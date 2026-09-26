# 图形栈（M3）

M3 的目标是「把屏幕点亮，并且能点」。当前实现由三层构成：

```
bootloader (src/boot/x86_64/boot.S)   标准 VBE int 0x10 -> 真实几何 @0x6000
        │
内核帧缓冲 (src/kernel/drivers/fb.c)   bpp 自适应 put/get pixel、矩形、字符
        │
GUI 任务  (src/kernel/drivers/gui.c)   窗口 + 按钮 + 计数 + 鼠标光标
                                      输入来自 drivers/mouse.c（PS/2，IRQ12）
```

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

## 3. 屏幕分区

- 上半屏 `[0, h/2)`：帧缓冲控制台 `fbcon`，通过 `fbcon_set_viewport()` 限定绘制带，
  滚动与清屏只作用于本带。
- 下半屏 `[h/2, h)`：GUI 任务，窗口 + `Click +1` 按钮 + 计数 + 鼠标光标。

分区消除了控制台输出覆盖光标 backing store 导致的拖影与闪烁。

## 4. GUI 任务与鼠标

`gui_task()` 是一个普通优先级的内核任务：

- 绘制标题栏、按钮（`Click +1`）与计数区；
- 轮询 PS/2 鼠标状态（`mouse_get_xy()` / `mouse_get_buttons()`），按下且落在按钮矩形内时
  计数 +1 并立即重绘；
- 光标的 backing store 用 `fb_get_pixel()` / `fb_put_pixel()` 存取，因此天然适配任意位深；
- 空闲时 `hlt()` 等待中断，不忙等。

### 踩坑：鼠标完全不动

`pic_init()` 把所有主片 IRQ 一并屏蔽，其中包括**级联用的 IRQ2**。鼠标在从片 IRQ12，
主片 IRQ2 不打开，从片的中断根本送不到 CPU。`pic_unmask()` 现在在打开从片 IRQ 时
会同时打开主片 IRQ2。

## 验证

```powershell
powershell -File run.ps1 -Headless
python build/grab_iso.py       # 抓帧：确认桌面 + 窗口已绘制
python build/grab_mouse.py     # 注入鼠标移动：确认光标跟随
python build/grab_click.py     # 注入点击：确认计数 0 -> 1
```

## 已知限制

- 需要 **BIOS / Legacy（CSM）** 引导；纯 UEFI 机器需要单独的 GOP 引导器。
- 目前是内核态 GUI 任务，还不是完整的窗口管理器与 compositor（属 M4）。
- 2D 软渲染，未接 GPU 加速（属 M5）。
