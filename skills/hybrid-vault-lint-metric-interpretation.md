---
title: "混合 vault 的 lint 指标解读 — 框架扫全库,wiki 层只占三分之一"
category: skills
tags:
  - vault-health
  - cli
  - debugging
sources:
  - "_raw/_archived/2026-10-22-hybrid-vault-lint-metric-interpretation.md"
  - obsidian_wiki/lint.py (_WIKILINK_RE L60, 链接抽取 L255)
created: 2026-10-22T10:05:00Z
updated: 2026-10-22T03:15:00Z
summary: "本 vault 是混合结构:552 页 wiki 层(有 category:)+ 900 页个人层(buckets/Chronicle/Clippings)。框架 lint/graph 扫全库,所以 missing_frontmatter 901、trust_metadata_errors 359 几乎全是个人层噪音。wiki 层 39 条断链里 17 条以上是代码块里的 bash 双括号测试被 wikilink 正则误判,真断链约 6 条。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-22"
base_confidence: 0.88
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
relationships:
  - target: "[[skills/vault-audit-pitfalls]]"
    type: related_to
  - target: "[[entities/obsidian-wiki-framework]]"
    type: related_to
  - target: "[[concepts/obsidian-wiki-vault-structure]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-22-hybrid-vault-lint-metric-interpretation|2026-10-22-hybrid-vault-lint-metric-interpretation]]"
---

# 混合 vault 的 lint 指标解读

> 本 vault 不是纯 wiki —— 它同时是一个个人 Obsidian 库。框架不知道这件事,
> 于是按"全库都是知识页"来扫,产出的一大批指标其实是**个人层的噪音**。

## 1 · 页面集分两层,判据是 `category:` frontmatter

**症状:** `obsidian-wiki lint` 报 `pages: 1459`、`missing_frontmatter: 901`、
`confidence_missing_fields: 905`、`trust_metadata_errors: 359` —— 看着像"库烂了",
实际不是。

**根因:** 框架的页面发现逻辑(`obsidian_wiki/vault.py:iter_md`)只跳过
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
| **`broken_links`** | **163** | **39** | 多数是代码块假阳性,见 §5 |
| `orphan_pages` | 7 | 0 | 全是 `AGENTS.md`/`CLAUDE.md`/`_meta/*`,不该被链接 |
| `duplicate_titles` | 2 | 0 | 全在个人层(`Clash.md` ×2、`Git-flow.md` ×2) |
| `duplicate_stems` | 7 | 4 | 4 个在 wiki 层(不同项目下的同名 `architecture-overview` 等) |
| `typed_relationship_issues` | 1 | 1 | `concepts/emotion-wave-visualization.md` 用了非法关系类型 `used_by` |

**做法:** 读 lint 报告时**先分层再下结论**。最快的一刀:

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

**已确认:** 逐条过滤 `broken_links` 后剩 39 条在 wiki 层、124 条在个人层;
个人层 top 是 `Chronicle/2024/深入浅出 Greasemonkey.md`(32 条)与 `log.md`(21 条)。

## 2 · `stats.total_pages` 三个口径一个都不匹配

**症状:** `.manifest.json` 的 `stats.total_pages` 记 534。

**根因:** 三个数各指不同的东西:

| 口径 | 数值 | 谁在用 |
|---|---|---|
| `stats.total_pages` | 534 | manifest 自述(已过时) |
| wiki 层实际 | 552 | 知识层的真实规模 |
| 框架扫描 | 1459 | `lint` / `graph-analyse` 的 `pages` |

`stats.total_sources_ingested` 记 109,而 `sources` 实际有 **119** 个键 —— 同样漂移。

**做法:** **`stats` 是派生态,不是事实来源。** 要真相就读
`len(manifest['sources'])` 和实际扫出来的页面数。`last_updated` 字段同样会滞后:
本 vault 最后一次摄入发生在 2026-10-21 11:02,但 `last_updated` 停在 04:25。

**已确认:** `len(m['sources'])` = 119 vs `m['stats']['total_sources_ingested']` = 109;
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

**做法:** 报告孤儿数时**分三层**:真内容孤儿 / 框架文件 / 机器生成报告。
只有第一类值得行动。

## 4 · 「stale core」的定义对剪藏批次噪声很大

按 skill 定义:≥5 条入链 **且** ≥90 天未更新。本 vault 命中 31 个。

**根因:** 其中大半是 2026-07-07 ~ 07-09 那批 Clippings 摄入的产物 ——
入链密度够了(10–23 条),但内容还停在原始剪藏层面,所以 `updated` 一直停在 7 月。
**这类页"stale"不是因为被遗忘,而是因为从来没被真正写过第二版。**

**做法:** 报告 stale 列表时区分两种 stale:
**被遗忘的**(入链多、内容成熟、只是久未更新)与**从未写透的**(剪藏直转,`updated` ≈ `created`)。
后者要的不是"刷新",是"重写"。可用 `created` 与 `updated` 相差 <1 天来识别。

**注:** 这也是[[skills/vault-audit-pitfalls]]那类审计陷阱的同一根因 ——
**指标必须先对齐到正确的页面集与正确的字段语义,数字才有意义。**

**已确认:** 31 个 stale core 中,`concepts/prompt-caching.md`(created/updated 均 2026-06-29)、
`entities/ique-dsi.md`(07-01)、`concepts/animation-easing-functions.md`(07-07)均为
`created == updated`,即直转未改写。

## 5 · lint 的断链报告里,近半是代码块里的 bash 双括号测试

**症状:** wiki 层报 38 条断链,逐条看会发现大半根本不是链接 —— 是 shell 代码片段。

**根因:** `lint.py:255` 的链接抽取直接对**原始页面文本**跑 wikilink 正则,**不剥离代码块**:

```python
_WIKILINK_RE = re.compile(r"\[\[([^\]|#]+?)(?:[|#][^\]]*?)?\]\]")
# lint.py:255
for raw in _WIKILINK_RE.findall(text):
```

于是 bash 的**双括号条件测试**(两个左方括号紧邻、两个右方括号紧邻),以及同样写法的 zsh / JS 片段,全部被当成 wikilink 解析。

**实测(2026-10-22,wiki 层 38 条):**

| 类别 | 条数 | 例子 |
|---|---|---|
| 代码块假阳性 | **17**(明确)+ 若干边缘 | bash 双括号测试 `-z "${isterm}"` → target 是 `-z-"${isterm}"` |
| 真断链 | **约 6** | `sdautolayout-package`、`roadmap`、`homebrew-weekly-20260831`、`claude-code-agent-teams-known-issues` |

被误判的页面:`concepts/inshellisense-reload-compat`、`concepts/zsh-shell-config-patterns`、`references/chezmoi-bitwarden-keychain`、`skills/safe-rm-wrapper-design`、`skills/zellij-terminal-multiplexer`、`synthesis/consolidation-2026-07-30`。

**做法:**

- **写进 wiki 的 shell 片段用 POSIX 单括号 `[ ]`** —— bash 同样支持,且不触发 wikilink 正则。本 vault 的 [[skills/obsidian-wiki-daily-cron-macos]] 就为此把脚本里的双括号写法写成了 POSIX 单括号形式,并加了一条说明。
- 判"这条 finding 是不是真断链":看 target 长得像不像**页面名**。真断链的 target 是词组(roadmap、sdautolayout-package);假阳性的 target 含 `$`、引号,或以 `-` 开头的一堆 flag。
- 修的时候**不要**去改代码块里的双括号写法 —— 那是改文档内容去迁就检查器。要么按上面换表达形式,要么忽略该 finding。

> [!warning] 连锁效应
> 我自己新写的页面也踩了同一个坑:lint 报出 `skills/obsidian-wiki-daily-cron-macos.md → -f-"$manifest"`。**任何人在 wiki 里贴 bash 双括号,都会凭空多一条断链。** 这也是本 vault 的"代码块假阳性"必须单独计数、不能与真断链混在一起的原因。

**已确认:** 逐条把 38 条 target 打印出来分类,17 条明确是 shell 语法;其余 22 条里仍有一批是代码片段(`-o-login`、`^`、`$`、`zsh-autosuggestions.zsh"`、`'first',-1`、`immer',-never`),真断链约 6 条,且全部落在机器生成的 `synthesis/consolidation-*` 报告页(按约定不改)与一条 `sdautolayout-package`(早前已单独报告)。

## Related

- [[skills/manifest-delta-accounting-traps]] — 指标解读的另一半:先搞清字段契约
- [[skills/vault-audit-pitfalls]] — 同一根因的前三个实例(frontmatter 窗口 / taxonomy / memory 歧义)
- [[skills/obsidian-wiki-trust-ledger]] — 信任层的字段要求,以及 `--all` 扫全库的后果
- [[skills/obsidian-wiki-memory-surface-gotchas]] — doctor drift 的同类误报
- [[entities/obsidian-wiki-framework]] — 框架本体
- [[concepts/obsidian-wiki-vault-structure]] — 标准的纯 wiki 结构(本 vault 是它的超集)

## Sources

- [[_raw/_archived/2026-10-22-hybrid-vault-lint-metric-interpretation|2026-10-22-hybrid-vault-lint-metric-interpretation]]（本会话捕获）
