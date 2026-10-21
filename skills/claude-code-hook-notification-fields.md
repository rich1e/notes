---
title: "Claude Code hook 做通知 — 字段、matcher 与四个静默失败"
category: skills
tags:
  - claude-code
  - shell
  - automation
  - debugging
sources:
  - "_raw/_archived/2026-10-21-claude-code-hooks-notifications.md"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "Stop 的 stdin 自带 last_assistant_message(transcript 是异步写的,不要读);Notification 按 matcher 区分完成/等待;async:true 让 hook 不进关键路径;macOS osascript 未授权时静默失败。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.8
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
relationships:
  - target: "[[concepts/claude-code-hooks-lifecycle]]"
    type: extends
  - target: "[[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-21-claude-code-hooks-notifications|2026-10-21-claude-code-hooks-notifications]]"
---

# Claude Code hook 做通知

> 把 hook 事件当作「agent 语义状态」的推送源时，四个决定成败的事实。

## 1 · `Stop` 输入自带 `last_assistant_message`，不要读 transcript

Stop hook 的 stdin JSON 里有 `last_assistant_message` —— Claude 最后一条回复的全文。

**官方文档明确说明 transcript 是异步写入的**："may not yet include the current turn's most recent messages"，并建议需要最终回复文本的 hook 用 `last_assistant_message` 而不是 `transcript_path`。

```sh
msg=$(printf '%s' "$last_assistant_message" | head -n 1)
```

省掉一次可能几 MB 的文件读取，也避免了「读到旧内容」的竞态。

## 2 · `Notification` 的 matcher 是「完成 vs 等待」的天然区分器

一个笼统的 `Notification` hook 会把各种噪音都收进来。`notification_type` 有十几类，与本场景相关的只有几个：

| matcher | 含义 | 映射成 |
|---|---|---|
| `permission_prompt` | 等你批准工具调用（挂了约 6 秒才触发） | 等待 |
| `agent_needs_input` | 后台 session 等你输入 | 等待 |
| `elicitation_dialog` / `elicitation_url_dialog` | MCP 表单 / URL 等待 | 等待 |
| `agent_completed` | 后台 session 完成或失败 | 完成 |
| `idle_prompt` | 完成约 60 秒后你仍未输入 | 可选的复提醒 |

`auth_success` / `elicitation_complete` / `quota_*` / `plugin_notification` 与状态无关，**不要订阅** —— 否则状态栏会被无关事件刷满。

**做法**：配置里写窄 matcher，脚本里再做一次白名单过滤（双保险）：

```json
"matcher": "permission_prompt|elicitation_dialog|elicitation_url_dialog|agent_needs_input|agent_completed"
```

## 3 · `async: true` 让 hook 不进关键路径

hook 默认**同步**执行，Claude Code 会等它退出。`async: true` 是 command hook 的一等字段："Claude Code starts the hook process and immediately continues without waiting for it to finish"。

```json
{ "type": "command", "command": "...", "async": true }
```

通知类 hook 一律加。这样整条链路（包括 50–100ms 的 `osascript` 调用）都在 agent 关键路径之外，不需要自己用 `run-shell -b` 之类的手段造异步。

## 4 · macOS 的 `osascript` 通知未授权时**静默失败**

```sh
osascript -e 'display notification "..."'   # 什么都不显示，也不报错
```

**原因**：官方文档点明 —— osascript 的通知**通过系统的 Script Editor 应用路由**。如果 Script Editor 没有通知权限，命令失败是静默的，macOS 也不会弹窗提示你授权。

**这是唯一会让整条通知渠道无声失效的坑。**

**做法**：

1. 安装后让用户手动跑一次 `osascript -e 'display notification "test"'`，去 系统设置 → 通知 → **Script Editor** 打开「允许通知」
2. 自检命令（`doctor` 之类）里实跑一次并明确提示这条路径
3. 装了 `terminal-notifier` 就优先用它 —— 不经 Script Editor 中转，没有这个问题，通知归属也可控（`-title` / `-subtitle` / `-group`）

## 5 · `settings.json` 合并必须只增删自己的条目

用户可能已有别的工具的 hooks（本机就有 obsidian-wiki 的 `SessionStart` / `Stop`）。幂等合并规则：

- 改写前先备份成 `settings.json.bak.<时间戳>`
- **追加**数组元素，绝不替换数组
- 每个条目在 `command` 里带唯一 marker，卸载时按 marker 精确摘除
- 用 `python3` 做 JSON 解析与序列化 —— 手写 JSON 合并出错的代价太高

## 与「容器内通知」的关系

本篇是**事件驱动**路线的一个具体实现。它与外观轮询类方案（[[entities/tmux-notify]]、tmux 原生 `set-hook`）的对比如下：

| | hook 事件 | 外观轮询 |
|---|---|---|
| 触发源 | 工具的生命周期事件 | 渲染内容 / 输出变化 |
| 语义 | 「完成」「等待授权」等**有意义的类别** | 只有「有变化」 |
| 误报 | 无 | 有 |

hook 路线的独特价值在于它提供**语义分类**（尤其是 `permission_prompt` 这种「等你」状态），而外观式只能告诉你「有动静」。这是 [[concepts/appearance-based-process-completion-detection]] 三条路线里信息量最高的一条 ^[inferred]。

## Related

- [[concepts/claude-code-hooks-lifecycle]] — 挂载点语义（本页是其通知场景的展开）
- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]] — 用 `printf '\a' > /dev/tty` + tmux bell 的终端通知路线
- [[concepts/appearance-based-process-completion-detection]] — 三条通知路线的总体对比
- [[skills/claude-code-settings]] — `settings.json` 的配置位置与结构

## Sources

- [[_raw/_archived/2026-10-21-claude-code-hooks-notifications|claude-code-hooks-notifications]]（另一 session 草稿，含官方 hooks-guide 引用）