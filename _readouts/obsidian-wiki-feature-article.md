---
title: "一个 AI 自己维护的知识库：obsidian-wiki 专题文章（lecturer voice）"
topic: "obsidian-wiki 专题文章"
voice: lecturer
category: references
tags:
  - reference
  - obsidian-wiki
summary: "obsidian-wiki 三个月运行复盘：585 页、129 源、222 次操作、36% 维护；从架构、写入查询路径到失效边界，含四张架构图与量化附录。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.88
provenance:
  extracted: 0.82
  inferred: 0.15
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
created: 2026-11-11T09:52:51Z
updated: 2026-11-11T09:52:51Z
---

# 一个 AI 自己维护的知识库：obsidian-wiki 专题文章（lecturer voice）

> 三个数字先放在这里：**585 个知识页、129 个已登记源、222 次操作**——其中 **79 次是维护**，占 36% [[references/vault-metrics-2026-11]]。这篇文章讲这套系统怎么运转、为什么这样设计、以及它在什么地方会失效。

## 1. Context：知识为什么会蒸发

先看它想解决的问题。框架 README 的描述是：你某个周二解决了一个难题，三个月后在另一个仓库里又从头解决一遍，因为答案留在一份你再也找不到的聊天记录里 ^[原文出自 README] [[entities/obsidian-wiki-framework]]。

它的思想来源是 Andrej Karpathy 的 LLM Wiki gist：**知识编译一次并持续维护**，而不是每次问模型同一个问题、或每次重跑一遍 RAG [[entities/obsidian-wiki-framework]]。

从形态上看，它不是笔记应用，而是一套 skill-based 框架：40 个 markdown skill、一个 Python CLI 包、一个零构建的 Chrome 捕获扩展，以及可选的 QMD 本地语义检索 [[entities/obsidian-wiki-framework]]。真正的执行者是阅读这些 markdown 指令的 AI agent，而不是某个界面 ^[inferred]。

本文的全部数字来自它的一个真实实例：截至 2026-11-11，585 个知识页、129 个源、222 条操作流水 [[references/vault-metrics-2026-11]]。所以下面讲的机制不是纸上设计。

## 2. Core Concepts：五个概念

### 2.1 三层目录，三种角色

vault 里的东西不是平铺的笔记，而是分成三层：知识目录装内容（concepts / entities / skills / references / synthesis / journal / projects / misc / sources），系统文件装状态（`index.md` / `log.md` / `hot.md` / `.manifest.json`），内部目录装框架自己的记忆面（`_meta/`、`_insights.md`、`_raw/` 等）[[concepts/obsidian-wiki-vault-structure]]。把三者混为一谈，是后面大多数误解的来源 [[references/obsidian-wiki-architecture-diagrams]]。

```mermaid
flowchart TD
    V[(vault root)] --> SYS[系统文件]
    V --> INNER[内部目录]
    V --> CAT[9 类知识目录]

    SYS --> I["index.md<br/>全量索引"]
    SYS --> L["log.md<br/>操作流水"]
    SYS --> H["hot.md<br/>语义快照"]
    SYS --> MF[".manifest.json<br/>摄入账本"]

    INNER --> M1["_meta/<br/>taxonomy · profile · todos"]
    INNER --> M2["_insights.md<br/>图谱分析"]
    INNER --> M3["_raw/<br/>待摄入"]
    INNER --> M4["_staging/<br/>审核队列"]
    INNER --> M5["_readouts/<br/>叙事产物"]

    CAT --> C1["concepts/"]
    CAT --> C2["entities/"]
    CAT --> C3["skills/"]
    CAT --> C4["references/"]
    CAT --> C5["synthesis/"]
    CAT --> C6["journal/"]
    CAT --> C7["projects/"]
    CAT --> C8["misc/"]
    CAT --> C9["sources/"]

    classDef sys fill:#e8f0fe,stroke:#4285f4;
    classDef inner fill:#fff4e5,stroke:#f59e0b;
    classDef cat fill:#e6f4ea,stroke:#34a853;
    class SYS,I,L,H,MF sys;
    class INNER,M1,M2,M3,M4,M5 inner;
    class CAT,C1,C2,C3,C4,C5,C6,C7,C8,C9 cat;
```

### 2.2 每个知识页是一份契约

每页必须有 `title` / `category` / `tags` / `sources` / `created` / `updated` 六项 frontmatter；推荐再加 `summary`、`tier`、`lifecycle`、`base_confidence`、`provenance` 与类型化 `relationships` [[concepts/obsidian-wiki-vault-structure]]。这些字段不是装饰：`summary` 供查询做廉价索引，`lifecycle` 与 `base_confidence` 供信任层做漂移检测 [[skills/obsidian-wiki-trust-ledger]]。

> 一个已知的小矛盾：结构页标题写作「8 类目」，正文却列出了 9 个目录 [[concepts/obsidian-wiki-vault-structure]]。以正文列表为准 ^[ambiguous]。

### 2.3 skill 是 agent 的接口

框架把「怎么摄入、怎么查、怎么清理」写成 40 份 `SKILL.md`，agent 读哪份就执行哪套流程；CLI 负责确定性部分——索引、锁、图分析、lint [[entities/obsidian-wiki-framework]]。这也是它能同时接 12 个不同 agent 的原因：接入的是同一份 markdown 契约，不是同一个应用 [[entities/obsidian-wiki-framework]]。

### 2.4 编译优先，检索其次

摄入分四阶段：Ingest（读源）→ Pull（抽概念、实体、命题、关系）→ Merge（与已有页合并，不重复）→ Schema（维持分类、链接与索引一致）[[entities/obsidian-wiki-framework]]。查询只是读这些编译产物；QMD 与 wikilink 图是两套并列的检索面，都不是真相源 [[references/obsidian-wiki-architecture-diagrams]]。

### 2.5 自举

这个 vault 记录的对象之一就是它自己的运行时。框架的 README、`AGENTS.md`、各 skill 与本 vault 的 `CLAUDE.md`、`_meta/taxonomy.md` 高度同源，所以摄入框架本源时应只保留索引页，不重复蒸馏 [[concepts/wiki-framework-self-reference]]。

## 3. How It Works：一次写入与一次查询

### 3.1 写入路径

源（URL / PDF / GitHub / 会话）进入 `_raw/` 或直接摄入，由 `wiki-ingest` 类 skill 完成四阶段编译，产出 9 类知识页；随后 `obsidian-wiki memory sync` 在一把文件锁下原子更新 `index.md` / `log.md` / `hot.md` / `_meta/profile.md` / `_meta/todos.md` [[references/obsidian-wiki-architecture-diagrams]]。手写这五个文件会在并发时被覆盖，唯一例外是 `hot.md` 的 `## Key Takeaways` [[skills/obsidian-wiki-memory-surface-gotchas]]。

```mermaid
flowchart LR
    S["源<br/>URL · PDF · GitHub · 会话"] --> R["_raw/<br/>或直接摄入"]
    R --> ING["wiki-ingest<br/>（skill）"]
    ING --> D["distill<br/>去重 · 改写 · 建链"]
    D --> P["9 类知识页"]
    P --> MEM["obsidian-wiki memory sync"]
    MEM --> IDX["index.md"]
    MEM --> LOG["log.md"]
    MEM --> HOT["hot.md"]
    P --> MAN[".manifest.json"]
    P --> QMD[("QMD<br/>notes-wiki")]
    P --> G["wikilink graph"]

    Q["问题"] --> GQ["graph-query<br/>索引预检"]
    GQ --> G
    GQ --> P
    Q --> QMD
    QMD --> P

    classDef truth fill:#e6f4ea,stroke:#34a853;
    classDef derived fill:#f3e8fd,stroke:#9333ea;
    class P truth;
    class IDX,LOG,HOT,MAN,QMD,G derived;
```

### 3.2 查询路径

先跑 `graph-query` 做索引预检，拿到候选页与最短路径；需要语义召回时再走 QMD，最后才读页面正文 [[entities/obsidian-wiki-framework]]。与传统 RAG 的差别在于：候选来自已经编译好的摘要与图结构，而不是从原始文本里临时切片 [[references/obsidian-wiki-architecture-diagrams]] ^[inferred]。

### 3.3 多 agent

所有 agent 共享一份 `AGENTS.md`，`CLAUDE.md` / `GEMINI.md` / `.hermes.md` 是指向它的符号链接；skill 通过各 agent 的 skills 目录分发，vault 始终只被 CLI 写一次 [[entities/obsidian-wiki-framework]]。本机 `doctor` 报告 12 个 agent 安装已就位 [[entities/obsidian-wiki-framework]]。

```mermaid
flowchart LR
    A["AGENTS.md<br/>唯一事实源"] --> C["CLAUDE.md<br/>symlink"]
    A --> G["GEMINI.md<br/>symlink"]
    A --> HE[".hermes.md<br/>symlink"]
    A --> CU[".cursor/rules/*.mdc"]

    C --> S1["~/.claude/skills/wiki-*"]
    G --> S2["~/.gemini/skills/wiki-*"]
    HE --> S3["~/.hermes/skills/wiki-*"]
    CU --> S4["Cursor rules"]

    S1 --> CLI["obsidian-wiki CLI"]
    S2 --> CLI
    S3 --> CLI
    S4 --> CLI
    CLI --> V[("vault")]

    classDef src fill:#e6f4ea,stroke:#34a853;
    class A src;
```

### 3.4 多 vault

全局配置目录里每个 vault 一份 `config.<name>`，`config` 是一个指向当前激活 vault 的符号链接；`/wiki-switch` 改持久默认，`@name` 只对单次请求生效 [[concepts/multi-vault-routing]]。

### 3.5 维护：三套容易混淆的机制

`trust-record` 是**漂移基线**（记录人工签字后哪些页被改过），不是晋级闸门；晋级由 `wiki-lint --consolidate` 的 `age>30d AND conf>0.7` 规则决定 [[skills/obsidian-wiki-trust-ledger]]。定时维护用 macOS launchd 而非 crontab，改时间必须 `bootout` 后 `bootstrap` 重载 [[skills/obsidian-wiki-daily-cron-macos]]。

```mermaid
flowchart TD
    SK["写类 skill<br/>ingest · capture · synthesize · update"] --> CLI["obsidian-wiki memory sync"]
    CLI --> LOCK{{"文件锁 + 原子写"}}
    LOCK --> I["index.md"]
    LOCK --> L["log.md"]
    LOCK --> H["hot.md"]
    LOCK --> PF["_meta/profile.md"]
    LOCK --> TD["_meta/todos.md"]
    U["用户"] -->|"唯一例外"| K["hot.md · Key Takeaways"]

    classDef lock fill:#ffe8e8,stroke:#dc2626;
    classDef user fill:#e8f0fe,stroke:#4285f4;
    class LOCK lock;
    class U,K user;
```

这些维护值不值得，有实测数字：222 条操作里 **125 条内容生产（56%）、79 条维护（36%）、18 条查询（8%）** [[references/vault-metrics-2026-11]]。

## 4. Implications and Limits

### 4.1 真正的差异是「编译触发点」

2026-11-11 的复核推翻了一个直觉：**「检索型工具不编译」是错的**。Notion Agent 已经可以创建和编辑页面与数据库 [[synthesis/obsidian-wiki × ai-knowledge-tools]]，Copilot V4 的 Agent 也能创建 Obsidian 文件 [[synthesis/obsidian-wiki × ai-knowledge-tools]]。四个工具的差异因此不在「会不会编译」，而在**谁在什么时候触发编译** ^[inferred]。

| 编译触发点 | 谁触发 | 代表 | 维护落在谁头上 |
|---|---|---|---|
| **摄入时** | 流程（ingest skill） | obsidian-wiki | 使用者：222 条操作中 36% 是维护 [[references/vault-metrics-2026-11]] |
| **提问后** | 人（看到答案，决定写回） | Notion Agent / Copilot Agent | 人，按需 [[synthesis/obsidian-wiki × ai-knowledge-tools]] |
| **整理时** | 人（大纲 + 双链） | Logseq | 人的整理习惯 |
| **不编译** | 无 | 纯 RAG 模式 | 模型与索引 |

结论：**编译触发点越靠前，维护越前置、查询越便宜；越靠后，维护越轻、但对模型与索引的依赖越强。** obsidian-wiki 的独特之处不是「会编译」，而是把编译设成了默认路径 ^[inferred] [[synthesis/obsidian-wiki × ai-knowledge-tools]]。

### 4.2 两种失败模式

流程触发的编译，风险是「产物腐烂」——36% 的维护成本就是它的价格 [[references/vault-metrics-2026-11]]。提问触发的编译，风险是「写回的是一次性答案，而非可复用知识」^[inferred] [[synthesis/obsidian-wiki × ai-knowledge-tools]]。不编译的检索，风险是「答案随模型漂移」。

### 4.3 自举的代价：漂移不会报错

结构页描述的行为与运行时的实际行为，共享同一批 markdown；分歧只会表现为反复出现的警告或语义已变的栏目 [[synthesis/concepts-obsidian-wiki-vault-structure × entities-obsidian-wiki-framework]]。可验证的例子有三个：

- `doctor` 的 `index drift` 对嵌套页是永不收敛的误报，权威判据应是 `changed` [[skills/obsidian-wiki-memory-surface-gotchas]]。
- `memory hot` 的 Active Threads 永远取 ID 最小的 7 条，新线程被饿死 [[skills/obsidian-wiki-memory-surface-gotchas]]。
- `recap` 超 350 词会截塌结构，并优先删掉「最近活动」 [[skills/obsidian-wiki-memory-surface-gotchas]]。

### 4.4 硬边界：2 MB

vault 里只要存在一个约 2 MB 以上的 `.md`，Obsidian 启动时就可能渲染进程内存耗尽、窗口全白且不恢复 [[concepts/obsidian-large-markdown-renderer-oom]]。所以「页面大小」不是审美问题，而是可用性问题；本 vault 的平均页 5.3 KB、最大 19.7 KB，仍在这个边界之内 [[references/vault-metrics-2026-11]]。

### 4.5 谁不该用它

如果知识主要是一次性的、即问即弃的，检索型工具更划算：没有摄入成本，也没有 36% 的维护 [[synthesis/obsidian-wiki × ai-knowledge-tools]] ^[inferred]。如果团队需要多人实时协作与权限管理，云端数据库仍然是更自然的载体 [[synthesis/obsidian-wiki × ai-knowledge-tools]] ^[inferred]。

### 4.6 证据状态

obsidian-wiki 侧的数字与机制全部来自本 vault 的页面与实测日志 [[references/vault-metrics-2026-11]]；外部工具的对比已于 2026-11-11 逐条对照一手来源复核，7 条中 3 条确认、4 条修正 [[synthesis/obsidian-wiki × ai-knowledge-tools]]。仍不确定的只剩 Copilot VaultQA 是否移除、Obsidian 未来是否内置 AI、Notion credits 的档位归属三项 ^[ambiguous]。

## 5. Recap：五句话

1. obsidian-wiki 是给 agent 用的知识编译框架，不是笔记应用 [[entities/obsidian-wiki-framework]]。
2. 结构分三层：知识目录是内容，系统文件是状态，内部目录是框架记忆面 [[concepts/obsidian-wiki-vault-structure]]。
3. 写入走四阶段编译加一把锁；查询先读编译产物与图，再考虑语义检索 [[entities/obsidian-wiki-framework]]。
4. 它把智能前置到写入，因此把维护也前置到写入：实测 36% 的操作是维护 [[references/vault-metrics-2026-11]]。
5. 它最强的地方（自描述）也是它最脆的地方（契约漂移），需要持续的一致性检查 [[skills/obsidian-wiki-memory-surface-gotchas]]。

## 附录 A：量化快照

| 指标 | 值 |
|---|---|
| 知识页 | 585 |
| wikilink | 6319（lint 口径 588 页） |
| 断链 / 孤儿 / 缺 frontmatter | 0 / 0 / 0 |
| 总体积 / 平均 / 最大页 | 3.09 MB / 5.3 KB / 19.7 KB |
| 已登记源 | 129（document 30 / url 29 / github_repo 11 / 其余 59） |
| 操作流水 | 222（内容 56% / 维护 36% / 查询 8%） |
| 研究专题 / 项目 / 跨库导入 | 16 / 9 / 1 |
| QMD 知识页 / 原始素材 | 585 / 92 |

数据来源：[[references/vault-metrics-2026-11]]。

## 附录 B：演进时间线

| 阶段 | 时间 | 主题 | 标志 |
|---|---|---|---|
| 0 · 个人笔记 | 2025-06 ~ 2026-05 | 无结构 Markdown 库 | 首个提交 2025-06-20 |
| 1 · 框架接入 | 2026-06-29 ~ 07-09 | 笔记变成可查询知识 | `INIT` → lint / cross-link / synthesize / query / capture |
| 2 · 规模化摄入 | 2026-07-26 ~ 08-27 | 外部源 + 自动化 + 跨库 | web ingest、launchd、cross-vault import、staging |
| 3 · 检索与多库 | 2026-09-03 ~ 09-13 | 语义检索、第二个 vault | gitingest、claude-mem、multi-vault、QMD |
| 4 · 治理与信任 | 2026-10-20 ~ 11-11 | 标签 / 生命周期 / 大文件 / 信任账本 | taxonomy fix、memory surface 修复、OOM 治理、trust review |

数据来源：[[references/vault-metrics-2026-11]]。

## Coverage

**引用页面（11）**：[[entities/obsidian-wiki-framework]]、[[concepts/obsidian-wiki-vault-structure]]、[[concepts/wiki-framework-self-reference]]、[[concepts/multi-vault-routing]]、[[skills/obsidian-wiki-memory-surface-gotchas]]、[[skills/obsidian-wiki-trust-ledger]]、[[skills/obsidian-wiki-daily-cron-macos]]、[[concepts/obsidian-large-markdown-renderer-oom]]、[[references/vault-metrics-2026-11]]、[[references/obsidian-wiki-architecture-diagrams]]、[[synthesis/obsidian-wiki × ai-knowledge-tools]]。

**推断性陈述**：7 处（执行者是 agent、查询候选来自编译产物、编译触发点结论、两类失败模式、适用边界两处、回顾综合）。

**证据缺口**：外部对比仍有 3 项不确定（Copilot VaultQA 去留、Obsidian 一方 AI、Notion credits 档位）；没有 QMD 命中率/延迟实测；没有跨机器与多人协作实测；维护成本未计入人工阅读时间；结构页「8 类目 / 9 目录」矛盾未修正。
