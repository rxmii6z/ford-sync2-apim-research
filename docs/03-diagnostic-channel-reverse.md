# 3. The ISO 15765 diagnostic socket — full reverse

This is the technical heart of the project. The SYNC 2 firmware exposes a
diagnostic channel as a **Winsock socket** on a custom address family. We
recovered the entire usage recipe from two shipping DLLs — `VNILib.dll` (the
transport wrapper) and `VNIDiagSvc.dll` (the diagnostic service that uses it) —
then spent ~10 on-car builds learning why a *second* process can send on it but
never receive.

> All analysis is static (capstone/pefile) plus on-car read-only probes. Addresses
> below are the firmware's own (image base `0x10000000` for `VNIDiagSvc`).

## 3.1 The address family and sockaddr

The diagnostic socket uses Winsock **address family `0x21`**. Its sockaddr is
**10 bytes**:

```c
struct iso_sa {        // 10 bytes, little-endian
    uint16_t family;   // 0x0021
    uint16_t src;      // local logical address (APIM = 0x00D0)
    uint16_t z;        // 0
    uint16_t mark;     // 1
    uint16_t tgt;      // target logical address (offset 8)
};
```

A UDS request/response rides as the socket payload: request `22 DIDhi DIDlo` →
response `62 DIDhi DIDlo <data…>`, or a negative response `7F 22 <NRC>`.

## 3.2 The open sequence (from `UpdateOutboundDiag` @ `0xEF0C`)

Reconstructed call-for-call from the firmware:

```c
WSADATA w; WSAStartup(0x0202, &w);                       // Winsock 2.2
SOCKET s;
VNI_OpenDiagnosticTP(&s, sendTO_ms, recvTO_ms, 0);       // VNILib.dll; != 0 = OK
DWORD ta = 0;
setsockopt(s, 0xD000 /*SOL_ISO*/, 0xD0000001 /*SO_TA_TYPE*/, &ta, 4);
// bind + connect use a zeroed sockaddr => {0x21, 0xD0, 0, 1, 0}
struct iso_sa local  = {0x0021, 0x00D0, 0, 1, 0};
struct iso_sa remote = {0x0021, 0x00D0, 0, 1, 0};        // target 0 = itself
bind(s,    (sockaddr*)&local,  10);
connect(s, (sockaddr*)&remote, 10);
// then, per DID:
WSASend(s, &wsabuf /* "22 F1 41" */, 1, &nsent, 0, 0, 0);
WSARecvFrom(s, &rbuf, 1, &nrecv,
            NULL,                 // lpFlags = NULL  (important)
            (sockaddr*)&from, &fromlen /* =10 */,
            NULL, NULL);          // no overlapped
```

Notable points, all verified:

- **Default timeouts are 2500 ms** (overridable via registry
  `…\VNIDiagSvc\DiagSendTimeout` / `DiagRecvTimeout`).
- The firmware's **target is `0` (itself)** — it reads *its own* identity DIDs
  (`F141` = ECU part number, etc.). It never addresses another ECU on this socket.
- `WSARecvFrom` is called with **`lpFlags = NULL`**, `fromlen = 10`, no overlapped.

## 3.3 What `VNI_OpenDiagnosticTP` actually does

Disassembled from a memory dump of `VNILib.dll`:

```c
HANDLE m = CreateMutex(NULL, FALSE, "VNIOutbound_Mtx");   // single-owner
DWORD  r = WaitForSingleObject(m, arg4 /* = 4th param */);
if (r == WAIT_TIMEOUT /*0x102*/) return 0x102;            // fails cleanly if busy
// only if the mutex was acquired:
SOCKET s = WSASocketW(0x21 /*af*/, 4 /*type=SOCK_RDM*/, 3 /*proto=ISO15765R*/,
                      NULL, 0, WSA_FLAG_OVERLAPPED);
setsockopt(s, 0xFFFF, 0x1005 /*SO_SET_SVC_TYPE*/, &svc, 4);
setsockopt(s, 0xFFFF, 0x1006 /*SO_RCVTIMEO*/,    &recvTO, 4);
setsockopt(s, 0xFFFF, 0x1007 /*SO_SNDTIMEO*/,    &sendTO, 4);
```

Two facts matter enormously:

- **protocol = 3 = ISO15765R = the *routed* transport.** So any socket opened this
  way is already on the routed path — reaching another ECU is an *addressing*
  question, not a transport-selection question.
- The mutex is named **`VNIOutbound_Mtx`** — "**Outbound**". The open **fails
  cleanly** (returns `0x102`) if the mutex is already held. `VNILib.dll` exports
  **no receive function** (`VNI_OpenDiagnosticTP`, `VNI_CloseDiagnosticTP`,
  `VNI_SendDisplayTP`, power/reboot helpers — but nothing to *read*). So reception
  is done with raw Winsock `WSARecvFrom` on the socket, exactly as in §3.2.

## 3.4 The investigation: why a second process can't receive

We built read-only probes that replicate the firmware and tried to read a DID.
Consistent result across **every** variation: **`WSASend` succeeds, `connect`
succeeds, but `WSARecvFrom` returns `WSAEINVAL (10022)` immediately** (not a
timeout). The matrix we ruled out:

| Variable tried | Values tested | Result |
|---|---|---|
| Target address | self `0x00`, PCM `0xE0`, Bus_1 nodes `A2/A4/A6`, `0xE8`, functional, tester `0xF1` | recv `10022` (functional send = `10051` NETUNREACH) |
| Receive call form | `recv()`, `recvfrom()`, `WSARecv`, `WSARecvFrom(from=NULL)`, overlapped+event | all recv `10022` |
| `lpFlags` | `NULL` vs `&flags` | no difference |
| Local `bind` sockaddr | last field `0xD0` vs firmware's `0` | no difference |
| Source address | APIM `0xD0` vs tester `0xF1` | bind accepted, recv still `10022` |
| Transport | confirmed already ISO15765R (routed) | n/a |
| Timing / ownership | our open returns `1`, not `0x102` → we **hold** the mutex | no contention at that instant |

The decisive observations:

1. **The error is `WSAEINVAL`, immediate — never `WSAETIMEDOUT`.** If the problem
   were "no one is answering", we'd get a 2500 ms timeout. An immediate EINVAL
   means the *receive call itself* is being rejected by the stack for this socket.
2. **An exact, byte-for-byte replica of the firmware's own `readDID` still fails.**
   `readDID` (@ `0xEA0C`) calls `WSASend` then `WSARecvFrom(lpFlags=NULL,
   from=&from, fromlen=10, overlapped=NULL)` — identical to our probe. So it is not
   our code.
3. **We do acquire the channel** (open returns `1`, not `0x102`), so this is not
   mutex contention in the moment.

### Conclusion

The only explanation consistent with all of it: **the inbound/receive side of the
diagnostic channel is bound to the resident diagnostic service (`VNIDiagSvc`), not
to whoever opens a socket.** `VNIDiagSvc` runs continuously; the `VNIOutbound_Mtx`
only guards the brief *open* critical section, but the service's own socket stays
registered as the receiver for the APIM's address. A second, user-mode socket is
allowed to *transmit*, but the routed ISO 15765R dispatcher delivers responses to
the service's endpoint — so our `WSARecvFrom` has no valid inbound flow and is
rejected with EINVAL.

Making reception work would require **stopping, replacing, or hooking
`VNIDiagSvc`** — i.e. modifying a running vehicle-module service. That crosses the
read-only line (and risks the platform watchdog), so **this path is closed by
design**, and we stopped here.

## 3.5 Why this still doesn't get you engine data anyway

Even if reception worked, the firmware only ever targets address `0` (itself), and
the only DIDs the APIM's service is configured to poll are **identity** values
(see [docs/04](04-apim-signal-layer.md) §cache). The engine (PCM) is behind the
VMCU gateway on C-CAN. See [docs/05](05-conclusion-and-obd.md) for the full
architectural verdict.
