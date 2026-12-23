---
title: "omo Skill-Embedded MCPs（skill 自带 MCP）"
category: concepts
tags:
  - omo
  - mcp
  - skill
  - token-optimization
  - concept
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/reference/features.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/installation.md"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
provenance:
  extracted: 0.93
  inferred: 0.05
  ambiguous: 0.02
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev docs/reference/features.md (MCPs section) + installation.md on 2026-12-23"
tier: supporting
relationships:
  - target: "[[skills/claude-code-token-optimization]]"
    type: related_to
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: related_to
  - target: "[[entities/oh-my-openagent]]"
    type: related_to
summary: "omo 的三层 MCP 架构：内置 MCP（运行时注入，4 个）、Claude Code .mcp.json loader、SKILL.md frontmatter 声明的 skill-embedded MCP。skill MCP 客户端按 sessionID:skillName:serverName 隔离，可用 timeout 限每次请求，支持 OAuth 2.1 远端 MCP。"
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---

# omo Skill-Embedded MCPs（skill 自带 MCP）

> omo 的 **Skill-Embedded MCPs** 解决「MCP servers 吃 context budget」问题——MCP 不在主 session 里常驻，**随 skill 按需 spin up**。2026-12 上游把它写进**三层 MCP 架构**里，机制细节（隔离键、timeout、OAuth）已经文档化。

## 问题

> "MCP servers eat your context budget. We fixed that."（2026-08 README）

MCP servers（web 搜索、docs 检索、GitHub 代码搜索等）每个都暴露 N 个 tools 与 schemas。一次性全加载会让主 context window 被塞满，**留给实际任务的 token 反而少了**。

## 三层 MCP 架构

| Tier | 来源 | `opencode mcp list` 能看到？ |
|---|---|---|
| 1 — 内置 | omo 在运行时通过 OpenCode plugin API 注入（`websearch`、`context7`、`grep_app`、`lsp`） | 否 |
| 2 — Claude Code `.mcp.json` | 从 `.mcp.json` 读入并由 omo 在运行时 merge，支持 `${VAR}` 展开 | 否 |
| 3 — Skill-embedded | 在 `SKILL.md` frontmatter 里声明，按 session 按需起 | 否 |
| — 原生 OpenCode | 直接写在 `opencode.json` 的 `mcp` key 下，不经插件 | 是 |

**关键坑**：因为 MCP 是运行时注入的，`opencode mcp list` 只读 OpenCode 的静态配置，所以它会显示 `No MCP servers configured`——**这是预期行为，不是 bug**。要看 omo 实际提供了哪些 MCP，用：

```bash
bunx oh-my-openagent doctor --verbose
```

关掉内置 MCP 用插件配置里的 `disabled_mcps`：

```jsonc
{ "disabled_mcps": ["websearch", "grep_app"] }
```

## 内置 MCP（4 个）

| MCP | 说明 |
|---|---|
| `websearch` | 实时 web 搜索，底层 Exa AI |
| `context7` | 任意库与框架的官方文档检索 |
| `grep_app` | 公开 GitHub 仓库的极速代码搜索，适合找实现样例 |
| `lsp` | 本地 LSP 工具：diagnostics、symbols、references、renames |

`lsp` 这一个 MCP 供 9 个 `lsp_*` 别名（`lsp_status`、`lsp_diagnostics`、`lsp_prepare_rename`、`lsp_rename`、`lsp_format`、`lsp_goto_definition`、`lsp_find_references`、`lsp_symbols`、`lsp_install_decision`），它们**不进 native tool registry**。

## Skill-Embedded MCPs

```yaml
---
description: Browser automation skill
mcp:
  playwright:
    command: npx
    args: ["-y", "@anthropic-ai/mcp-playwright"]
---
```

- `skill_mcp` 工具负责调用这些操作，带完整 schema discovery。
- server 条目可设 `timeout`（毫秒，1 到 2147483647），**限每次 MCP 请求**（tool call、resource read、prompt fetch 与 list）。缺失或越界就保持 MCP SDK 默认值。
- **客户端按 session 隔离**，key 是 `${sessionID}:${skillName}:${serverName}`。

### OAuth-enabled MCP

skill 可以声明受 OAuth 保护的远端 MCP，OAuth 2.1 且完整 RFC 合规（RFC 9728、8414、8707、7591）：

```yaml
---
description: My API skill
mcp:
  my-api:
    url: https://api.example.com/mcp
    oauth:
      clientId: ${CLIENT_ID}
      scopes: ["read", "write"]
---
```

## 与「全局 MCP」的对比

| 维度 | 全局 MCP（默认） | Skill-Embedded MCP（omo） |
|---|---|---|
| 加载时机 | session 启动时全加载 | skill 启动时按需加载 |
| context 占用 | 持续占 | 临时占 |
| 适用 | 频繁使用的 MCP | 偶尔使用的 MCP |
| 配置 | `.mcp.json` 或 `opencode.json` | skill 内置（`SKILL.md` frontmatter） |
| 可见性 | `opencode mcp list` 可见 | 不可见，用 `doctor --verbose` |

另一层 context 保护是 `tool-output-truncator` hook：它会截断 `grep`、`glob`、`lsp_diagnostics`、`interactive_bash`、`skill_mcp`、`webfetch` 的输出，并按 context window 动态调整。

## Light Edition 的对应实现

omo Light Edition（Codex CLI）有 **4 个 plugin-scoped MCP**：

| MCP | 用途 |
|---|---|
| `grep_app` | GitHub 代码搜索 |
| `context7` | 官方文档 |
| `git_bash` | Git 操作 |
| `lsp` | LSP（diagnostics 与 navigation） |

另有共享的 `ast-grep` skill。**`codegraph` 已不在列表**（2026-08 页面写的是 5 个）。

## 与 vault 已有概念的关系

| vault 已有 | 在 Skill-Embedded MCPs 中的体现 |
|---|---|
| [[skills/claude-code-token-optimization]] | 直接落地「token 节流」的工程方案 |
| [[concepts/mcp-server-protocol-quirks]] | 反转 vault MCP 默认全局注册的策略——按 skill scope |
| [[entities/claude-code-agent-teams-feature]] | Team Mode member 是独立 session，各自的 skill MCP 客户端按 session 隔离 inferred |
| [[concepts/ai-tool-specialization]] | MCP 跟着 skill 而非跟着 session——专业化更细 |

## Open Questions

- 生命周期管理 → 已解决：客户端按 `${sessionID}:${skillName}:${serverName}` 隔离，`timeout` 限单次请求；上游未描述显式 close 协议 ambiguous
- 跨 skill 共享 MCP → 已解决：key 含 `skillName`，所以两个 skill 用同一个 server 会各起一个客户端，**不共享**；同一 skill 同一 session 内复用同一客户端
- 与 [[concepts/agent-team-display-modes]] 的「deferred schemas」关系——Claude Code 的 `alwaysLoad: false` 似乎同思路但机制不同，上游未对比 ambiguous

## Related

- [[entities/oh-my-openagent]] — 框架本体
- [[concepts/omo-editions-ultimate-vs-light]] — Light 的 plugin-scoped MCP
- [[skills/claude-code-token-optimization]] — 直接落地 vault token 优化哲学
- [[concepts/mcp-server-protocol-quirks]] — MCP 注册策略反转
