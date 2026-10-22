---
title: "混合 vault 的 lint 指标解读 — 框架扫全库,wiki 层只占三分之一"
category: skills
tags:
  - markdown
  - cli
  - tools
summary: "本 vault 是混合结构:552 页 wiki 层(有 category:)+ 900 页个人层(buckets/Chronicle/Clippings)。框架 lint/graph 扫全库,所以 missing_frontmatter 901、trust_metadata_errors 359 几乎全是个人层噪音。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: null
base_confidence: 0.9
lifecycle: draft
lifecycle_changed: 2026-10-22
provenance:
  extracted: 0.8
  inferred: 0.2
sources:
  - "obsidian-wiki session (2026-10-22)"
---

# 混合 vault 的 lint 指标解读

本 vault 不是纯 wiki —— 它同时是一个个人 Obsidian 库。框架不知道这件事,
于是按"全库都是知识页"来扫,产出的一大批指标其实是**个人层的噪音**。

## 1 · 页面集分两层,判据是 `category:` frontmatter

**Behavior:** `obsidian-wiki lint` 报 `pages: 1459`、`missing_frontmatter: 901`、
`confidence_missing_fields: 905`、`trust_metadata_errors: 359` —— 看着像"库烂了",
实际不是。

**Explanation:** 框架的页面发现逻辑(`obsidian_wiki/vault.py:iter_md`)只跳过
`_raw` / `_archived` / `_staging` / `_archives` / 隐藏目录,**其余全部 `.md` 都是页面**。
本 vault 的构成:

| 层 | 判据 | 页数 | 所在目录 |
|---|---|---|---|
| **wiki 层** | 有 `category:` frontmatter | **552** | `concepts/ entities/ skills/ references/ synthesis/ journal/ misc/ projects/` |
| **个人层** | 无 frontmatter | **900** | `buckets/` `Chronicle/` `Clippings/` `sources/` `Dashboard/` |

900 个个人页被计入后,`missing_frontmatter` 必然是 900+ 量级。**这三项指标里
个人层占绝对多数**:

| lint 指标 | 总数 | wiki 层实际 | 解读 |
|---|---|---|---|
| `missing_frontmatter` | 901 | ~0 | 全部个人层 |
| `confidence_missing_fields` | 905 | ~0 | 全部个人层 |
| `trust_metadata_errors` | 359 | ~0 | 全部个人层 |
| `missing_summaries` | 903 | ~0 | 全部个人层 |
| **`broken_links`** | **163** | **38** | 真实待修,集中在 wiki 层 |
| `orphan_pages` | 7 | 0 | 全是 `AGENTS.md`/`CLAUDE.md`/`_meta/*`,不该被链接 |
| `duplicate_titles` | 2 | 0 | 全在个人层(`Clash.md` ×2、`Git-flow.md` ×2) |
| `duplicate_stems` | 7 | 4 | 4 个在 wiki 层(不同项目下的同名 `architecture-overview` 等) |
| `typed_relationship_issues` | 1 | 1 | `concepts/emotion-wave-visualization.md` 用了非法关系类型 `used_by` |

**Workaround / Pattern:** 读 lint 报告时**先分层再下结论**。最快的一刀:

```bash
# 按 category: 有无切出 wiki 层
python3 - <<'PY'
import re, pathlib
FM = re.compile(r'^---\n(.*?)\n---', re.S)
root = pathlib.Path('.')
for p in sorted(root.rglob('*.md')):
    rel = p.relative_to(root)
    if any(x.startswith('.') for x in rel.parts): continue
    if rel.as_posix().startswith(('_raw/', '_meta/', '_staging/')): continue
    t = p.read_text(encoding='utf-8', errors='replace')
    m = FM.match(t)
    if not (m and re.search(r'^category:', m.group(1), re.M)):
        print('PERSONAL:', rel.as_posix())
PY
```

再把 lint 的每条 finding 按 `page` 过滤到 wiki 层集合,才是真正要修的清单。

**Confirmed by:** 逐条过滤 `broken_links` 后剩 38 条在 wiki 层、125 条在个人层;
个人层 top 是 `Chronicle/2024/深入浅出 Greasemonkey.md`(32 条)与 `log.md`(21 条)。

## 2 · `stats.total_pages` 三个口径一个都不匹配

**Behavior:** `.manifest.json` 的 `stats.total_pages` 记 534。

**Explanation:** 三个数各指不同的东西:

| 口径 | 数值 | 谁在用 |
|---|---|---|
| `stats.total_pages` | 534 | manifest 自述(已过时) |
| wiki 层实际 | 552 | 知识层的真实规模 |
| 框架扫描 | 1459 | `lint` / `graph-analyse` 的 `pages` |

`stats.total_sources_ingested` 记 109,而 `sources` 实际有 **119** 个键 —— 同样漂移。

**Workaround / Pattern:** **`stats` 是派生态,不是事实来源。** 要真相就读
`len(manifest['sources'])` 和实际扫出来的页面数。`last_updated` 字段同样会滞后:
本 vault 最后一次摄入发生在 2026-10-21 11:02,但 `last_updated` 停在 04:25。

**Confirmed by:** `len(m['sources'])` = 119 vs `m['stats']['total_sources_ingested']` = 109;
`m['last_updated']` = `2026-10-21T04:25:06Z`,而 `log.md` 最后一条 INGEST 是
`2026-10-21T11:02:49Z`。

## 3 · 「孤儿 0」是分层后的结论,不是没查

cross-linker 跑完报 `orphans_remaining=11`,lint 报 `orphan_pages=7`。
**两组里没有一个是真内容孤儿**:

- lint 的 7 个 = `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` / `README.md` /
  `_meta/profile.md` / `_meta/taxonomy.md` / `_meta/todos.md`
- cross-linker 的 11 个 = 上面 3 个 `_meta/*` + 8 个机器生成的
  `synthesis/consolidation-*` 与 `synthesis/cross-link-*` 报告页

**这些页本就不该被链接** —— 前者是框架自己的文件,后者是历史报告快照。
把它们计入"孤儿"是**度量口径的问题,不是缺陷**。

**Workaround / Pattern:** 报告孤儿数时**分三层**:真内容孤儿 / 框架文件 / 机器生成报告。
只有第一类值得行动。

## 4 · 「stale core」的定义对剪藏批次噪声很大

按 skill 定义:≥5 条入链 **且** ≥90 天未更新。本 vault 命中 31 个。

**Explanation:** 其中大半是 2026-07-07 ~ 07-09 那批 Clippings 摄入的产物 ——
入链密度够了(10–23 条),但内容还停在原始剪藏层面,所以 `updated` 一直停在 7 月。
**这类页"stale"不是因为被遗忘,而是因为从来没被真正写过第二版。**

**Workaround / Pattern:** 报告 stale 列表时区分两种 stale:
**被遗忘的**(入链多、内容成熟、只是久未更新)与**从未写透的**(剪藏直转,`updated` ≈ `created`)。
后者要的不是"刷新",是"重写"。可用 `created` 与 `updated` 相差 <1 天来识别。

**Notes:** 这也是"按字节窗口读 frontmatter"那类审计陷阱的同一根因 ——
**指标必须先对齐到正确的页面集与正确的字段语义,数字才有意义。**

**Confirmed by:** 31 个 stale core 中,`concepts/prompt-caching.md`(created/updated 均 2026-06-29)、
`entities/ique-dsi.md`(07-01)、`concepts/animation-easing-functions.md`(07-07)均为
`created == updated`,即直转未改写。
