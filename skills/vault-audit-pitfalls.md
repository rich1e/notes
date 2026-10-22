---
title: "审计本 vault 的三个陷阱 — frontmatter 窗口、taxonomy 缺口、memory 歧义"
category: skills
tags:
  - vault-health
  - debugging
  - markdown
sources:
  - "_raw/_archived/2026-10-21-vault-audit-pitfalls.md"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "按字节窗口读 frontmatter 会在长 sources 列表上误报缺字段(实际犯过);taxonomy 覆盖不全,大量在用 tag 非规范;`memory` 的规范义是 ARC 内存管理,不是认知记忆。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.82
provenance:
  extracted: 0.72
  inferred: 0.26
  ambiguous: 0.02
relationships:
  - target: "[[skills/obsidian-wiki-memory-surface-gotchas]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-21-vault-audit-pitfalls|2026-10-21-vault-audit-pitfalls]]"
---

# 审计本 vault 的三个陷阱

> 三条都在实际审计中造成过错误结论。前两条会让审计脚本产出**看起来很精确的错误数字**。

## 1 · 按字节窗口读 frontmatter 会误报缺字段

**症状：** 用固定字节数（如 `read_text()[:1200]`）截取 frontmatter 检查字段是否存在，会**系统性误报**。实测一轮扫描报「6 页缺 `base_confidence`/`lifecycle`」，其中 `entities/throttlestop.md` 被列为最严重的一个（两个字段都缺）。

**真相：** 那个页面**完全合规** —— `base_confidence: 0.8` 在第 30 行、`lifecycle: reviewed` 在第 31 行。但它的 `sources:` 有 7 条长 URL（第 20–27 行），把字段推到了 1200 字节窗口之外。

**做法：** 用 frontmatter 的结束分隔符定界，不要用字节数：

```python
import re
def fm(p):
    t = p.read_text(encoding="utf-8", errors="replace")
    m = re.match(r'^---\n(.*?)\n---', t, re.S)   # ← 按分隔符
    return m.group(1) if m else ''
```

同样的坑对 `summary` / `tier` / `provenance` 全部成立 —— 任何**位置靠后**的字段都可能被截掉。长 `sources:` 列表在本 vault 是常态。

**验证：** 改法后误报从 6 页降到 5 页，`throttlestop.md` 从「缺两个字段」变成合规。

> **连带教训** —— 报告「缺陷」之前先确认检测逻辑本身没坏。这与 [[skills/obsidian-wiki-memory-surface-gotchas]] 里 doctor 的 drift 误报同类：**指标口径错了，而数字看起来很精确。**

## 2 · taxonomy 覆盖不全，大量在用 tag 非规范

`_meta/taxonomy.md` 不含 vault 里实际在用的许多 tag：

| 出现的页面 | 用的 tag |
|---|---|
| `skills/wiki-token-threshold-mechanics` | `obsidian-wiki` · `wiki-status` · `vault-maintenance` |
| `concepts/safe-destroy-by-default` | `cli-design` · `safety` |
| `concepts/git-worktree-pool-pattern` | `worktree` |
| `concepts/cpu-undervolting` | `undervolting` · `fivr` · `msr` · `intel` · `throttlestop` |
| `concepts/throttlestop-fivr-undervolting` | `throttlestop` · `fivr` · `msr-0x150` · `undervolt` |

而 2026-10-20 那轮 `tag_alias_normalized=140` 的归一**没扫到它们** —— 说明 alias 表覆盖与实际用词之间存在缺口，不是「这些页面忘了改」。

**二选一，需要 vault owner 拍板：**

- **补 taxonomy** —— 把上表的 tag 加成 canonical（它们有明确语义，不是噪声）
- **改页面** —— 收敛到已有 canonical（`cli` / `hardware` / `git` / `ai-agents` 等）

**写新页面时只用 canonical tag，别学源页。** 判断某个 tag 是否规范：

```bash
grep -cE "\`$t\`" _meta/taxonomy.md    # 0 = 非规范
```

> 别把「非规范」当成「应该删」—— `undervolting` / `fivr` 携带了 taxonomy 里 `hardware` 完全丢失的领域信息（`hardware` 的定义是 "GPU, network, devices"，不含 CPU 降压这一族）。

## 3 · `memory` 的规范义是 ARC，不是认知记忆

写 `tags: [memory]` 时极易理解为「记忆 / 认知」，但 taxonomy 里 `memory` 指 **ARC（Automatic Reference Counting）**：

> | `memory` | `reference-counting` | Memory management — ARC has its own tag |
> | `arc` | — | ARC (Automatic Reference Counting) — one form of `memory` |

**做法：** Swift 内存管理用 `memory` / `arc`；agent 记忆架构页用 `ai-agents` 或该页自己的 tag。**不要**用 `memory` 指代认知记忆 —— 它在 taxonomy 层已被 ARC 占用。

## 推论

三条的共同点：**在这个 vault 里，「看起来对」是最不可靠的验证**。

- 字段检查看着精确，被字节窗口骗了
- tag 看着合理，不在 taxonomy 里
- `memory` 看着显然，语义是别的

可操作的防御：**任何审计结论都要有一个能证伪的交叉检查**（换一种方法再算一次、检查原始文件、对照 taxonomy 原文）。只有一种算法得出的数字不该直接写进报告 ^[inferred]。

## Related

- [[skills/obsidian-wiki-memory-surface-gotchas]] — doctor drift 的同类误报
- [[skills/obsidian-wiki-trust-ledger]] — 信任层的字段要求
- [[skills/manifest-delta-accounting-traps]] — 同源问题的另外三个实例:哈希前缀 / 归档键漂移 / 目录当源
- [[skills/hybrid-vault-lint-metric-interpretation]] — 同一根因:指标必须先对齐到正确的页面集
- [[skills/wiki-lint]] — tag 归一由它执行
- [[concepts/obsidian-wiki-vault-structure]] — `_meta/` 在结构中的位置

## Sources

- [[_raw/_archived/2026-10-21-vault-audit-pitfalls|vault-audit-pitfalls]]（本会话捕获）