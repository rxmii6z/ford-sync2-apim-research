# 1. The SYNC 2 platform

Everything below was read from the live unit via a small on-device recon tool
(a self-contained `.exe`, since embedded Windows CE has no command shell).

## Hardware & OS

| Parameter | Value | Notes |
|---|---|---|
| OS | Windows CE 6.0 (Windows Embedded Automotive) | build 0, platform 3 |
| CPU | ARM (Cortex-A8) | CPU type 3080, level 4, rev 0x0005 |
| SoC | Freescale/NXP **i.MX51** | |
| OEM string | "Ford Sync GenII" | |
| RAM | ~495 MB total | |
| Display | 800 × 480, resistive touch | |
| Memory page size | 4096 bytes | relevant to memory dumping |

The head unit is the **APIM** (Accessory Protocol Interface Module): the CPU,
flash, Bluetooth, screen and software all live here. This is where any custom app
runs. The APIM does **not** connect to the vehicle CAN buses directly — see
[docs/02](02-vehicle-network-architecture.md).

The stock UI is Flash (SWF / ActionScript 2) rendered by `Desktop.exe`. A custom
app can be a native `.exe` or a Flash-skin plugin.

## Build toolchain

Code is cross-compiled for **Windows CE 6.0 / ARM** with the cegcc toolchain
(`arm-mingw32ce-gcc`), most conveniently via the ENLYZE Docker image:

```bash
docker run --rm -v "$PWD":/work -w /work \
  ghcr.io/enlyze/windows-ce-build-environment-arm \
  arm-mingw32ce-gcc -O2 -DUNDER_CE -D_WIN32_WCE=0x0600 \
  -o build/app.exe src/app.c -lws2
```

Validate the resulting PE before copying it to the unit:

- **Machine** = `0x01C0` (ARM) or `0x01C2` (ARMNT/Thumb-2)
- **Subsystem** = `9` (Windows CE GUI)

## OS quirks that bite you

- **No `cmd.exe`.** Embedded CE has no command interpreter; `.bat` files don't run.
  Wrap every operation in a one-tap `.exe` that writes a log file and/or shows a
  `MessageBox`.
- **No ANSI `wsprintfA`** in `coredll`. The ANSI formatting helpers are missing.
  Work in UTF-16 (`WCHAR`) everywhere, and write logs as raw UTF-16.
- **`CreateFile(CREATE_ALWAYS)` quirk** on some USB-FAT drivers: overwriting an
  existing file can "succeed" with `GetLastError() == 0` but write nothing.
  Delete/rename the previous output before re-running a tool.
- **Core DLLs are not copyable.** `CopyFile` on the key system DLLs returns
  `ERROR_ACCESS_DENIED (5)` — they're locked on flash. The workaround (dumping
  them from memory) is in [docs/06](06-methodology-and-tools.md).
- **A USB watchdog guards the host port.** The host-controller registry key keeps
  a reboot counter and a class/VID blacklist; misbehaving USB devices can induce a
  reboot. Well-behaved mass-storage and CDC-serial devices are fine.
