---
title: "obsidian-wiki 架构图集（Mermaid）"
category: references
tags:
  - obsidian-wiki
  - vault-health
  - reference
  - maintenance
sources:
  - "[[concepts/obsidian-wiki-vault-structure]]"
  - "[[entities/obsidian-wiki-framework]]"
  - "[[skills/obsidian-wiki-memory-surface-gotchas]]"
  - "[[concepts/multi-vault-routing]]"
created: 2026-11-11T09:26:56Z
updated: 2026-11-11T09:26:56Z
summary: "四张可直接复用到专题文章的 Mermaid 图：目录结构、ingest→query 数据流、memory surface 写入链、多 agent bootstrap 拓扑。每张图附一句读图要点与对应源页。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.9
provenance:
  extracted: 0.8
  inferred: 0.18
  ambiguous: 0.02
relationships:
  - target: "[[concepts/obsidian-wiki-vault-structure]]"
    type: derived_from
  - target: "[[entities/obsidian-wiki-framework]]"
    type: derived_from
  - target: "[[skills/obsidian-wiki-memory-surface-gotchas]]"
    type: related_to
---

# obsidian-wiki 架构图集（Mermaid）

> 为专题文章准备的矢量图，Obsidian 原生渲染，复制到任何支持 Mermaid 的编辑器（GitHub、Notion、Typora、Marp）都能用。
> 每张图只表达一个结构，不追求信息密度。

## 图 1 · 目录结构

**读图要点**：知识目录是「内容」，系统文件是「状态」，内部目录是「框架自己的记忆面」——三者不要混为一谈。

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

对应源页：[[concepts/obsidian-wiki-vault-structure]]

## 图 2 · ingest → compile → query 数据流

**读图要点**：知识在进入 vault 时就被编译（distill），查询只是读编译产物；QMD 与 graph 是两套并列的检索面，都不是真相源。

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

对应源页：[[entities/obsidian-wiki-framework]]、[[concepts/obsidian-wiki-vault-structure]]

## 图 3 · memory surface 的写入链

**读图要点**：五个文件由一把锁统一写；`hot.md` 的 `## Key Takeaways` 是唯一的用户可写区，其余手写内容都会被下一次重建覆盖。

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

对应源页：[[skills/obsidian-wiki-memory-surface-gotchas]]

## 图 4 · 多 agent bootstrap 拓扑

**读图要点**：所有 agent 共享同一份 `AGENTS.md` 与同一套 skill 目录约定；vault 只被 CLI 写一次，agent 数量不影响数据层。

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

对应源页：[[entities/obsidian-wiki-framework]]、[[concepts/multi-vault-routing]]

## 使用建议

| 场景 | 用哪张 |
|---|---|
| 文章开头介绍「一个 vault 长什么样」 | 图 1 |
| 解释「为什么查询快、为什么不是 RAG」 | 图 2 |
| 解释「为什么不能手改 index/hot」 | 图 3 |
| 解释「为什么多个 AI 工具能共用一份记忆」 | 图 4 |

## Related

- [[concepts/obsidian-wiki-vault-structure]] — 图 1 的完整文字版
- [[entities/obsidian-wiki-framework]] — 图 2 / 图 4 的完整文字版
- [[skills/obsidian-wiki-memory-surface-gotchas]] — 图 3 的已知边界
- [[references/vault-metrics-2026-11]] — 配套的量化底稿
- [[synthesis/obsidian-wiki × ai-knowledge-tools]] — 配套的横向对比
