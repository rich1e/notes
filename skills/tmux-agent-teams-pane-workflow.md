---
title: "Tmux × Claude Code Agent Teams 实战 — Pane 工作流与故障排查"
category: skills
tags:
  - tmux
  - claude-code
  - agent-teams
  - workflow
  - skill
summary: Claude Code Agent Teams 选 tmux 模式后的 pane 工作流：3 个 pane 操作技巧（zoom / detach / scroll）、CLAUDE.md 共享上下文协议、Delegate 模式防抢活、5 大常见故障排查（teammateMode 未生效、终端太小、prefix 冲突、剪贴板不通、session 残留）。
sources:
  - "https://blog.csdn.net/qq_60735796/article/details/157912075"
created: "2026-08-13T01:40:00Z"
updated: "2026-12-23T10:00:35Z"
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
base_confidence: 0.78
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 经 r.jina.ai 抓到 CSDN 原文全文并逐节核对；修正 prompt 与 CLAUDE.md 示例的逐字偏差、模式数量、剪贴板与 tmux 前置条件等硬错误，补上安装 / 概念 / 速查表 / 监控 Window / Pane 命名等整节遗漏，删掉无源断言并移入源未覆盖小节"
tier: supporting
relationships:
  - target: "[[concepts/agent-team-display-modes]]"
    type: extends
  - target: "[[concepts/tmux-config-importance-override]]"
    type: related_to
---

# Tmux × Claude Code Agent Teams 实战 — Pane 工作流与故障排查

> 源文：CSDN《tmux完全指南：让多个Claude Code Agent同时工作的终端基础》，作者 @逐梦苍穹（`blog.csdn.net/qq_60735796`），`Published Time: 2026-02-09T22:31:22+08:00`。
> 抓取方式（2026-12-23）：直连 `blog.csdn.net` 返回 521 + JS 反爬挑战；Wayback CDX 无该 URL 快照；改用 `r.jina.ai` 拿到 1501 行 markdown 全文。本地副本：`Clippings/tmux完全指南：让多个Claude Code Agent同时工作的终端基础.md`。

## 为什么 Agent Teams 需要 tmux（源文 §1-§2）

源文开篇的问题：「这些 Agent 在终端里到底怎么显示？我怎么同时看到它们各自在做什么？」

Claude Code Agent Teams 有三种 Teammate 显示模式（源文原文）：

- **in-process**：所有 Teammate 在同一个终端窗口内，用 `Shift+Up/Down` 切换查看（默认）
- **tmux**：每个 Teammate 占据独立的 tmux pane，一目了然
- **iterm2**：利用 iTerm2 的原生标签页（仅限 iTerm2 用户）

源文推荐 tmux 模式的理由：不依赖特定终端软件，任何 macOS/Linux 终端都能用，而且可以 detach 后台运行。

tmux 三大核心优势（源文 §2.3 表格）：**多面板显示**（一个屏幕同时看到 Lead + 所有 Teammates）/ **后台持久运行**（关掉终端窗口或 SSH 断开，Agent 继续工作）/ **随时恢复**（`tmux a` 一条命令回到工作现场）。

## macOS 从零安装（源文 §3）

```bash
# 3.1 Homebrew（如果还没有）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew --version            # Homebrew 4.x.x

# 3.2 tmux
brew install tmux
tmux -V                   # tmux 3.5a (or similar)

# 3.3 Claude Code（需要 Node.js 18+）
node -v
brew install node         # 如果没有 Node.js
npm install -g @anthropic-ai/claude-code
claude --version

# 3.4 一键验证
echo "=== Environment Check ===" && \
tmux -V && node -v && claude --version && \
echo "=== All Good! ==="
```

源文提醒：Apple Silicon（M1/M2/M3/M4）上 Homebrew 装在 `/opt/homebrew`，安装脚本会提示加 PATH，**务必按提示操作**。源文给出的参考输出是 `tmux 3.5a` / `v22.13.0` / `1.0.33 (Claude Code)`。

## tmux 核心概念（源文 §4）

层级结构：`Server → Session（会话）→ Window（窗口）→ Pane（面板）`

- **Session**：最外层容器，可含多个 Window；可 detach（关终端仍后台运行），可随时 reattach。源文类比「工作空间」，举例 `tuck-dev` / `blog` 两个 session
- **Window**：Session 内的标签页；底部状态栏显示所有 Window，带 `*` 的是当前 Window
- **Pane**：Window 内的分屏区域，每个 Pane 是独立终端；**Agent Teams 的每个 Teammate 就运行在独立 Pane 中**
- **前缀键**：默认 `Ctrl+B`。用法是「按下 `Ctrl+B` → **松开** → 再按功能键」，源文说这类似 Vim 的 leader key

## tmux 动手实操（源文 §5）

```bash
# 5.1 第一个 session
tmux                    # 自动命名为 0
tmux new -s my-first    # 带名字（推荐）

# 5.2 分屏
# Ctrl+B "   水平分割（上下两半）
# Ctrl+B %   垂直分割（左右两半）

# 5.3 在 Pane 之间切换
# Ctrl+B ↑ / ↓ / ← / →

# 5.4 Zoom
# Ctrl+B z   放大当前 pane 到全屏；再按一次恢复原始布局

# 5.5 滚动查看历史输出
# Ctrl+B [   进入滚动模式（Copy Mode）
#   ↑/↓ 或 PgUp/PgDn 翻页；q 或 Esc 退出

# 5.6 Detach / Reattach
# Ctrl+B d   分离（session 进后台）
tmux ls                 # 查看后台 session
tmux a -t my-first      # 重新连接

# 5.7 关闭和清理
# Ctrl+B x   关闭当前 pane（提示确认 y/n）
# Ctrl+B &   关闭当前 window（会提示确认）
tmux kill-session -t my-first
tmux kill-server        # 关闭所有 session —— 谨慎使用
```

源文强调 §5.4 在 Agent Teams 中「极其有用」：先用方向键切到某个 Teammate 的 Pane，`Ctrl+B z` 放大看详细输出，看完再 `Ctrl+B z` 缩回去。§5.5 之前源文提醒：tmux 的 Pane 默认不能用鼠标滚轮滚动（后面配置章节会教怎么开）。

## 快捷键速查表（源文 §6）

| 快捷键 | 功能 | 使用场景 |
|---|---|---|
| `Ctrl+B d` | Detach（分离） | 让 Agent 们在后台继续工作 |
| `Ctrl+B ↑↓←→` | 切换 Pane | 在 Lead 和 Teammates 之间切换 |
| `Ctrl+B z` | Zoom Pane | 放大查看某个 Teammate 的输出 |
| `Ctrl+B [` | 滚动模式 | 查看 Teammate 的历史输出 |
| `Ctrl+B "` | 水平分屏 | 手动创建新 Pane |
| `Ctrl+B %` | 垂直分屏 | 手动创建新 Pane |
| `Ctrl+B c` | 新建 Window | 创建新标签页（如监控用） |
| `Ctrl+B n/p` | 切换 Window | 在标签页间切换 |
| `Ctrl+B x` | 关闭 Pane | 清理不需要的 Pane |

源文记忆技巧：`d`=detach，`z`=zoom，`[`=看(scroll)，`"`=横线(水平分)，`%`=竖线(垂直分)。

## 推荐配置（源文 §7.2，`~/.tmux.conf` 逐字）

```bash
# ============================================
# tmux config optimized for Claude Code Agent Teams
# ============================================

# --- 基础设置 ---
# 开启鼠标支持（可以用鼠标点击切换 pane、拖拽调整大小、滚轮翻页）
set -g mouse on

# 提高历史记录行数（Agent 输出可能很长）
set -g history-limit 50000

# 减少 Esc 键延迟（默认 500ms，太慢了）
set -sg escape-time 10

# 开启 256 色支持
set -g default-terminal "screen-256color"

# --- 状态栏美化 ---
# 状态栏位置
set -g status-position bottom

# 状态栏颜色
set -g status-style 'bg=#1a1a2e fg=#888888'

# 左侧：session 名称
set -g status-left '#[fg=#4ec9b0,bold] [#S] '
set -g status-left-length 20

# 右侧：时间
set -g status-right '#[fg=#666666] %H:%M '

# 当前 window 高亮
set -g window-status-current-style 'fg=#4ec9b0,bold'

# --- Pane 边框 ---
# 非活动 pane 边框颜色
set -g pane-border-style 'fg=#333333'
# 活动 pane 边框颜色（绿色高亮，方便识别当前 pane）
set -g pane-active-border-style 'fg=#4ec9b0'

# --- 便捷键绑定 ---
# Ctrl+B r 重新加载配置（修改配置后不用重启 tmux）
bind r source-file ~/.tmux.conf \; display-message "Config reloaded!"

# Ctrl+B | 垂直分屏（比 % 更直觉）
bind | split-window -h
# Ctrl+B - 水平分屏（比 " 更直觉）
bind - split-window -v

# Alt+Arrow 不用 prefix 直接切换 pane（更快）
bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D
```

**让配置生效**（源文 §7.3，三种方法）：

1. 在 tmux 中按 `Ctrl+B` 然后 `:` 进命令模式，输入 `source-file ~/.tmux.conf`
2. 已配置 `bind r` 的话直接 `Ctrl+B r`
3. 重启 tmux：`tmux kill-server` 后 `tmux new -s dev`

**配置后的效果**（源文 §7.4）：鼠标可以直接用（点击切换 Pane、滚轮翻页、拖拽边框调大小）/ `Alt+方向键` 快速切换 / `|` 和 `-` 更直觉的分屏 / 历史记录 5 万行 / 暗色调状态栏 + 当前 pane 绿色高亮。

## 一次性的环境配置（源文 §8.1）

```bash
# 8.1.1 启用 Agent Teams 实验功能
echo 'export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1' >> ~/.zshrc
source ~/.zshrc

# 8.1.2 配置 teammateMode 为 tmux
cat ~/.claude/settings.json 2>/dev/null || echo "文件不存在，需要创建"
```

`~/.claude/settings.json` 内容：

```json
{
  "teammateMode": "tmux"
}
```

源文备注：如果你已经有其他配置项，只需要在 JSON 对象里添加 `"teammateMode": "tmux"` 即可。

```bash
# 8.1.3 验证环境
echo $CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS   # 应该输出 1
tmux -V
claude --version
```

## 启动 Agent Teams（源文 §8.2）

```bash
cd ~/your-project
claude
```

英文 prompt（源文逐字）：

```
I need a team to build this project in parallel. Please create teammates:
- "bridging-dev" to implement the Bridging layer (PrivateAPIs.swift, BridgingHelpers.swift)
- "engine-dev" to build the MenuBarEngine core (ControlItemManager.swift)
- "utility-dev" to create utility extensions (NSScreen+Extensions.swift)

Read CLAUDE.md for project context. Each teammate should work on their assigned files only.
```

中文 prompt（源文逐字）：

```
帮我创建一个开发团队来并行开发这个项目。需要3个teammate：
- "bridging-dev" 负责 Bridging 层代码
- "engine-dev" 负责引擎核心代码
- "utility-dev" 负责工具类扩展

请阅读 CLAUDE.md 了解项目上下文。每个 teammate 只修改自己负责的文件。
```

Claude Code（Lead Agent）收到请求后会自动（源文 §8.2.3）：

1. 创建 Shared Task List（`~/.claude/tasks/`）
2. 使用 `create_teammate` 工具为每个 Teammate 启动独立的 Claude Code 实例
3. 因为你配置了 `"teammateMode": "tmux"`，每个 Teammate 会自动在新的 tmux pane 中打开

源文强调「就是这么自动——你不需要手动分屏，Claude Code 会通过 tmux API 自动创建 Pane」。

## 3 个高频 Pane 操作（源文 §8.3）

| 操作 | 快捷键 | 场景 |
|---|---|---|
| **Zoom** | `Ctrl+B z` | 当前 pane 放大到全屏 → 再按一次恢复 |
| **Detach / Reattach** | `Ctrl+B d` / `tmux a`（或 `tmux a -t session-name`） | 让 Agent 在后台持续工作（关终端也不停） |
| **Scroll 历史** | `Ctrl+B [` → `↑/↓` 或 `PgUp/PgDn` → `q` 退出 | 查看 Teammate 的完整输出 |

**配合方向键切换 Pane**：`Ctrl+B ↑/↓/←/→` 在 Lead 与各 Teammate 之间跳；配了 `Alt+方向键`（§7 配置）可以直接 `Alt+→` / `Alt+↓` 更快切。

## CLAUDE.md — Teammate 的唯一上下文（源文 §8.5）

**关键约束**：Teammate **不会**继承 Lead 的对话历史。它们启动后唯一的上下文来源是：

1. Lead 发给它们的 Task 描述
2. 项目根目录的 `CLAUDE.md` 文件

源文示例（逐字）：

```markdown
# Project: Tuck (macOS Menu Bar Manager)

## Tech Stack
- Swift + SwiftUI (70%) + AppKit (30%)
- macOS 14+ deployment target
- Xcode 15+

## Architecture
- /Sources/Bridging/ → Private API wrappers (CGS, SkyLight)
- /Sources/Engine/ → MenuBarEngine core (ControlItemManager)
- /Sources/Utils/ → Extensions (NSScreen, NSStatusItem)

## Important Rules
- Each agent ONLY modifies files in their assigned directory
- Always run `swift build` before marking task as complete
- Use `@MainActor` for all UI-related code
- Never force unwrap optionals
```

源文结论：Teammate 启动后会自动读取这个文件，获取项目上下文；每个 Teammate 应该负责**不同的文件**，避免冲突。

## Delegate 模式（防 Lead 抢活，源文 §8.4）

在 Lead Agent 的 pane 中按 `Shift+Tab` 进入 Delegate 模式：

```
Normal Mode → [Shift+Tab] → Delegate Mode → [Shift+Tab] → Auto-Accept Mode
     ↑                                                            │
     └──────────────────── [Shift+Tab] ───────────────────────────┘
```

**Delegate 模式下的 Lead 只能使用协调工具**（创建 Teammate、发送消息、更新任务），不能自己写代码。源文说这可以防止 Lead「抢活」，确保它专注于分配和协调。

## 三种模式的对比与选型（源文 §9.3）

| 特性 | in-process | tmux | iterm2 |
|---|---|---|---|
| 终端要求 | 任意 | 任意 + tmux | 仅 iTerm2 |
| 显示方式 | 同一窗口切换 | 独立 Pane | 原生标签页 |
| 同时看到所有 Agent | 不能 | 能 | 能 |
| 后台运行 | 不支持 | **支持** | 不支持 |
| SSH 远程场景 | 不支持 | **支持** | 不支持 |
| 配置复杂度 | 零 | 低 | 零 |

**推荐**：

- 如果你是 **iTerm2 用户**且不需要后台运行 → 选 `iterm2`
- 如果你需要**后台运行**或在**远程服务器**上使用 → 选 `tmux`
- 如果你只是想**快速试试** → 用默认的 `in-process`

详细模式对比见 [[concepts/agent-team-display-modes]]（源文只列了 3 种模式）。

iTerm2 用户另有两个选项（源文 §9.1-§9.2）：`tmux -CC` 启动 tmux 控制模式，让 iTerm2 接管 tmux 显示、把 tmux pane 变成 iTerm2 原生 pane；或直接在 `~/.claude/settings.json` 里设 `{"teammateMode": "iterm2"}`，完全不需要 tmux。

## 实战场景与高级技巧（源文 §10）

### 场景一：启动 Agent Teams 后去吃饭（§10.1）

```bash
cd ~/tuck-app
claude
# > "Create a team of 3 to implement Phase 1..."
# Ctrl+B d    Detach
# 去吃饭（Agent 们继续工作）
tmux a        # 重新连接，所有 Agent 的输出都保留着
```

### 场景二：在远程服务器上运行（§10.2）

```bash
ssh user@server
tmux new -s ai-dev
claude
# > "Create team..."
# SSH 断开后（网络不好、关电脑等）Agent 们在服务器上继续运行
ssh user@server
tmux a -t ai-dev    # 回到工作现场
```

### 场景三：用额外的 Window 做监控（§10.3）

```bash
# Ctrl+B c    创建 Window 1
watch -n 5 'git log --oneline -10'     # 监控 git 提交
tail -f ~/project/build.log             # 监控构建日志
# Ctrl+B 0    回到 Agent Teams（Window 0）
# Ctrl+B 1    看监控（Window 1）
```

### 技巧：调整 Pane 布局（§10.4）

`Ctrl+B Space` 在预设布局间循环切换：`even-horizontal`（等宽水平）/ `even-vertical`（等高垂直）/ `main-horizontal`（一个大 pane 在上）/ `main-vertical`（一个大 pane 在左）/ `tiled`（网格）。源文推荐 `main-vertical`——左边大窗口给 Lead，右边小窗口给 Teammates。

### 技巧：给 Pane 命名（§10.5）

```bash
# 在 tmux 命令模式下（Ctrl+B :）
select-pane -T "bridging-dev"
```

或加到 `~/.tmux.conf` 开启 Pane 标题显示：

```bash
set -g pane-border-status top
set -g pane-border-format " #{pane_title} "
```

## 5 大常见故障排查（源文 §11）

### 1. tmux session 残留（Agent 结束后 session 还在）§11.1

```bash
tmux ls                            # 查看所有残留 session
tmux kill-session -t session-name  # 杀掉不需要的 session
tmux kill-server                   # 杀掉所有（核弹级操作）
```

**预防**：在 `~/.tmux.conf` 中添加 `set -g remain-on-exit off`（源文注释：「当窗口内最后一个 pane 关闭时，自动关闭窗口」）。

### 2. Teammate 没有出现在新的 Pane 中 §11.2

源文列的 3 个可能原因：

1. **`teammateMode` 没设对** —— `cat ~/.claude/settings.json` 确认有 `"teammateMode": "tmux"`
2. **不在 tmux 环境内启动的 Claude Code** —— 错误做法是直接在普通终端 `claude`；正确做法是先 `tmux new -s dev` 再 `claude`
   > 源文补充：「如果你已经设置了 `teammateMode: "tmux"`，Claude Code 即使在普通终端启动，也会尝试调用 tmux 来创建 Pane。但为了最佳体验，建议先进入 tmux Session。」
3. **环境变量没有生效** —— `echo $CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 为空就重新 `source ~/.zshrc`

### 3. Pane 空间不够（终端太小）§11.3

- **方法一**：放大终端窗口（全屏）
- **方法二**：用 `Ctrl+B z` Zoom 到需要看的 Pane
- **方法三**：`Ctrl+B Space` 切换到更合适的布局
- **方法四**：减少同时显示的 Pane 数，让部分 Teammate 在不同 Window 中

### 4. tmux 和 macOS 剪贴板不通 §11.4

```bash
brew install reattach-to-user-namespace
```

或者更简单：开启鼠标支持后，按住 `Option(Alt)` 键 + 鼠标选择 = 使用终端原生选择（绕过 tmux），然后 `Cmd+C` 复制。

### 5. Prefix 键 `Ctrl+B` 和其他程序冲突 §11.5

```bash
# 添加到 ~/.tmux.conf
unbind C-b
set -g prefix C-a
bind C-a send-prefix
```

源文备注：改完后所有「Ctrl+B」操作变成「Ctrl+A」。

## 总结（源文 §12）

**安装 3 步走**：

```bash
brew install tmux                                                    # 安装
echo 'export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1' >> ~/.zshrc     # 启用
# 在 ~/.claude/settings.json 中添加 "teammateMode": "tmux"           # 配置
```

**日常使用 5 个快捷键**：

| 快捷键 | 你要做的事 |
|---|---|
| `Ctrl+B d` | 「我先去忙别的，你们继续」 |
| `tmux a` | 「我回来了，让我看看进度」 |
| `Ctrl+B ↑↓←→` | 「让我看看这个 Teammate 在干嘛」 |
| `Ctrl+B z` | 「放大看看它写的代码」 |
| `Ctrl+B [` | 「往上翻翻它之前的输出」 |

**核心认知**：

- tmux 的 Detach/Reattach 是 Agent Teams 后台运行的基础
- `CLAUDE.md` 是所有 Teammate 的共享上下文，务必写好
- 每个 Teammate 应该负责**不同的文件**，避免冲突
- Delegate 模式（`Shift+Tab`）让 Lead 专注协调，不「抢活」

## 源未覆盖（勿当结论用）

以下断言在 2026-12-23 抓取的 CSDN 原文全文中**找不到依据**：

- 「全屏终端窗口（`Cmd+Ctrl+F` iTerm2 / `Ctrl+B z` 放大单 pane）」——源文 §11.3 方法一只说「放大终端窗口（全屏）」，没有给 `Cmd+Ctrl+F` 快捷键。
- 「详细 **5 模式**对比见 [[concepts/agent-team-display-modes]]」——源文只列了 in-process / tmux / iterm2 **3 种**模式。
- 「**tmux 是远程服务器跑 Agent Teams 的必需前置**」——源文 §9.3 表格只说 3 种模式里只有 tmux 支持 SSH 远程场景，没有说「必需」。
- 「`tmux new -s ai-dev` → `cd ~/your-project` → `claude`」作为 §8.2 的启动顺序——源文 §8.2.1 只写 `cd ~/your-project` + `claude`；「先 tmux 再 claude」出现在 §11.2 的排障条目里。
- 源文的 prompt 与 CLAUDE.md 示例被本页早期版本改写过（去掉了 `PrivateAPIs.swift` / `BridgingHelpers.swift` / `ControlItemManager.swift` / `NSScreen+Extensions.swift` / `(CGS, SkyLight)` / `(NSScreen, NSStatusItem)` 等括号细节）——本页已恢复逐字原文。
- 「`remain-on-exit off` 预防 session 残留」——源文确实给了这条，但注释写的是「当窗口内最后一个 pane 关闭时，自动关闭窗口」，与「session 残留」的因果关系源文未展开。

## 相关页面

- [[concepts/agent-team-display-modes]] — 5 种 teammateMode 全景
- [[concepts/tmux-config-importance-override]] — gpakosz tmux 配置的 `#!important` 标记
- [[concepts/tmux-pane-maximize-stateful]] — gpakosz `<prefix> +` 跨 window 保留状态
- [[concepts/tmux-installer-safety-pattern]] — install.sh 安全设计
