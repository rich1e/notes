---
title: "tmux 状态栏渲染 — 跨 session 可见性与重画门控"
category: concepts
tags:
  - tmux
  - shell
  - debugging
sources:
  - "_raw/_archived/2026-10-21-oh-my-tmux-status-line-integration.md"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "window-status-format 只渲染当前 client 所在 session 的窗口,跨 session 徽章不可见;改 option 只是标脏,重画要等 status-interval(默认 15s),需 refresh-client -S 显式破门控。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.8
provenance:
  extracted: 0.8
  inferred: 0.17
  ambiguous: 0.03
relationships:
  - target: "[[concepts/config-load-order-and-override]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-21-oh-my-tmux-status-line-integration|2026-10-21-oh-my-tmux-status-line-integration]]"
---

# tmux 状态栏渲染

> 把状态栏当"通知面板"用时，两个渲染层的事实决定实现方式：**渲染范围**与**重画时机**。

## 可见性：窗口徽章只在其所属 session 的默认栏可见

在 session A 的某个窗口上点亮徽章，人切到 session B 时**完全看不到**。

原因：`window-status-format` 渲染的是**当前 client 所在 session 的窗口列表**。跨 session 时，A 的窗口根本不在 B 的状态栏里 —— 不是渲染失败，是那个 item 不存在。

**做法**：跨 session 可见性需要另加一条**全局**指示器，放在 `status-right`（每个 session 都渲染）：

```tmux
#{?@pending, #[fg=#af8700]🔔#{@pending}#[default],}
```

局部徽章（每窗口）+ 全局计数（每 session）+ 瞬时提示与跳转菜单，三者才构成完整的跨 session 体验。

## 重画：改 option 只是"标脏"，不是重画

man page 原文：*"The status line is automatically refreshed at interval **if it has changed**"* —— 改 option 只把状态栏标记为脏，真正重画要等下一个 tick。默认 `status-interval` 15 秒，常见配置 10 秒。

**对「任务完成通知」这类场景，这等于没有通知。**

**做法**：状态变更后显式破门控：

```sh
tmux list-clients -F '#{client_name} #{client_session}' \
  | awk -v s="$target_session" '$2 == s { print $1 }' \
  | while read -r c; do tmux refresh-client -t "$c" -S; done
```

`-S` 只刷新状态栏、不重画 pane，代价极低。实测在 `status-interval 10` 下，加 `refresh-client -S` 后徽章 100ms 内出现。

## 两个 format 展开语义（实测）

### `#{@opt}` 在 `window-status-format` 里按**当前窗口**解析

这是做每窗口徽章的前提。man page 中 `W:` 循环里邻窗用 `next_@name` 反证了这一点。

### `#{E:@opt}` 展开两次，且第二遍**保留外层 item 上下文**

可以把整段徽章公式存进一个 global option，用户配置里只留一个短占位符 —— 展开时会再按当前窗口解析一次。

实测：两个窗口分别设 `done` / `wait`，`display -pF '#{W:#{E:window-status-format}}'` 分别渲染出 ✔ 与 ⏳。

## 与加载顺序的耦合

状态栏补丁还有另一个坑：**oh-my-tmux 的主题重算发生在 `source tmux.conf.local` 之后**，会整体覆盖插件注入的 `status-right` / `window-status-format`。这条本身属于加载顺序问题，见 [[concepts/config-load-order-and-override]]。

两者的解法是同一个：**不要依赖时序，在真正需要显示的那一刻自愈**（幂等地确保补丁在位）。

## 反模式

- ❌ 只用 `window-status-format` 做跨 session 通知 —— 用户切走就看不见
- ❌ 改完 option 就以为会立刻显示 —— 要等 `status-interval`
- ❌ 用 `refresh-client`（不带 `-S`）刷新 —— 会连 pane 一起重画，代价大得多

## Related

- [[concepts/config-load-order-and-override]] — 主题重算覆盖插件补丁的时序问题
- [[concepts/tmux-hook-semantics]] — 钩子侧的排查方法（`display-time` 同属"消息看不见"这一类）
- [[entities/gpakosz-tmux]] — oh-my-tmux 的主题与状态栏结构
- [[skills/tmux]] — 状态栏配置示例
- [[concepts/iterm2-tmux-bottom-gap]] — 状态栏「位置」侧的另一类问题：终端网格取整留下的底部余数，与重绘时序无关

## Sources

- [[_raw/_archived/2026-10-21-oh-my-tmux-status-line-integration|oh-my-tmux-status-line-integration]]（另一 session 草稿，tmux 3.8 + oh-my-tmux 2.x）