---
title: What desktop apps for coding agents add to Claude Code and Codex
category: misc
tags: [ai-agents, claude-code, mcp, macos, cli]
sources:
  - "https://yardlet.app/blog/what-agent-apps-add.html"
source_url: "https://yardlet.app/blog/what-agent-apps-add.html"
summary: >-
  Yardlet 作者对九款 macOS 编码 agent 桌面应用的横向对比：四种「获知 agent 状态」的机制、各自在 agent 配置里留下什么、系统提示注入与空闲内存数据。
affinity: {}
promotion_status: misc
stub: false
valid_from: 2026-11-13
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:14:35Z
updated: 2026-12-02T09:14:35Z
---

# What desktop apps for coding agents add to Claude Code and Codex

Yardlet 作者（zzunkie）于 2026-11-13 发布的横向评测。作者本人做其中一款（Yardlet），文章开头即声明利益相关；除 Yardlet 外，入选应用均为商业产品或 GitHub ≥ 10k star 的开源项目。文中每条主张都链到固定 commit 的代码或官方文档。

**中心论点**：同时运行多个 agent 的桌面应用，必须先知道每个 agent 处于「working / waiting for you / done」中的哪个状态；Claude Code 与 Codex 原本是为直接使用而设计的，所以每款桌面应用各自选择一种获知方式——而这个选择决定了应用**给 agent 增加了什么**，以及**你不再使用后还在 Mac 上留下什么**。

## 四种获知 agent 状态的机制

| 机制 | 做法 | 代表应用 | 代价 |
|---|---|---|---|
| **agent 全局设置里的 hooks** | 在 `~/.claude/settings.json`、`~/.codex/hooks.json` 等注册命令，在 turn 结束/请求权限/通知时触发 | Orca、Paradev（原 Superset） | 全局生效——包括你关掉应用后在 Terminal 里起的会话；拖到废纸篓后仍可能残留 |
| **只对单个进程生效的 hooks** | 在自家终端里用 shell function / PATH 前置包装 `claude`、`codex`，用 `--settings` 或 `-c` 注入本次进程专属 hook | cmux | 你输入的命令已不是实际运行的命令；包装器可引入意外 flag |
| **终端信号：OSC 7501** | Claude Code 2.1.295 起支持 Program Status Protocol（转义序列 OSC 7501），直接告诉终端 working/waiting/done | Herdr app（仅靠它）、cmux / Orca（与 hooks 并用） | 只支持较新版本 agent；信息量少（Claude 附一行说明，Codex 目前只有状态） |
| **agent 自己的协议** | Claude Code 的 `-p --input-format stream-json --output-format stream-json`、Codex App Server（JSON-RPC）、Agent Client Protocol（ACP） | T3 Code、Paseo、Vibe Kanban、Yardlet；Orca / Paradev 的聊天视图 | 应用要自己绘制对话；只支持有协议的 agent；协议没暴露的能力只能等 |

除状态之外，一些应用还会：

- 往 **system prompt** 里加自己的文本（告诉 agent 它运行在应用内、如何链 PR、如何把任务交给另一个 agent）；
- 把 **skills** 装进 agent 的全局 skills 目录；
- 在 agent 配置里把项目文件夹标记为 **trusted**；
- 通过 **MCP server** 注入工具说明（cmux 的 Computer Use、T3 Code、Paseo 默认 onboarding、Yardlet）。

## 九款应用对照（2026-11-13）

| 应用 | 状态发现方式 | 写入 agent 自身配置 | 自己的 system prompt 文本 | 空闲内存 |
|---|---|---|---|---|
| cmux 0.65.2.2 | 包装器按进程注入 hooks + OSC 7501 | 默认不写 | 否 | 193 MiB |
| Conductor | 未公开 | 未公开（闭源） | 是 | 153 MiB |
| Herdr app 0.1.15 | 仅 OSC 7501 | 不写 | 否 | 77 MiB |
| Orca 1.4.257 | 全局 hooks + OSC 7501 | hooks、status line、trust 条目 | 否 | 675 MiB |
| Paradev 2.0.8（原 Superset） | 全局 hooks | hooks 与 skills | 否 | 259 MiB |
| Paseo 0.15.4 | Agent SDK / App Server 事件 | 若保留 onboarding 默认则装 skills | 否 | 537 MiB |
| T3 Code 0.1.9 | Agent SDK / App Server 事件 | 不写 | 是，每个会话 | 532 MiB |
| Vibe Kanban 0.1.44 | stream-json / App Server 事件 | 默认不写 | 否 | 未测 |
| Yardlet 0.11.11 | stream-json / App Server 事件 | 不写 | 其 MCP server 的说明 | 53 MiB |

> 空闲内存来自作者 11-09/10 在 M1 Pro / 16 GB / macOS 15.6.1 上的测量：首次打开、空 home 目录、静置 1 分钟后采样 2 分钟，取 `phys_footprint` 总和；agent CLI 用替身、不计入。

## 值得注意的细节

- **全局 hook 的反作用力**：写全局配置的应用后来都补了撤销机制。Paradev 在用户报告后加了 per-agent 开关与守卫；Orca 在关闭开关时移除 hooks；Paseo 的终端 hooks 默认关闭。cmux 则证明 hooks 可以完全不落到用户设置里。
- **包装器的风险是真实的**：cmux 某次 5 月发布给每次 `claude` 启动都加了 `--allow-dangerously-skip-permissions`。该 flag 本身不开启 bypass，但在终端 UI 下会让普通启动走 Claude Code 的危险模式路径；发布约一小时后用户报告，维护者当天移除。
- **协议路线的边界**：Cursor Agent、Pi、Muse Code 不支持按会话注入 MCP server，因此在 Yardlet 里这些任务拿不到它的工具。

## Yardlet 自己的做法

- Claude Code 走 `--print --input-format stream-json --output-format stream-json`；Codex 走 `app-server --stdio`；OpenCode、Antigravity、Kimi Code、Grok Build、Hermes 走 ACP。
- 不注册 hook，不写 `~/.claude`、`~/.claude.json`、`~/.codex`；终端面板只设置 `TERM`、`COLORTERM`，并把 `PAGER`/`GIT_PAGER` 设为 `cat`。
- 每个会话通过会话自身选项附加 `yardlet-mcp`（约 900 字符说明 + 最多 46 个工具，其中 21 个浏览器工具），并提供关闭浏览器工具的开关。
- 用 `--allowedTools` 预批准自己的任务/会话/设置工具；与自带 MCP server 地址冲突时用 `--settings` 把用户自己的 server 排除出该进程。
- Codex 每条 thread 显式设置权限模式（默认 Ask for approval）；Claude Code 传 `--allow-dangerously-skip-permissions` 以便之后切换 Bypass，但会话仍以默认模式启动。

## 自查命令

```bash
# 每次会话都会跑的 hooks
grep -n '"command"' ~/.claude/settings.json
cat ~/.codex/hooks.json
grep -n -A3 '^\[hooks' ~/.codex/config.toml

# 每次会话都会加载的 skills
ls ~/.claude/skills ~/.agents/skills

# 在应用的终端里看包装
type claude codex

# 正在运行的 agent 的启动参数
ps -o args= -p "$(pgrep -nx claude)"
```

应用的 hook 通常检查一个只有它自己的终端才设置的变量，所以「找到了 hook」不等于「它在别的会话里会做事」。要移除时，优先用应用自己的开关。

## 局限

- 作者读代码与文档，并未逐款运行观察写入行为（内存帖除外）。
- Conductor 闭源，无法核查。
- 删除应用后这些文件是否被清理，未找到文档说明。
- 各应用每几天就发版，数据随时可能过时。

## Concepts

- [[concepts/agent-app-state-discovery]] — 从本文抽象出的四种状态发现机制与残留半径模型
- [[concepts/claude-code-hooks-lifecycle]] — Claude Code hook 生命周期
- [[concepts/codex-app-server-daemon-auth]] — Codex App Server 的进程与环境模型

## Entities

- [[entities/t3-code]] — 协议路线代表之一
- [[entities/herdr]] — 注意：本文的「Herdr app」与 vault 里的 Herdr TUI 是不同产品

## Open Questions

- 删除应用后，全局 hooks / skills / trust 条目由谁清理？文章未能回答。
- 协议路线在「协议未暴露的能力」上会退化多少？除 MCP 注入外未量化。
- 空闲内存与并发负载下的内存差异很大（Yardlet 53 → 214 MiB，T3 532 → 867 MiB），但只有三款做了负载测试。

## Related

- [[concepts/agent-app-state-discovery]]
- [[entities/t3-code]]
- [[concepts/t3-code-outside-agent-mcp-bridge]] — T3 对外暴露 MCP server 的反方向

## Sources

- <https://yardlet.app/blog/what-agent-apps-add.html> — 原文（2026-11-13；本次通过 defuddle 抓取，无本地快照）
