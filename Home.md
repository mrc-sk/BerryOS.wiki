# BerryOS User Guide

BerryOS is a proprietary **hybrid kernel** operating system, currently based on x86_64 (with ARM64 and RISC-V planned),
written in C and assembly, and featuring a proprietary graphics stack.

> **Current status — M5 "desktop loop closed" is done.**
> The whole screen is a desktop now: wallpaper, an icon column and a taskbar, with the
> command line living inside a draggable, raisable, closable **Terminal window**. UIs are
> described in `Bui`, a declarative text language, and executables are `.bppg` text files
> — a Bui interface plus an ordinary shell script. The old split-screen demo (console on
> the top half, a `Click +1` button on the bottom half) is gone.
> Verified on QEMU (SeaBIOS) and VirtualBox; VMware and bare metal (Legacy/CSM BIOS) also boot.

> **Licence Notice**: This project is released under the **AGPL-3.0**, with additional **restrictions on non-commercial use**.
> See [Licence](./License) for details.

## Quick Start

One command — build the kernel, pack the ISO and launch QEMU:

```powershell
powershell -File run.ps1                 # build + make ISO + open a QEMU window
powershell -File run.ps1 -Headless       # same, but with no window (for scripted checks)
powershell -File run.ps1 -NoBuild        # skip rebuilding, just boot the existing ISO
powershell -File run.ps1 -SkipRun        # build + make ISO only
```

> Invoke it as `powershell -File run.ps1`; plain `.\run.ps1` may not execute in some sandboxed hosts.

Step by step, if you prefer:

```powershell
powershell -File build.ps1               # build the kernel and bootloader -> build/disk.img
python tools/make_iso.py                 # generate build/berryos.iso (El Torito no-emulation)
qemu-system-x86_64 -drive file=build/berryos.iso,format=raw,if=ide,media=cdrom -boot d
```

## What you should see

1. The kernel prints `BerryOS 0.0.1 -- hybrid kernel booting on x86_64`.
2. Subsystem self-tests report `[M1] MM self-test`, `[M4] ATA self-test`, `[BFS] self-test`,
   and `[M4] graphics: VBE fb bound @0x... (WxH, pitch N, Bbpp)`.
3. A boot splash, then the **desktop**: wallpaper, an icon column on the left and a taskbar
   at the bottom. A **Terminal window** holds the command line; other windows hold the
   built-in About and Bui Playground interfaces.
4. Double-click an icon to open it, drag a title bar to move a window, click the close box
   to dismiss it.

The kernel log is written to `build\kernel_run.log` (debug-console port `0xE9`
when launched through `run.ps1`).

## Headless verification

```powershell
python tools/desktop_smoke.py      # pixels + keyboard + real mouse, against build/disk.img
python tools/desktop_smoke.py iso  # same, against build/berryos.iso
python tools/shell_smoke.py        # drive the shell through a full command sequence
```

`desktop_smoke.py` asserts three different things, because "did it render?" cannot be
answered from a log: exact pixel colours via Pillow, real scan codes through the monitor's
`sendkey`, and real PS/2 mouse input via `mouse_move` / `mouse_button`.

## Documentation

- [Build and Run](./Build)
- [Boot Process](./Boot)
- [Kernel Architecture](./Architecture)
- [Graphics Stack (M3)](./Graphics)
- [Desktop, Bui and .bppg (M5)](./Desktop)
- [Roadmap](./Roadmap)
- [Licence](./License)
