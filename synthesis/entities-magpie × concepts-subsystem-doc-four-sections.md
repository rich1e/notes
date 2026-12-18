---
title: "magpie × 子系统文档四段式（职责 / 运行时路径 / 约束 / 验证）"
category: synthesis
tags: [llm, ai-agents, ai-coding, codebase-structure, synthesis]
sources:
  - "[[references/magpie-agent-engineering]]"
  - "[[references/magpie-code-architecture]]"
  - "[[references/magpie-docs-system]]"
summary: >-
  四段式不是写作风格，而是静态依赖图的补集：机器只能算出「职责」的近似，运行时路径、失败行为与验证必须人写并挂证据；第四段是三振晋升的落点。
provenance:
  extracted: 0.2
  inferred: 0.7
  ambiguous: 0.1
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-12-18
created: 2026-12-18T02:11:01Z
updated: 2026-12-18T02:11:01Z
---

# magpie × 子系统文档四段式

## The Connection

- [[entities/magpie]] 是一个 9,554 个 `.go` 文件、159 个包的 Go 单体网关，同时自带 `docs/subsystems/` 19 篇固定四段式的子系统文档。
- [[concepts/subsystem-doc-four-sections]] 把这四段抽成范式：职责与真相来源 / 运行时路径 / 约束与失败行为 / 验证，并要求每条断言挂 issue 号、用户 handle 或测试名。

两页单独看，一页讲产品与代码形状，一页讲文档写法。放在一起才出现的问题是：**在一个机器已经能算出依赖图的大仓里，人还要手写这四段——写的到底是哪一部分机器算不出来的知识？**

## Where They Co-occur

| 共现页 | 它提供了什么 |
|---|---|
| [[references/magpie-code-architecture]] | 159 包的 fan-in / fan-out、656 条跨包调用边，以及 `ast-extract` 的两处硬限制（2,000 文件上限、产不出 `calls` 边） |
| [[references/magpie-docs-system]] | docs/ 的两层入口、单一真相、三段流程（Maintain / Describe / Review）、19 篇的入链出链分布 |
| [[references/magpie-agent-engineering]] | 反假绿验收、三振晋升（`LESSONS.md` → `docs/code-standards.md` → 写成测试）、`AGENTS.md` 作为按需加载的路由表 |

## Cross-cutting Insight

**一、四段式是静态依赖图的补集，而不是它的另一种表述。** 把代码架构页与四段式并排看，四段的「可自动化程度」是递减的：

- 职责与真相来源 ≈ 依赖图能给近似（fan-in 告诉你改它的风险面），但「真相存在哪个字段 / 哪个文件」仍要人指认；
- 运行时路径 ≈ 调用图给不出：magpie 的 656 条边是包限定名匹配的上界近似，不区分同名方法、不解析接口分派；而 `ast-extract` 在这个仓上连边都产不出来（2,000 文件上限恰好漏掉 `gateway` / `agent` / `gui` / `library` / `sessions`）^[inferred]；
- 约束与失败行为 ≈ 依赖图里根本没有这一维（body 上限、重试语义、413 之后的行为）；
- 验证 ≈ 依赖图只给到测试脚手架（`testenv` fan-in 82），给不出「哪个 `Test*` 证明这条契约没坏」。

所以四段式恰好覆盖了「机器算不出、但改代码前必须知道」的那部分架构知识——它不是把依赖图翻译成散文，而是补上依赖图的结构性盲区^[inferred]。

**二、文档的分片轴 ≠ 包的分片轴。** `subsystems/README.md` 自己声明：一个子系统可以横跨多个包甚至多个仓库，参考描述的是这些部分共同提供的行为，不需要列出每个函数。数据也支持这条：代码体积第一是 `gateway`（23MB），依赖中心是 `lazyre`（2 个文件 / 42 个包），而最大的文档是 `gateway-routing.md`（5,994 行 / 1234 KB）。**文档体积跟着「运行时路径有多长、失败行为有多少种」走，不跟着代码体积或 fan-in 走**^[inferred]。这也解释了为什么 19 篇之间的互链被刻意压低（平均 3–4 条）：单一真相原则下，互链越多，同一事实被复制进多处散文的机会越大^[inferred]。

**三、第四段是慢环的落点，文档格式因此是快环与慢环之间的接口。** [[concepts/subsystem-doc-four-sections]] 只说第四段「把文档和测试绑定」；[[references/magpie-agent-engineering]] 只说三振晋升把复发 ≥3 次的教训写进 `docs/code-standards.md` 并尽可能写成测试。两页各说一半：合起来看，验证段是**夜间复盘 Agent 判断「这条约束是否已经被自动化」的账本**——没有第四段，晋升无处落地，教训只能停在散文里；而 Review 流程里那条「检查所引测试是否真的覆盖该行为」正是把第四段变成可执行审查的机制^[inferred]。于是「约束系统」与「文档系统」是同一套机制的两端。

**四、密度是上下文预算的函数，不只是可读性问题。** 四段式被公认「对读者不友好」，但 [[references/magpie-agent-engineering]] 记录 `AGENTS.md` 是路由表、Agent 只按需加载**单份**子系统契约。在「读者是每次只加载一份的 Agent」这个前提下，高密度才成立：行数与字节数严重脱钩（`agent-wiring.md` 679 行 = 557 KB，`gateway-routing.md` 5,994 行 = 1234 KB），一次性全量塞进上下文会直接挤爆预算^[inferred]。于是「链接而非复制」在 agent 语境下不只是防腐烂，而是**防上下文成本乘以 N**^[inferred]。

## Tensions and Trade-offs

- **「不记历史」与「每条断言挂来源」表面冲突。** [[references/magpie-docs-system]] 记 magpie 的规则是文档只写当前行为、提案留在 issue / PR、想知道「为什么当初这么选」只能去 `LESSONS.md` 或 git；而四段式页要求每条断言挂 issue 号、事故或测试名。二者只有在「**历史被外置成指针**」这个读法下同时成立：文档持有引用，历史留在 issue / `LESSONS.md` / git^[ambiguous]。
- **四段式的适用边界需要修正。** 概念页称四段式「只适用于有历史的子系统」，但同一仓的规则是文档不记历史^[ambiguous]。更准确的说法是：四段（职责 / 运行时 / 约束 / 验证）本身不依赖历史，依赖历史的是「每条断言挂来源」这层附加写法^[inferred]。
- **清点数据自相矛盾。** 子系统文档数量：概念页 Sources 写「同目录 24 篇」，而 [[entities/magpie]]、[[references/magpie-docs-system]] 与清点快照 [[_raw/_archived/magpie-docs-inventory-2026-12-17]] 都是 19 篇 + 1 份索引；`gateway-routing.md` 体量：概念页写「单篇 180KB」，快照实测 5,994 行 / 1234 KB^[ambiguous]。本页以机器清点为准。
- **代价：单文件可以长到不可用。** 1.26MB 的 `gateway-routing.md` 在 Obsidian 里会白屏（[[concepts/obsidian-large-markdown-renderer-oom]]）；「契约变了才改散文」是判断题，能自动查的只有「源码链接是否仍解析」这一条。

## Strongest Objection

**反对意见**：本页把四段式读成「依赖图的补集 + 慢环落点」，可能只是把一个纪律极强的仓库事后合理化。全部证据来自同一次 checkout（`e10b0f3`）派生出的三篇页面，其中两处基础清点（19 vs 24 篇、180KB vs 1234KB）已经互相矛盾；四段式也可能只是任何高纪律仓库都会收敛出的常见 house style——只要文档里出现了失败模式，任何格式看起来都像依赖图的补集。

> test: 在 checkout `e10b0f3` 上抽出 `docs/subsystems/*.md` 第四段出现的全部 `Test*` 名字，逐个 `rg -l` 定位测试文件，再查 `LESSONS.md` 与 `docs/code-standards.md` 是否提到同一行为或同一条教训；若多数测试能在晋升记录 / issue 引用中找到出处，「第四段是慢环落点」成立；若第四段的测试名与晋升记录基本无交集，则本页洞见不成立，四段式只是写作模板。

## Open Questions

- 19 篇文档里，有多少篇的「真相来源」指向单一字段 / 单一文件？若普遍指向多处，第一段是否已经退化成目录？
- 文档体积（`gateway-routing.md` 1234 KB）与该子系统实际运行时路径的长度是否相关？能否用「文档字节数 / 涉及包数」当契约复杂度的代理指标？
- 慢环只做单向升维（软约束 → 硬约束），缺降级与回收（见 [[references/magpie-agent-engineering]]）。当一条硬约束被降级时，验证段是否要同步删掉对应测试名——目前没有流程规定。

## Related

- [[entities/magpie]] — 样本本身：9,554 文件的 Go 单体 + 19 篇四段式文档
- [[concepts/subsystem-doc-four-sections]] — 范式定义
- [[references/magpie-docs-system]] — 两层入口、单一真相、三段流程
- [[references/magpie-code-architecture]] — 依赖图 / 调用图与 `ast-extract` 的硬限制
- [[references/magpie-agent-engineering]] — 约束系统与三振晋升（第四段的来源）
- [[concepts/agent-environment-engineering]] — 这套实践所属的第三层
- [[concepts/three-strikes-promotion-rule]] — 教训晋升为规则的机制
- [[concepts/obsidian-large-markdown-renderer-oom]] — 1.26MB 单文件的后果
- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] — magpie 的另一条合成线（三层控制平面）
