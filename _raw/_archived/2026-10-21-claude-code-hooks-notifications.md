---
title: "用 Claude Code hooks 做跨 session 通知：字段、matcher 与静默失败"
category: skills
tags:
  - topic/claude-code
  - hooks
  - notifications
  - osascript
summary: "Stop 输入自带 last_assistant_message；Notification 的 matcher 区分完成/等待；async:true 不阻塞；osascript 未授权时静默失败。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "tmux-whistle"
base_confidence: 0.9
lifecycle: draft
lifecycle_changed: 2026-10-21
provenance:
  extracted: 0.9
  inferred: 0.1
sources:
  - "tmux-whistle session (2026-10-21)"
---

把 Claude Code 的 hook 事件当作"agent 语义状态"的推送源时，四个关键事实。

## `Stop` 输入自带 `last_assistant_message`，不要读 transcript

**Behavior:** Stop hook 的 stdin JSON 里有 `last_assistant_message`，即 Claude 最后一条
回复的全文。

**Explanation:** 官方文档明确说明 transcript 是**异步写入**的，"may not yet include the
current turn's most recent messages"，并建议需要最终回复文本的 hook 用
`last_assistant_message` 而不是 `transcript_path`。

**Workaround / Pattern:** 通知类 hook 直接取这个字段，取首行截断即可：

```sh
msg=$(printf '%s' "$last_assistant_message" | head -n 1)
```

省掉一次可能几 MB 的文件读取，也避免了"读到旧内容"的竞态。

**Confirmed by:** 构造 hook JSON 喂进适配器，`@whistle_msg` 正确写入首行文本。

## `Notification` 的 matcher 是"完成 vs 等待"的天然区分器

**Behavior:** 一个笼统的 `Notification` hook 会把各种噪音都收进来；
按 matcher 订阅才能拿到有意义的状态。

**Explanation:** `notification_type` 有十几类，与本场景相关的只有几个：

| matcher | 含义 | 映射成 |
|---|---|---|
| `permission_prompt` | 等你批准工具调用（挂了约 6 秒才触发） | 等待 |
| `agent_needs_input` | 后台 session 等你输入 | 等待 |
| `elicitation_dialog` / `elicitation_url_dialog` | MCP 表单/URL 等待 | 等待 |
| `agent_completed` | 后台 session 完成或失败 | 完成 |
| `idle_prompt` | 完成约 60 秒后你仍未输入 | 可选的复提醒 |

`auth_success` / `elicitation_complete` / `quota_*` / `plugin_notification` 与状态无关，
不要订阅 —— 否则状态栏会被无关事件刷满。

**Workaround / Pattern:** 配置里写窄 matcher，脚本里再做一次白名单过滤（双保险）：

```
"matcher": "permission_prompt|elicitation_dialog|elicitation_url_dialog|agent_needs_input|agent_completed"
```

**Confirmed by:** 端到端测试逐类型断言：无关类型不写任何状态。

## `async: true` 让 hook 不进关键路径

**Behavior:** hook 默认**同步**执行，Claude Code 会等它退出。

**Explanation:** `async: true` 是 command hook 的一等字段：
"Claude Code starts the hook process and immediately continues without waiting for it to finish"。

**Workaround / Pattern:** 通知类 hook 一律加 `"async": true`。这样整条链路
（包括 50–100ms 的 `osascript` 调用）都在 agent 的关键路径之外，不需要自己
用 `run-shell -b` 之类的手段造异步。

**Confirmed by:** 配置里写入 `async: true`，agent 结束瞬间即可继续输入。

## macOS 的 `osascript` 通知未授权时**静默失败**

**Behavior:** `osascript -e 'display notification "..."'` 什么都不显示，也不报错。

**Explanation:** 官方文档点明了原因：osascript 的通知**通过系统的 Script Editor 应用路由**。
如果 Script Editor 没有通知权限，命令失败是静默的，macOS 也不会弹窗提示你授权。
这是唯一会让整条通知渠道无声失效的坑。

**Workaround / Pattern:**

1. 安装后让用户手动跑一次 `osascript -e 'display notification "test"'`，
   去 系统设置 → 通知 → **Script Editor** 打开"允许通知"。
2. 自检命令（`doctor` 之类）里实跑一次并明确提示这条路径。
3. 装了 `terminal-notifier` 就优先用它 —— 不经 Script Editor 中转，没有这个问题，
   通知归属也可控（`-title` / `-subtitle` / `-group`）。

**Confirmed by:** 官方 hooks-guide 的故障排查段落；本机实跑验证。

## 附：`settings.json` 合并必须只增删自己的条目

用户可能已有别的工具的 hooks（本机就有 obsidian-wiki 的 `SessionStart` / `Stop`）。
幂等合并的规则：

- 改写前先备份成 `settings.json.bak.<时间戳>`；
- **追加**数组元素，绝不替换数组；
- 每个条目在 `command` 里带唯一 marker，卸载时按 marker 精确摘除；
- 用 `python3` 做 JSON 解析与序列化 —— 手写 JSON 合并出错的代价太高。

**Confirmed by:** 测试用一份"已含他人 hooks"的 settings 验证：合并后原条目一字不动，
重复执行结果一致，`--uninstall` 只摘除带 marker 的。
