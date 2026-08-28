# BerryOS User Guide

BerryOS is a proprietary **hybrid kernel** operating system, currently based on x86_64 (with ARM64 and RISC-V planned),
written in C and assembly, and featuring a proprietary GPU direct-drive graphics stack.

&gt; **Licence Notice**: This project is released under the **AGPL-3.0**, with additional **restrictions on non-commercial use**.
&gt; See [Licence](./License) for details.

## Quick Start

Build and generate a bootable ISO:

```powershell
.\build.ps1                 # Build the kernel and bootloader -&gt; build/disk.img
python tools/make_iso.py    # Generate build/berryos.iso (El Torito no-emulation)
```

Boot in QEMU:

```powershell
qemu-system-x86_64 -drive file=build/berryos.iso,format=raw,if=ide,media=cdrom -boot d
```

Upon boot, you should see the kernel initialise the M0 / M1 / M4 stages in sequence, followed by the execution of user tasks (such as `[task 1] run 1`).

## Documentation

- [Build and Run](./Build)
- [Boot Process](./Boot)
- [Kernel Architecture](./Architecture)
- [Licence](./License)
- [Roadmap](./Roadmap)
