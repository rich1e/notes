---
title: "obsidian-wiki 信任账本的真实语义 — 它是漂移基线,不是晋级闸门"
category: skills
tags:
  - vault-health
  - cli
summary: "trust-record 记录的是逐页 reviewed_confidence + material_fingerprint 基线,只用于事后检测漂移,不控制任何晋级。--all 在本 vault 会扫全库约 1400 页(含 787 页 buckets 每日笔记)并把它们标为已审阅。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "obsidian-wiki"
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-10-21
provenance:
  extracted: 0.85
  inferred: 0.15
sources:
  - "obsidian-wiki session (2026-10-21)"
---

# obsidian-wiki 信任账本的真实语义

信任层是 `lifecycle` 与 `base_confidence` 的消费方(`trust.py` / `context_pack.py` / `memory.py`),
但它**不控制晋级** —— 这一点极易误解,且误解会导致用错初始化方式。

## 它做什么:漂移基线

`trust.py:281-347` 的 `build_trust_ledger()` 逐页记录:

```python
{
  "reviewed_confidence": <人工批准的置信度>,
  "material_fingerprint": page_fingerprint(...),   # 材质内容指纹
  "reviewed_at": <ISO 时间戳>,
  "lifecycle": metadata["lifecycle"],               # 用于 ILLEGAL_TRANSITIONS 检查
}
```

`check_trust_ledger()` 随后拿当前页状态与该基线比对,报出:

| 分类 | 含义 |
|---|---|
| `reviewed` | 已在账本中 |
| `unreviewed` | **不在**账本中 |
| `not_applicable` | 页无 `base_confidence` |
| `stale` | 审阅后材质被改动(fingerprint 不符) |
| `score_mismatches` | 审阅后 `base_confidence` 被改 |

**用途是「哪些页在人工签字后被改过」,不是「哪些页够格晋级」。**

## 晋级是另一套机制

`consolidate` 规则的 `created >30d AND base_confidence >0.7` 是 LINT_CONSOLIDATE 里的一条硬编码,
与信任层**完全无关**。本 vault 有 168 页因 `conf<0.7` 被该规则永久跳过 —— 建不建账本都一样。

**这两个「生命周期」系统同名不同源,极易混淆:**

| | 消费方 | 作用 |
|---|---|---|
| `lifecycle` + `base_confidence` 的**晋级** | wiki-lint consolidate 规则 | conf>0.7 才自动提升 |
| `lifecycle` + `base_confidence` 的**账本** | trust.py | 事后漂移检测 |

## `--all` 在本 vault 是错的用法

**Behavior:** `--all` 看起来是「初始化账本」的正常做法,但在本 vault 会造成实质误导。

**Explanation:** 三个叠加原因。

1. **语义反了。** 未被记入账本的页才标 `unreviewed`。跑 `--all` 是把当前值**记为已审阅** ——
   包括那 168 页的 0.4~0.69。它不会暴露它们,只会**盖章确认你并不信任的数值**。
   `--approved` 的 help 原文是 "confirm a human approved every confidence value being recorded"。
2. **范围是全库不是分类页。** `iter_trust_pages()` 扫全 vault,只跳过 `TRUST_SKIP_DIRS`;
   无 `.okignore` 时 `--all` 会覆盖 **约 1400 页**,包含 787 页 `buckets/` 每日笔记 ——
   把原始日记批量盖成「人工已审阅的知识」。
3. **无中性初始化路径。** `--approved` 是 argparse 必填项,不存在「记录基线但不宣称审批」的写法。

**做法:** 账本缺失**不会坏任何东西** —— `doctor` 不检查它。是否建立基线是纯可选项。
真要建,用 `--page` 逐页记录你实际复审过的页面,并先写 `.okignore` 排除 `buckets/` 等目录。

## 前置字段要求

`schema.required_trust_fields = ["base_confidence", "lifecycle", "updated"]`。
三者齐全的页进 `reviewed`;缺 `base_confidence` 的进 `not_applicable`。

`ILLEGAL_TRANSITIONS`(`trust.py:40-43`)禁止:
`reviewed/verified/disputed → draft`(回落)、`archived → 任何值`(终态)。
即 **只有 ingest 能写 draft,其它状态不能回落到 draft**。

**Confirmed by:** 读 `trust.py:281-347` / `:381-461` / `:588-620` 与 `cli.py:3073-3160`;
`obsidian-wiki trust-check` 返回 `fail` / `errors:[{"issue":"ledger_missing"}]`;
`--help` 确认 `--approved` 必填且无替代路径。

**Notes:** 本 vault 实测 517 个分类页中 508 有 `base_confidence`(进 reviewed)、9 缺(进 not_applicable),
其中 5 页缺字段全部是机器生成的报告页与 `_meta/` 框架文件 —— 对它们 `not_applicable` 是**正确分类**,
因为它们不是需要被信任的主张,而是动作日志。不应为它们补字段。