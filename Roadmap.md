# 路线图

## 已完成

- [x] x86_64 引导：El Torito **no-emulation** ISO，SeaBIOS 可完整启动到内核
- [x] 混合内核 M0 启动流程
- [x] M1 内存子系统：pmm（伙伴系统）、slab、分页、ELF
- [x] M1 调度子系统、用户态与系统调用（阶段四）
- [x] M4 设备框架、ATA、BerryFS 文件系统、图形帧缓冲（VBE `1024x768x32`）
- [x] M2 用户态与 libc 起步（init / worker 任务运行）

## 规划中

- [ ] 从 raw 硬盘 / USB 直接启动（完善 bootloader `int 0x13` 读取分支）
- [ ] ARM64 / RISC-V 架构支持
- [ ] GPU 直驱图形栈完善
- [ ] 更完善的设备驱动与文件系统
