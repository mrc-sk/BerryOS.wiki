# 构建与运行

## 环境要求

- clang（LLVM）/ ld.lld / llvm-objcopy
- python3 + pycdlib
- qemu-system-x86_64

## 安装工具链

```powershell
python tools/setup_toolchain.py
```

安装后**重启终端**使 PATH 生效。

## 构建内核

```powershell
.\build.ps1
```

生成 `build/disk.img`（raw 硬盘镜像）以及 `build/kernel.bin`、`build/boot.bin`。

## 生成可启动 ISO

```powershell
python tools/make_iso.py      # -> build/berryos.iso
```

ISO 采用 **El Torito no-emulation**：BIOS 将 `(boot 扇区 + 内核)` 合并镜像整体载入内存，
bootloader 无需 `int 0x13` 读盘，规避软盘仿真的几何/驱动器号坑，对 SeaBIOS、VMware、
Bochs 及物理机光驱均兼容。

## 在 QEMU 中运行

```powershell
qemu-system-x86_64 -drive file=build/berryos.iso,format=raw,if=ide,media=cdrom -boot d
```

无窗口验证：

```powershell
python tools/check_vga.py     # 串口 + VGA 内存检查
python tools/screenshot.py    # 生成 build/berryos-screen.png
```

## 无 make 的替代方式

直接双击 `run.bat`（自动构建 + 启动 QEMU 窗口）。
