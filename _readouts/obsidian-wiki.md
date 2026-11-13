---
title: "obsidian-wiki：一个自举知识库的运行方式（lecturer 讲义）"
topic: "obsidian-wiki"
voice: lecturer
category: references
tags:
  - reference
  - obsidian-wiki
summary: "obsidian-wiki 的 lecturer 讲义：问题背景、五个核心概念、写入与查询路径、边界与证据缺口；所有事实均引用本 vault 页面。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.85
provenance:
  extracted: 0.8
  inferred: 0.17
  ambiguous: 0.03
sources:
  - "[[entities/obsidian-wiki-framework]]"
  - "[[concepts/obsidian-wiki-vault-structure]]"
  - "[[concepts/wiki-framework-self-reference]]"
  - "[[concepts/multi-vault-routing]]"
  - "[[skills/obsidian-wiki-memory-surface-gotchas]]"
  - "[[skills/obsidian-wiki-trust-ledger]]"
  - "[[skills/obsidian-wiki-daily-cron-macos]]"
  - "[[concepts/obsidian-large-markdown-renderer-oom]]"
  - "[[references/vault-metrics-2026-11]]"
  - "[[references/obsidian-wiki-architecture-diagrams]]"
  - "[[synthesis/obsidian-wiki × ai-knowledge-tools]]"
created: 2026-11-11T09:29:04Z
updated: 2026-11-11T09:47:13Z
---

# obsidian-wiki：一个自举知识库的运行方式（lecturer 讲义）

> 讲义目标：讲清它解决什么问题、由哪几个概念组成、一次写入与一次查询各经过什么、以及它在什么条件下会失效。

## 1. Context

先看它想解决的问题。框架 README 的说法是：你某个周二解决了一个难题，三个月后在另一个仓库里又从头解决一遍，因为答案留在一份你再也找不到的聊天记录里 ^[原文出自 README]。它要修的就是这件事 [[entities/obsidian-wiki-framework]]。

它不是一个笔记应用，而是一套 **skill-based 框架**：40 个 markdown skill、一个 Python CLI 包、一个零构建的 Chrome 捕获扩展，以及可选的 QMD 本地语义检索 [[entities/obsidian-wiki-framework]]。真正的执行者是阅读这些 markdown 指令的 AI agent，而不是某个界面 ^[inferred]。

它的思想来源是 Andrej Karpathy 的 LLM Wiki gist：**知识编译一次并持续维护**，而不是每次问模型同一个问题、或每次重跑一遍 RAG [[entities/obsidian-wiki-framework]]。

本 vault 就是它的一个实例：截至 2026-11-11，有 585 个知识页、129 个已登记源、222 条操作流水 [[references/vault-metrics-2026-11]]。所以下面讲的机制不是纸上设计，而是这个实例正在跑的东西。

## 2. Core Concepts

**概念一：三类目录，三种角色。** vault 里的东西不是平铺的笔记，而是分成三层：知识目录装内容（concepts / entities / skills / references / synthesis / journal / projects / misc / sources），系统文件装状态（`index.md` / `log.md` / `hot.md` / `.manifest.json`），内部目录装框架自己的记忆面（`_meta/`、`_insights.md`、`_raw/` 等）[[concepts/obsidian-wiki-vault-structure]]。把三者混为一谈，是后面大多数误解的来源 [[references/obsidian-wiki-architecture-diagrams]]。

**概念二：每个知识页是一份契约。** 每页必须有 `title` / `category` / `tags` / `sources` / `created` / `updated` 六项 frontmatter；推荐再加 `summary`、`tier`、`lifecycle`、`base_confidence`、`provenance` 与类型化 `relationships` [[concepts/obsidian-wiki-vault-structure]]。这些字段不是装饰：`summary` 供查询做廉价索引，`lifecycle` 与 `base_confidence` 供信任层做漂移检测 [[skills/obsidian-wiki-trust-ledger]]。

> 一个已知的小矛盾：结构页标题写作「8 类目」，正文却列出了 9 个目录 [[concepts/obsidian-wiki-vault-structure]]。以正文列表为准 ^[ambiguous]。

**概念三：skill 是 agent 的接口。** 框架把「怎么摄入、怎么查、怎么清理」写成 40 份 `SKILL.md`，agent 读哪份就执行哪套流程；CLI 负责确定性部分（索引、锁、图分析、lint）[[entities/obsidian-wiki-framework]]。这也是它能同时接 12 个不同 agent 的原因——接入的是同一份 markdown 契约，不是同一个应用 [[entities/obsidian-wiki-framework]]。

**概念四：编译优先，检索其次。** 摄入分四阶段：Ingest（读源）→ Pull（抽概念、实体、命题、关系）→ Merge（与已有页合并，不重复）→ Schema（维持分类、链接与索引一致）[[entities/obsidian-wiki-framework]]。查询只是读这些编译产物；QMD 与 wikilink 图是两套并列的检索面，都不是真相源 [[references/obsidian-wiki-architecture-diagrams]]。这条路线与 Notion AI、Obsidian 插件那类「提问时现算」的检索型工具形成对照 [[synthesis/obsidian-wiki × ai-knowledge-tools]]。

**概念五：自举。** 这个 vault 记录的对象之一就是它自己的运行时。框架的 README、`AGENTS.md`、各 skill 与本 vault 的 `CLAUDE.md`、`_meta/taxonomy.md` 高度同源，所以摄入框架本源时应只保留索引页，不重复蒸馏 [[concepts/wiki-framework-self-reference]]。

## 3. How It Works

**写入路径。** 源（URL / PDF / GitHub / 会话）进入 `_raw/` 或直接摄入，由 `wiki-ingest` 类 skill 完成四阶段编译，产出 9 类知识页；随后 `obsidian-wiki memory sync` 在一把文件锁下原子更新 `index.md` / `log.md` / `hot.md` / `_meta/profile.md` / `_meta/todos.md` [[references/obsidian-wiki-architecture-diagrams]]。手写这五个文件会在并发时被覆盖，唯一例外是 `hot.md` 的 `## Key Takeaways` [[skills/obsidian-wiki-memory-surface-gotchas]]。

**查询路径。** 先跑 `graph-query` 做索引预检，拿到候选页与最短路径；需要语义召回时再走 QMD，最后才读页面正文 [[entities/obsidian-wiki-framework]]。这与传统 RAG 的差别在于：候选来自已经编译好的摘要与图结构，而不是从原始文本里临时切片 [[references/obsidian-wiki-architecture-diagrams]] ^[inferred]。

**多 agent。** 所有 agent 共享一份 `AGENTS.md`，`CLAUDE.md` / `GEMINI.md` / `.hermes.md` 是指向它的符号链接；skill 通过各 agent 的 skills 目录分发，vault 始终只被 CLI 写一次 [[entities/obsidian-wiki-framework]]。本机 `doctor` 报告 12 个 agent 安装已就位 [[entities/obsidian-wiki-framework]]。

**多 vault。** 全局配置目录里每个 vault 一份 `config.<name>`，`config` 是一个指向当前激活 vault 的符号链接；`/wiki-switch` 改持久默认，`@name` 只对单次请求生效 [[concepts/multi-vault-routing]]。

**维护。** 有三套容易混淆的机制：`trust-record` 是**漂移基线**（记录人工签字后哪些页被改过），不是晋级闸门；晋级由 `wiki-lint --consolidate` 的 `age>30d AND conf>0.7` 规则决定 [[skills/obsidian-wiki-trust-ledger]]。定时维护用 macOS launchd 而非 crontab，改时间必须 `bootout` 后 `bootstrap` 重载 [[skills/obsidian-wiki-daily-cron-macos]]。这些维护是否值得，有实测数字：222 条操作里 **125 条内容生产（56%）、79 条维护（36%）、18 条查询（8%）** [[references/vault-metrics-2026-11]]。

## 4. Implications and Limits

**第一，选型判据不是「哪个工具更强」，而是「知识多久用一次」。** 使用频率低、复用间隔长的问题适合编译型；此刻就想知道的即兴问题适合检索型 —— 这是从两者失败模式反推出来的判据，不是实测结论 ^[inferred] [[synthesis/obsidian-wiki × ai-knowledge-tools]]。

**第二，两种工具死法不同。** 检索型死于「答案看起来对但已漂移」，编译型死于「编译产物慢慢腐烂」；前者的修复是验证输出，后者的修复是持续投入维护预算 [[synthesis/obsidian-wiki × ai-knowledge-tools]] ^[inferred]。

**第三，自举系统的漂移不会报错。** 结构页描述的行为与运行时的实际行为，共享同一批 markdown；分歧只会表现为反复出现的警告或语义已变的栏目。可验证的例子有三个：`doctor` 的 `index drift` 对嵌套页是永不收敛的误报，权威判据应是 `changed`；`memory hot` 的 Active Threads 永远取 ID 最小的 7 条，新线程被饿死；recap 超 350 词会截塌结构并优先删掉「最近活动」 [[skills/obsidian-wiki-memory-surface-gotchas]]。这条结论的完整论证见 [[synthesis/concepts-obsidian-wiki-vault-structure × entities-obsidian-wiki-framework]]。

**第四，有硬边界。** vault 里只要存在一个约 2 MB 以上的 `.md`，Obsidian 启动时就可能渲染进程内存耗尽、窗口全白且不恢复 [[concepts/obsidian-large-markdown-renderer-oom]]。所以「页面大小」不是审美问题，而是可用性问题。

**第五，本讲义的证据边界。** obsidian-wiki 侧的数字与机制全部来自本 vault 的页面与实测日志 [[references/vault-metrics-2026-11]]；与 Logseq / Notion AI / Obsidian 插件的对比已于 2026-11-11 逐条对照一手来源复核（3 条确认、4 条修正），逐条证据见对比页的「证据附录」[[synthesis/obsidian-wiki × ai-knowledge-tools]]。仍不确定的只剩少数版本行为 ^[ambiguous]。

## 5. Recap

1. obsidian-wiki 是给 agent 用的知识编译框架，不是笔记应用 [[entities/obsidian-wiki-framework]]。
2. 结构上分三层：知识目录是内容，系统文件是状态，内部目录是框架记忆面 [[concepts/obsidian-wiki-vault-structure]]。
3. 写入走四阶段编译加一把锁；查询先读编译产物与图，再考虑语义检索 [[entities/obsidian-wiki-framework]]。
4. 它把智能前置到写入，因此把维护也前置到写入：实测 36% 的操作是维护 [[references/vault-metrics-2026-11]]。
5. 它最强的地方（自描述）也是它最脆的地方（契约漂移），需要持续的一致性检查 [[skills/obsidian-wiki-memory-surface-gotchas]]。

## Coverage

**引用页面（11）**：[[entities/obsidian-wiki-framework]]、[[concepts/obsidian-wiki-vault-structure]]、[[concepts/wiki-framework-self-reference]]、[[concepts/multi-vault-routing]]、[[skills/obsidian-wiki-memory-surface-gotchas]]、[[skills/obsidian-wiki-trust-ledger]]、[[skills/obsidian-wiki-daily-cron-macos]]、[[concepts/obsidian-large-markdown-renderer-oom]]、[[references/vault-metrics-2026-11]]、[[references/obsidian-wiki-architecture-diagrams]]、[[synthesis/obsidian-wiki × ai-knowledge-tools]]。

**推断性陈述**：6 处（多处已标 `^[inferred]`；第 2 节「真正的执行者是 agent」、第 3 节「候选来自编译产物而非临时切片」、第 4 节两条选型/失败模式结论，以及回顾中的综合判断）。

**证据缺口**：
- 外部工具（Logseq / Notion AI / Obsidian 插件）的对比已一手复核，证据见对比页「证据附录」；剩余不确定项 3 条（Copilot VaultQA 是否移除、Obsidian 未来是否内置 AI、Notion credits 的档位归属）。
- 没有 QMD 的命中率、查询延迟或 token 节省实测，仅有机制描述。
- 没有跨机器、多人协作场景的实测；多 vault 与 launchd 均只在本机验证。
- 维护成本只统计了 `log.md` 里的操作条数，未计入人工阅读与判断时间。
- `concepts/obsidian-wiki-vault-structure` 的「8 类目 / 9 目录」矛盾尚未修正。
