# 启动流程

BerryOS 使用自写 bootloader（实模式 → 保护模式 → 长模式），位于
`src/boot/x86_64/`，由 clang 集成汇编器编译。

## 两种引导方式

### 1. El Torito no-emulation ISO

`build/berryos.iso` 的引导镜像 = `(boot 扇区 + 内核)` 合并。BIOS 将整个镜像载入内存：

- `0x7C00`：boot 扇区
- `0x7E00`：原始内核镜像

bootloader **无需 `int 0x13` 读盘**（规避软盘仿真的几何/驱动器号坑），流程：
1. **16 位实模式**：设置栈；尝试 `int 0x13` 读盘（供 raw 硬盘 / USB 场景），失败则用 RAM 中已有内核。
2. **VBE**：切换 `1024x768x32` 线性帧缓冲，信息存入 `0x6000`。
3. 构建页表，启用 **PAE + 长模式**。
4. **64 位**：把内核从 `0x7E00` 拷贝到 `0x100000` 并跳转（内核链接地址 `0x100000`）。

### 2. raw 硬盘 / USB（两级引导）

`build/disk.img` 采用**两级引导**，可被 SeaBIOS 识别为可引导硬盘，并支持 USB：

- **LBA 0（MBR）**：精简 MBR，含**分区表**，读取 stage2 到 `0x7000` 并跳转。
- **LBA 1（stage2）**：读内核（LBA 2+）到 `0x7E00`，进入长模式，拷贝到 `0x100000` 并跳转。
- **LBA 2+**：原始内核镜像。

启动命令：`qemu-system-x86_64 -hda build/disk.img`，或写入 USB 后从物理机启动。

> 早期软盘仿真 ISO 的 LBA 扩展读（`AH=42`）不被所有 BIOS 支持，故 ISO 改用 no-emulation；
> raw 硬盘使用 `int 0x13 AH=42` 读取，并注意更新 DAP 的 offset 字段以按扇区递增写入缓冲区。
