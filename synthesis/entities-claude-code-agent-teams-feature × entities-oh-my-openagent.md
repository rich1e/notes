---
title: "Claude Code Agent Teams × Oh My OpenAgent"
category: synthesis
tags:
  - ai-agents
  - claude-code
  - omo
  - synthesis
sources:
  - "[[entities/claude-code-agent-teams-feature]]"
  - "[[entities/oh-my-openagent]]"
  - "[[concepts/omo-team-mode]]"
  - "[[concepts/omo-ultrawork-mode]]"
  - "[[concepts/agent-team-cost-overhead]]"
created: 2026-11-11T08:53:14Z
updated: 2026-11-11T08:53:14Z
summary: "Agent Teams 提供协调基座（mailbox、文件锁、显示模式），OMO 提供行为策略（IntentGate、ultrawork、资源上限）。两者的失效面几乎不重叠，多 agent 的瓶颈正从「能不能通信」转向「知不知道该停」。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.78
provenance:
  extracted: 0.4
  inferred: 0.55
  ambiguous: 0.05
relationships:
  - target: "[[entities/claude-code-agent-teams-feature]]"
    type: derived_from
  - target: "[[entities/oh-my-openagent]]"
    type: derived_from
  - target: "[[concepts/omo-team-mode]]"
    type: related_to
  - target: "[[concepts/agent-team-cost-overhead]]"
    type: related_to
---

# Claude Code Agent Teams × Oh My OpenAgent

## The Connection

[[entities/claude-code-agent-teams-feature]] 是 Anthropic 在 Claude Code 里给出的**多 agent 协调基座**：一个 lead + 多个独立 context 的 teammate，共享 TaskList（file lock 防 race）、Mailbox JSON 做对等消息、5 种显示模式（in-process / split-panes / auto / tmux / iterm2）。它定义的是「agent 之间怎么说话、任务怎么被认领、界面怎么显示」^[extracted]。

[[entities/oh-my-openagent]] 是 OpenCode 上的**编排框架**：11 个 discipline agents（Sisyphus 协调、Hephaestus 深执行、Prometheus 规划、Oracle / Librarian / Explore 辅助）、54+ 生命周期 hooks、5 个内置 MCP、Team Mode v4.0（lead + 最多 8 人）、以及一个单词 `ultrawork`。它定义的更多是「什么时候该派活、派给谁、什么时候算完成」^[extracted]。

两者的关系不是竞品，而是**上下两层**：OMO 的 Team Mode 在 vault 里被明确记为「extends」Agent Teams 的显示模式与 mailbox 协议（见 [[concepts/omo-team-mode]] 的 relationships）。也就是说，同一套协调原语之上，长出了一层策略。

## Where They Co-occur

- **Team Mode 的谱系**：`omo-team-mode` 直接标注 `derived_from` [[concepts/claude-code-agent-teams]]，并 `extends` 显示模式与 mailbox 协议。
- **成本与规模**：[[concepts/agent-team-cost-overhead]] 的「每个 teammate 独立 context，成本随人数线性增长，官方建议 3-5 人」与 OMO Team Mode 的 `max_parallel_members=4` / `max_members=8` 是同一个约束的两种写法。
- **race 与认领**：`concepts/agent-team-race-condition-task-claim` 的文件锁，与 `omo-discipline-agents` 里「5+ specialists 并行时不能两个 agent 改同一文件」是同一问题的两侧。
- **可视化**：两个系统都用 tmux pane 作为 teammate 的可见容器（`agent-team-display-modes` / `omo-team-mode`）。

## Cross-cutting Insight

**Agent Teams 的 9 条已知限制几乎全部落在协调层；OMO 的卖点几乎全部落在策略层。两者的失效面几乎不重叠。**

把两页的限制/风险并列，会看到一个清晰的分工：

| 失效类别 | Agent Teams 的处理 | OMO 的处理 |
|---|---|---|
| 同文件被多人改 | 列为「不适用场景」，靠人避免 | Team Mode 的资源上限 + 纪律 agent 分工 |
| context / token 膨胀 | 承认成本线性，建议 3-5 人 | Todo Enforcer + Goal Audit 控制停止 |
| 用户不知道在干什么 | 5 种显示模式（可见性） | tmux 可视化（可见性） |
| 任务跑不完 / 无限循环 | 未提供停止语义 | `ultrawork`「不停直到审计说 done」 |
| 用户指令模糊 | 未提供 | IntentGate（Ultimate）/ 关键词（Light） |

于是可以得到一个反直觉的判断：**当通信问题被原语解决之后，多 agent 系统的可靠性瓶颈就转移到了「停止条件」** ^[inferred]。Agent Teams 把「怎么协作」做得足够好，以至于剩下的失败都表现为「协作得很顺利，但方向错了 / 停不下来」。OMO 的 headline 特性——一个词触发、审计说 done 才停——正是在补这一层。

这也解释了 OMO 为什么敢写「Install. Type `ultrawork`. Done. You don't need to know any of it」：它把策略层收进默认值，让用户不必自己设计停止条件。代价是策略不可见（见下节）。

## Tensions and Trade-offs

- **暴露限制 vs 隐藏策略**：Agent Teams 把 9 条限制写在文档里，调试时你知道该怀疑什么；OMO 的「你不需要知道任何细节」在采用时很爽，出问题时却少了一张故障地图。可观测性和易用性在这里直接对立。
- **原语 vs 默认值**：原语给你自由度，但要求你自己定义「完成」；默认值替你定义「完成」，但那个定义是别人写的。
- **多模型 vs 单供应商**：OMO 的定位是「not locked to Claude / OpenAI」，用 GPT-5.6 + Kimi K3 + GLM 把月成本压到约 $49；Agent Teams 绑定 Claude 生态，成本随 teammate 线性上升。便宜的代价是跨模型行为不一致，而策略层恰恰最依赖行为一致性。

## Strongest Objection

**「两层分工」可能只是谱系错觉。** OMO Team Mode 明确是从 Agent Teams 派生出来的，把它当作「独立的第二套设计」来对照，等于把同一份设计的两个版本说成两种范式；而「停止条件是新瓶颈」这一结论，主要证据是 OMO README 的营销文案（extracted 0.92，但来源单一）。若 OMO 实际运行时仍需大量人工介入，「停止契约」就只是一句 slogan ^[inferred]。

> test: 用同一个模糊任务（例如「把这个仓库的性能优化一下」）分别在 Agent Teams（3-5 teammates）与 OMO `ultrawork` 下运行，记录三项指标：人工介入次数、结束时任务的实际完成度、以及「它自称完成」与「人工判定完成」的差异。若两者的人工介入次数无显著差异，本页应把「策略层填补了停止条件」改写为「策略层只是把停止条件包装得更好」。

## Open Questions

- Agent Teams 是否会在后续版本引入官方的「完成判定」原语（类似 Goal Audit）？若会，OMO 的差异化还剩什么？
- OMO 的 11 个 discipline agents 里，Oracle / Librarian / Explore 的精确角色在 README 中缺失（标为 ambiguous），这层不透明会如何影响故障归因？
- 两套系统都依赖 tmux 做可视化；在没有 tmux 的环境（纯 IDE 终端）里，协调原语是否还能成立？

## Related

- [[entities/claude-code-agent-teams-feature]] — 协调基座
- [[entities/oh-my-openagent]] — 编排框架
- [[concepts/omo-team-mode]] — OMO 对 Agent Teams 的派生
- [[concepts/omo-ultrawork-mode]] — 单词触发的策略入口
- [[concepts/agent-team-cost-overhead]] — 规模与成本约束
- [[concepts/agent-team-race-condition-task-claim]] — 共享任务列表的并发控制
