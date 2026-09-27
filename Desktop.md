# 桌面、Bui 与 .bppg（M5）

M5 把 M3 的「分屏 demo」（上半屏帧缓冲控制台 + 下半屏一个 `Click +1` 按钮）
整体替换成**全屏桌面**。命令行没有消失 —— 它搬进了桌面上一个可拖动、可置顶、
可关闭的 Terminal 窗口，而且 **shell 本身一行都没改**。

这套东西由四块组成，彼此边界很干净：

```
Bui           界面即文本：渲染层 + 声明式语言（drivers/bui.c）
  │
  ├── .bppg   文本可执行程序：Bui 界面 + shell 脚本（drivers/bppg.c）
  │
tcon          终端文本面：sys_write 的落点（drivers/tcon.c）
  │
desktop       全屏窗口管理器：壁纸 / 图标 / 任务栏 / 拖动（drivers/desktop.c）
```

---

## 1. Bui —— 界面即文本

Bui（Berry User Interface）同时是两样东西：

1. **整个系统的渲染层**。所有绘制都走 `bui_*`，而**全系统只有这一处知道裁剪矩形**。
   正因如此，「只重画这一块」才成为可能 —— 分区重绘不是额外加的机制，而是渲染层的固有性质。
2. **一门声明式小语言**：

```
bui 1
theme wall #101820
theme panel #1B2430
theme accent #6CA8FF
grid 40 60 132 128
window "Bui Playground" 240 150 780 500
rect   24 24 340 130 #1E2A3A
label  44 46 "this window is just Bui text" #9BD770
button 24 190 224 46 "say hello" #27324A :say hello from a Bui button
term   24 264 736 210
```

| 指令 | 作用 |
|---|---|
| `bui <ver>` | 魔数行（独立文件的必需首行） |
| `theme <key> <#rrggbb>` | `wall` `panel` `ink` `accent` `termfg` `termbg` `face` `facehi` |
| `grid x y dx dy` | 桌面图标网格（仅 `desktop.bui` 用） |
| `window "<标题>" x y w h` | 该界面所属窗口；标题栏就用这个名字 |
| `rect` / `label` / `button` / `term` | 控件；坐标相对于窗口客户区 |

按钮动作有四种：`:close`、`:say <文本>`、`:fill <#rrggbb>`、`:open <应用>`。

### 没有 widget 对象

`:fill` 直接改写 Bui 文档里那个 `rect` 节点的颜色字段。也就是说
**「可变节点」就是「能交互」的全部实现** —— 系统里不存在任何 widget 对象、
回调表或事件循环里的监听者。一个控件能做什么，取决于它的动作字符串。

`term` 是个活控件：它显示的就是 shell 的那块终端面。

### 主题来自磁盘

桌面的主题与图标网格存在 BerryFS 的 `desktop.bui`（首次启动自动种下）。
**改这个文件再重启，桌面外观就变了，不必重编内核。** 内建的 About 与
Bui Playground 窗口本身也各是一段 Bui 文本。

---

## 2. .bppg —— 文本可执行程序

BerryFS 单文件上限 `8 × 512 = 4096` 字节，装不下任何有意义的 ELF，
但装得下**一个文本程序**：

```
bppg 1
name Hello
icon H
color #9BD770
ui
  window "Hello - a .bppg program" 220 140 720 470
  label  26 24 "this window came from hello.bppg" #9BD770
  button 26 116 200 46 "say hi" #27324A :say hi from hello.bppg
  term   26 184 668 250
run
  say hello.bppg ran its own run script
  season
```

- `bppg 1` 是魔数，后面跟 `name` / `icon` / `color` 元数据。
- `ui` 段是 Bui。
- `run` 段是**普通 shell 脚本**。

打开一个 `.bppg` 时，桌面把 `run` 的每一行**塞进键盘队列**
（`keyboard_inject()`）。于是程序拿到的正是「坐在提示符前的那个人」的权限与词汇
—— **没有私有 ABI，没有新系统调用**。这就是选择「文本程序」的全部意义所在。

BerryFS 上每个 `*.bppg` 自动成为一个桌面图标，双击即开
（也可以用 `pane open <名字>`）。

---

## 3. 终端文本面（tcon）

`sys_write()` 不再直接写帧缓冲控制台，而是写进一块**纯文本缓冲**（`drivers/tcon.c`）；
桌面每帧把这块面画进 Terminal 窗口的客户区。

**这就是为什么 shell 没有为「进窗口」改过一行。** `wipe`（清屏）同理，
只作用于这块面。终端网格（列 × 行）由窗口客户区大小决定，也就是
**由桌面决定 shell 的屏幕尺寸**（当前 59 列 × 38 行）。

键盘回显（`kbd_echo`）也要写 tcon，否则打字看不见。

---

## 4. 窗口管理器

- 壁纸 + 图标列（**列优先**排布，即「自动排列」）+ 底部任务栏（窗口按钮、`berry`、运行时长）。
- 窗口：拖标题栏移动、右上角关闭、点标题栏置顶；标题取自 Bui 的 `window` 行；最多 6 个。
- 重绘是**分区的**：指针移动只重画 16×16 的光标；shell 有输出只重画显示终端的那块矩形；
  拖动只重画新旧矩形的**并集**。Bui 原语对裁剪矩形提前退出，所以 `redraw()`
  可以写成「画全部」而几乎不花代价。

### Canvas 窗口

用户态 `SYS_GFX_*` 系统调用在桌面存在时以 **Canvas 窗口的独立后备缓冲**为目标
（坐标相对窗口，超出即裁掉），所以画完的内容不会在下次重绘时被擦掉。
没有 Canvas 窗口聚焦时，`SYS_GFX_*` 是**静默 no-op** —— 绝不会去糊桌面。

### `pane`：让 shell 反过来操作窗口

`pane` 列出窗口与应用、`pane open <应用>`、`pane close`，走新增的
`SYS_DESKTOP`（21 号系统调用）。**内核并不知道 "pane" 这个词** ——
它只提供 LIST / OPEN / CLOSE 三个动作。

---

## 踩坑记录

每一条都是先看见怪现象、再挖到根因。

### `.bss` 越界会伪装成别处的崩溃

`pmm_init()` 把 `[0, 0x200000)` 留给**早期内核栈**（`start.S` 里
`movq $0x200000, %rsp`），所以内核镜像（含 `.bss`）必须止步于此。

给画布声明一个 `static uint32_t g_canvas[CANVAS_W * CANVAS_H];`（1.4 MB）
就把 `__kernel_end` 顶过了线。PMM 于是把仍属内核的页发给任务栈 ——
画布第一次写入就毁掉栈，表现为**毫不相关代码里的取指异常 → 三重故障**，
和「数组变大」毫无表面关联。

现在 `kmain()` 一进来就打印 `__kernel_end` 并对照 `0x200000` 报警，
画布改用 `kmalloc`。**任何 MB 级的东西都必须 `kmalloc`，绝不能声明静态数组。**

### 「先画后清标志」会丢更新

桌面一次全屏重绘可能耗时百毫秒级。其间 shell 被调度进来开了新窗口并置上
「整屏重绘」标志，桌面画完却把这个请求清掉了 —— 症状是**窗口出来了、
任务栏没有它的按钮**。

改成 **`cli()` 里先原子领取（取走并清零）再绘制**：绘制期间产生的变化
会重新置位，下一轮生效。

### 逐像素调用的填充太慢（并导致「截图抓到半张桌面」的误判）

`fb_fill_rect()` 原本逐像素调 `fb_put_pixel()`，一次 1280×1024 全屏填充
= 130 万次调用，而桌面每次结构变化都要全屏重绘，模拟环境里慢到肉眼可见。
更麻烦的是它会让人**误判**：截图抓在重绘中途，看起来像「任务栏没被重绘」。

现在按行打包填充（`fill_row`），字形按**行程（run）**绘制，终端空白单元直接跳过。
`desktop_probe.py`（逐步输入 + 逐帧读数）才是判断「哪一步弄坏了」的正确工具。

### 窗口内容会溢出客户区

Bui 控件坐标是窗口相对的，超出窗口的 `term` 会画到边框外。
现在画内容前先把裁剪矩形**收紧到客户区**（`bui_clip_narrow`），画完还原
（`bui_clip_restore`）。这是渲染不变式：**窗口内容绝不画出客户区**。

### 双击会被重绘吃掉

每次按键抬起都触发一次全屏重绘，把双击的第二次按下吞掉了。
现在抬起不再重绘（拖动过程中已逐帧重画新旧矩形并集），选中只重画该图标那一小块。

### 内核需要自带 memcpy

`struct win tmp = g_win[i];` 这样的**结构体整体赋值**会让 clang 生成
`memcpy` 调用，而 `-nostdlib` 下没有实现，链接直接失败
（`ld.lld: error: undefined symbol: memcpy`）。
`src/kernel/lib/kstring.c` 手写了 `memcpy` / `memmove` / `memset` / `memcmp`。

---

## 验证

```powershell
python tools/desktop_smoke.py      # 对 build/disk.img
python tools/desktop_smoke.py iso  # 对 build/berryos.iso
python tools/desktop_probe.py      # 逐步输入 + 逐帧读数（诊断用）
```

`desktop_smoke.py` 用三类断言，因为「画出来了没有」光看日志是答不了的：

1. **像素**：用 Pillow 在截图上按**精确颜色**断言 —— 壁纸带、任务栏底色与其文字色、
   图标底色、终端文字色各自出现在该出现的位置。
   QEMU 的 PPM 是 RGB888、24bpp 下颜色不打折，所以可以严格比对。
2. **键盘**：monitor 的 `sendkey` 打真实扫描码，断言转录。
3. **鼠标**：`mouse_move` / `mouse_button` 驱动真 PS/2 鼠标。
   光标定位靠「**屏上唯一的纯黑像素就是光标**」（主题里没有别的 `#000000`）；
   点击图标以选中高亮为证；双击开窗以窗口列表为证。

任务栏按钮数按窗口数断言（`1 → 2 → 3`），这条专抓「窗口出来了、任务栏却没更新」。

> 双击验证要在 **0.4 秒内且中间不能夹 `screendump`** —— 一次 dump + 存 PNG 就超时了。

---

## 已知限制

- 窗口不能缩放 / 最小化。
- 没有文件管理器，没有多虚拟桌面。
- `.bppg` 还不能「定义新命令」（只能跑已有词汇）。
- 2D 软渲染，未接 GPU 加速。
