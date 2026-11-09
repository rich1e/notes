---
title: "wiki-status token 阈值机制 — 为何常是假警报"
category: skills
tags:
  - obsidian-wiki
  - token-optimization
  - wiki-status
  - vault-maintenance
  - operations
sources:
  - wiki-status SKILL.md (Step 3b token footprint)
  - wiki-query SKILL.md (tiered retrieval, line 108/180)
  - 本 session 实测 (2026-08-04, KG 273 pages)
created: 2026-08-04T13:00:00Z
updated: 2026-11-09T07:47:40Z
summary: wiki-status 报的 token footprint 是"全量入 context"的最坏情况(全 vault 字节÷4),没有常规操作会全量加载;但它随 vault 线性增长,2026-11 已达 ~793K / 567 页,默认阈值 100K 早已被远超。真实单次 query 由索引扫描 + top3 页面构成,当前瓶颈是 index.md 本身(172KB ≈ 43K token)。调阈值治标,控 index 与 summary 长度治本。
tier: supporting
lifecycle: verified
lifecycle_changed: "2026-08-04"
base_confidence: 0.88
provenance:
  extracted: 0.7
  inferred: 0.28
  ambiguous: 0.02
relationships:
  - target: "[[skills/claude-code-token-optimization]]"
    type: related_to
  - target: "[[concepts/obsidian-wiki-vault-structure]]"
    type: related_to
---

# wiki-status token 阈值机制

> `⚠️ Full wiki exceeds 100K tokens` 这个告警在成熟 vault 上**常是假警报**。它衡量的是一个**永不发生**的最坏情况。

## 这个数字到底衡量什么

`wiki-status` 的 token footprint(SKILL Step 3b):把 **vault 所有页的字节数 ÷ 4**(4 chars/token 启发式)相加,拿这个**全量总和**去比 `WIKI_TOKEN_WARN_THRESHOLD`(默认 100000)。

它回答的问题是:「假如把整个 vault 一次性塞进 context,要多少 token?」—— 但**没有任何常规操作会这么做**。

## 真实成本 vs 全量指标(2026-11-09 实测,567 页 / 3.17 MB)

| 操作 | 真实 token | 说明 |
|---|---|---|
| **index-only pass**(query 起手) | **~43K**(整读 index.md)/ 实际按 frontmatter 扫描时更低 | `index.md` 已达 172 KB |
| **典型 query**(索引 + 展开 3 页) | **~45–50K** | 分层检索的实际负载 |
| 全量加载(**阈值比的就是这个**) | **~793K** | 永不发生,但线性增长 |

> 历史对照:2026-08-04 同一指标是 273 页 / 227K。三个月后页数翻倍、全量涨到 3.5 倍——**这个数不是常数,它跟着 ingest 一路涨**。

wiki-query 是**分层检索**(wiki-query SKILL 第 108/180 行):
1. 先扫 frontmatter 索引 → 打分排序
2. **只 Read 前 3 页全文**
3. **`skip peripheral pages unless they are the only match`** —— peripheral 默认被跳过

所以进 context 的是「索引 + 少数几页」。2026-08 时这套分层还留了 5 倍余量;到 567 页时,**光把 index.md 整读一遍就吃掉默认 100K 阈值的 43%**——余量已经很小,继续增长会先撞上 index 这个天花板,而不是全量总和。

## 三个关键结论

### 1. 超阈值的成因
- 页数 567(2026-08 时 273)+ 默认阈值 100K 对成熟 vault 明显偏低——全量 793K 是阈值的 **7.9 倍**。
- 但这 7.9 倍里绝大部分是**永不加载**的长尾;真正天天进 context 的是 `index.md` 本身。
- 大多数 supporting 页 in≥5,是「连接密集的健康页」,**不是冗余**。

### 2. 为何"降 tier 减 token"无效
**降 tier 不删字节。** `tier:` 只是 frontmatter 一行值,改它不改文件大小。降 peripheral 的**唯一**作用是让 query 更早跳过该页 —— 但 query 本来就只读 top 3、本来就跳 peripheral。为一个不存在的瓶颈做大规模 frontmatter 改动 = 伪优化。

> 另一障碍:框架硬规则「demote:in≤1 **AND** 90d+ stale」。对 <90 天的年轻 vault,**0 个合规 demote 候选**——降 tier 这条路连入口都没有。

### 3. 阈值调整取决于什么
取决于**最大的单次加载操作**(≈ index-only 成本 × 安全系数),**不是** vault 全量总和。

| 量 | 与 vault 规模的关系 |
|---|---|
| 全量总和(告警比的数) | **强正相关**(线性,随 ingest 一直涨) |
| 真实 query 成本 | **几乎无关**(永远只读 top 3) |
| index-only pass | 弱正相关(273 页才 14.4K,涨到 2000 页也才 ~100K) |

**现状(2026-11-09 复核)**:本 vault **并未设置** `WIKI_TOKEN_WARN_THRESHOLD`,走默认 100000。此前本页写「已设 250000」与磁盘不符,已更正。要静音,在 `~/.obsidian-wiki/config` 显式加 `WIKI_TOKEN_WARN_THRESHOLD=250000`;设 `0` 完全关闭。

**但更该优先做的是压 `index.md`**:它是唯一被高频加载的大文件(172 KB ≈ 43K token),而全量 793K 里的长尾根本不会被读。压缩索引条目长度的收益,远大于调阈值。

## 何时才是真问题(不是假警报)

- **`index.md` 单文件**逼近几十万 token → 索引条目写太长(当前每条含 title + summary + tags,172 KB / 567 页)。**这是本 vault 当前第一个真实瓶颈**,比全量总和更值得盯。
- **单次 query 本身**逼近阈值 → summary 写太长,或单页正文过大。
- 这时才该考虑:精简索引条目与 summary、拆 vault、或对确实过时的长尾走 `wiki-rebuild` 归档。

## 相关

- 通用 token 优化:[[skills/claude-code-token-optimization]]
- vault 结构与 tier 定义:[[concepts/obsidian-wiki-vault-structure]]
- 同属框架运维:[[skills/obsidian-wiki-daily-cron-macos]] — launchd 每日维护定时任务安装
- 同类误报:[[skills/obsidian-wiki-memory-surface-gotchas]] — `doctor` 的 `index drift` 对嵌套页同样永不收敛,判据应看 `changed`
