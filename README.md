# Ford SYNC 2 (APIM) — Telemetry Research & Reverse Engineering

A read-only reverse-engineering study of the **Ford SYNC 2 / MyFord Touch** head
unit (APIM), aimed at answering one concrete question:

> Can a custom app running on the SYNC 2 touchscreen read live **engine** data
> (coolant temp, intake air temp, DPF/FAP regeneration, RPM…) to display cool
> telemetry — **using only the car's existing wiring, and without ever writing
> to a vehicle module?**

Short answer, proven the hard way: **no — not from inside the APIM.** The engine
data never reaches anything the head unit can read. This repo documents *why*, in
enough detail that the next person doesn't have to rediscover it, plus the
architecture we mapped along the way and the viable alternative (a wired USB
OBD adapter).

Target vehicle: **Ford Focus ST 2.0 TDCi, Mk3 phase 2 (2015)**, SYNC 2 head unit.
The findings generalize to most C1-platform Ford SYNC 2 units (i.MX51 / Windows CE 6.0).

---

## ⚠️ Read-only, non-destructive, educational

**The single rule of this whole project: READ ONLY.** Every experiment only ever
*reads* data. Nothing here writes to, flashes, calibrates, or actuates any vehicle
module. Only these diagnostic read services are ever sent:

- UDS `0x22` ReadDataByIdentifier
- OBD-II Mode `0x01` (current data)
- UDS `0x19 02` ReadDTCInformation

**Never** `0x2E` (WriteDataByIdentifier), `0x14` (ClearDTC), `0x31`
(RoutineControl), `0x2F` (IOControl), or any reflash/calibration service.

This is research on the author's **own vehicle**, for understanding and personal
telemetry. It is not a jailbreak tutorial, not an exploit kit, and contains no
vehicle-identifying data. Reverse engineering for interoperability/education.
Do not use any of this to tamper with a vehicle you don't own, or with safety or
emissions systems. No warranty — touching a car's electronics is at your own risk.

---

## TL;DR — what we learned

1. **The SYNC 2 head unit is a Windows CE 6.0 ARM computer (i.MX51)** that reaches
   the vehicle network only indirectly, through a secondary microcontroller (the
   **VMCU**) over an internal IPC link. See [docs/01](docs/01-platform.md) and
   [docs/02](docs/02-vehicle-network-architecture.md).

2. **The APIM has a real diagnostic channel** (an ISO 15765 / UDS socket, Winsock
   address family `0x21`). We reverse-engineered it completely — the open
   sequence, the 10-byte sockaddr, the send/receive calls — from the shipping
   firmware. See [docs/03](docs/03-diagnostic-channel-reverse.md).

3. **But a second (user) process cannot receive on that channel.** A parallel
   socket can *transmit* requests, yet every *receive* fails immediately with
   `WSAEINVAL (10022)` — even a byte-for-byte replica of the firmware's own code.
   The receive endpoint is owned by the APIM's resident diagnostic service
   (`VNIDiagSvc`). This was established across ~10 on-car test builds.

4. **The engine data isn't available to the APIM by *any* route:** not the diag
   socket (reception reserved), not the signal layer (no engine signals), not raw
   CAN (the CAN controllers live on the VMCU, not the APIM). The engine (PCM) sits
   on the powertrain bus **behind the VMCU gateway**, which simply doesn't forward
   those parameters to the head unit. See [docs/05](docs/05-conclusion-and-obd.md).

5. **What the APIM *can* give you, 100% wired & safe:** GPS (position/heading/
   speed), CAN vehicle speed, yaw rate (lateral G), outside-air temperature, door
   and power-mode state — via the APIM "signal layer" (DataManager / EVM / CANIO).
   See [docs/04](docs/04-apim-signal-layer.md).

6. **For engine data, the clean wired path is a USB OBD adapter.** The head unit's
   USB host stack already works and ships a generic USB-serial (CDC-ACM) class
   driver that enumerates a serial device as a `COMx` port — so a **CDC-class USB
   ELM327** on the OBD port is feasible, and leaves Bluetooth free for the phone
   (a Bluetooth ELM327 would fight the phone for the SYNC 2 BT stack).

---

## Documents

| File | Contents |
|---|---|
| [docs/01-platform.md](docs/01-platform.md) | The SYNC 2 platform: Windows CE 6.0, i.MX51, build toolchain, OS quirks |
| [docs/02-vehicle-network-architecture.md](docs/02-vehicle-network-architecture.md) | APIM ↔ VMCU, the CAN buses, how the head unit reaches (and doesn't reach) the vehicle network |
| [docs/03-diagnostic-channel-reverse.md](docs/03-diagnostic-channel-reverse.md) | Full reverse of the ISO 15765 diagnostic socket, and the complete investigation into why reception fails |
| [docs/04-apim-signal-layer.md](docs/04-apim-signal-layer.md) | The APIM signal layer (DataManager/EVM/CANIO): what telemetry *is* available |
| [docs/05-conclusion-and-obd.md](docs/05-conclusion-and-obd.md) | The verdict, the architectural reason, and the USB-OBD path |
| [docs/06-methodology-and-tools.md](docs/06-methodology-and-tools.md) | How we did it: memory-dumping locked DLLs, cross-module disassembly, safety discipline |

---

## Status

Reverse-engineering phase **complete**. The diagnostic-channel question is answered
and closed. Remaining practical work (a separate effort): a `COMx` ELM327 reader
for engine data, and a signal-layer probe for the "cool" telemetry.

## License

Documentation licensed under **CC BY 4.0** — use it, build on it, just credit back.
