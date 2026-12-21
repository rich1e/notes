---
title: claude-mem 记忆架构 — 捕获 / 压缩 / 注入三段
category: concepts
tags:
  - memory
  - claude-code
  - mcp
  - concept
sources:
  - https://github.com/thedotmack/claude-mem
  - https://github.com/thedotmack/claude-mem/blob/main/plugin/skills/how-it-works/SKILL.md (v17.17.0, 2026-12-20)
  - https://docs.claude-mem.ai/configuration
  - https://docs.claude-mem.ai/architecture/database
  - "Clippings/开源 Claude Code 自动记忆管理插件 Claude-Mem 完整上手攻略.md (兔兔AGI, 2026-03-03, 二手)"
created: 2026-07-29T09:04:00Z
updated: 2026-12-21T08:56:05Z
summary: >-
  claude-mem 把跨会话记忆拆成三段：hook 捕获工具调用 → haiku 压成 observation 存 SQLite（bun:sqlite
  + FTS5 + 本地 embedding 向量，Chroma 已移除）→ 第二次会话起 SessionStart 自动注入。3 层检索省 10× token。
provenance:
  extracted: 0.85
  inferred: 0.1
  ambiguous: 0.05
base_confidence: 0.8
lifecycle: reviewed
lifecycle_reason: "2026-12-21 复核上游 v17.17.0 how-it-works / configuration / database 文档后改写存储与隐私段"
tier: core
lifecycle_changed: "2026-12-21"
relationships:
  - target: "[[entities/claude-mem]]"
    type: derived_from
  - target: "[[entities/sqlite]]"
    type: uses
---

# claude-mem 记忆架构

[[entities/claude-mem]] 的长期记忆本质是一条 **capture → compress → inject** 的流水线。理解这三段，就理解了「Claude 如何跨会话记住东西」。

## 1. 捕获（capture）

每次 Claude 执行 Read / Edit / Bash，`PostToolUse` hook 异步（`async: true`）把这次调用送进 worker；调用**失败**时走 `PostToolUseFailure`，同一个 handler 把输出记成 `{error, is_interrupt}`，所以失败尝试也进记忆。并非所有工具都记——`CLAUDE_MEM_SKIP_TOOLS` 默认跳过 `ListMcpResourcesTool,SlashCommand,Skill,TodoWrite,AskUserQuestion`（噪音工具）。`PreToolUse` 同步跑 `file-context`，为读文件补历史上下文，并可触发 File Read Gate 拦下整文件 Read。

## 2. 压缩 + 存储（compress）

- **压缩模型**：默认是**别名** `haiku`（跟随最新 Haiku，不是钉死的 `claude-haiku-4-5`）；`CLAUDE_MEM_MODEL` 写完整 ID 才钉版本。旧默认 `claude-haiku-4-5-20251001` 的安装会被自动迁到 `haiku`（gateway 安装除外）。可切 OpenRouter / Gemini / Codex。tier routing 的总结档用 `CLAUDE_MEM_TIER_SUMMARY_MODEL`（旧名 `CLAUDE_MEM_TIER_SMART_MODEL` 已不在当前配置表里）。
- **observation 结构**：每条含 `title / subtitle / narrative / text / facts / concepts / type / files_read / files_modified`，并分 6 类（`decision` / `bugfix` / `feature` / `refactor` / `discovery` / `change`）——类型定义来自可切换的 **mode**（`CLAUDE_MEM_MODE`，如 `code` / `code--zh` / `law-study` / `email-investigation`，支持按项目覆盖与 `/set-mode`、`/mode-creator` 自建）。
- **存储**：
  - **[[entities/sqlite|SQLite]]**（bun:sqlite，WAL 模式）— `sdk_sessions` / `observations` / `session_summaries` / `user_prompts` / `tool_uses`（schema v51，原始 tool I/O 的持久侧索引）；全文检索走 **FTS5** 虚拟表 + trigger 同步。
  - **向量检索** — 改为 worker 内置的本地 embedding（`CLAUDE_MEM_SEARCH_BY_MEANING`，默认 true），与关键词结果混合排序，`CLAUDE_MEM_SEARCH_MAX_DISTANCE` 做余弦截断。**Chroma 已移除**：旧的 `CLAUDE_MEM_CHROMA_ENABLED=false` 会一次性迁到 `CLAUDE_MEM_SEARCH_BY_MEANING=false`，遗留目录用 `npx claude-mem cleanup --chroma` 清掉。
- **总结时机**：`Stop` hook 在会话结束时把本会话 observation 汇总成 summary；`SubagentStop` 单独处理子 agent 结束。

## 3. 注入（inject）

- **触发时机**：**记忆注入从项目的第二次会话开始**。第一次会话是"播种"，之后每次 `SessionStart(startup|clear|compact)` hook 把相关历史注入新会话开头；`continue` / `resume` 恢复既有会话时**不注入新 timeline**，以保住 prompt cache。
- **注入量**：默认 `CLAUDE_MEM_CONTEXT_OBSERVATIONS=50` 条 observation；会话摘要条数由 `CLAUDE_MEM_CONTEXT_SESSION_COUNT` 控制（当前配置文档只在示例里给出 `20`，未在参数表列默认值）。`CLAUDE_MEM_SEMANTIC_INJECT=auto` 可让后续 prompt 召回更早的决策（v17.15 起）。
- **前置全库**：跑 `/learn-codebase` 可一次性把整个 repo 读进记忆（约 5 分钟，可选），把认知缓存前置。

### 注入的第二形态：目录级 CLAUDE.md

除了会话开头的 prompt 注入，claude-mem 还能把记忆**落到文件系统**——为被操作的项目文件夹自动生成/维护 `CLAUDE.md`（开关是 `CLAUDE_MEM_FOLDER_CLAUDEMD_ENABLED`，**默认关闭**；旧名 `CLAUDE_MEM_FOLDER_INDEX_ENABLED` 已换）。流程：识别文件夹 → 查该目录相关 observation → 整理成活动时间线（observation ID、时间、类型 emoji、标题、预估 token）→ 写入并用 `<claude-mem-context>` 标签包裹。这利用了 Claude Code 原生「自动读目录 `CLAUDE.md`」的机制，把记忆变成**被动注入**（无需 MCP 调用即被读到）。**项目根（含 `.git` 的目录）被排除**，避免覆盖手写的项目级 `CLAUDE.md`。

关键设计：**`<claude-mem-context>` 标签之外的用户内容在重新生成时保留**——用户可在生成块上下写手工文档、目录指令、架构约定，与自动时间线共存。标签因此既是「自动生成区边界」，也是幂等重写的锚点。

```
# Authentication Module        ← 用户手写，保留
This folder contains auth code.

<claude-mem-context>           ← 系统自动生成/覆盖区
# Recent Activity
| ID | Time | Type | Title | Tokens |
| #1234 | 4:30 PM | 🔵 | Implemented user auth | ~250 |
</claude-mem-context>

## Manual Notes                ← 用户手写，保留
- OAuth providers go in /providers/
```

## 3 层检索（省 10× token）

查历史记忆遵循固定工作流，避免一次拉全量：

1. **`search`** → 返回索引表（ID + 时间 + 类型 + 标题，约 50–100 token/条）
2. **`timeline`** → 围绕某 anchor 取前后 N 条上下文
3. **`get_observations(ids=[…])`** → 只对筛选后的 ID 批量取全文（约 500–1000 token/条）

先筛后取，比无脑拉全文省约 10× token。这与 [[skills/claude-code-token-optimization]] 的思路一致——**检索也是 token 预算的一部分**。

## 数据存哪、隐私边界

全部在 `~/.claude-mem/`（SQLite 库 `claude-mem.db` + 向量索引 + logs + `settings.json`）。设置从 `~/.claude-mem/settings.json` 读（模型、worker 端口、数据目录、日志级别、注入量），不再是纯环境变量。

出机器的边界比旧版写的更宽：

- **匿名使用分析默认开启**——`npx claude-mem telemetry disable` 或 `DO_NOT_TRACK=1` 关闭。
- **压缩 provider 调用**必然出机器（除非选 CMEM Pro 托管 observer）。
- **`<private>` 块**在 prompt 文本、工具输入与工具结果里会在存储、搜索与云同步前被剥离；本地 worker 上显式保存的内容按原样保留。
- **云同步 opt-in**（cmem.ai Cloud Sync / CMEM Pro）才上传 observation 叙述与完整 prompt——本地免费 / 上云付费的边界仍在。

## 无尽模式（Endless Mode，beta）— 历史功能，当前无法复核

2026-08 记录：beta 的无尽模式用仿生记忆思路把上下文上限从约 50 次工具调用推到约 **1000 次（~20 倍）**——实时压缩每次调用的输出，token 用量削减约 **95%**，把上下文增长复杂度从 **O(N²) 降到 O(N)**。

**复核结论（2026-12-21）**：v17.17.0 的 `docs/public/`、README、docs.json 与仓库路径里都**不再有 Endless Mode**；changelog 里只在 v12.4.1 时代提到它（"Switch to beta branch to access Endless Mode features"）。上面这组数字（1000 次 / 95% / O(N) / 60–90 秒延迟）**无法对当前源复核**，按历史记录保留，不作为现状陈述。

## 相关页面

- [[entities/claude-mem]] — 插件本体
- [[concepts/claude-code-hooks-lifecycle]] — 驱动这条流水线的 9 个 hook
- [[skills/claude-mem-memory-usage]] — 把架构落成日常操作
- [[concepts/prompt-caching]] — 同属「上下文复用」哲学（KV 缓存 vs 跨会话记忆）

## Related

- [[synthesis/Research: claude-mem 长期记忆]] — 综合页:capture→compress→inject 流水线的端到端实操
- [[synthesis/concepts-claude-mem-memory-architecture × skills-claude-code-settings]] — synthesis:记忆(记什么)与配置(在哪生效)共享的作用域陷阱
- [[synthesis/concepts-deterministic-agent-memory × concepts-claude-mem-memory-architecture|确定性 agent 记忆 × claude-mem 记忆架构]] — synthesis(三层检索是对压缩损失的补偿)
