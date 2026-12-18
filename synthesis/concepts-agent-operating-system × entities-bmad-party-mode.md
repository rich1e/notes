---
title: "Agent Operating System (AOS) × BMad Party Mode"
category: synthesis
tags:
  - ai-agents
  - bmad-method
  - memory
  - agent-teams
  - synthesis
sources:
  - "[[entities/bmad-method]]"
  - "[[entities/bmad-named-agent]]"
  - "[[skills/bmad-customize-skill]]"
summary: "AOS 五层与 7 段 checkpoint 是单写者协议，Party Mode 的价值在多写者分歧：模板无处存被否决方案，去重原则还会抹掉刚买来的独立性。"
provenance:
  extracted: 0.2
  inferred: 0.7
  ambiguous: 0.1
base_confidence: 0.70
lifecycle: draft
lifecycle_changed: 2026-12-18
created: 2026-12-18T02:09:39Z
updated: 2026-12-18T02:09:39Z
---

# Agent Operating System (AOS) × BMad Party Mode

## The Connection

[[concepts/agent-operating-system|Agent Operating System (AOS)]] 把 agent 的 memory 拆成职责单一的五层（Handoff / Auto / claude-mem / ADR / Knowledge Base），并把 compact 当**同步点**而非备份点，配套一份 7 段 checkpoint 模板。

[[entities/bmad-party-mode|BMad Party Mode]] 把 5 个命名 agent 召进**同一对话房间**，让持有冲突优先级的 personas 当面对质——"tradeoff 在对话里浮现，而不是 sprint 进去三周后"；v6.10 起还内置 anti-consensus club 专门抵抗快速达成一致。

两页各自都把对方当背景：AOS 只谈**信息按类型存哪一层**，Party Mode 只谈**谁在同一时刻说话**。叠起来才看到同一个对象的两半——**AOS 的五层全是单写者协议，而 Party Mode 的房间是多写者产物**。 ^[inferred]

## Where They Co-occur

- [[entities/bmad-method]] — "BMad 命名 agent = AOS 的具名 persona 落地"；同页又把 Party Mode 列为 4 模式借鉴 subagent / agent team 的产物
- [[entities/bmad-named-agent]] — 5 个命名 agent 被记为 "AOS 五层中 Knowledge Base 层的具名化载体"，同时是 party 的 cast 成员
- [[skills/bmad-customize-skill]] — "Customization = AOS 五层中 Knowledge Base + ADR Memory 的落地"，而它最常定制的对象正是 `bmad-party-mode`（default mode / default party / house rules）
- 间接但决定性：[[concepts/bmad-party-mode-modes]] 决定 party 是"一个模型 voicing 5 persona"还是 spawn 独立 agent —— 这个开关决定 AOS 眼里看到几个 Auto Memory 实例

## Cross-cutting Insight

**AOS 的五层与 7 段 checkpoint 模板是单写者协议；Party Mode 的全部价值建立在多写者之上——两者在 compact 那一刻正面相撞。** ^[inferred]

1. **模板里没有"被否决的方案"这个槽位。** AOS 的 ADR 层声明要存"架构决策、理由、权衡、替代方案"，但 7 段模板（Done / Todo / Decisions / Risks / Open Questions / Next Actions / Candidate Long-term Memories）没有任何一段承载"哪个方案被否决、为什么被否、谁反对"：`## Decisions` 只记"已作出的关键决策及理由"，`## Open Questions` 只记未解决的问题。而 Party Mode 的产出恰恰以**没被采纳的那条路**为主——房间结束后最有价值的残留物，正好落进模板的缝里。 ^[inferred]

2. **AOS 的"避免重复"原则与 Party Mode 的"防收敛"目标方向相反。** AOS 写"一种信息只存在最合适的一层，避免重复与互相覆盖"；[[concepts/bmad-party-mode-modes]] 写"一个模型 voicing 5 personas 会悄悄收敛：它们共享 mind"，为此 spawn 真 agent 买独立性。同一决策上的两种对立立场在语义上就是"重复"，于是去重式 memory 层会在写入时把刚花 token 买来的独立性退回去。 ^[inferred]

3. **模式降级会静默改变 memory 拓扑。** `agent-team → subagent → session` 在 harness 不支持时自动降级（`agent-team` 仅 Claude Code 可用）：`session` 模式下 5 个 persona 共享一个 mind、一个 Auto Memory、一个 checkpoint 写者；`agent-team` 模式下是 N 个独立 context window 却仍只有一个 Handoff 文件。**同一场 party 在 AOS 眼里可以是"1 个 agent 表态 5 次"或"5 个 agent 各表一次态"——checkpoint 里没有任何字段能区分这两种情况。** ^[inferred]

**推论**：AOS 缺的不是第六层，而是**归属（attribution）**——五层全按"信息类型"切分，没有一层按"说话者"切分。BMad 用"硬编码身份 + 两层 TOML override"在 AOS 之外补上了这一维（见 [[concepts/bmad-named-agent-architecture]]）。 ^[inferred]

## Tensions and Trade-offs

- **独立性有价，保存独立性再加价**：spawn 模式本身更贵（[[concepts/agent-team-cost-overhead]]）；若 memory 层随后把分歧去重掉，等于为独立性付两次钱、只拿一次货。 ^[inferred]
- **单作者 checkpoint 的可消费性 vs 多作者保真度**：7 段模板之所以好用，正因为它是**一个写者给出的结论**，下一 session 的 agent 可以直接消费。给模板加分歧段落会降低可消费性——这是真实代价，不是免费改进。 ^[inferred]
- **身份层的归属存在来源冲突**：[[skills/bmad-customize-skill]] 断言 customization = AOS 的 Knowledge Base + ADR Memory 落地；本页把它读作"说话者注册表"，与按内容分层的五层正交。两者不能同时成立——若 customization 属于 KB/ADR，则 AOS 已覆盖身份；若不属于，则五层确实漏了一维。 ^[ambiguous]
- **anti-consensus club 是刻意制造分歧的组件**：它放大上述所有缺口（分歧量更大），但它的目的就是让决策更慢更硬——与 AOS "compact 是同步点、快速续接"的节奏取向相反。 ^[inferred]

## Strongest Objection

> **最强反驳**：分歧本来就该丢。AOS 自己划了线——应沉淀的是"决策理由、关键证据、未解之谜"，可丢弃的是"本次尝试的命令、失败的探索路径"；party 房间里 persona 的争论属于过程性内容，决策一旦定了存结论就够，ADR 层已经写了"替代方案"。所以这不是缺口，是设计。

**回应**：这个反驳暴露的是 AOS 内部的不一致，而不是化解它。ADR 层的职责声明里**有**"替代方案"，7 段 checkpoint 模板里却**没有**承载它的槽位——"应沉淀"清单与模板实现对不上。Party Mode 只是把这条缝照亮：单写者场景下这条缝无所谓（一个人自己知道为什么否掉某方案），多写者场景下它是硬伤（下一个 session 只读到结论，读不到"这条路被试过并被否决"）。 ^[inferred]

> test: `rg -n "替代方案|alternatives|rejected" concepts/agent-operating-system.md` 只命中 ADR 层的职责描述行，不命中 7 段模板的任何一段名（`## Done` / `## Todo` / `## Decisions` / `## Risks` / `## Open Questions` / `## Next Actions` / `## Candidate Long-term Memories`）；若该结果成立，则"AOS 声明要存替代方案、模板无处安放"成立。（撰写时已在本机实跑：只命中 ADR 职责行与"反对 end-of-session"一行，7 个模板段名零命中。）

## Open Questions

- checkpoint 模板是否该加第 8 段（如 `## Rejected Alternatives`）？还是让 ADR 层独立于 checkpoint 存储、由 party 结束时单独落盘？
- `agent-team` 模式下 N 个 context window 的 Auto Memory 该如何汇入同一个 Handoff？先合流再压缩是否已经重新收敛（等于把 spawn 的钱花在压缩器里）？
- 降级到 `session` 时，是否应在 checkpoint 里显式记录"本场 party 是单模型 voicing"？没有这个标记，后续 session 无法判断"5 个声音"的可信度。
- anti-consensus club（Wildcard / Level / Killjoy / Splinter）在 AOS 五层里算哪一类信息——Knowledge Base 层的规范，还是 ADR 层的决策风格？ ^[ambiguous]

## Related

- [[concepts/agent-operating-system|Agent Operating System (AOS)]] — 五层 memory + 7 段 checkpoint 模板
- [[entities/bmad-party-mode|BMad Party Mode]] — 多 persona 同房间对话
- [[concepts/bmad-party-mode-modes]] — 4 模式与降级链，决定 memory 拓扑
- [[entities/bmad-named-agent]] — 硬编码身份，party 的 cast
- [[skills/bmad-customize-skill]] — 身份 override 的两层 TOML
- [[entities/bmad-method]] — 框架本体
- [[concepts/agent-team-cost-overhead]] — spawn 独立性的代价
- [[synthesis/concepts-bmad-delivery-loop × entities-bmad-party-mode]] — 时序 vs 并发维度
- [[synthesis/concepts-bmad-delivery-loop × concepts-agent-operating-system]] — 工作流节奏 vs 记忆架构
- [[synthesis/concepts-agent-operating-system × concepts-ai-agent]] — AOS 是比喻而非事实（约束 vs 赋能）
