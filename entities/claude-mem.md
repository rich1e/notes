---
title: claude-mem — Claude Code 长期记忆压缩系统
category: entities
tags:
  - claude-code
  - mcp
  - memory
  - open-source
sources:
  - https://github.com/thedotmack/claude-mem
  - "gone:本地插件: ~/.claude/plugins/cache/thedotmack/claude-mem/13.12.4"
  - "Clippings/开源 Claude Code 自动记忆管理插件 Claude-Mem 完整上手攻略.md (兔兔AGI, 2026-03-03, 二手/v9.0.5 时代)"
source_url: https://github.com/thedotmack/claude-mem
created: 2026-07-29T09:04:00Z
updated: 2026-12-21T10:37:00Z
summary: >-
  Alex Newman (thedotmack) 出品的 Claude Code 记忆插件，Apache-2.0，当前 v17.17.0。用 9 个生命周期
  hook 把每次 Read/Edit/Bash 压成 observation 存入本地 SQLite（FTS5 + 本地向量索引，无 Chroma），
  下次会话自动注入相关上下文。
provenance:
  extracted: 0.9
  inferred: 0.05
  ambiguous: 0.05
base_confidence: 0.7
lifecycle: reviewed
tier: supporting
lifecycle_changed: "2026-12-21"
relationships:
  - target: "[[entities/sqlite]]"
    type: uses
---

# claude-mem

**claude-mem** 是一个为 [[entities/claude-code]] 提供跨会话长期记忆的插件，作者 Alex Newman（GitHub `thedotmack`），Apache-2.0 许可。当前版本 **v17.17.0**（2026-12-20）。

> **来源变更**：本页原先的一手来源是本地安装的 v13.12.4 插件文件（`~/.claude/plugins/cache/thedotmack/claude-mem/`）。该插件**已卸载**（目录不存在），本页已于 2026-12-21 按上游 v17.17.0 的 README、`docs/` 与 `plugin/hooks/hooks.json` 重写；`sources` 里那条本地插件路径已标 `gone:`。`~/.claude-mem/` 状态目录仍在（`backups/` `chroma/` `corpora/` `logs/` `observer-sessions/` `state/`）。

## 它解决什么问题

Claude Code 每次新会话都是"失忆"的——上一次的架构决策、踩过的坑、代码库结构全部要重新解释。claude-mem 让 Claude "记住"过去的工作：把每次工具调用压缩成 observation，会话结束时总结，下次会话开始时自动把相关记忆注入 prompt。核心口号是「compress, don't re-explain」，与本 wiki 的「[[concepts/prompt-caching|compile, don't retrieve]]」哲学同源。

## 核心机制（三段）

1. **捕获（capture）** — 通过 [[concepts/claude-code-hooks-lifecycle|9 个生命周期 hook]] 拦截工具调用，把 Read/Edit/Bash 异步压成结构化 observation。Claude Code 侧的 9 个事件是 `Setup`（`claude --init` / `--maintenance`）、`SessionStart`、`UserPromptSubmit`、`PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`Stop`、`SubagentStop`、`SessionEnd`。
2. **压缩 + 存储** — observation 落 [[entities/sqlite|SQLite]]（`~/.claude-mem/claude-mem.db`，`sessions`/`observations`/`summaries` 表）。**没有 Chroma**：语义与关键词两个索引都在同一个 SQLite 里——FTS5 虚拟表做关键词检索，本地向量索引做语义检索。压缩模型默认 `CLAUDE_MEM_MODEL=haiku`（别名，跟随最新 Haiku；写完整 ID 则锁定版本），摘要层另有 `CLAUDE_MEM_TIER_SUMMARY_MODEL`。
3. **注入（inject）** — **同一项目的第二次会话起**，`SessionStart` hook 把相关记忆的紧凑索引注入新会话开头，agent 需要细节时再按 ID 取全文。详见 [[concepts/claude-mem-memory-architecture]]。

向量索引细节（`docs/architecture/search-architecture`）：embedding 由一个 Bun 子进程计算，用 Granite 多语言模型的 q8 权重；一条记录按 ≤512 token 切块，每块一个 int8 向量，长的记录就有多个向量；排序取**最佳块**的余弦相似度，再与关键词排名做 reciprocal rank fusion。worker 从最新记录开始建索引，大历史可能建几小时；索引未建完时，还没向量的关键词命中会与已有向量的记录轮流排，不会被压下去。`CLAUDE_MEM_SEARCH_BY_MEANING` 默认 `true`，关掉就退回纯关键词（不下载模型、不调 embedding 端点、不维护向量索引）。

## 安装

```bash
# 方式 A：CLI 安装器（推荐）
npx claude-mem install
#   会探测本机已装的 agent 并询问要给哪些做配置；
#   `--setup browser` 打开浏览器向导，`--setup defer` 只备好运行时等用户首次访问，
#   `--ide opencode` 这类只配单个 agent，`--provider <x>` / CLAUDE_MEM_ONLINE_OPTIN=false 跳过登录

# 方式 B：Claude Code 插件市场
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

装完**重启 Claude Code**，此前会话的上下文会自动出现在新会话里。

⚠️ **陷阱**：`npm install -g claude-mem` **只装 SDK/库，不注册插件 hook、也不起 worker 服务**，记忆功能完全不生效。必须走 `npx claude-mem install` 或 `/plugin` 命令。这与 [[concepts/mcp-server-protocol-quirks|MCP 作用域陷阱]] 是同一类「安装方式决定是否真正启用」的坑。

`/learn-codebase` 可以一次性把整个仓库前置加载进记忆（典型仓库约 5 分钟，可选）。Copilot CLI、Goose、Roo Code、Warp、Zed、Amp 只拿到 memory search，**它们的会话不写入记忆**。

## 检索接口

检索走 `mcp-search` MCP server 暴露的 **3 个工具**，构成 token 友好的三步工作流，由随包的 `mem-search` skill 驱动，见 [[skills/claude-mem-memory-usage]]：

| 步骤 | 工具 | 返回 | 成本 |
|------|------|------|------|
| 1 | `search` | 紧凑索引 + ID，可按 type/date/project 过滤 | ~50–100 token/条 |
| 2 | `timeline` | 某条 observation 或某个查询周围的时间线上下文 | — |
| 3 | `get_observations` | 按 ID 取完整细节（**必须批量传多个 ID**） | ~500–1,000 token/条 |

索引行约为完整记录的十分之一大小，所以「过滤决定取多少条」而不是「每条有多大」。上游明确说明这个比例**不是**实测的召回率或端到端节省（issue #4138）。

worker 另外还提供代码导航（`smart_search`、`smart_outline`、`smart_unfold`）、主动存一条笔记（`save_memory`）以及在制品跟踪等工具。

## Web 查看器 + Worker HTTP API

Worker 服务（Bun 管理的本地 HTTP 服务）不只是 hook 的后端，还暴露 **10 个 HTTP 端点 + Web 查看器 UI**（`/viewer` 是记忆/会话/设置，`/` 是 My Work）。健康检查 `curl http://localhost:<port>/api/health`。

**端口**：默认 `37700 + (uid % 100)`——**按用户不同**，不是固定值。用 `CLAUDE_MEM_WORKER_PORT` 覆盖；实际端口写进 `~/.claude-mem/settings.json`，也可由 `GET /api/health` 报出。端口被占时 worker 直接启动失败，得换一个端口再重启。旧二手攻略里写的 37777 / 37702 都是特定机器或旧版本的值。

**查看器要 token**：打开 `http://localhost:<port>/?token=<token>`。裸 URL 能加载页面，但所有请求返回 `401`。token 从 URL 读进当前 tab 后会从地址栏移除，之后以 header 发送（事件流与图片没法带 header，就用 `?token=`）。不设 cookie——浏览器在 localhost 上跨端口共享 cookie，一个 cookie 会波及你访问的其它本地服务。写操作必须带 header。viewer 链接、安装器与会话启动文本里的链接**不带** token，要手工补。

## 目录级 CLAUDE.md（文件夹上下文）

除全局记忆库外，claude-mem 还能为**被操作的项目文件夹自动生成 `CLAUDE.md`**，作为该目录的「活动时间线」补充全局库。机制：识别文件夹 → 查该目录相关 observation → 整理成时间线表（observation ID、时间、类型 emoji、标题、预估 token）→ 写入并用 `<claude-mem-context>` 标签包裹。**标签之外的用户内容在重新生成时保留**——可在生成块上下写自己的文档、目录指令、架构约定。

**开关是 `CLAUDE_MEM_FOLDER_CLAUDEMD_ENABLED`，默认 `false`（关）**。旧文档与旧配置里写的 `CLAUDE_MEM_FOLDER_INDEX_ENABLED` 已不是这个名字。要用就在 `~/.claude-mem/settings.json` 里显式设 `"CLAUDE_MEM_FOLDER_CLAUDEMD_ENABLED": "true"`。详见 [[concepts/claude-mem-memory-architecture]] 注入段。

## 无尽模式（Endless Mode，beta）

> **本节无法复核**。v17.17.0 的 README、`docs/`（含 `modes`、`architecture/*`）与 `plugin/hooks/hooks.json` 里都**找不到** Endless Mode / 无尽模式的任何表述。旧版（v13.12.4 时代）记录的「约 1000 次工具使用、削减约 95% token、O(N²)→O(N)、每次调用加 60–90 秒延迟」目前**没有上游依据**，不要当成现行能力引用。

## 依赖与要求

- **Node.js `^20.19 || >=22.12`**（20.x 线要 20.19+，或 22.12+）。旧记录写的「≥ 20.12」是错的。
- Bun（worker 由 Bun 管理）、SQLite3（`bun:sqlite` 原生模块）

## 隐私与云同步

**记忆默认全部本地**——存在 `~/.claude-mem`，除了发给压缩 provider（Claude / OpenRouter / Gemini / OpenAI 兼容端点）的调用外不出机器。用 `<private>` 标签排除敏感内容。

**云同步是 opt-in**：cmem.ai Cloud Sync 有 30 天免费试用（首次不需要卡），之后 $12/月；它用你当前的 memory provider。`--provider <x>`、`CLAUDE_MEM_ONLINE_OPTIN=false` 或非交互/CI shell 可以完全跳过登录流程。

⚠️ **匿名使用分析默认开启**（不是 opt-in）——`npx claude-mem telemetry disable` 关闭。采集内容见上游 telemetry 文档。旧版本记录里「默认全部本地、不上传」的说法**不准确**：记忆是本地的，但匿名分析默认在发。

**双重标签系统**：`<private>`（用户控制，保护敏感内容不入库）+ `<claude-mem-context>`（系统级，标记自动生成区、防重复存储）。两者职责不同——前者是隐私边界，后者是幂等/去重标记。

## 已知问题

- **空 `CLAUDE.md`**：`v9.0.5` 已知 bug——目录级上下文会生成空 `CLAUDE.md`。临时解法：手动删已建目录、在 `.gitignore` 加模式 ^[ambiguous]（二手来源）。该功能现在默认关闭，所以这个坑在默认配置下不会再触发。

## 相关页面

- [[concepts/claude-mem-memory-architecture]] — 捕获/压缩/注入三段架构
- [[concepts/claude-code-hooks-lifecycle]] — 6 个 hook 事件如何驱动记忆
- [[skills/claude-mem-memory-usage]] — 安装、检索、知识 agent、调优实操
- [[entities/claude-code]] — 宿主 agent
- [[concepts/mcp-server-protocol-quirks]] — 同类安装作用域坑

## Related

- [[synthesis/Research: claude-mem 长期记忆]] — 自身综合页(入口)
