---
title: "git worktree 池模式 × 破坏性操作的默认安全设计"
category: synthesis
tags:
  - git
  - cli
  - ai-agents
sources:
  - "[[concepts/git-worktree-pool-pattern]]"
  - "[[concepts/safe-destroy-by-default]]"
  - "[[entities/treehouse]]"
created: 2026-10-20T00:00:00Z
updated: 2026-10-20T00:00:00Z
summary: "池模式有 return 和 destroy/prune 两个破坏性操作,但安全契约只覆盖了后者 —— return 会无条件 reset 回 default branch HEAD,却没有任何 opt-in 护栏。缺口恰好落在用户最不知道自己在删什么的那个命令上。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-20"
base_confidence: 0.85
provenance:
  extracted: 0.30
  inferred: 0.62
  ambiguous: 0.08
relationships:
  - target: "[[concepts/git-worktree-pool-pattern]]"
    type: derived_from
  - target: "[[concepts/safe-destroy-by-default]]"
    type: derived_from
  - target: "[[entities/treehouse]]"
    type: implements
---

# git worktree 池模式 × 破坏性操作的默认安全设计

> [[concepts/safe-destroy-by-default]] 的立论是教科书式的:`prune` / `destroy` 默认 dry-run、风险分类独立 opt-in、干掉一刀切的 `--force`([[entities/treehouse]] v2.0.0 是它的案例)。但同一套原则没有覆盖 [[concepts/git-worktree-pool-pattern]] 里**另一个同样破坏性的命令** —— `return`。本页指出这个缺口,以及它为什么不是疏忽而是**分配依据选错了** ^[inferred]。

## 池模式有两个破坏性操作,契约只写了一个

池模式的核心循环是 `acquire → 用 → return`。「用完 return」里的 return 做什么:

> worktree 自动 **reset 到 default branch HEAD**、保留依赖与构建缓存 —— [[entities/treehouse]]

**reset 到 default branch HEAD 就是丢弃工作树里所有未提交内容。** 这是与 `destroy` 完全同级、不可逆的数据丢失。

而 `safe-destroy-by-default` 的两个「命令的形状」小节分别写了 `prune` 和 `destroy`,**没有 `return`**。同源页的反模式清单也一样:

> ❌ `prune` / `destroy` 默认"全部删除" —— 哪怕 dry-run 的输出用户也没看,误删一次便万劫不复。

`return` 不在清单里。池模式页对 return 的描述只有"自动 reset + return",没有任何关于未提交内容如何处理的说明 ^[extracted]。

## 缺口为什么恰好落在最危险的位置

`destroy` / `prune` 和 `return` 的关键差别不在**破坏性**,而在**意图可见度**:

| | 用户调用时想的是 | 是否知道自己会删数据 |
|---|---|---|
| `destroy` | 「删掉这个池」 | ✅ 明确知道 |
| `prune` | 「清理陈旧工作树」 | ✅ 明确知道 |
| **`return`** | 「**归还**」 | ❌ **以为是归还,实际是丢弃** |

**护栏被分配到了意图清晰的地方,而没被分配到意图模糊的地方** —— 这与 safety-by-default 的初衷正好相反:默认安全的价值恰恰在于替用户兜住他没意识到的那部分。`return` 是唯一一个「调用者心智模型与实际破坏性不一致」的命令,也正是最需要护栏的那个 ^[inferred]。

一个具体的触发路径:agent 跑完一轮任务,中途发现 bug 但还没提交,调用 `return` 归还工作树 —— 未提交的改动被 reset 掉。agent 侧的心智是"我把环境还回去了",而实际发生的是"我把工作丢了"。

## 一处需要区分的既有保护

treehouse 2.1.0 加了 `--if-lease-id`(128-bit lease 身份条件 return)。这是真实的守卫,但它防的是**并发**不是**数据丢失** —— 它保证"归还的是我租的那一个",不保证"归还的内容是安全的"。两者是正交的 concern,而当前只有前者有护栏 ^[inferred]。

## 最强的反对意见

**这个缺口可能根本不存在,只是没被记录。** `return` 也许会拒绝或警告 dirty 工作树 —— [[entities/treehouse]] 的「设计态度」段落未必覆盖了所有命令的行为细节,两页都只是没写,不能据此推断实现是裸的 `reset`。本页的证据是**文档缺口**,不是**实现缺陷** ^[ambiguous]。

可检验的查询:

> test: 在一个 slot 里做未提交修改,然后 `treehouse return <path>` —— 命令是拒绝、警告、还是静默 reset?若拒绝或警告,本页应改写为「契约未覆盖已有实现」;若静默 reset,则是真实的数据丢失路径。

## 开放问题

- **state 自愈与 return 的叠加风险。** 池模式页记录:state 解析失败时,自愈会把所有残留条目**标记为 leased**(`LeaseHolder = "recovered: ..."`),`destroy` 需要显式 `--include-leased` 才能删。那 `return` 呢?若用户批量 return 这些"恢复条目",等于 reset 掉一个可能含真实工作的工作树 —— 自愈策略(宁标 leased 不冒险)与 return 语义(默认就是 reset)方向相反 ^[inferred]
- **`--if-lease-id` 为什么只有并发维度?** 是否存在对称的 `--if-clean` / `--if-merged` 设计空间?这是最容易想到的补丁
- **池的所有者是否该在 acquire 时就知道归还语义?** 若 `return` 的破坏性被写进 `acquire` 的输出(而非只有 help 文本),是不是更符合"把护栏放在意图形成处"

## Related

- [[concepts/git-worktree-pool-pattern]] — acquire / return / lease 三态模型
- [[concepts/safe-destroy-by-default]] — 三类风险独立 opt-in 的设计原则
- [[entities/treehouse]] — 参考实现,`--force` → `--include-*` 的演进
- [[concepts/ai-agent-sandbox]] — 池模式的上层场景
- [[concepts/agent-operating-system]] — 文件系统作为协调总线