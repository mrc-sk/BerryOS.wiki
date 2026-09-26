# BerryOS User Guide

BerryOS is a proprietary **hybrid kernel** operating system, currently based on x86_64 (with ARM64 and RISC-V planned),
written in C and assembly, and featuring a proprietary graphics stack.

> **Current status — M3 "graphics lit up" is done.**
> The VBE framebuffer, a GUI task and the PS/2 mouse all work: the lower half of the screen shows a
> window with a `Click +1` button and a live mouse cursor. Clicking the button increments the counter.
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
3. The screen splits: the **upper half** is the framebuffer console, the **lower half** is the GUI
   (window + `Click +1` button + mouse cursor). Demo tasks (`[task N] run K`) run alongside.
4. Move the mouse inside the QEMU window and click the button — the counter goes `0 -> 1 -> 2 ...`.

The kernel log is written to `build\kernel_run.log` (debug-console port `0xE9`
when launched through `run.ps1`).

## Headless verification

```powershell
python build/grab_iso.py       # boot with no window and capture frames
python build/grab_mouse.py     # inject mouse movement, verify the cursor follows
python build/grab_click.py     # inject a click, verify the counter increments
```

## Documentation

- [Build and Run](./Build)
- [Boot Process](./Boot)
- [Kernel Architecture](./Architecture)
- [Graphics Stack (M3)](./Graphics)
- [Roadmap](./Roadmap)
- [Licence](./License)
