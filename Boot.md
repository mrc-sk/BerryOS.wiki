# 启动流程

BerryOS 使用自写 bootloader（实模式 → 保护模式 → 长模式），位于
`src/boot/x86_64/`，由 clang 集成汇编器编译，引导扇区限制在 512 字节内。

## 两种引导方式

### 1. El Torito no-emulation ISO（推荐）

`build/berryos.iso` 的引导镜像 = `(boot 扇区 + 内核)` 合并。BIOS 将整个镜像载入内存：

- `0x7C00`：boot 扇区
- `0x7E00`：原始内核镜像

bootloader **无需 `int 0x13` 读盘**（规避软盘仿真的几何/驱动器号坑），流程：

1. **16 位实模式**：设置栈；尝试 `int 0x13` 读盘（供 raw 硬盘 / USB 场景），失败则用 RAM 中已有内核。
2. **标准 VBE（`int 0x10 AX=4F02h`）**：依次尝试
   `0x411B`(1024×768×32) → `0x4117`(800×600×32) → `0x4113`(640×480×32)，
   取第一个成功的模式；再把**真实几何**写入 `0x6000` 交给内核：
   `PhysBasePtr`、`XRes`、`YRes`、`LinBytesPerScanLine`、`BitsPerPixel`。
3. 构建页表，启用 **PAE + 长模式**。
4. **64 位**：把内核从 `0x7E00` 拷贝到 `0x100000` 并跳转（内核链接地址 `0x100000`）。

### 2. raw 硬盘 / USB（两级引导）

`build/disk.img` 采用**两级引导**，可被 SeaBIOS 识别为可引导硬盘，并支持 USB：

- **LBA 0（MBR）**：精简 MBR，含**分区表**，读取 stage2 到 `0x7000` 并跳转。
- **LBA 1（stage2）**：读内核（LBA 2+）到 `0x7E00`，进入长模式，拷贝到 `0x100000` 并跳转。
- **LBA 2+**：原始内核镜像。

启动命令：`qemu-system-x86_64 -hda build/disk.img`，或写入 USB 后从物理机启动。

## 踩坑记录

- **不要硬编码分辨率与 pitch**。boot 扇区曾经写死 `1024x768 / pitch 4096`，而 QEMU 11.1 的
  SeaBIOS 实际给出的是 `1280x1024 @15bpp`，导致每行 stride 全部错位，表现为花屏 / 条纹。
  现在几何一律从 VBE 返回值读取。
- **不要依赖 QEMU 私有的 Bochs dispi 端口**（`0x1CE` / `0x1CF`）。它只在 QEMU 下存在，
  换到 VirtualBox / 物理机就点不亮；改用标准 `int 0x10` 后即可跨虚拟机与真机。
- **位深必须自适应**。SeaBIOS 可能给 15bpp（RGB555），按 32bpp 写 4 字节/像素会错位。
  `drivers/fb.c` 按 15 / 16 / 24 / 32bpp 分别打包。
- **内核搬运长度不能硬编码**。`boot.S` 里曾写死「拷贝 96 KiB 内核」。加入 splash 字标后
  kernel.bin 涨到约 174 KB，96 KiB 之后的部分全部丢失 —— 症状是开机字标（存在 `.rodata` 里）
  后半截被调色板 0 号色平铺成一块淡紫矩形，看起来和「大小」毫无关系。
  现在由 `tools/kern_size.py` 量真实大小并注入 `-DKERNEL_COPY_BYTES` / `-DKERNEL_SECTORS`
  （`build.ps1` 与 `Makefile` 都会注入），并带**低内存窗口护栏**：超限直接 `exit 1`。
- **暂存窗口只有约 607 KiB**。bootloader 先把内核暂存在实模式低端内存
  （`0x7E00`..`0x9FC00`，即 EBDA 上界）再搬到 `0x100000`。超了这个窗口会静默踩坏
  BIOS 数据。同样由 `kern_size.py` 把关。
- 早期软盘仿真 ISO 的 LBA 扩展读（`AH=42`）不被所有 BIOS 支持，故 ISO 改用 no-emulation；
  raw 硬盘使用 `int 0x13 AH=42` 读取，并注意更新 DAP 的 offset 字段以按扇区递增写入缓冲区。
  （disk 变体的读循环只用**段推进**、DAP offset 恒为 0，为的是塞进 512 字节扇区。）
- 页表使用 **2MB 页**而非 1GB 页，避免 VMware 虚拟 CPU 不支持导致的 Triple Fault。

## 内核镜像的内存上界

`pmm_init()` 把 `[0, 0x200000)` 留给**早期内核栈**（`start.S` 里 `movq $0x200000, %rsp`），
所以内核镜像（含 `.bss`）**必须止步于 `0x200000`**。

一旦越界，PMM 会把仍属内核的页当成空闲页发给任务栈，越界缓冲的第一次写入就毁掉那个栈，
表现为**毫不相关代码里的取指异常 → 三重故障** —— 与「某个数组变大了」毫无表面关联。

`kmain()` 现在一进来就打印 `__kernel_end` 并对照 `0x200000` 报警。
**任何 MB 级的东西都必须 `kmalloc`，绝不能声明静态数组。**

> 重建 ISO 别忘了：`build.ps1` 只出 `disk.img`，ISO 要另跑 `tools/make_iso.py`。
> 跑旧 ISO 的症状是「新功能没生效」，很容易误判成代码问题。
