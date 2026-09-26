# 内核架构

BerryOS 是**混合内核**（hybrid kernel），多架构设计：x86_64（当前）、ARM64 / RISC-V（规划）。

## 分层

| 层 | 内容 |
|---|---|
| 用户态 | 用户程序 + 自研最小 libc（`user/lib/`） |
| 系统调用 | `int 0x80` 调用门（DPL=3） |
| 内核态 | MM / Sched / Syscall / Driver / FS |
| 硬件 | CPU · 内存 · 磁盘（ATA）· 显示（VBE） |

## 目录结构

- `src/kernel/` — 内核主体
  - `arch/x86_64/` — 架构相关：GDT / IDT / 中断 / 定时器 / 串口 / VGA / 上下文切换
  - `mm/` — 内存管理：pmm（伙伴系统）、slab、分页、ELF64 加载器
  - `sched/` — M:N 调度器
  - `syscall/` — 系统调用分发
  - `user/` — 用户进程宿主
  - `drivers/` — 驱动：**fb（帧缓冲）**、**fbcon（帧缓冲控制台）**、**gui**、**mouse（PS/2）**、
    keyboard、ata、dev（设备框架）、font8x8
  - `fs/` — BerryFS 文件系统
- `src/boot/x86_64/` — 自写引导器：`boot.S`（ISO / 实模式引导 + 标准 VBE）、`mbr.S`（硬盘 MBR）
- `user/` — 用户态程序（init、worker、libc）
- `tools/` — 构建 / 验证脚本
- `build/` — 构建产物（grab_iso / grab_mouse / grab_click 等验证脚本）

## 子系统与里程碑

| 阶段 | 内容 | 状态 |
|---|---|---|
| **M0** | 自研 bootloader（实模式→保护模式→长模式，2MB 页）+ 串口 / VGA 输出 | ✅ |
| **M1** | 中断子系统、物理内存（pmm / slab / 分页）、M:N 调度、用户态与系统调用 | ✅ |
| **M2** | 最小 libc + C 用户程序 | ✅ |
| **M3** | 图形点亮：VBE 帧缓冲 + GUI 任务 + PS/2 鼠标 | ✅ |
| **M4** | 桌面闭环：WM + GUI 工具包 + BerryFS + 终端 | 规划 |
| **M5** | GPU 直驱 + 多设备 + 中文输入法 + SDK / 文档 | 规划 |

## 启动时序（`kmain`）

1. 串口 / VGA 初始化，打印版本。
2. **MM 自检**：分配不同尺寸后全部归还，打印 `[M1] MM self-test: ... PASS`；再做
   `map_page` 映射并写读验证。
3. **设备与文件系统**：ATA 自检（读 LBA0 校验 `0x55AA`）、BerryFS 挂载与自检。
4. **图形（M3）**：`fb_bind()` 绑定 VBE 帧缓冲 → 清屏 → 屏幕分区 → 画顶栏与控制台窗口 →
   像素回读自检 `[M4] graphics self-test: pixel readback = 0x... -- PASS (green)`。
5. **调度器**：创建 demo 任务、用户进程任务与 **GUI 任务**，然后 `sched_start()`。

## 屏幕分区

帧缓冲有两个所有者，它们**不再共用同一片像素**：

- `[0, h/2)` — 帧缓冲控制台（`fbcon`，通过 `fbcon_set_viewport()` 限定绘制带）
- `[h/2, h)` — GUI 任务（窗口、按钮、鼠标光标）

此前两者重叠，控制台输出会覆盖光标 backing store，导致拖影与闪烁；分区后问题消失，
光标位置也被限制在 GUI 半屏内。

## 用户态错误的处理

用户态发生 `#PF`（缺页）时**不再触发内核 panic**：内核只调用 `sched_exit()` 终止该进程，
调度器继续运行其余任务。
