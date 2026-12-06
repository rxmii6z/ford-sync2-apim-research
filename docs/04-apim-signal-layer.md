# 4. The APIM signal layer — what telemetry *is* available

Separately from the diagnostic socket, the APIM receives a set of **decoded
signals** from the VMCU over the IPC signal layer (`IPC_ILPROT`) and re-publishes
them to its own services. This is the clean, wired, read-only source for
"non-engine" telemetry. Reverse-engineered statically from `VNIGeneralSvc.dll`
(exports/imports + strings).

## 4.1 Signals that exist (confirmed)

| Signal | Mechanism | Evidence (string / key) |
|---|---|---|
| **Vehicle speed (km/h)** | EVM / CANIO | `EVM_VEHICLE_VehV`, `EVM_DRVRTSR_Vehicle_Speed_St`; CAN ID `0x3A`/`0x425` on MS-CAN |
| **Yaw rate** (lateral G proxy) | EVM | `EVM_VEHICLE_VehYaw` (`Yaw_W_Actl`) |
| **Outside air temperature** | EVM | `EVM_VEHICLE_OUTSIDE_AIR_TEMP (C=%d, F=%d)` |
| **GPS position / heading / time / date** | DataManager | namespace `GPSData`: `.Position`, `.Tracking`, `.Time`, `.Date` |
| **Passenger door status** | EVM | `EVM_PJBGATEWAY_PASSENGERDOORSTATUS` |
| **Power mode** (ign/ACC/…) | EVM | `EVM_POWERMODE` |
| **Illumination / compass / heading** | EVM / GPS | `Illum`, `Compass`, `Heading` |

That's a genuinely useful "cool telemetry" set: GPS track logging, speed, lateral
G from yaw, outside temp, doors, ignition state — all 100% wired, all read-only.

## 4.2 Signals that are **absent** (the honest limit)

The signal strings list **no** `coolant`, **no** intake/`IAT`, **no** `DPF`/FAP
regen, **no** `RPM`/engine speed, no gear, no fuel/odometer. Confirmed again by a
dedicated string sweep of `VNIGeneralSvc`, `DataManager`, and the `.bcf` signal DB.

In other words: **the MS-CAN signal set the VMCU forwards to the APIM does not
include engine parameters.** They are simply not there to read.

## 4.3 The read APIs (all read-only)

Three layers, increasing in granularity and cost. **Only call the read/subscribe
side** — never the `Set*`/`Send*`/`Write*` counterparts.

### A. DataManager (`DataManager.dll`) — simplest
Already-decoded values stored by namespace/key. Read with:
- `DMInit`, `DPCreateGenericNamespace`
- **`DPGetValueString`**, **`DPGetValueDWORD`**, **`DPGetValueBool`**

e.g. `DPGetValueString("GPSData", "Position", buf, n)`. No bus access at all.
(Avoid `DPSetValue*` = writes.)

### B. EVM (`EVM.dll`) — real-time events
- **`EVMSubscribe`**, `EVMUnsubscribe`
- Create a WinCE message queue, subscribe to event classes/IDs, read pushed
  messages (`EVM_VEHICLE_VehV`, `VehYaw`, `OUTSIDE_AIR_TEMP`, doors, power-mode).
- (Avoid `EVMWritePubQ` = publish.)

### C. CANIO (`CANIO.dll`) — raw signals
- `OpenSignalLayer`, `SetSignalFilters`, `CreateSignalQueue`,
  `ReceiveQueuedSignals`, **`ReceiveSignals`**, `GetOverlappedSignalResult`
- Subscribe to signal IDs (e.g. speed `0x3A`/`0x425`) and receive raw frames; you
  then need the bit/scale mapping from the `SyncGen2.bcf` signal database.
- (Avoid `SendSignals` / `SetSignalTimeouts`.)

## 4.4 The service's DID cache (identity only)

The APIM's diagnostic service persists the DIDs it polls into the registry at
`Software\Ford\DataManager\gns\OutboundDIDs`. The keys present are **identity
only**:

```
VIN, VMCUVersion, VMCUSoftwarePN, HardwarePN, AssemblyPN, APIMSerial, CalibrationPN
```

(Actual values redacted here — they are vehicle-identifying.) There is **no engine
DID** in this cache, which independently confirms the APIM never reads engine data
even via its own service.

## 4.5 Practical note

Exact function signatures and the numeric EVM event IDs are not reliably
extractable from `VNIGeneralSvc.dll` alone (ARMNT/Thumb-2 driven by pointer
tables; the real definitions live in `DataManager.dll` / `EVM.dll` / `CANIO.dll`).
A signal probe would start with DataManager (`DPGetValueString("GPSData",
"Position", …)`) to validate the "read the already-decoded store" approach, then
move to EVM for real-time values.
