---
title: "oh-my-tmux 状态栏集成：加载时序、跨 session 可见性与重画门控"
category: skills
tags:
  - topic/tmux
  - oh-my-tmux
  - status-line
  - plugin-development
summary: "主题重算发生在 source tmux.conf.local 之后，会覆盖插件补丁；窗口徽章只在其所属 session 可见；状态栏重画受 status-interval 门控。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "tmux-whistle"
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-10-21
provenance:
  extracted: 0.85
  inferred: 0.15
sources:
  - "tmux-whistle session (2026-10-21)"
---

给 oh-my-tmux 写状态栏插件时，三个决定实现的时序/可见性事实。tmux 3.8 + oh-my-tmux 2.x。

## 主题重算在 source `tmux.conf.local` 之后，会覆盖插件补丁

**Behavior:** 插件在加载时把内容注入 `status-right` / `window-status-format`，
启动时看着是对的；执行 `prefix r` 重载后，`status-right` 里的注入**消失了**。

**Explanation:** oh-my-tmux 的 `.tmux.conf` 很早就 `source` 了 `tmux.conf.local`，
但**之后**才用 shell 变量重算主题，并重新 `set -g status-right` /
`setw -g window-status-format`。插件在那之前打的补丁被整体覆盖。

更麻烦的是：没有一个可靠的"配置已就绪"信号可以等。`run-shell -b` 是异步的，
固定延迟（`-d 0.5`）只是把竞态窗口缩小，主题块跑得慢时照样输。

**Workaround / Pattern:** **不要依赖加载顺序，改成自愈** —— 在真正需要显示的那一刻
（投递通知时）重新确保补丁在位：

```sh
whistle_deliver() {
  whistle_ensure_status_line   # 幂等：缺了就补，有了就跳过
  ...
}
```

这是唯一不依赖时序的可靠时机：没有通知时补丁在不在都无所谓，
有通知时它必须在，而我们正好在那一刻。

**Confirmed by:** 隔离 server 上 `source-file` 重载两次后再发通知，徽章与全局计数都正确出现。

## 窗口徽章只在其所属 session 的默认栏可见

**Behavior:** 在 session A 的窗口上点亮徽章，人在 session B 时**完全看不到**。

**Explanation:** `window-status-format` 渲染的是**当前 client 所在 session 的窗口列表**。
跨 session 时，A 的窗口根本不在 B 的状态栏里。

**Workaround / Pattern:** 跨 session 的可见性需要另加一条**全局**指示器，
放在 `status-right`（每个 session 都渲染）：

```tmux
#{?@pending, #[fg=#af8700]🔔#{@pending}#[default],}
```

配合"瞬时提示 + 一键跳转菜单"，三者才构成完整的跨 session 体验。

**Confirmed by:** 真实配置起隔离 server，在 agentA 置状态，`display -pF '#{E:status-right}'`
在 agentA 的 client 上渲染出 `🔔1`。

## 状态栏重画受 `status-interval` 门控

**Behavior:** 改了 option，徽章最多要等 `status-interval` 秒才出现。

**Explanation:** man page 原文是 *"The status line is automatically refreshed at interval
**if it has changed**"* —— 改 option 只是把状态栏**标脏**，真正重画要等下一个 tick。
默认 15 秒，常见配置 10 秒。对"任务完成通知"来说这等于没有通知。

**Workaround / Pattern:** 状态变更后显式破门控：

```sh
tmux list-clients -F '#{client_name} #{client_session}' \
  | awk -v s="$target_session" '$2 == s { print $1 }' \
  | while read -r c; do tmux refresh-client -t "$c" -S; done
```

`-S` 只刷新状态栏，不重画 pane，代价极低。

**Confirmed by:** 在 `status-interval 10` 的 server 上观察，加 `refresh-client -S` 后
徽章 100ms 内出现。

## 附：`#{@opt}` 与 `#{E:@opt}` 的上下文语义（实测）

- `#{@opt}` 在 `window-status-format` 里**按当前窗口解析** —— 这是做每窗口徽章的前提。
  man page 里 `W:` 循环的邻窗用 `next_@name` 反证了这一点。
- `#{E:@opt}` 把 option 内容展开、再当 format 展开一次，**第二遍仍保留外层 item 上下文**。
  所以可以把整段徽章公式存进一个 global option，用户配置里只留一个短占位符。

**Confirmed by:** 两个窗口分别设 `done` / `wait`，`display -pF '#{W:#{E:window-status-format}}'`
分别渲染出 ✔ 与 ⏳。
