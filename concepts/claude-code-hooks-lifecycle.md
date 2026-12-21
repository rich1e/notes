---
title: Claude Code 生命周期 Hook — claude-mem 的 9 个挂载点
category: concepts
tags:
  - claude-code
  - memory
  - concept
sources:
  - https://github.com/thedotmack/claude-mem/blob/main/plugin/hooks/hooks.json (v17.17.0, 2026-12-20)
  - https://docs.claude-mem.ai/hooks-architecture
  - https://github.com/thedotmack/claude-mem
  - "Clippings/开源 Claude Code 自动记忆管理插件 Claude-Mem 完整上手攻略.md (兔兔AGI, 2026-03-03, 二手)"
created: 2026-07-29T09:04:00Z
updated: 2026-12-21T08:56:05Z
summary: >-
  claude-mem 靠 Claude Code 的 hook 系统运转：v17.17.0 的 plugin/hooks/hooks.json 挂 9 个事件
  （Setup / SessionStart / UserPromptSubmit / PostToolUse / PostToolUseFailure / PreToolUse /
  Stop / SubagentStop / SessionEnd），命令统一走 claude-mem CLI，worker 端口按 uid 分配。
provenance:
  extracted: 0.95
  inferred: 0.03
  ambiguous: 0.02
base_confidence: 0.82
lifecycle: reviewed
lifecycle_reason: "2026-12-21 复核上游 v17.17.0 hooks.json + hooks-architecture 文档后重写事件表"
tier: core
lifecycle_changed: "2026-07-29"
---

# Claude Code 生命周期 Hook（claude-mem 实证）

Claude Code 的 hook 系统允许插件在会话生命周期的特定节点执行命令。[[entities/claude-mem]] 完全靠 hook 驱动——不改 Claude 本体，只在事件点挂脚本。以下 9 个挂载点来自**一手** `plugin/hooks/hooks.json`（v17.17.0，2026-12-20），是理解「记忆何时捕获、何时注入」的关键。

> 复核说明（2026-12-21）：本页原先依据本地插件 `~/.claude/plugins/cache/thedotmack/claude-mem/13.12.4/hooks/hooks.json`，该版本已从本机卸载，路径失效；现改为以上游 `plugin/hooks/hooks.json` 与 `docs/public/hooks-architecture.mdx` 为准。事件数从 6 增至 9，命令从 `worker-service.cjs` HTTP 调用改为 `claude-mem` CLI 子命令。

## 9 个挂载点

| Hook 事件 | matcher | 命令 | timeout | async |
|---|---|---|---|---|
| **Setup** | `*` | `version-check.js`（补齐 marketplace 安装缺失依赖 + 记录安装标记） | 300s | — |
| **SessionStart** | `startup\|resume\|clear\|compact` | `claude-mem start`（拉起 worker） | 60s | **是** |
| **SessionStart** | `startup\|clear\|compact` | `claude-mem hook claude-code context`（注入记忆；worker 未起时自己拉） | 60s | 否 |
| **SessionStart** | `startup\|resume\|clear\|compact` | `node ensure-launcher.cjs`（保证 launcher 在 PATH 上） | 300s | 否 |
| **UserPromptSubmit** | （无 matcher） | `claude-mem hook claude-code session-init` | 15s | 否 |
| **PostToolUse** | `*` | `claude-mem hook claude-code observation` | 120s | **是** |
| **PostToolUseFailure** | `*` | `claude-mem hook claude-code observation`（失败调用也记，输出记为 `{error, is_interrupt}`） | 120s | **是** |
| **PreToolUse** | `Read\|^read_file$\|^Bash$\|^Grep$\|^Glob$\|^memory_search$\|^memory$\|^mcp__.+__memory_search$` | `claude-mem hook claude-code file-context`（补文件历史；可触发 File Read Gate 拦整文件 Read） | 15s | 否 |
| **Stop** | （无 matcher） | `claude-mem hook claude-code summarize` | 120s | **是** |
| **SubagentStop** | （无 matcher） | `claude-mem hook claude-code subagent-stop` | 30s | **是** |
| **SessionEnd** | （无 matcher） | `claude-mem hook claude-code session-end`（标记会话完成 + 停 worker） | 无 | **是** |

三点与旧版不同：

- **`SessionEnd` 现在是真事件**，不再是二手攻略的推测。它的职责是「标记会话完成 + 停 worker」（`DELETE /worker/session`、`UPDATE sessions SET completed_at`），**不是**持久化落盘——落盘由 `Stop` 的 summarize 与 worker 写入负责。
- **`PreToolUse` 变同步且 matcher 扩大**：从只匹配 `Read` 扩到 Read / read_file / Bash / Grep / Glob / memory_search / memory / `mcp__*__memory_search`，并从 `async: true` 改为同步执行，因为它现在要能在读文件前**拦截**（File Read Gate）。
- **构建期约束**：`scripts/build-hooks.js` 生成 `hooks.json`，运行时条目禁止出现 `shell` 键、命令必须是 `claude-mem`（Setup 的 shell 包装是唯一例外）。

捕获/总结类 hook（PostToolUse、PostToolUseFailure、Stop、SubagentStop、SessionEnd）都是 `async`，不阻塞 Claude 主流程——**记忆是旁路，不拖慢交互**；注入与拦截类（context、session-init、file-context）保持同步，因为它们的返回值要进当轮上下文。

## 为什么这样切分

- **SessionStart 注入 vs UserPromptSubmit 初始化分离**：会话级上下文只需注入一次（SessionStart），而每条 prompt 可能需要刷新会话记忆句柄（UserPromptSubmit）。`continue` / `resume` 恢复既有会话时**不注入新 timeline**，以保住 prompt cache。
- **PostToolUse + PostToolUseFailure 全量捕获 + skip 名单**：两个事件用 matcher `*` 兜底所有工具（含失败调用），再靠 `CLAUDE_MEM_SKIP_TOOLS` 过滤噪音，比逐个 matcher 更稳。
- **worker 常驻但端口不固定**：SessionStart 先拉起 worker，后续 hook 通过 `claude-mem` CLI 与之通信，避免每个 hook 重启进程。端口是**按用户分配**的 `37700 + (uid % 100)`（可用 `CLAUDE_MEM_WORKER_PORT` 覆盖），实际端口写在 `~/.claude-mem/settings.json` 并由 `GET /api/health` 报告——旧版「默认 37702」只是某个 uid 的取值。

## 与 wiki 已有 hook 知识的关系

本 vault 已有 [[skills/claude-code-settings]]（四级配置作用域）、[[concepts/mcp-server-protocol-quirks]]（MCP 作用域）。hook 是第三条「Claude Code 可扩展性」支柱——**配置管作用域、MCP 管外部工具、hook 管生命周期事件**。三者共同构成「用好 Claude Code 要知道的底层机制」。

## 相关页面

- [[entities/claude-mem]] / [[concepts/claude-mem-memory-architecture]] — hook 驱动的记忆系统
- [[skills/claude-code-settings]] — 配置作用域
- [[concepts/mcp-server-protocol-quirks]] — MCP 服务器作用域

## Related
- [[skills/claude-code-stop-hook-auto-capture]] — 同一套 Stop hook 的另一面：obsidian-wiki 的自动捕获、kill switch、以及 hook 不读 vault 配置
- [[skills/claude-code-hook-notification-fields|Claude Code hook 做通知]] — matcher 语义、`async:true`、osascript 静默失败
- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g|Claude Code × tmux 通知 — hook + bell 转发]] — 事件驱动的替代路线(仅限有 hook 的工具);Stop / PermissionRequest 可直接驱动终端通知

- [[synthesis/Research: claude-mem 长期记忆]] — 综合页:hook 装在 claude-mem 上的具体效果(该页仍按旧的 6 个 hook 写,待刷新)
- [[synthesis/concepts-claude-code-hooks-lifecycle × concepts-deterministic-agent-memory|Hook 捕获 × 确定性 Agent 记忆]] — synthesis：hook 是采样器，不是事务日志
