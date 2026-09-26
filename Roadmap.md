# 路线图

## 已完成

- [x] x86_64 引导：El Torito **no-emulation** ISO，SeaBIOS 可完整启动到内核
- [x] 混合内核 M0 启动流程（实模式 → 保护模式 → 长模式，2MB 页）
- [x] M1 内存子系统：pmm（伙伴系统）、slab、分页、ELF64
- [x] M1 调度子系统、用户态与系统调用（阶段四）
- [x] M2 用户态与 libc 起步（init / worker 任务运行）
- [x] M4 设备框架、ATA、BerryFS 文件系统
- [x] **M3 图形点亮**
  - [x] 标准 VBE（`int 0x10`）多模式回退 + 真实几何读取（不再依赖 QEMU 私有端口）
  - [x] bpp 自适应帧缓冲（15 / 16 / 24 / 32bpp）+ 像素回读自检
  - [x] 屏幕分区：控制台上半屏 / GUI 下半屏
  - [x] GUI 任务：窗口 + `Click +1` 按钮 + 计数 + 鼠标光标
  - [x] PS/2 鼠标驱动 + PIC 级联（IRQ2）修复
  - [x] 跨虚拟机验证：QEMU / VirtualBox；VMware 与物理机（Legacy/CSM）可引导

## 规划中

- [ ] **M4 桌面闭环**：窗口管理器（浮动 + 平铺可切换）、GUI 工具包、BerryFS 完善、终端 demo
- [ ] **M5**：GPU 直驱与 2D/3D 加速、多输入设备、中文输入法、SDK / 文档 / 镜像交付
- [ ] ARM64 / RISC-V 架构支持（目前仅有入口桩）
- [ ] IPC（端口 / 共享内存）与 init 进程
- [ ] 从 raw 硬盘 / USB 直接启动的引导分支完善
- [ ] UEFI（GOP）引导器，支持无 CSM 的物理机
