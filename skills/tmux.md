---
title: Tmux 快速参考
category: skills
tags:
  - tmux
  - cli
  - tools
  - ai-agents
  - debugging
summary: Tmux 快捷键、display-popup 与插件测试防泄漏：区分进程/server/session 数量，使用独立 socket、清理钩子和资源阈值避免 agent 遗留测试实例。
sources:
  - https://gist.github.com/ryerh/14b7c24dfd623ef8edc7
  - "url:https://www.youtube.com/watch?v=7BP9iWiKx8Q"
  - "url:https://github.com/ericmckevitt/Dotfiles/blob/main/tmux.conf"
  - conversation:2026-11-17
created: 2026-06-29
updated: 2026-11-17T02:14:28Z
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-06-29"
base_confidence: 0.83
provenance:
  extracted: 0.80
  inferred: 0.18
  ambiguous: 0.01
relationships:
  - target: "[[skills/claude-code-settings]]"
    type: related_to
  - target: "[[skills/terminal-music]]"
    type: related_to
  - target: "[[skills/zellij-terminal-multiplexer]]"
    type: related_to
  - target: "[[concepts/tmux-pane-split-for-agents]]"
    type: related_to
  - target: "[[skills/tmux-join-pane-swap-pane]]"
    type: extends
  - target: "[[concepts/tmux-pane-layout-rearrangement]]"
    type: related_to
  - target: "[[skills/tmux-display-popup-shortcuts]]"
    type: related_to
  - target: "[[concepts/tmux-user-option-pitfalls]]"
    type: related_to
---

# Tmux 快速参考

> 适用于 Tmux 2.3+。前缀键默认为 `Ctrl+b`（下文简写为 `PREFIX`）。

## 基本命令

```bash
tmux [new -s 会话名 -n 窗口名]   # 新建会话
tmux at [-t 会话名]              # 恢复会话
tmux ls                          # 列出所有会话
tmux kill-session -t 会话名      # 关闭会话
```

## 关闭会话的其他方式

除了 `tmux kill-session -t 会话名` 之外，还有 4 种关闭会话的替代方式：

```bash
tmux kill-server                 # 杀掉整个 tmux server（所有 session 一起关闭）
tmux kill-session -a             # 关闭除当前 session 之外的全部
tmux kill-session -a -t 目标名   # 关闭除指定 session 之外的全部
```

**命令行模式：** 在 PREFIX 提示符下输入 `:kill-session`，等价于关闭当前 session。

**级联关闭：** 在 pane 内执行 `exit`（或按 `Ctrl+d`）退出 shell 时——若这是当前 window 的最后一个 pane，window 自动关闭；若这是当前 session 的最后一个 window，session 自动关闭。这是"清空"会话最自然的方式。

> ⚠️ 注意 `PREFIX d` 只是**脱离**（detach）—— session 在后台保持运行，并未被关闭。

## 会话操作（PREFIX 后）

```
:new<回车>   启动新会话
s            列出所有会话
$            重命名当前会话
d            退出 tmux（后台保持运行）
```

## 窗口操作

```
c   创建新窗口
w   列出所有窗口
n   下一个窗口
p   上一个窗口
f   查找窗口
,   重命名当前窗口
&   关闭当前窗口
```

调整窗口排序：
```
swap-window -s 3 -t 1   交换 3 号和 1 号窗口
move-window -t 1        移动当前窗口到 1 号
```

## 窗格操作

```
%   垂直分割
"   水平分割
o   交换窗格
x   关闭窗格
q   显示窗格编号（出现时按数字选中）
z   切换窗格最大化/最小化
{   与上一个窗格交换位置
}   与下一个窗格交换位置
空格 切换布局
```

调整尺寸：
```
PREFIX : resize-pane -D 20   当前窗格向下扩大 20 格
PREFIX : resize-pane -t 2 -L 20   编号 2 的窗格向左扩大 20 格
```

同步所有窗格输入：
```
PREFIX : setw synchronize-panes
```

## 文本复制模式

`PREFIX + [` 进入，`PREFIX + ]` 粘贴。

建议开启 Vi 模式（`.tmux.conf`）：
```
setw -g mode-keys vi
```

Vi 模式常用键：`h/j/k/l`（移动）、`w/b`（逐词）、`Space`（开始选中）、`Enter`（复制）、`q`（退出）

## 推荐配置（~/.tmux.conf）

```bash
# 修改前缀键为 Ctrl+z（与 Vim 冲突少）
set -g prefix C-z

set -g base-index         1      # 窗口从 1 开始编号
set -g display-panes-time 10000  # PREFIX-Q 显示时长（ms）
set -g mouse              on     # 开启鼠标支持
set -g pane-base-index    1      # 窗格从 1 开始编号
set -g renumber-windows   on     # 关闭窗口后重排编号

setw -g allow-rename      off    # 禁止进程修改窗口名
setw -g automatic-rename  off    # 禁止自动命名
setw -g mode-keys         vi     # 复制模式使用 Vi 键位
```

## 插件管理（TPM）

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
bash ~/.tmux/plugins/tpm/bin/install_plugins
```

推荐插件：

| 插件 | 功能 |
|------|------|
| `tmux-plugins/tmux-resurrect` | 持久化保存/恢复会话 |
| `tmux-plugins/tmux-sensible` | 合理默认配置 |
| `tmux-plugins/tmux-yank` | 系统剪贴板集成 |
| `tmux-plugins/tmux-pain-control` | 窗格操作快捷键增强 |
| `seebi/tmux-colors-solarized` | Solarized 配色 |
| [[entities/tmux-notify\|rickstaa/tmux-notify]] | 进程结束通知(轮询 pane 尾行匹配提示符后缀;OS / Telegram / Pushover / 自定义命令) |

## 状态栏配置示例

```bash
set -g status-right '#{prefix_highlight} #H | %a %Y-%m-%d %H:%M'
set -g @prefix_highlight_show_copy_mode 'on'
```

## `display-popup`：保留当前上下文的浮动命令面板

`display-popup` 在当前 pane 上方打开一个临时终端，适合 `lazygit`、`fzf` session 切换、REPL、文件管理器、编辑器与 AI CLI 等短时操作。底层 pane 和 session 不会消失。

```tmux
bind C-y display-popup -E \
  -d "#{pane_current_path}" \
  -w 80% -h 80% \
  "lazygit"
```

- `-E`：命令退出时自动关闭弹窗
- `-d "#{pane_current_path}"`：从当前 pane 的工作目录启动
- `-w` / `-h`：按终端百分比设置尺寸

它不适合需要持续观察的服务器或长任务；这些场景仍应使用独立 pane/window。完整快捷键方案、session 切换配方与反模式见 [[skills/tmux-display-popup-shortcuts]]，原始演示见 [[misc/web-youtube-com-watch-v-7bp9iwikx8q]]。

## Agent 测试防泄漏：检查进程、server 与 session

> 背景：开发 tmux 插件时，agent 常通过 `new-session -d` 或独立测试 socket 启动多个后台 server。客户端命令返回不等于资源已经释放；如果最后一个 shell 仍等待输入，server 会继续驻留。

### 先区分五种数量口径

| 口径 | 命令 | 说明 |
|---|---|---|
| 当前用户的 tmux 进程 | `pgrep -u "$(id -u)" -x tmux \| wc -l` | 包含 server、attached client 和瞬时命令，不等于 session 数 |
| 活跃 server | 逐 socket 探测 `list-sessions` | 最接近“还有多少个 tmux server 在运行” |
| 陈旧 socket | 同上，区分探测失败项 | 没有 server，但文件未 unlink；占空间但不占常驻进程 |
| session 总数 | 遍历各 socket 的 `list-sessions` | `tmux ls` 只检查默认 socket |
| pane / window 总数 | 遍历各 socket 的 `list-panes -a` / `list-windows -a` | 用于判断单个测试是否异常膨胀 |

先统计当前用户的 tmux 进程：

```bash
pgrep -u "$(id -u)" -x tmux | wc -l | tr -d ' '
```

查看进程年龄和资源占用：

```bash
ps -axo pid,ppid,etime,%cpu,%mem,command | grep '[t]mux'
```

Linux 若不支持 `-axo`，改用：

```bash
ps -eo pid,ppid,etime,%cpu,%mem,command | grep '[t]mux'
```

`pgrep` 的数字只能作为资源告警，不能判断“开了几个 session”。一个 tmux server 加一个 attached client 就可能是 2 个 tmux 进程。

### 统计活跃 server 与陈旧 socket

tmux 默认 socket 目录：

```bash
socket_dir="${TMUX_TMPDIR:-/tmp}/tmux-$(id -u)"
```

如果测试使用 `-S /custom/path.sock` 放在该目录之外，需要把自定义目录也纳入检查。

`find -type s` 只能数 socket 文件。`kill-server` 后 socket 可能仍然存在，因此必须逐个探测：

```bash
active=0
stale=0

for sock in "$socket_dir"/*; do
  [ -S "$sock" ] || continue
  if tmux -S "$sock" list-sessions >/dev/null 2>&1; then
    active=$((active + 1))
  else
    stale=$((stale + 1))
  fi
done

printf 'active_servers=%d stale_sockets=%d\n' "$active" "$stale"
```

如果测试 server 统一以 `agent-test-` 命名，只统计测试实例：

```bash
for sock in "$socket_dir"/agent-test-*; do
  [ -S "$sock" ] || continue
  tmux -S "$sock" list-sessions >/dev/null 2>&1 \
    && echo "active: $sock" \
    || echo "stale:  $sock"
done
```

统计所有活跃 server 的 session 总数：

```bash
for sock in "$socket_dir"/*; do
  [ -S "$sock" ] || continue
  tmux -S "$sock" list-sessions -F '#{session_name}' 2>/dev/null || true
done | wc -l | tr -d ' '
```

统计所有活跃 server 的 pane 总数：

```bash
for sock in "$socket_dir"/*; do
  [ -S "$sock" ] || continue
  tmux -S "$sock" list-panes -a -F '#{pane_id}' 2>/dev/null || true
done | wc -l | tr -d ' '
```

### 安全清理规则

**永远不要**用下面这些命令清理测试环境：

```bash
pkill -x tmux       # 会杀掉用户正在工作的 server/client
killall tmux        # 同上
tmux kill-server    # 可能关闭当前/默认 server 和全部真实 session
```

只关闭已确认的精确 socket：

```bash
tmux -S "$sock" list-sessions -F '#{session_name} #{session_windows}w #{session_attached} attached'
tmux -S "$sock" kill-server
rm -f "$sock"
```

`rm -f` 只删除已经确认无 server 的精确 socket 路径。不要用通配符批量删除仍可能承载真实 session 的 socket。

### 最小安全测试脚本

独立脚本可以用 `trap` 保证正常退出、失败和中断时都清理；**Bats helper 内不要使用 `trap ... EXIT`**，它会覆盖 Bats 自己的结果上报，详见 [[skills/posix-sh-bats-pitfalls]]。

```bash
#!/usr/bin/env bash
set -euo pipefail

socket_dir="${TMUX_TMPDIR:-/tmp}/tmux-$(id -u)"
mkdir -p "$socket_dir"

limit="${MAX_TMUX_TEST_SERVERS:-10}"
active=0
for sock in "$socket_dir"/agent-test-*; do
  [ -S "$sock" ] || continue
  if tmux -S "$sock" list-sessions >/dev/null 2>&1; then
    active=$((active + 1))
  fi
done
if [ "$active" -ge "$limit" ]; then
  printf 'tmux test server limit reached: %s >= %s\n' "$active" "$limit" >&2
  exit 1
fi

# 防止从外层 tmux 或旧 server 继承目标
unset TMUX TMUX_PANE TMUX_SOCKET

sock="$socket_dir/agent-test-$$-${RANDOM}.sock"
cleanup() {
  tmux -S "$sock" kill-server 2>/dev/null || true
  rm -f "$sock"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

# 插件测试使用干净配置；需要 fixture 时替换 /dev/null
tmux -S "$sock" -f /dev/null new-session -d -s test

# 在这里执行插件测试与断言
tmux -S "$sock" list-sessions
```

关键点：

- **唯一 socket**：每次测试单独命名，避免误杀其他 agent 的测试。
- **启动前限额**：活跃测试 server 达到上限就失败退出，不要继续堆积。
- **精确清理**：`kill-server` 只针对 `$sock`，随后显式 `rm -f "$sock"`。
- **干净配置**：`-f /dev/null` 避免加载用户主题、插件和 hook；需要测试配置时传入专用 fixture。
- **隔离环境**：`unset TMUX TMUX_PANE TMUX_SOCKET`，避免命令落到外层 server 或继承旧 socket 变量。参见 [[concepts/tmux-user-option-pitfalls]]。

Bats 中应把清理放进 `teardown()`，而不是 helper 的 `EXIT` trap：

```bash
setup() {
  socket_dir="${TMUX_TMPDIR:-/tmp}/tmux-$(id -u)"
  export TEST_TMUX_SOCK="$socket_dir/agent-test-$$-${BATS_TEST_NUMBER}.sock"
  tmux -S "$TEST_TMUX_SOCK" -f /dev/null new-session -d -s main
}

teardown() {
  tmux -S "$TEST_TMUX_SOCK" kill-server 2>/dev/null || true
  rm -f "$TEST_TMUX_SOCK"
}
```

### 排查顺序

1. `pgrep -x tmux` 发现进程异常增多。
2. `ps ... grep '[t]mux'` 查看 `etime`、`%CPU`、`%MEM`，识别长期驻留的 server。
3. 逐 socket 执行 `list-sessions`，区分活跃 server 与陈旧 socket。
4. 只对确认属于测试的精确 socket 执行 `kill-server`，再删除残余 socket。
5. 修复测试脚本：独立 socket、`-f /dev/null`、`trap` 或 `teardown`、启动前限额。

## 相关页面
- [[skills/posix-sh-bats-pitfalls]] — tmux 测试 socket 清理、`-f /dev/null` 与 Bats `EXIT` trap 覆盖问题
- [[concepts/tmux-hook-semantics|tmux hooks 的数组语义]] — 命名 key 才能共存;`client-attached` 与 `display-time` 陷阱
- [[concepts/tmux-user-option-pitfalls|user option 的六个静默陷阱]]
- [[concepts/tmux-statusline-rendering|状态栏渲染]] — 跨 session 可见性与重画门控
- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji|tmux set-hook 机制]] — tmux 原生的窗口活动/静默事件(零依赖,但判定比插件宽松)
- [[misc/web-zhangjoto-github-io-liferea-proxychains-rss|Liferea 订阅被墙 RSS]] — feed 来源可设为命令输出,逐源代理而非全局代理
- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g|Claude Code × tmux 通知 — hook + bell 转发]] — 事件驱动的替代路线(仅限有 hook 的工具);`bell-action any` + `monitor-bell` + `allow-passthrough` 三项配置

- [[skills/claude-code-settings]] — Tmux 与 Claude Code session 配合使用
- [[skills/terminal-music]] — 终端中优雅听歌
- [[skills/zellij-terminal-multiplexer]] — tmux 友好的现代替代：Rust 写、YAML 布局、状态栏开箱即用
- [[entities/herdr]] — 专为 AI Agent 设计的终端复用器（鼠标优先、Agent 状态感知、后台服务器持有所有进程）
