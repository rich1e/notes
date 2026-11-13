---
title: "Vault 量化快照与演进时间线（2026-11）"
category: references
tags:
  - vault-health
  - maintenance
  - obsidian-wiki
  - reference
sources:
  - ".manifest.json（129 条 sources / 16 条 research / 9 个 projects）"
  - "log.md（222 条操作流水，2026-06-29 ~ 2026-11-11）"
  - "git log（提交节奏，2025-06-20 起）"
  - "obsidian-wiki lint（588 页 / 6319 链接）"
  - "qmd ls（notes-wiki 585 / notes-papers 92）"
created: 2026-11-11T09:17:23Z
updated: 2026-11-11T09:17:23Z
summary: "2026-11 快照：585 个知识页、3.09 MB、6319 条 wikilink、129 个已摄入源、222 条操作流水；内容生产 56%、维护 36%、查询 8%。含四阶段演进时间线与可直接引用的五条结论。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.9
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
relationships:
  - target: "[[entities/obsidian-wiki-framework]]"
    type: related_to
  - target: "[[concepts/obsidian-wiki-vault-structure]]"
    type: related_to
  - target: "[[skills/obsidian-wiki-memory-surface-gotchas]]"
    type: related_to
---

# Vault 量化快照与演进时间线（2026-11）

> 为「obsidian-wiki 专题文章」准备的量化底稿。所有数字在 2026-11-11T09:17Z 实测，复现命令见文末。
> **口径**：知识页 = `.okignore` 过滤后的 9 类目录（concepts / entities / skills / references / synthesis / journal / projects / misc / sources）。仓库里还有 `buckets/`、`Chronicle/`、`Dashboard/`、`Clippings/` 约 900 个个人页，不计入任何数字。
> **自指说明**：下列数字在写入本页**之前**测得。本页加入后知识页为 586、总体积增加约 6.2 KB——这是快照类页面的固有偏差，引用时说明「截至 2026-11-11T09:17Z」即可。

## 一、量化快照

### 知识规模

| 指标 | 值 |
|---|---|
| 知识页 | **585** |
| ├ concepts | 165 |
| ├ synthesis | 97 |
| ├ skills | 78 |
| ├ entities | 77 |
| ├ projects | 61 |
| ├ references | 56 |
| ├ sources | 24 |
| ├ misc | 23 |
| └ journal | 4 |
| wikilink 总数 | **6319**（lint 口径 588 页） |
| 断链 / 孤儿 / 缺 frontmatter | **0 / 0 / 0** |
| 总字节 | **3,093,947 B（约 3.0 MiB）** |
| 平均 / 中位 / 最大页 | 5,289 B / 5,057 B / 19,683 B |
| git 跟踪的 .md | 1,541（含个人层，**不可用于文章**） |

### 摄入结构

| 指标 | 值 |
|---|---|
| 已登记源 | **129** |
| ├ document / url / github_repo | 30 / 29 / 11 |
| ├ user_draft / video / web | 6 / 3 / 2 |
| └ source_type 缺失（早期条目） | 48 |
| 由源直接产出的页面 | **156** |
| 研究专题（manifest.research） | **16** |
| 项目（manifest.projects） | **9** |
| 跨 vault 导入 | **1** |

源的时间分布：2026-07 **54**、08 **24**、09 **12**、10 **31**、11 **2**（另有 6 条无 `last_ingested`）。

### 操作结构（log.md 的 222 条）

| 类别 | 条数 | 占比 | 主要动词 |
|---|---|---|---|
| 内容生产 | 125 | **56%** | INGEST 50、INGEST_URL 22、WIKI_SYNTHESIZE 14、WIKI_RESEARCH 13、CAPTURE 12 |
| 维护治理 | 79 | **36%** | LINT 17、CROSS_LINK 16、LINT_CONSOLIDATE 14、LINT_FIX 6、TAG_NORMALIZE 6 |
| 查询 | 18 | **8%** | QUERY 13、STATUS / STATUS_INSIGHTS 4 |

月度操作量：2026-06 **4**、07 **73**、08 **73**、09 **22**、10 **39**、11 **11**。
月度提交量：2026-07 **32**、08 **35**、09 **16**、10 **18**、11 **12**（截至 11-11）。

### 运行时

| 指标 | 值 |
|---|---|
| QMD 知识页 / 原始素材 | **585 / 92** |
| 未关闭待办 / 已关闭 | **20 / 5** |
| 用户画像事实 | 5 |
| index.md 体积 | 168 KB（自动生成，不计入知识页） |

## 二、演进时间线

### 四个阶段

| 阶段 | 时间 | 主题 | 标志 |
|---|---|---|---|
| 0 · 个人笔记 | 2025-06 ~ 2026-05 | 无结构 Markdown 库 | 首个提交 2025-06-20「create note」 |
| 1 · 框架接入 | 2026-06-29 ~ 07-09 | 把笔记变成可查询知识 | `INIT` → lint / cross-link / synthesize / query / capture / research |
| 2 · 规模化摄入 | 2026-07-26 ~ 08-27 | 外部源 + 自动化 + 跨库 | web ingest、launchd 定时、cross-vault import、staging |
| 3 · 检索与多库 | 2026-09-03 ~ 09-13 | 语义检索、第二个 vault | gitingest、claude-mem、multi-vault、QMD |
| 4 · 治理与信任 | 2026-10-20 ~ 11-11 | 标签/生命周期/大文件/信任账本 | taxonomy fix、memory surface 修复、OOM 治理、trust review |

### 关键节点

| 日期 | 事件 | 出处 |
|---|---|---|
| 2025-06-20 | 仓库首个提交，个人笔记时代 | `git log` |
| 2026-04-03 | 首次出现 vault 级配置提交 | `git log` |
| **2026-06-29** | `INIT` + 首次 `WIKI_UPDATE`，框架正式接管 | `log.md` |
| 2026-07-01 | 图谱着色（`GRAPH_COLORIZE`） | `log.md` |
| 2026-07-02 | 首次 cross-link / tag audit | `log.md` |
| 2026-07-07 | 首次 lint、consolidate、synthesize、daily | `log.md` |
| 2026-07-08 | 首次 query 与 capture | `log.md` |
| 2026-07-09 | 首次多轮 web research | `log.md` |
| 2026-07-26 | 首次 URL 摄入（外部源进入） | `log.md` |
| 2026-08-05 | 首次出现 launchd（定时任务） | `log.md` |
| 2026-08-23 | 首次跨 vault 导入 | `log.md` |
| 2026-09-05 | 首次多 vault 路由 | `log.md` |
| 2026-09-06 | 首次 gitingest（GitHub 仓库摄入） | `log.md` |
| 2026-09-13 | 首次 QMD 语义检索 | `log.md` |
| 2026-10-20 | 标签词表治理（`TAXONOMY_FIX`） | `log.md` |
| 2026-11-05 | 大文件导致 Obsidian 白屏的治理 | [[concepts/obsidian-large-markdown-renderer-oom]] |
| 2026-11-09 | 首次信任账本审计（`TRUST_REVIEW`） | `log.md` |
| 2026-11-11 | 本轮 5 页跨域合成 + 本快照 | `log.md` |

## 三、可直接写进文章的五条结论

1. **建设期集中且短。** 7 月与 8 月各 73 条操作、32/35 次提交，三个月内把「笔记库」变成「知识库 + 运行时」；9 月回落到 22 条，说明日常使用并不重。
2. **维护不是零成本，但可量化。** 222 条操作里 **36% 是维护**（lint / cross-link / consolidate / tag / fix），略高于查询（8%）。这是一篇「真实使用」文章最有说服力的数字。
3. **摄入节奏是「一次性穷举 + 按需补充」。** 7 月一次性摄入 54 个源，之后每月 12–31 个；知识页却持续增长（synthesis 已达 97），说明后期增长主要来自**合成与改写**，不是新源。
4. **页面是原子单元，不是长文。** 平均 5.3 KB、中位 5.1 KB、最大 19.7 KB。专题文章本身不在这个尺度上——它是把多个原子页重新编排的产物。
5. **工具链是逐层长出来的。** 先有「写入与查询」（7 月），再有「规模化与自动化」（8 月），然后才是「语义检索与多库」（9 月），最后是「治理与信任」（10–11 月）。顺序反过来说明：**先跑起来，再优化检索**。

## 四、口径与陷阱

- **585 vs 1541**：前者是知识页，后者是 git 里所有 markdown（含个人日记与剪藏）。文章引用错口径会自相矛盾。
- **lint 的 588**：包含 `index.md` / `log.md` / `hot.md` 三个系统文件，所以比 585 多 3。
- **log.md 只有 222 条**：框架接入（2026-06-29）之前的历史操作没有记录，不能据此推断「早期没有维护」。
- **48 个源缺 `source_type`**：早期 manifest 条目没有该字段，按类型统计时会出现 37% 的「未知」。
- **提交数 ≠ 工作量**：存在 `pre-wiki-lint snapshot` 这类批量快照提交，月度提交量只能看趋势，不能当成本。
- **manifest 的 `last_updated` 是手工推进的**（见 [[skills/manifest-delta-accounting-traps]]），`daily-update` 的「是否有新源」探测依赖它，差点误报——统计时不要把它当成真实写入时间。

## 五、复现命令

```bash
# 知识页与体积
find concepts entities skills references synthesis journal projects misc sources -name '*.md' | wc -l
du -ch $(find concepts entities skills references synthesis journal projects misc sources -name '*.md') | tail -1

# 摄入结构
python3 -c "import json;d=json.load(open('.manifest.json'));print(len(d['sources']),len(d['research']),len(d['projects']))"

# 操作结构
python3 - <<'PY'
import re,collections
c=collections.Counter()
for l in open('log.md'):
    m=re.match(r'^- \[\d{4}-\d{2}-\d{2}T[^\]]*\] ([A-Z_]+)',l)
    if m: c[m.group(1)]+=1
print(sum(c.values()), c.most_common())
PY

# 提交节奏
git log --format='%ad' --date=format:'%Y-%m' | sort | uniq -c

# 健康度与检索规模
obsidian-wiki lint | head -8
qmd ls notes-wiki | wc -l
```

## Related

- [[entities/obsidian-wiki-framework]] — 被量化的框架本体
- [[concepts/obsidian-wiki-vault-structure]] — 统计口径的依据
- [[skills/obsidian-wiki-memory-surface-gotchas]] — log / index / hot 的已知坑
- [[skills/manifest-delta-accounting-traps]] — manifest 字段不可信之处
- [[synthesis/concepts-obsidian-wiki-vault-structure × entities-obsidian-wiki-framework]] — 从数字回到「契约与漂移」的解读
- [[references/obsidian-wiki-architecture-diagrams]] — 配套的 Mermaid 架构图
- [[synthesis/obsidian-wiki × ai-knowledge-tools]] — 配套的横向对比
