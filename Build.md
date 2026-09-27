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

## 一键构建 + 运行（推荐）

```powershell
powershell -File run.ps1
```

`run.ps1` 依次完成「编译内核 → 生成 El Torito ISO → 启动 QEMU」，并把内核日志落到
`build\kernel_run.log`。

| 命令 | 作用 |
|---|---|
| `powershell -File run.ps1` | 构建 + 打 ISO + 打开 QEMU 窗口（可交互） |
| `powershell -File run.ps1 -Headless` | 同上但不弹窗，配合抓帧脚本验证 |
| `powershell -File run.ps1 -NoBuild` | 跳过编译，直接启动已有 ISO |
| `powershell -File run.ps1 -SkipRun` | 只构建 + 打 ISO，不启动 QEMU |

> 请用 `powershell -File run.ps1` 调用；在部分受限终端里直接 `.\run.ps1` 点源执行不会真正跑起来。

也可以直接双击 **`run.bat`**（等价于构建 + 启动 QEMU 窗口）。

## 构建内核

```powershell
powershell -File build.ps1            # -> build/disk.img + boot.bin + kernel.bin
powershell -File build.ps1 -Clean     # 清理重建
powershell -File build.ps1 -Vmdk      # 额外生成 build/berryos.vmdk（VMware）
```

脚本会先跑 `tools/kern_size.py`：量出内核真实大小，注入
`-DKERNEL_COPY_BYTES` / `-DKERNEL_SECTORS`，并检查它是否超出 bootloader 的低内存暂存窗口
（超出直接失败，而不是留到运行时踩坏 BIOS 数据）。

## 生成可启动 ISO

```powershell
python tools/make_iso.py      # -> build/berryos.iso
```

ISO 采用 **El Torito no-emulation**：BIOS 将 `(boot 扇区 + 内核)` 合并镜像整体载入内存，
bootloader 无需 `int 0x13` 读盘，规避软盘仿真的几何/驱动器号坑，对 QEMU（SeaBIOS）、
VirtualBox、VMware、Bochs 及物理机光驱均兼容。

## 在 QEMU 中运行

```powershell
qemu-system-x86_64 -drive file=build/berryos.iso,format=raw,if=ide,media=cdrom -boot d
```

## 无窗口验证

```powershell
python tools/desktop_smoke.py      # 无窗口启动 + 像素/键盘/鼠标断言 -> build/desktop_smoke/
python tools/desktop_smoke.py iso  # 同上，对 build/berryos.iso
python tools/shell_smoke.py        # 驱动 shell 跑完整命令序列 -> build/shell_smoke/
python tools/check_vga.py          # 串口 + VGA 文本内存检查
python tools/screenshot.py         # 生成 build\berryos-screen.png
```

> 抓内核日志要用 `-debugcon file:`：`serial_putc()` 写的是 QEMU 的 debugcon 端口 `0xE9`，
> **不是 COM1**，所以 `-serial` 什么也抓不到。

## 在 VirtualBox 中运行

图形栈使用标准 VBE（`int 0x10`）后，VirtualBox 同样可以点亮，而且鼠标捕获比 QEMU 窗口更稳定，
适合做交互体验：

```powershell
python tools/make_iso.py

VBoxManage createvm --name BerryOS --ostype Other_64 --register
VBoxManage modifyvm BerryOS --memory 256 --ioapic on --vram 16 --graphicscontroller vboxvga
VBoxManage storagectl BerryOS --name IDE --add ide --controller PIIX4
VBoxManage storageattach BerryOS --storagectl IDE --port 1 --device 0 `
                        --type dvddrive --medium "$PWD\build\berryos.iso"
VBoxManage startvm BerryOS
```

## 在 VMware Workstation 中运行

> 注意：
> 1. `disk.img` 是**硬盘 MBR 镜像**，不能挂成 CD-ROM/软盘。
> 2. bootloader 使用 **2MB 页** 页表，避免 VMware 虚拟 CPU 不支持 1GB 大页导致 Triple Fault。

```powershell
powershell -File build.ps1 -Vmdk     # 生成 build\berryos.vmdk
```

然后删除 VM 目录下残留的 `*.lck` 锁文件夹，启动「其他 64 位」虚拟机即可。

## 物理机

ISO 写入 U 盘、`disk.img` 用 `dd` 写入 U 盘均可从物理机启动，但**必须开启 Legacy/CSM 引导**：
本项目的 bootloader 是 BIOS 实模式起步的，纯 UEFI（无 CSM）机器暂时无法启动。
