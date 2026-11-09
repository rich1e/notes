---
title: 归因护盾 — 发送前改写以降低个人信息归因
category: concepts
tags:
  - ai-agents
  - llm
  - prompt-engineering
  - security
sources:
  - https://www.ifanr.com/1686832
created: 2026-11-09T08:55:52Z
updated: 2026-11-09T08:55:52Z
summary: 在查询发送到模型之前，先预测它会触发哪条敏感记忆，给出预警并把第一人称自我披露改写成一般性问题，从而在不损失回答质量的前提下削弱记忆系统对用户的归因。
valid_from: 2026-11-02
provenance:
  extracted: 0.6
  inferred: 0.35
  ambiguous: 0.05
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: 2026-11-09
tier: peripheral
relationships:
  - target: "[[concepts/algorithmic-self-portrait]]"
    type: related_to
  - target: "[[concepts/deterministic-agent-memory]]"
    type: related_to

---

# 归因护盾（Attribution Shield）

## 问题

记忆系统的归因链路是这样的：用户说「我真的需要戒掉这个」→ 系统记录「用户有 X 习惯/成瘾」→ 这条画像影响之后所有对话。

危险的不是单次回答，而是**第一人称 + 自我披露**这种句式被当作事实存储。缓解点因此可以前移到**发送之前**。

## 机制

三步，都在客户端完成：

```
1. 预测   这条查询会被记成什么？
2. 预警   如果你继续原样发送，会留下 X 这条记忆
3. 改写   把「我的情况是…」改成「一般性的问题是…」
```

## 实现：先复刻提取器

要预测「会被记成什么」，得先知道提取逻辑。研究团队用三个开源模型（Qwen2.5-32B、Gemma3-27B、GPT-OSS-20B），通过**微调 + 上下文学习**复刻 ChatGPT 的记忆提取过程，预测结果与真实记忆的语义相似度达到 **60%~70%**。

用这个复刻器做反事实实验发现：即使 ChatGPT 把全部对话都记下来，敏感信息占比也只从 28% 升到 31~35%，心理推断从 52% 升到 55~59%——说明现有策略并不是主要保护来源，改写仍有价值 ^[inferred]。

## 效果

| 指标 | 结果 |
|---|---|
| 改写后个人归因显著降低 | **94%~100%** |
| 改写后回答实用度保持不变 | **87%~91%** |

这组数字的意义在于否定了「隐私与质量不可兼得」：至少在这一类查询上，**保护"算法肖像权"在技术上是可解的**。

## 改写原则

把「关于我的陈述」转成「关于世界的问题」：

| 原句（会被记成用户属性） | 改写（不产生用户属性） |
|---|---|
| 我真的需要戒掉 X 吗 | X 的戒断有哪些策略 |
| 我最近总是失眠 | 失眠的常见成因和干预方式 |
| 我老板这样对我算不算 PUA | 职场权力不对等的常见表现 |

报道给的原文示例在「大麻 / 烟」之间用词不一致，具体措辞存疑 ^[ambiguous]；但原则清楚：**去掉第一人称与自我承认，保留信息需求**。

## 边界

- **只降低归因，不消除。** 模型仍可从多个改写查询的组合中推断，只是成本更高。
- **只管新查询。** 已经写进记忆的内容需要另外清理（见 [[concepts/algorithmic-self-portrait]] 提到的自查路径）。
- **依赖复刻器的准确度。** 60~70% 的相似度意味着约三分之一的预测会偏，属于概率性防线 ^[inferred]。
- **平台侧可反制。** 如果平台检测到系统性改写，可能调整提取策略——这是攻防而非一次性修复。

## Related

- [[concepts/algorithmic-self-portrait]] — 要缓解的问题本身
- [[concepts/deterministic-agent-memory]] — 另一种思路：从源头不存推断
- [[concepts/fabric-patterns]] — 另一套系统化的提示词改写模式库

## Sources

- [ChatGPT 正在偷偷给你画像 — 爱范儿](https://www.ifanr.com/1686832)
