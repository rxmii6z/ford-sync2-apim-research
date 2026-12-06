# 6. Methodology & tools

How the research was actually done — useful if you want to reproduce or extend it.

## 6.1 Safety discipline (the rule that shaped everything)

Everything is **read-only**. Concretely:

- Only diagnostic *read* services are ever emitted: UDS `0x22`, OBD `0x01`,
  UDS `0x19 02`. A hard guard in the probe code refuses anything else before it
  ever hits the socket.
- On-car probes use **one** channel open, **one** connect, and **no** close loop —
  repeated open/close or multiple simultaneous opens can trip the platform
  watchdog and reboot the unit.
- Static binary analysis is done entirely **offline** on a PC. It is not a vehicle
  action and carries no risk to the car.

## 6.2 On-device recon

Because embedded Windows CE has no shell, each operation is a self-contained ARM
`.exe` that runs on one tap and writes a UTF-16 log (and/or shows a `MessageBox`):

- **recon tool** — dumps the registry/system tree (buses, services, drivers, USB
  config) to a text report. This is where the CAN topology, the diag transports,
  and the USB-serial driver were all found.
- **memory-dump tool** — see §6.3.

## 6.3 Dumping locked system DLLs (ToolHelp + ReadProcessMemory)

The interesting DLLs (`VNILib`, `DataManager`, `EVM`, `CANIO`, `VNISending`) can't
be copied — `CopyFile` returns `ERROR_ACCESS_DENIED (5)`. Two failed approaches and
the fix:

1. **`CopyFile`** → `ACCESS_DENIED`. (Locked on flash.)
2. **`LoadLibrary` + read from the returned handle** → returned a kernel-space base
   (`0x86xxxxxx`) unreadable from user mode, and the handle wasn't the real image
   base. Dump = 0 bytes.
3. **Working method:** `CreateToolhelp32Snapshot` + `Module32First/Next` to get the
   module's *real* base (`modBaseAddr`) and size (`modBaseSize`), then
   `ReadProcessMemory(GetCurrentProcess(), base+off, …)` page by page (4 KB),
   zero-filling any unreadable page to preserve RVA alignment. `ReadProcessMemory`
   performs the copy kernel-assisted, so it reads regions a direct user-mode read
   would fault on.

Note: a memory dump is the **loaded image** (sections spread by RVA, IAT resolved),
not the on-disk file, and the PE header page may be freed (zeroed) — which is fine
for disassembly. Offset in the dump == RVA.

## 6.4 Static analysis

- **pefile + capstone** (ARM & Thumb-2) on a PC.
- For headered DLLs (e.g. `VNIDiagSvc.dll`), resolve `bl`/`b` thunks to import
  names via the IAT, and annotate `ldr`-literal loads with their pointed-to string
  or import. This is how `WSASend`/`WSARecvFrom`/`setsockopt`/`VNI_OpenDiagnosticTP`
  etc. were identified at their call sites.
- For headerless **memory dumps** (e.g. `VNILib.dll.bin`, PE header page freed),
  disassemble raw at `offset == RVA`, infer the image base from literal-pool
  pointers to known strings, and read string/const literals directly from the dump.
- **Cross-module** disassembly was essential: `VNIDiagSvc` *calls into* `VNILib`
  (`VNI_OpenDiagnosticTP`), so understanding the socket meant disassembling both.

## 6.5 On-car probe loop

Each hypothesis became a tiny read-only `.exe` copied to the unit via USB key, run
once, and its log file read back. Roughly a dozen iterations walked the space of
targets, receive-call forms, bind/connect sockaddr fields, and source addresses
(see [docs/03](03-diagnostic-channel-reverse.md) §3.4) until the EINVAL-on-receive
behaviour was fully characterised and explained.

## 6.6 Reproducing

1. Install an on-device file manager / jailbreak so you can run custom `.exe`s and
   read `\Windows\`.
2. Build the recon and memory-dump tools (see [docs/01](01-platform.md) toolchain)
   and pull the registry report + the `VNI*`/`DataManager`/`EVM`/`CANIO` DLLs.
3. Disassemble offline (pefile/capstone), per §6.4.
4. For any on-car test, keep it read-only and single-open (§6.1).
