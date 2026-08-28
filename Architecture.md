# 内核架构

BerryOS 是**混合内核**（hybrid kernel），多架构设计：x86_64（当前）、ARM64 / RISC-V（规划）。

## 目录结构

- `src/kernel/` — 内核主体
  - `arch/x86_64/` — 架构相关：GDT / IDT / 中断 / 定时器 / 串口 / VGA / 启动
  - `mm/` — 内存管理：pmm（伙伴系统）、slab、分页、ELF
  - `sched/` — 调度器
  - `syscall/` — 系统调用
  - `drivers/` — 驱动：键盘、ATA、帧缓冲 fbcon、设备框架
  - `fs/` — BerryFS 文件系统
- `src/boot/` — 自写引导器
- `user/` — 用户态程序（init、worker、libc 起步）
- `tools/` — 构建 / 验证脚本

## 子系统启动阶段

内核启动时按阶段初始化：

- **M0**：启动与基础环境
- **M1**：内存子系统（pmm / slab / 分页）、调度子系统、用户态与系统调用
- **M4**：设备框架、ATA、BerryFS、图形帧缓冲（VBE `1024x768x32`）

每个阶段都会在串口输出诊断日志（如 `[M1]`、`[M4]`），便于调试与验证。
