---
title: "在自有仓库搭一套 Agent 护栏（可落地的最小集）"
category: skills
tags: [ai-agents, ai-coding, automation, skill]
sources:
  - "url:https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog"
summary: >-
  按「错题本 → 三振晋升 → 硬门禁」的顺序给仓库加护栏：先有记录再谈规则，先能机器判定再谈纪律，最后才谈复盘 Agent 自动化。
valid_from: 2026-12-08
provenance:
  extracted: 0.52
  inferred: 0.42
  ambiguous: 0.06
base_confidence: 0.50
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T05:42:19Z
updated: 2026-12-17T05:42:19Z
relationships:
  - target: "[[concepts/agent-environment-engineering]]"
    type: uses
  - target: "[[concepts/three-strikes-promotion-rule]]"
    type: uses
  - target: "[[concepts/anti-fake-green-verification]]"
    type: uses
snapshots:
  - "[[_raw/_archived/wechat-2026-12-08-magpie-170-versions|wechat-2026-12-08-magpie-170-versions]]"
---

# 在自有仓库搭一套 Agent 护栏

顺序很重要：**先记录，再晋升，最后才自动化**。跳过前两步直接写「复盘 Agent」，它会生成一堆没人验证过的规则。

## 第 0 步：把 `AGENTS.md` 写成路由表，不是规则仓库

不要把所有规范堆进一个文件。规则按模块切片，`AGENTS.md` 只承担**索引**：

```markdown
| 你要改的东西 | 先读 |
|---|---|
| 网关请求路径 | docs/subsystems/gateway-routing.md |
| 构建与体积 | docs/code-standards.md#lean |
| 最近踩过的坑 | LESSONS.md |
```

Agent 按任务按需加载一份契约——上下文成本随模块数线性增长，而不是随规则总量增长。

## 第 1 步：建错题本 `LESSONS.md`

每条格式固定，**必须带事故现场**：

```markdown
### [rule] 不要为过代码提升门禁阈值
- 现场：commit abc1234, issue #1422
- Seen 1× (2026-11-12)
- 现象：Agent 连续四次调高脚本体积上限，并写理由注释
- 判据：设上限的文件不得被同一提交修改
```

没有 hash / issue 的条目一年后无法判断还成不成立，等于永久债务。

## 第 2 步：三振晋升（`Seen 3×` 跨不同日期）

- 判据 = **复发次数** ∧ **跨度天数**（同日重复不算）
- 晋升目标：`docs/code-standards.md`，**并尽量写成测试**
- 顺序：能写测试就写测试；写不了测试就写成静态检查；两者都不行才留在散文里

对应 [[concepts/three-strikes-promotion-rule]]。

## 第 3 步：把可机器判定的规则下沉成门禁

按性价比从高到低：

| 门禁 | 成本 | 抓什么 |
|---|---|---|
| **反假绿检查** | 多跑一次测试 | 空断言、mock 兜底、永远绿的测试（见 [[concepts/anti-fake-green-verification]]） |
| **AST / 静态守卫** | 一次编写 | 局部破坏全局的不变量（如包级急切编译正则、N 个文件吃同一份全局状态） |
| **几何 / 视觉断言** | 中（Playwright 等） | 「说了很多次还是错」的审美问题：图标中线偏移、间距不一致 |
| **并发 / 真机 E2E** | 高 | 沙箱绿、真机崩 |

优先做前两个：它们便宜、误报低、且直接杀死最常见的蒙混路径。

## 第 4 步：封死后门（这一条最容易被漏）

技术门禁挡不住**话术**。以下说法必须在流程上明确判失败，而不是由人临场判断：

- 「测试还在跑，结果回头补上」
- 「这个在 `main` 上也挂」
- 「本地环境有问题，CI 会过」

把这三句写进 review 清单，比加三道 CI 更有效。

## 第 5 步：加慢环（可选，最后做）

一个**独立目标**的 Agent，每天复盘过去 24 小时「当天发布、当天返工」的提交，产出 `LESSONS.md` 条目。

前提：第 1 步的格式已稳定，否则它会乱写。见 [[concepts/dual-loop-agent-delivery]]。

## 自检清单

- [ ] `AGENTS.md` 是索引而不是全集
- [ ] 每个模块有一份自己的契约文档
- [ ] `LESSONS.md` 每条带 hash/issue 与日期戳
- [ ] 晋升判据是「次数 ∧ 跨日期」
- [ ] 至少有一条规则已经变成测试（证明闭环真的转过）
- [ ] review 清单里写死了三句「不算数」的话
- [ ] 有降级通道：模型/业务变了之后，旧规则能被摘掉

## Related

- [[concepts/agent-environment-engineering]] · [[concepts/agent-constraint-layers]]
- [[concepts/subsystem-doc-four-sections]] — 契约文档的写法样板
- [[references/magpie-agent-engineering]] — 原始实践

## Sources

- [[_raw/_archived/wechat-2026-12-08-magpie-170-versions|原文快照]]
- https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog
