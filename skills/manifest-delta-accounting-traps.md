---
title: "manifest 增量核算的三个陷阱 — 哈希前缀、提升后键漂移、目录当源"
category: skills
tags:
  - vault-health
  - cli
  - debugging
sources:
  - "_raw/_archived/2026-10-22-manifest-delta-accounting-traps.md"
created: 2026-10-22T10:05:00Z
updated: 2026-11-09T08:19:33Z
summary: "手算 .manifest.json 增量时三个必踩的坑:content_hash 存裸 hex 而非 sha256: 前缀;_raw/ 提升到 _raw/_archived/ 后键不更新导致假 missing;给 cache-check 传目录会被当作单个源。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-22"
base_confidence: 0.65
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
relationships:
  - target: "[[skills/vault-audit-pitfalls]]"
    type: related_to
  - target: "[[entities/obsidian-wiki-framework]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-22-manifest-delta-accounting-traps|2026-10-22-manifest-delta-accounting-traps]]"
---

# manifest 增量核算的三个陷阱

> 审计本 vault 的 `.manifest.json` 时,手写脚本算 delta 连续踩了三次。框架自身的
> `obsidian-wiki cache-check` 三次都是对的 —— 坑全在"绕过框架自己实现一遍"的路径上。

## 1 · `content_hash` 存的是裸 hex,不是 `sha256:` 前缀

**症状:** 手写脚本用 `hashlib.sha256(...).hexdigest()` 算出 `sha256:<hex>` 形式,
和 manifest 里的 `content_hash` 一比,30 个源全部报 modified。

**根因:** `.manifest.json` 里的 `content_hash` 是**裸 hex**(64 位十六进制,无前缀)。
框架自己比较时会先归一化:

```python
# obsidian_wiki/cache.py:221
def _strip_algo(existing: str | None) -> str:
    """Drop an optional ``algo:`` prefix so ``sha256:<hex>`` == ``<hex>``."""
```

`cache.py:469` 的比较走 `_strip_algo(entry.get("content_hash")) != current_hash`。
写入侧 `_format_hash()`(cache.py:226)会**沿用既有格式**,所以同一份 manifest 里
`sha256:` 前缀和裸 hex 都可能并存。

**做法:** 自己算 delta 时必须先归一化:

```python
def strip_algo(s):
    return s.split(':', 1)[1] if s and ':' in s and len(s.split(':', 1)[0]) < 12 else s

if sha256_file(p) == strip_algo(entry.get('content_hash')):   # ✅
```

判"内容是否变过"优先用 `obsidian-wiki cache-check`,不要自己重算哈希。
自己写脚本时,先去看 `cache.py` 的比较函数到底怎么比。

**已确认:** 修正比较方式后,`modified` 从 30 → **0**,与 `cache-check` 的
`"modified": []` 一致。同一次审计里另外 19 个 Clippings 文件的 mtime 与 manifest
记录的 `modified_at` **完全相同**、git 里也只有一次提交 —— 从未被人改过。

## 2 · `_raw/X` 提升到 `_raw/_archived/X` 后,manifest 键不跟着改

**症状:** `cache-check` 报 12 个源 missing,但文件明明在 `_raw/_archived/` 里躺着。

**根因:** 草稿被提升成正式页时,原始草稿会归档到 `_raw/_archived/`。
**manifest 的键却仍指向提升前的 `_raw/X`**,于是查盘时找不到 → 判为 missing。
实际是**假 missing**:内容一页没丢。

2026-10 审计时,本 vault 有 12 条陈旧键(全部是 2026-09 之前的旧批次)。**这些键已于 2026-10 修复,截至 2026-11-09 剩余 0 条**;下表保留为当时的现场记录:

```
_raw/agent-operating-system.txt          → _raw/_archived/agent-operating-system.md
_raw/trek.txt                             → _raw/_archived/trek.md
_raw/zustand.txt                          → _raw/_archived/zustand.md
_raw/github-bmad-code-org-bmad-method.txt
_raw/github-code-yeongyu-oh-my-openagent.txt
_raw/2026-09-02-nstextattachment-bounds-overflow.md
_raw/2026-09-02-swiftui-editor-scrollview-vs-attachment.md
_raw/2026-09-02-uikit-nstextattachment-imagebounds-api-gap.md
_raw/2026-09-06-ios-bundle-id-case-sensitivity.md
_raw/2026-09-06-ios26-xcode26-required.md
_raw/2026-09-06-xcode-multiple-installation.md
```

**新约定本身是对的** —— 2026-10-20 之后的批次(`_raw/_archived/2026-10-21-*.md` ×10)
键名全部正确。**这 12 条是旧批次的遗留漂移,不是机制缺陷。**

**做法:** 判 missing 时,若 manifest 键落在 `_raw/` 且文件不在,
**先查 `_raw/_archived/<同名>`** 再下"已删除"的结论。修复方式是改键,不是删条目。

**注:** 2026-10 审计时另有 **22 个 `_raw/_archived/` 文件压根没有 manifest 条目**(截至 2026-11-09 仍剩 **15 个**) —— 已提升成页
但从未记账。两类漂移方向相反(键没改 / 键没建),都指向同一件事:**归档这一步
没有把 manifest 一起更新**。根治点应在提升流程里,而非事后补账。

**已确认:** 逐个 `ls _raw/_archived/<name>` 核对,12/12 命中。

## 3 · 给 `cache-check` 传目录,它会把目录当**一个**源

**症状:** `obsidian-wiki cache-check . Clippings _raw ~/Downloads` 返回
`"new": ["...Clippings", "..._raw", "~/Downloads"]` —— 三个目录各自被当成一个新源,
而不是展开成目录下的文件。

**根因:** `cache-check` 的签名是 `cache-check vault sources...`,每个
`sources` 参数按**单个文件**处理;manifest 里记的是文件级键,目录本身没有对应条目,
于是每个目录都算"新"。

**做法:** 要做目录级增量,得自己枚举文件后逐个传入。注意
**文件名含空格**时不能用 shell 裸展开(`$FILES` 会被拆词),要用 Python 的
`subprocess` 传 argv 列表,或走框架的 Python API。

**已确认:** 改用逐文件枚举后,`new` 从 3(目录)变成真实文件级结果。

## 共同点

三条都是「**框架的契约与直觉不一致**」,而不是框架算错了:

| 你的直觉 | 实际契约 |
|---|---|
| `content_hash` 带 `sha256:` 前缀 | 裸 hex,比较时归一化 |
| 源被移走 = 丢了 | 可能只是归档到了 `_raw/_archived/` |
| `cache-check <dir>` = 查目录 | 按单文件处理 |

**做法:能用框架 CLI 就用框架 CLI。** 手写复现只是为了做交叉验证,代价是踩三次坑。

## Related

- [[skills/vault-audit-pitfalls]] — 同类"读错字段导致精确的错误数字"
- [[skills/hybrid-vault-lint-metric-interpretation]] — 指标解读的另一半:先把页面集分层
- [[skills/obsidian-wiki-memory-surface-gotchas]] — doctor drift 的同类误报
- [[skills/obsidian-wiki-trust-ledger]] — 信任层与 manifest 是两套独立记账
- [[entities/obsidian-wiki-framework]] — 框架本体
- [[concepts/obsidian-wiki-vault-structure]] — `_raw/` 在结构中的位置

## Sources

- [[_raw/_archived/2026-10-22-manifest-delta-accounting-traps|2026-10-22-manifest-delta-accounting-traps]]（本会话捕获）
