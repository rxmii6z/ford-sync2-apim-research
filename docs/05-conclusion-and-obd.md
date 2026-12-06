# 5. Verdict, and the wired OBD path

## 5.1 Verdict — engine data is not reachable from the APIM

We checked **four** doors into engine data from inside the head unit. All four are
closed:

| # | Path | Result |
|---|---|---|
| 1 | **Diagnostic socket** (ISO 15765 / UDS) | Reception reserved to the resident `VNIDiagSvc` service; a parallel socket can send but never receive (immediate `WSAEINVAL`). Proven across ~10 on-car builds incl. a byte-exact firmware replica. See [docs/03](03-diagnostic-channel-reverse.md). |
| 2 | **Service DID cache** (`…\DataManager\gns\OutboundDIDs`) | Identity only (VIN, part numbers, serial). The service polls **no** engine DID. |
| 3 | **Signal layer** (DataManager / EVM / CANIO / `.bcf`) | **No** engine signals (no coolant/intake/DPF/RPM). See [docs/04](04-apim-signal-layer.md). |
| 4 | **Raw CAN** | The CAN controllers (`SJA1000x`) are on the **VMCU**, not the APIM. The APIM reaches them only through the IPC diag/signal transports — i.e. doors 1–3. No direct bus access. |

### The architectural reason

The engine controller (PCM) sits on the **powertrain bus (C-CAN), behind the VMCU
gateway**. The VMCU exposes to the head unit only:

- a **signal set that excludes engine parameters**, and
- a **diagnostic transport whose reception is captured by the APIM's own service**.

So the engine's live data never propagates to anything an app on the APIM can read.
This isn't a bug to defeat; it's how the gateway is designed (load/isolation between
the infotainment domain and the powertrain domain). The engine data lives only on
**HS-CAN at the OBD-II connector**.

## 5.2 The wired alternative: a USB OBD adapter

Since the data is at the OBD port, the clean, wired, read-only way to it is an
**OBD adapter (ELM327)** — and it can be done over **USB**, so Bluetooth stays free
for the phone.

### Why not Bluetooth
A Bluetooth ELM327 uses the Serial Port Profile and would have to share the SYNC 2
Bluetooth radio with the phone (HFP/A2DP/PBAP). Juggling a second BT link alongside
the phone is unreliable and tends to cost you hands-free/audio. Wired USB avoids the
conflict entirely.

### Why USB is feasible (verified from the unit)
- **USB host works.** Host controllers `HCD_HSOTG` (+ `EHCI`/`OHCI`) are present and
  hub-enabled; mass storage on the same port is already used routinely.
- **A generic USB-serial class driver ships:** `AutoUSBSer.DLL` is registered for
  both `SERIAL_CLASS` and `USBSER_CLASS` (USB **CDC-ACM**), prefix `"COM"`. A CDC
  serial device **enumerates automatically as a `COMx` port**.
- **CDC is not blacklisted.** The host controller's class blacklist blocks HID-boot,
  printer, video, smart-card, wireless (`0xE0`) and misc (`0xEF`) — but **not**
  `0x02`/`0x0A` (CDC) nor `0x08` (mass storage).

So a CDC-class USB ELM327 should enumerate as `COMx`; an app opens it with
`CreateFile("COMx:")` and speaks ELM AT commands, then OBD-II mode 01:

- `01 05` — engine coolant temperature (`°C = A − 40`)
- `01 0F` — intake air temperature (`°C = A − 40`)
- `01 0C` — engine RPM, `01 0D` — vehicle speed
- DPF/FAP regeneration: manufacturer-specific DID + EGT proxies (PID sweep,
  read-only)

### Caveats
- **Pick a CDC-ACM adapter**, not an FTDI/CH340/PL2303 one — those use vendor
  drivers that aren't on the image (adding one means a registry `LoadClients` entry).
- `COM3` is already taken by the telematics modem; `AutoUSBSer` will assign another
  free `COMx`, so the app should scan ports.
- The USB port has a watchdog (reboot counter + VID/PID blacklist); a well-behaved
  CDC serial device is low-risk.

## 5.3 What a finished telemetry app looks like

- **Engine signals** (coolant / intake / DPF / RPM): USB CDC ELM327 on OBD → `COMx`.
- **"Cool" signals** (GPS track, speed, lateral-G via yaw, outside temp): APIM
  signal layer (DataManager/EVM), no adapter needed.
- A single 800×480 GUI on the SYNC 2 screen can merge both sources.

All of it read-only.
