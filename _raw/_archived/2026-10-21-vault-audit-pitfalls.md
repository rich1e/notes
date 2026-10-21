---
title: "审计本 vault 的三个陷阱 — frontmatter 窗口、taxonomy 缺口、memory 歧义"
category: skills
tags:
  - vault-health
  - debugging
  - markdown
summary: "按字节窗口读 frontmatter 会在长 sources 列表上误报缺字段(我犯过);taxonomy 覆盖不全,大量在用 tag 非规范;`memory` 的规范义是 ARC 内存管理,不是认知记忆。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "obsidian-wiki"
base_confidence: 0.8
lifecycle: draft
lifecycle_changed: 2026-10-21
provenance:
  extracted: 0.7
  inferred: 0.3
sources:
  - "obsidian-wiki session (2026-10-21)"
---

# 审计本 vault 的三个陷阱

三条都在本次会话中实际造成过错误结论,或即将造成。

## 1 · 按字节窗口读 frontmatter 会误报缺字段

**Problem:** 用固定字节数(如 `read_text()[:1200]`)截取 frontmatter 来检查字段是否存在,
在本 vault 会**系统性误报**。实测:一轮扫描报「6 页缺 `base_confidence`/`lifecycle`」,
其中 `entities/throttlestop.md` 被列为最严重的一个(两个字段都缺)。

**Root cause:** 那个页面其实**完全合规** —— `base_confidence: 0.8` 在第 30 行,
`lifecycle: reviewed` 在第 31 行。但它的 `sources:` 有 7 条长 URL(第 20–27 行),
把字段推到了 1200 字节窗口之外。

**Fix:** 用 frontmatter 的结束分隔符定界,不要用字节数:

```python
import re
def fm(p):
    t = p.read_text(encoding="utf-8", errors="replace")
    m = re.match(r'^---\n(.*?)\n---', t, re.S)   # ← 按分隔符,不用字节窗口
    return m.group(1) if m else ''
```

同样的坑对 `summary` / `tier` / `provenance` 全部成立 —— 任何**位置靠后**的字段都可能被截掉。
长 `sources:` 列表是本 vault 的常态(`entities/throttlestop.md`、`entities/kevin-glynn` 等)。

**Confirmed by:** 同一次扫描,改用 `re.match(r'^---\n(.*?)\n---', ...)` 后
误报从 6 页降到 5 页,`throttlestop.md` 从缺两个字段变成**合规**。

**Notes:** 连带教训 —— 报告一个「缺陷」之前,先确认检测逻辑本身没坏。
这与 [[skills/obsidian-wiki-memory-surface-gotchas]] 里 doctor 的 drift 误报是同一类:
**指标口径错了,而数字看起来很精确。**

---

## 2 · taxonomy 覆盖不全,大量在用 tag 非规范

**Behavior:** `_meta/taxonomy.md` 不含 vault 里实际在用的许多 tag。

实测非规范 tag(源页正在用):

| 出现的页面 | 用的 tag |
|---|---|
| `skills/wiki-token-threshold-mechanics` | `obsidian-wiki` · `wiki-status` · `vault-maintenance` |
| `concepts/safe-destroy-by-default` | `cli-design` · `safety` |
| `concepts/git-worktree-pool-pattern` | `worktree` |
| `concepts/cpu-undervolting` | `undervolting` · `fivr` · `msr` · `intel` · `throttlestop` · `降压` · `散热` |
| `concepts/throttlestop-fivr-undervolting` | `throttlestop` · `fivr` · `msr-0x150` · `undervolt` · `intel` · `降压` |

而 2026-10-20 那轮 `LINT_CONSOLIDATE tag_alias_normalized=140` 的归一**没扫到它们** ——
说明 alias 表覆盖与实际用词之间存在缺口,不是「这些页面忘了改」。

**Explanation:** 两选一,需要 vault owner 拍板:

- **补 taxonomy** —— 把上表的 tag 加成 canonical(它们有明确语义,不是噪声)
- **改页面** —— 收敛到已有 canonical(`cli` / `hardware` / `git` / `ai-agents` 等)

**做法:** 写新页面时**只用 canonical tag**,别学源页。判断某个 tag 是否规范:

```bash
grep -cE "\`$t\`" _meta/taxonomy.md    # 0 = 非规范
```

**Notes:** 别把「非规范」当成「应该删」—— `undervolting` / `fivr` 携带了 taxonomy 里
`hardware` 完全丢失的领域信息(`hardware` 的定义是 "GPU, network, devices",不含 CPU 降压这一族)。

---

## 3 · `memory` 的规范义是 ARC,不是认知记忆

**Behavior:** 写 `tags: [memory]` 时极易理解为「记忆 / 认知」,但在 taxonomy 里
`memory` 是 **ARC(Automatic Reference Counting)**:

> | `memory` | `reference-counting` | Memory management — ARC has its own tag |
> | `arc` | — | ARC (Automatic Reference Counting) — one form of `memory` |

**Root cause:** taxonomy 明确把 `memory` / `arc` 列为「相关但不同的概念,应各有 canonical 行」
(它们在 alias 图里不能循环:`memory → arc`,但 `arc` 不指回 `memory`)。

**做法:** Swift 内存管理用 `memory` / `arc`;agent 记忆架构页用
`deterministic-agent-memory` 页自己的 tag 或 `ai-agents`。**不要**用 `memory` 指代认知记忆 ——
它在 taxonomy 层已被 ARC 占用。

**Confirmed by:** `grep -E "^\| \`memory\`|\`arc\`" _meta/taxonomy.md` 及 alias 循环规则段落。

---

## Related

- [[skills/obsidian-wiki-memory-surface-gotchas]] — 同一层的另一个误报(doctor drift 口径错)
- [[skills/wiki-lint]] — tag 归一由它执行,其 alias 表的覆盖面就是本条的根源
- [[concepts/obsidian-wiki-vault-structure]] — `_meta/` 在结构中的位置