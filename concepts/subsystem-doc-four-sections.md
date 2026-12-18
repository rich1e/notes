---
title: "子系统文档四段式（职责 / 运行时路径 / 约束 / 验证）"
category: concepts
tags: [ai-coding, ai-agents, concept]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  magpie 的 docs/subsystems 每篇固定四段：职责与真相来源、运行时路径、约束与失败行为、验证。每条断言都挂 issue 号或用户来源，把「为什么这么写」变成可回溯的一等公民。
valid_from: 2026-12-17
provenance:
  extracted: 0.75
  inferred: 0.22
  ambiguous: 0.03
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T03:12:37Z
updated: 2026-12-18T02:12:02Z
relationships:
  - target: "[[entities/magpie]]"
    type: derived_from
  - target: "[[concepts/ai-tool-specialization]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# 子系统文档四段式

## 核心命题

大多数项目的架构文档写「是什么」，然后迅速腐烂。magpie 的 `docs/subsystems/` 换了个组织轴：**每篇只写一个子系统，且固定四段**——

1. **Responsibilities and sources of truth** —— 这个子系统负责什么，**真相存在哪个字段 / 哪个文件**（精确到函数名）
2. **Runtime path** —— 一次请求从头到尾经过哪些函数，第几步发生什么
3. **Constraints and failure behavior** —— 失败时的行为、边界、限制（例如 body 上限、重试语义）
4. **Verification** —— 怎么证明它还对（对应的 `Test*` 名字）

## 为什么这四段能抗腐烂

| 段 | 抗的是什么腐烂 |
|---|---|
| 职责 + 真相来源 | 「改了哪里会牵一发动全身」——先给出唯一的真相位置，避免多头写入 |
| 运行时路径 | 「这段代码什么时候跑」——按调用顺序写，读的人能自己复原时序 |
| 约束与失败行为 | 「它撑不住的时候会怎样」——这是最常被文档漏掉、又最常被线上打脸的一段 |
| 验证 | 「凭什么相信它没坏」——给测试名，不给信心 |

> 第四段是关键差异：**它把文档和测试绑定**。没有验证段的架构说明只是一份愿望清单^[inferred]。

## 溯源写法

这套文档里每条断言后面都挂着来源：issue 编号（`#1422`）、用户 handle（Discord / X 上的反馈者）、测试名。例如：

> 「It was 128 MB until a long Codex session that had read many images went past it decoded… got the 413 on all five of Codex's retries（#1422, `TestImage…`）」

这种写法把「**为什么是这个值**」变成可回溯的：数字背后有一个具体的事故、一个人、一个测试。代价是文档极其冗长、密度极高——`gateway-routing.md` 单篇 180KB。

## 代价与适用边界

- **对读者不友好**：这类文档是给「要改这段代码的人」读的，不是给新人做 overview 的。新人入口是 `docs/subsystems/README.md`（维护参考、描述语义变更、审查变更三条流程）。
- **需要强制纪律**：没有 lint / review 约束，四段会退化成一段。
- **只适用于「有历史」的子系统**：四段式记录的是决策与事故，一个刚写出来的模块没有可写的历史。

## 对本 wiki 的启示

这条范式与 vault 自己的 `references/` 页有相同的取向：**优先记录「为什么」和「失效时怎样」，而非「是什么」**^[inferred]。区别是本 wiki 的合成页多一层跨域连接（见 [[concepts/ai-tool-specialization]] 对「专才 vs 通才」的处理方式）。

## Related

- [[entities/magpie]] — 该范式的主要样本
- [[references/magpie-docs-system]] — 这套范式所在的 26 文件体系：两层入口与互链结构
- [[concepts/ai-tool-specialization]] — 文档与测试绑定的做法
- [[concepts/bmad-delivery-loop]] — 另一种「交付流程化」的组织思路
- [[synthesis/entities-magpie × concepts-subsystem-doc-four-sections]] — synthesis：四段式是依赖图的补集，第四段是三振晋升落点

## Sources

- `docs/subsystems/README.md` 与同目录 24 篇子系统文档
- https://github.com/yetone/magpie
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
