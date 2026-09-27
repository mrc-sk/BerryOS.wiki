# 图形栈（M3 起点 → M5 桌面）

M3 的目标是「把屏幕点亮，并且能点」；M5 把它扩成了完整的桌面闭环。
当前实现分四层：

```
bootloader (src/boot/x86_64/boot.S)   标准 VBE int 0x10 -> 真实几何 @0x6000
        │
Bui         (src/kernel/drivers/bui.c)  渲染层 + 声明式界面语言
        │                               全系统唯一知道裁剪矩形的地方
tcon        (src/kernel/drivers/tcon.c) 终端文本面：sys_write 的落点
        │
desktop     (src/kernel/drivers/desktop.c) 全屏窗口管理器
                                        输入来自 drivers/mouse.c（PS/2，IRQ12）
```

> **M5 变更**：M3 的「上半屏控制台 / 下半屏 GUI」分屏已被**桌面**取代 ——
> 整屏归桌面，控制台不再是屏幕的一块。`fbcon` 只在拿不到 VBE 模式时兜底。
> Bui、`.bppg`、窗口管理与分区重绘详见 [桌面、Bui 与 .bppg](./Desktop)。
> 本页保留下半部分内容记录 M3 的帧缓冲与 VBE 基础，它们仍是底座。

## 1. 标准 VBE（可移植）

bootloader 不再使用 QEMU 私有的 Bochs dispi I/O 端口，而是走标准 `int 0x10 AX=4F02h`，
按优先级回退：

| 模式号 | 分辨率 | 位深 |
|---|---|---|
| `0x411B` | 1024×768 | 32bpp |
| `0x4117` | 800×600 | 32bpp |
| `0x4113` | 640×480 | 32bpp |

成功后把 VBE 返回的**真实几何**写到 `0x6000`：`PhysBasePtr`、`XRes`、`YRes`、
`LinBytesPerScanLine`、`BitsPerPixel`。内核按这些值绑定帧缓冲，不假设任何常数。

这让同一份 ISO 能在 **QEMU（SeaBIOS）/ VirtualBox / VMware / 物理机** 上点亮，
而不只是 QEMU。

## 2. bpp 自适应帧缓冲

`drivers/fb.c` 把「怎么打包一个像素」收敛到 `fb_put_pixel()` 一个地方：

| 位深 | 布局 | 字节/像素 |
|---|---|---|
| 15bpp | RGB555 | 2 |
| 16bpp | RGB565 | 2 |
| 24bpp | RGB888（内存序 B,G,R） | 3 |
| 32bpp | XRGB8888 | 4 |

`fb_get_pixel()` 提供回读，用于启动自检：写一个绿色像素再读回，按通道带容差比较
（15bpp 无法精确表示 `0x00FF00`，最接近的绿色是 `0x00F800`），通过则打印
`-- PASS (green)`。

> 早期「永远按 32bpp 写」正是花屏 / 条纹的根因：QEMU 的 SeaBIOS 报告 15bpp，
> 每像素多写 2 字节会把之后每一行都错位。

## 3. 屏幕分区（M3；M5 起被桌面取代）

M3 时的做法：

- 上半屏 `[0, h/2)`：帧缓冲控制台 `fbcon`，通过 `fbcon_set_viewport()` 限定绘制带，
  滚动与清屏只作用于本带。
- 下半屏 `[h/2, h)`：GUI 任务，窗口 + `Click +1` 按钮 + 计数 + 鼠标光标。

分区消除了控制台输出覆盖光标 backing store 导致的拖影与闪烁。

> **M5 起这块不再存在**：整屏归桌面，shell 的输出去向也从「控制台」改成了
> 终端文本面 `tcon`，由桌面画进 Terminal 窗口。`fbcon` 退为无 VBE 时的兜底。

## 4. GUI 任务与鼠标（M3；M5 起为桌面任务）

M3 的 `gui_task()` 是一个普通优先级的内核任务：

- 绘制标题栏、按钮（`Click +1`）与计数区；
- 轮询 PS/2 鼠标状态（`mouse_get_xy()` / `mouse_get_buttons()`），按下且落在按钮矩形内时
  计数 +1 并立即重绘；
- 光标的 backing store 用 `fb_get_pixel()` / `fb_put_pixel()` 存取，因此天然适配任意位深；
- 空闲时 `hlt()` 等待中断，不忙等。

M5 把这个任务换成了 `desktop_task()`，并加了分区重绘、裁剪不变式、
`.bppg` 图标与 Canvas 离屏画布 —— 见 [桌面、Bui 与 .bppg](./Desktop)。

### 踩坑：鼠标完全不动

`pic_init()` 把所有主片 IRQ 一并屏蔽，其中包括**级联用的 IRQ2**。鼠标在从片 IRQ12，
主片 IRQ2 不打开，从片的中断根本送不到 CPU。`pic_unmask()` 现在在打开从片 IRQ 时
会同时打开主片 IRQ2。

### 踩坑：填充太慢会伪装成「没画对」

`fb_fill_rect()` 原本逐像素调 `fb_put_pixel()`，一次 1280×1024 全屏填充 = 130 万次调用。
桌面每次结构变化都要全屏重绘，模拟环境里慢到肉眼可见，而且会让人**误判**
（截图抓在重绘中途，看起来像「任务栏没被重绘」）。

现在按行打包填充（`fill_row`），字形按**行程（run）**绘制，终端空白单元直接跳过。

## 验证

```powershell
python tools/desktop_smoke.py      # 像素 + 键盘 + 真鼠标三类断言（disk.img）
python tools/desktop_smoke.py iso  # 同上，对 berryos.iso
python tools/desktop_probe.py      # 逐步输入 + 逐帧读数（诊断用）
```

M3 时期的 `build/grab_iso.py` / `grab_mouse.py` / `grab_click.py` 已随分屏 demo
一起退役，能力并入 `tools/desktop_smoke.py`。

## 已知限制

- 需要 **BIOS / Legacy（CSM）** 引导；纯 UEFI 机器需要单独的 GOP 引导器。
- 2D 软渲染，未接 GPU 加速。
- 窗口不能缩放 / 最小化；没有多虚拟桌面。
