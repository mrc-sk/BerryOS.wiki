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
  - `lib/kstring.c` — `memcpy` / `memmove` / `memset` / `memcmp`。
    clang 会把**结构体整体赋值**编成 `memcpy` 调用，`-nostdlib` 下必须自带。
  - `drivers/` — 驱动与图形：
    **fb**（帧缓冲，bpp 自适应，矩形按行打包）、**fbcon**（帧缓冲控制台，无 VBE 时兜底）、
    **bui**（渲染层 + 声明式界面语言，全系统唯一知道裁剪矩形的地方）、
    **bppg**（`.bppg` 文本程序解析 / 加载 / 序列化）、
    **tcon**（终端文本面，`sys_write` 的落点）、
    **desktop**（全屏窗口管理器）、**mouse**（PS/2）、keyboard、ata、dev（设备框架）、
    splash（开机字标）、font8x8
  - `fs/` — BerryFS 文件系统
- `src/boot/x86_64/` — 自写引导器：`boot.S`（ISO / 实模式引导 + 标准 VBE）、`mbr.S`（硬盘 MBR）
- `user/` — 用户态程序（init、worker、libc）
- `tools/` — 构建 / 验证脚本
  - `kern_size.py` 量内核真实大小并注入 `-DKERNEL_COPY_BYTES`，带低内存窗口护栏
  - `desktop_smoke.py` / `desktop_probe.py` — 桌面验证与逐帧诊断
  - `shell_smoke.py` — 驱动 shell 跑完整命令序列并断言转录
- `build/` — 构建产物（gitignore）

## 子系统与里程碑

| 阶段 | 内容 | 状态 |
|---|---|---|
| **M0** | 自研 bootloader（实模式→保护模式→长模式，2MB 页）+ 串口 / VGA 输出 | ✅ |
| **M1** | 中断子系统、物理内存（pmm / slab / 分页）、M:N 调度、用户态与系统调用 | ✅ |
| **M2** | 最小 libc + C 用户程序 | ✅ |
| **M3** | 图形点亮：VBE 帧缓冲 + GUI 任务 + PS/2 鼠标 | ✅ |
| **M4** | 设备框架 + ATA + BerryFS 持久化 + splash + shell 命令语言 / 命令包 | ✅ |
| **M5** | 桌面闭环：Bui 语言 + 全屏 WM + `.bppg` 文本程序 + shell 进窗口 | ✅ |
| **M6** | GPU 直驱 + 多设备 + 中文输入法 + SDK / 文档 | 规划 |

## 启动时序（`kmain`）

1. 串口 / VGA 初始化，打印版本；**打印 `__kernel_end` 并对照 `0x200000` 报警**
   （内核镜像含 `.bss` 必须止步于此，否则 PMM 会把内核自己的页发出去）。
2. **MM 自检**：分配不同尺寸后全部归还，打印 `[M1] MM self-test: ... PASS`；再做
   `map_page` 映射并写读验证。
3. **键盘**：初始化 PS/2 键盘并跑 `keyboard_selftest()`（用合成扫描码走同一条解码路径）。
4. **设备与文件系统**：ATA 自检（读 LBA0 校验 `0x55AA`）、BerryFS 挂载与自检。
5. **图形（M5）**：`fb_bind()` 绑定 VBE 帧缓冲 → `desktop_bind()` 接管整屏
   （复位终端文本面、按窗口客户区算网格、`kmalloc` 画布缓冲）→ 开机 splash →
   像素回读自检 `[M4] graphics self-test: pixel readback = 0x... -- PASS (green)`。
   只有在拿不到 VBE 模式时才回退到 `fbcon` 文本控制台。
6. **调度器**：创建 demo 任务、用户进程任务与**桌面任务**，然后 `sched_start()`。

## 桌面与图形栈

M5 起**整屏归桌面**。`sys_write()` 写的是终端文本面（`tcon`），桌面负责把它画进
Terminal 窗口客户区 —— 所以 shell 没有为「进窗口」改过一行。详见
[桌面、Bui 与 .bppg](./Desktop)。

## 用户态错误的处理

用户态发生 `#PF`（缺页）时**不再触发内核 panic**：内核只调用 `sched_exit()` 终止该进程，
调度器继续运行其余任务。
