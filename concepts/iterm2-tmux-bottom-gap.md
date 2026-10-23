---
title: >-
  iTerm2 底部缝隙：网格取整余数与 tmux 状态栏
category: concepts
tags: [tmux, macos, debugging, cli, shell]
aliases: [iterm2-tmux-gap, tmux-status-bar-gap]
relationships:
  - target: "[[entities/gpakosz-tmux]]"
    type: related_to
  - target: "[[concepts/tmux-statusline-rendering]]"
    type: related_to
  - target: "[[concepts/tmux-hook-semantics]]"
    type: related_to
sources:
  - conversation:2026-10-23
summary: >-
  tmux 状态栏与 iTerm2 窗口底边之间的缝隙，根因是 iTerm2 网格行数向下取整留下的余数，
  与 tmux 配置无关；余数为 0 或 1 时 iTerm2 会少放一整行，缝隙会突然跳到一整行。
provenance:
  extracted: 0.62
  inferred: 0.33
  ambiguous: 0.05
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-10-23
tier: supporting
created: 2026-10-23T07:27:08Z
updated: 2026-10-23T07:27:08Z
---

# iTerm2 底部缝隙：网格取整余数与 tmux 状态栏

tmux 的状态栏与 iTerm2 窗口底边之间出现的空隙，成因在终端模拟器的网格取整，不在 tmux。

## What It Is

iTerm2 按 `floor()` 决定网格能放几行，切不满一行的零头不会变成「半行」，而是原样留在网格底部；tmux 把 iTerm2 推过来的整数行全部填满，状态栏就是最后一行，于是这截零头夹在状态栏和窗口底边之间，看起来像一条缝。

缝隙大小**只跟窗口高度有关**，拖动窗口改高度它就跟着变——这也是「有时候看着正常、有时候底下有一条缝」的原因。

## How It Works

窗口的纵向结构（单位 pt）：

```
┌──────────────────────────────┐
│  标签栏 tab bar      = TAB_BAR │  ← iTerm2 画的固定高度
├──────────────────────────────┤
│  终端网格                     │  ← 顶部对齐，高度 = 行数 × CELL_H
│                              │
├──────────────────────────────┤
│  ★ 余数区  0 … CELL_H + PAD   │  ← 取整零头，全部堆在底部
└──────────────────────────────┘
```

tmux 侧无解：它只拿到整数行，拿不到「半行」，所以无论怎么调 `status-position`、`status-lines`、pane 布局都没用。

### 取整陷阱：余数为 0 或 1 时会少放一整行

真实行数**不是** `floor((H − TAB_BAR) / CELL_H)`，iTerm2 底部还固定留 `PAD`：

```
行数   = floor((窗口高 − TAB_BAR − PAD) / CELL_H)
缝隙pt = (窗口高 − TAB_BAR) − 行数 × CELL_H
```

所以「可用高度 `mod` CELL_H」为 0 或 1 时，iTerm2 会少放一整行，缝隙突然变成一整行：

| 可用高度 mod CELL_H | 按取模算出的缝隙 | 真实缝隙 |
|---|---|---|
| 0 | 0pt | `CELL_H`（18pt） |
| 1 | 1pt | `CELL_H + 1`（19pt） |
| ≥ 2 | 正确 | 正确 |

按取模写的检测脚本会在余数为 0/1 时误判成「已经对齐」而直接跳过。^[inferred]

实测（MacBook 16" / Retina 2x / MapleMono-NF-CN-Regular 13pt / `TAB_BAR=40`、`CELL_H=18`、`PAD=2`），窗口高度 → 底部缝隙（pt）：

```
880→12  885→17  886→18  887→19  888→2   890→4   894→8   898→12
902→16  904→18  905→19  906→2   910→6   916→12  922→18  940→18
```

16 个采样点与上面公式逐个吻合。^[ambiguous] 该 `PAD=2` 是否随显示缩放变化未验证（本次全部在 Retina 2x 下测得）。

### 另一个消费者：iTerm2 自带的 Status Bar

iTerm2 3.5+ 有自己的状态栏（Settings → Profiles → Session → Show status bar，默认关）。打开后它在网格**下方**再占约 17pt；若只配了一个「工作目录」组件，右侧全空，视觉上就是「一条空隙下面一行路径」，极易被误判成全部问题。排查时先确认它是不是开着——它贡献的那部分和取整余数是两笔账，关掉后缝隙往往只变小、不消失。

## 怎么诊断（可迁移到别的终端组合）

**三层比对**，任何一层不一致才是同步类问题：

| 层 | 取值命令 |
|---|---|
| pty winsize | `stty -f /dev/ttyXXX size` |
| 终端 app 自己的网格 | iTerm2 AppleScript `rows of current session` |
| 多路复用器客户区 | `tmux display-message -p '#{client_height}x#{client_width}'` |

iTerm2 的 `rows of session` 读的是**它自己的网格**而不是 pty——把 pty 手工改成 60 行（`stty rows 60`），tmux 立刻变成 60 而它纹丝不动，这一点可以用来证明「app 网格」与「pty」是解耦的两层。

三层一致 → 问题在渲染侧（取整余数 / padding），不在同步侧；此时继续查 tmux 配置是浪费时间。^[inferred]

**像素定量**（把「大概有条缝」变成数字）：

```bash
screencapture -x -o -l "$(osascript -e 'tell application "iTerm2" to return id of current window')" /tmp/w.png
```

- `-o` 去掉窗口阴影，否则上下各多一圈黑边，量出来的边界会偏
- iTerm2 的 `id of current window` 就是 `screencapture -l` 要的 window id
- 按行统计状态栏背景色（`status-style bg=#080808` 这类不透明纯色）出现的区间，得到状态栏像素高与它到窗口底边的距离
- 单元格高用文本行间距反推：相邻文字带间距 72px = 2 个字符格 → 36px/格（Retina 2x 下 36px = 18pt）
- 状态栏上沿减去 `(行数 − 1) × 单元格高` 就是网格顶部，即标签栏高度

**参数扫描定位**：把窗口高度按 1pt 步进，逐点记录行数与底部空隙。floor 取整的特征是**行数 +1 时空隙归零**；固定 padding 的特征是空隙恒定。一次扫描就能区分这两者，也能直接读出三个常量。

## 怎么修

把窗口高度吸附到 `TAB_BAR + N × CELL_H + PAD`，此时缝隙 = `PAD`，肉眼不可见。选**离当前高度最近**的那个：近的只缩不放（行数不变），远的涨一行。

吸附高度满足 `H ≡ TAB_BAR + PAD (mod CELL_H)`；本机即 `H ≡ 6 (mod 18)`，常见整齐值 888 / 906 / 924 / 942。

已落地的实现 `~/store/pkg/oh-my-tmux/iterm-fit.sh`（POSIX sh、零第三方依赖）：

| 用法 | 作用 |
|---|---|
| `iterm-fit.sh` | 检查并吸附；**已对齐时静默退出**（避免 attach 时刷屏） |
| `iterm-fit.sh --check` | 只报告缝隙与行数，不动窗口 |
| `iterm-fit.sh --calibrate` | 改了字号/行距/标签栏后重新标定三个常量 |

tmux 侧接法（写进 `.tmux.conf.local`）：`prefix + J` 手动触发 + `client-attached` 自动触发。hook 必须用命名 key `[client-attached]`，裸 `set-hook -g client-attached` 会清空整个数组、静默顶掉别人的钩子，见 [[concepts/tmux-hook-semantics]]。

## Implications

- **改了字号 / 行距 / 标签栏高度，三个常量全部失效**，缝隙会跳到完全不同的量级，必须重新标定。`--calibrate` 的做法是逐点加高直到行数 +1 得到一个整齐高度，再重复一次，两者之差即 `CELL_H`。
- **窗口高度一变就得重跑**。吸附是对高度的离散取值，没有办法让任意高度都无缝。
- 想一劳永逸：关掉 iTerm2 透明度、再把 tmux `status-style` 背景设成与终端背景同色，余数区画的就是终端背景色，两边同色缝隙自然消失，且不受窗口高度影响——代价是没有毛玻璃。^[inferred]
- 脚本只操作**最前面的那个** iTerm2 窗口。从别处 SSH 进来 attach 会改到本地窗口的高度，多窗口场景需要另设策略。

## Related

- [[entities/gpakosz-tmux]] — 本次用的配置，powerline 状态栏与 `.local` 覆写层
- [[concepts/tmux-statusline-rendering]] — 状态栏重绘的破门控机制，与本文的「像素测量」互补
- [[concepts/tmux-hook-semantics]] — hook 数组语义，决定自动触发怎么写才安全
- [[concepts/tmux-local-override-pattern]] — `.tmux.conf.local` 这层脚本接线放在哪
- [[skills/posix-sh-bats-pitfalls]] — 写这个脚本时踩到的 `$var` 紧邻中文必须写 `${var}`

## Sources

- 本次会话（`conversation:2026-10-23`）——iTerm2 3.7.4 / tmux 3.8 / macOS 26 实测，窗口高度 880–940pt 逐点扫描 + 像素复核；无常量外部引用