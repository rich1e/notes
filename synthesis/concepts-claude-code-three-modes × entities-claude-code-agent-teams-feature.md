---
title: "Claude Code 三种工作模式 × Agent Teams 功能"
category: synthesis
tags:
  - claude-code
  - ai-agents
  - anthropic
sources:
  - "[[concepts/claude-code-three-modes]]"
  - "[[entities/claude-code-agent-teams-feature]]"
  - "[[concepts/claude-code-agent-teams]]"
  - "[[concepts/agent-team-display-modes]]"
  - "[[concepts/agent-team-cost-overhead]]"
  - "[[concepts/agent-operating-system]]"
  - "[[concepts/deterministic-agent-memory]]"
created: 2026-10-20T00:00:00Z
updated: 2026-10-20T00:00:00Z
summary: "三模式对比把模式选择画成一棵决策树(单一复杂度轴),但 Agent Teams 内部又用 teammateMode 重开通信轴 —— 实际是 2 轴 15 种配置;且其 9 项限制几乎都是「没有自己的 session 层」的直接后果。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-20"
base_confidence: 0.78
provenance:
  extracted: 0.25
  inferred: 0.68
  ambiguous: 0.07
relationships:
  - target: "[[concepts/claude-code-three-modes]]"
    type: derived_from
  - target: "[[entities/claude-code-agent-teams-feature]]"
    type: derived_from
  - target: "[[concepts/agent-team-display-modes]]"
    type: extends
  - target: "[[concepts/agent-team-cost-overhead]]"
    type: related_to
---

# Claude Code 三种工作模式 × Agent Teams 功能

> [[concepts/claude-code-three-modes]] 把三种模式画成一棵**按任务复杂度分叉的决策树**,读起来像一条轴上的三个刻度。[[entities/claude-code-agent-teams-feature]] 则把 Agent Teams 当作一个**独立功能**来描述 —— 组件、限制、版本演进。两页各自的表述都成立,但合起来看时,那棵树的形状是错的 ^[inferred]。

## 模式选择其实是两个轴,不是一棵树的三个分叉

三模式页自己已经点出核心差异是「**会话数 + 通信能力**」—— 这是**两个**维度,但正文随即把它压进了一棵单轴决策树:

```
任务复杂度 / 需要多视角？
├── 低 → Default
├── 中 → Subagents
└── 高 → Agent Teams
```

三个模式恰好在这两个轴上高度相关(会话数递增时通信能力也递增),所以单轴树看不出问题。问题在于 **Agent Teams 把第二个轴重新打开了**:`teammateMode` 的 5 个取值(`in-process` / `split-panes` / `auto` / `tmux` / `iterm2`)不是通信拓扑的选择,而是**隔离域**的选择 —— 同一进程内共享内存、tmux pane、iterm2 pane,是三个不同的 OS 级隔离强度 ^[inferred]。

也就是说「选 Agent Teams」这个决定**并不能决定你的通信形态**,你还要在它内部做一次正交的、性质完全不同的决定。三模式 × 五显示 = 15 种实际配置,而 taxonomy 只呈现了 3 个 ^[inferred]。

> [[synthesis/concepts-agent-team-display-modes × entities-claude-code-agent-teams-feature|显示模式合成页]] 已经论证过这 5 个值是隔离域而非 UI 布局。本页的增量在于:**这个正交轴的存在,意味着「三模式」作为分类法是不稳定的** —— 它把一个 2 维空间压成了 1 维。

## 9 项限制几乎都是同一个原因:Agent Teams 没有自己的 session 层

把实体页列的 9 条限制按机制归类,会发现它们高度同源:

| 限制 | 缺的是什么 |
|---|---|
| `/resume` `/rewind` 不恢复 teammates | session 生命周期 |
| Permissions set at spawn,不能独立授权 | session 级权限边界 |
| One team per session | session 作为容器 |
| Lead is fixed,不能 promote | session 内的身份可变 |
| No nested teams(flat hierarchy) | session 的递归组合 |

Default 和 Subagents 免费拥有这些能力,因为它们**真的只有一个 session**。Agent Teams 是把单 session 模型上直接拼接了对等 peer,于是凡是需要 session 级生命周期的地方(恢复、权限升级、层级变更)都无处落脚 ^[inferred]。剩下的 4 条(task status lag、shutdown 慢、malformed mailbox、split pane 依赖 tmux/iTerm2)是工程细节,不同源。

**推论:会话层是这个功能唯一没建的那一层,而 AOS 的 handoff 层正在替它兜底。** 因为 teammates 不共享上下文,durable channel 只剩文件 —— 这正是 [[concepts/agent-operating-system]] 与 [[concepts/deterministic-agent-memory]] 在 Agent Teams 场景下从「最佳实践」变成「承重结构」的原因。[[synthesis/concepts-agent-operating-system × concepts-deterministic-agent-memory|AOS × 确定性记忆]] 已经论证过 AOS 是哲学全集;本页补一条:**Agent Teams 的 9 项限制,恰好划出了 AOS 必须覆盖的边界** —— 平台不提供的那部分,得由文件层提供。

## 张力与权衡

**「能力上三者重叠 90%」是不对称的重叠。** 三模式页的这句话若按对称理解会误导:实际是 `AgentTeams ⊆ Default` 在能力上成立(它多了并行,没多出能力面),反向不成立 —— 它砍掉的 9 项能力,Default 全都有。**并行度是用可达性换来的**,不是净增益 ^[ambiguous]。

**成本曲线与「强制多视角」的收益方向相反。** [[concepts/agent-team-cost-overhead]] 已论证 token 随 teammate 数线性增长且 3-5 人是拐点。这意味着:最贵的模式买到的是**视角多样性**,而视角多样性只在「正确答案不在你的初始假设里」时才产生价值。在你自己已经想清楚的任务上开 team,是纯成本 ^[inferred]。

## 最强的反对意见

**这个 2 轴框架可能只是文档写法的产物,不是真实结构。** `teammateMode` 在官方文档里的定位是**显示设置**(display),Anthropic 未必把它当作模式分类的一部分。把「显示维度」抬升成与「会话维度」并列的第二个轴,可能是我从外部观察者视角强行对称化的结果 —— 内部设计者也许真的认为 Agent Teams 就是「一种模式」,显示只是渲染细节 ^[ambiguous]。

可检验的查询(不编造出处):

> test: 官方三模式决策树文档里是否在任何位置提到 `teammateMode`?若完全没有提到,说明官方从未把它当作模式轴,本页的 2 轴论就是过度解读。

## 开放问题

- **缺失的 session 层是路线图上的项,还是根本不在计划内?** 若 `/resume` 永不恢复 teammates,那么任何跨越会话边界的 team 工作流都必须外部维护状态,这对 AOS 的文件层是额外负担。
- **AOS 层随 team 规模如何退化?** teammate 越多,需要保持同步的文件越多,而没有 session 来承载中间态。3 人可行的文件协议在 8 人时是否还成立,目前无数据。
- **`in-process` 默认值是否掩盖了成本?** 默认共享内存最省开销,但也最不可观测 —— 隔离域选择同时是成本选择和调试难度选择,这个双重含义在两页里都没有展开。

## Related

- [[concepts/claude-code-three-modes]] — 三模式对照与决策树
- [[entities/claude-code-agent-teams-feature]] — 4 组件架构 + 9 项限制
- [[synthesis/concepts-agent-team-display-modes × entities-claude-code-agent-teams-feature]] — 5 种 teammateMode 是隔离域选择(与本页互补,勿重复)
- [[synthesis/concepts-agent-team-cost-overhead × entities-claude-code-agent-teams-feature]] — 线性成本 × 功能门控
- [[synthesis/concepts-agent-team-race-condition-task-claim × concepts-deterministic-agent-memory]] — 文件锁作为动态调度下的确定性延伸
- [[synthesis/concepts-agent-operating-system × concepts-deterministic-agent-memory]] — AOS 作为哲学全集
- [[concepts/agent-team-mailbox-protocol]] — 对等通信的实际机制
- [[concepts/ai-tool-specialization]] — 按模型分级调度