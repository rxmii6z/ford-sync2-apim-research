# 2. Vehicle-network architecture (APIM ↔ VMCU ↔ CAN)

This is the single most important thing to understand, because it dictates what is
and isn't reachable from the head unit.

## The head unit does not touch CAN directly

```
   ┌─────────────────────────┐        IPC (IPCMP, ~250 kbit/s)       ┌──────────────┐
   │        APIM             │  ───────────────────────────────────  │     VMCU     │
   │  (Windows CE 6.0 / ARM) │                                        │ (gateway µC) │
   │  apps, Bluetooth, UI    │                                        │  SJA1000 CAN │
   └─────────────────────────┘                                        └──────┬───────┘
                                                                              │
                                          ┌───────────────────────────────────┼───────────────────────────┐
                                          │                                   │                           │
                                     ┌────┴─────┐                        ┌────┴─────┐               ┌──────┴─────┐
                                     │  B-CAN   │                        │  C-CAN   │               │  C3-CAN    │
                                     │ (CAN\0)  │                        │ (CAN\1)  │               │ (CAN\2)    │
                                     │ body     │                        │ POWERTRAIN│              │            │
                                     └──────────┘                        └────┬─────┘               └────────────┘
                                                                              │
                                                                         ┌────┴────┐
                                                                         │   PCM   │  ← engine data lives here
                                                                         │ (0x7E0) │
                                                                         └─────────┘
```

Key facts, all confirmed from the unit's registry (`Comm\VehicleNetwork\…`):

- The **APIM talks only to the VMCU**, over an internal **IPC** link
  (`IPCMP` miniport). It has no CAN transceiver of its own.
- The **VMCU** is the gateway. It owns the physical CAN controllers (`SJA1000x`)
  for **B-CAN** (`CAN\0`, body), **C-CAN** (`CAN\1`, *powertrain*), and
  **C3-CAN** (`CAN\2`).
- The engine control module (**PCM**) is on **C-CAN**, i.e. **behind the VMCU
  gateway**, two hops away from anything running on the APIM.

## What the IPC link carries to the APIM

Over that single IPC pipe, the VMCU exposes to the APIM exactly two kinds of
transport, and nothing else:

1. **A diagnostic transport** — `IPC\0` upper-binds to **ISO15765R** (a *routed*
   ISO 15765 / UDS transport). This is the socket reverse-engineered in
   [docs/03](03-diagnostic-channel-reverse.md). Registry also lists the full diag
   transport set: `ISO15765 (ISO2:)`, `ISO14230 (ISO1:)`, `DIAGPROT (ISO3:)`,
   `ISO15765RDisp (ISO4:)`.

2. **A signal layer** — `IPC_ILPROT` (`ILP0:`), the decoded-signal path consumed
   by the APIM services (DataManager / EVM / CANIO). See
   [docs/04](04-apim-signal-layer.md).

## Ford 1-byte logical addressing

Ford's internal diagnostic addressing uses the **low byte** of the standard
`0x7xx` diagnostic CAN ID:

| Module | 11-bit diag ID | 1-byte logical address |
|---|---|---|
| APIM (head unit) | `0x7D0` | `0xD0` |
| PCM (engine) | `0x7E0` | `0xE0` |
| TCM (transmission) | `0x7E1` | `0xE1` |

The APIM's own `LocalSourceAddress` is `0xD0` (confirmed in the registry). The
functional group `E0/E1/E2` (PCM/TCM) lives on the VMCU's `Bus_1`.

## Consequence

Because the APIM reaches the vehicle only through the VMCU, and the VMCU forwards
only (a) a decoded signal set and (b) a diagnostic transport whose reception is
owned by the APIM's own service, the head unit's "view" of the car is whatever the
VMCU chooses to publish. As [docs/04](04-apim-signal-layer.md) shows, that view
**contains no engine parameters**.
