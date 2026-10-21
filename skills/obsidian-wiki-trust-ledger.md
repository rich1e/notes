---
title: "obsidian-wiki 信任账本 — 它是漂移基线，不是晋级闸门"
category: skills
tags:
  - vault-health
  - cli
  - debugging
sources:
  - "_raw/_archived/2026-10-21-obsidian-wiki-trust-ledger-semantics.md"
  - "obsidian_wiki/trust.py (build_trust_ledger L281-347, check_trust_ledger L588-620)"
  - "obsidian_wiki/cli.py (trust-record L3073-3160)"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "trust-record 记录逐页 reviewed_confidence + material_fingerprint 基线,只用于事后漂移检测,不控制任何晋级;--all 在本 vault 会扫全库约 1400 页并把未复审页面标为已审阅。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.82
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
relationships:
  - target: "[[skills/obsidian-wiki-memory-surface-gotchas]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-21-obsidian-wiki-trust-ledger-semantics|2026-10-21-obsidian-wiki-trust-ledger-semantics]]"
---

# obsidian-wiki 信任账本

> 信任层消费 `lifecycle` 与 `base_confidence`，但它**不控制晋级**。混淆这两件事会导致用错初始化方式，而且错得很安静。

## 它做什么：漂移基线

`trust.py:281-347` 的 `build_trust_ledger()` 逐页记录：

```python
{
  "reviewed_confidence": <人工批准的置信度>,
  "material_fingerprint": page_fingerprint(...),   # 材质内容指纹
  "reviewed_at": <ISO 时间戳>,
  "lifecycle": metadata["lifecycle"],               # 供 ILLEGAL_TRANSITIONS 检查
}
```

`check_trust_ledger()` 随后拿当前页状态与基线比对：

| 分类 | 含义 |
|---|---|
| `reviewed` | 已在账本中 |
| `unreviewed` | **不在**账本中 |
| `not_applicable` | 页无 `base_confidence` |
| `stale` | 审阅后材质被改动（fingerprint 不符） |
| `score_mismatches` | 审阅后 `base_confidence` 被改 |

**用途是「哪些页在人工签字后被改过」，不是「哪些页够格晋级」。**

## 晋级是另一套机制

`consolidate` 规则的 `created >30d AND base_confidence >0.7` 是 LINT_CONSOLIDATE 里的一条硬编码，与信任层**完全无关**。本 vault 有 168 页因 `conf<0.7` 被该规则永久跳过 —— 建不建账本都一样。

**两个同名不同源的"生命周期"系统：**

| | 消费方 | 作用 |
|---|---|---|
| 晋级 | wiki-lint consolidate 规则 | conf>0.7 才自动提升 |
| 账本 | trust.py | 事后漂移检测 |
| 自愈 | `context_pack.py` / `memory.py` | 会话启动时注入上下文 |

## `--all` 在本 vault 是错的用法

三个叠加原因：

**① 语义反了。** 未被记入账本的页才标 `unreviewed`。跑 `--all` 是把当前值**记为已审阅** —— 包括那 168 页的 0.4~0.69。它不会暴露它们，只会**盖章确认你并不信任的数值**。`--approved` 的 help 原文是 "confirm a human approved every confidence value being recorded"。

**② 范围是全库不是分类页。** `iter_trust_pages()` 扫全 vault，只跳过 `TRUST_SKIP_DIRS`；无 `.okignore` 时 `--all` 会覆盖**约 1400 页**，包含 787 页 `buckets/` 每日笔记 —— 把原始日记批量盖成「人工已审阅的知识」。

**③ 无中性初始化路径。** `--approved` 是 argparse 必填项，不存在「记录基线但不宣称审批」的写法。

**做法：** 账本缺失**不会坏任何东西**（`doctor` 不检查它）。是否建立基线是纯可选项。真要建，用 `--page` 逐页记录你实际复审过的页面，并先写 `.okignore` 排除 `buckets/` 等目录。

## 字段要求与合法状态转移

`schema.required_trust_fields = ["base_confidence", "lifecycle", "updated"]`。三者齐全进 `reviewed`；缺 `base_confidence` 进 `not_applicable`。

`ILLEGAL_TRANSITIONS`（`trust.py:40-43`）禁止：

- `reviewed` / `verified` / `disputed` → `draft`（回落）
- `archived` → 任何值（终态）

即 **只有 ingest 能写 `draft`，其它状态不能回落到 `draft`**。

刻意**未**禁止：`draft → verified`。理由是账本快照是稀疏的，两次审阅之间完全可能合法地经过 `reviewed`，把这对标成非法会误报。

## 本 vault 实测

517 个分类页中 508 有 `base_confidence`（进 `reviewed`）、9 缺（进 `not_applicable`）。缺字段的 5 页全部是**机器生成的报告页与 `_meta/` 框架文件** —— 对它们 `not_applicable` 是**正确分类**，因为它们不是需要被信任的主张，而是动作日志。**不应为它们补字段。**

## Related

- [[skills/obsidian-wiki-memory-surface-gotchas]] — 同一维护层的另一类陷阱
- [[skills/vault-audit-pitfalls]] — 审计本 vault 时的测量误差
- [[skills/wiki-lint]] — consolidate 规则的执行者
- [[concepts/obsidian-wiki-vault-structure]] — `_meta/` 的职责

## Sources

- [[_raw/_archived/2026-10-21-obsidian-wiki-trust-ledger-semantics|obsidian-wiki-trust-ledger-semantics]]（本会话捕获）
- `trust.py` L281-347 / L588-620 · `cli.py` L3073-3160