---
title: "obsidian-wiki × AI 知识库工具"
category: synthesis
tags:
  - ai-tools
  - llm
  - obsidian-wiki
  - ai-agents
  - synthesis
sources:
  - "[[entities/obsidian-wiki-framework]]"
  - "[[references/vault-metrics-2026-11]]"
  - "https://github.com/logseq/logseq — README + Releases（retrieved 2026-11-11）"
  - "https://github.com/logseq/docs/blob/master/db-version.md（retrieved 2026-11-11）"
  - "https://www.notion.com/pricing（retrieved 2026-11-11）"
  - "https://www.notion.com/product/ai（retrieved 2026-11-11）"
  - "https://github.com/brianpetro/obsidian-smart-connections — README v4（retrieved 2026-11-11）"
  - "https://github.com/logancyang/obsidian-copilot — README v4（retrieved 2026-11-11）"
  - "https://www.obsidiancopilot.com/en/pricing（retrieved 2026-11-11）"
  - "https://obsidian.md/changelog（retrieved 2026-11-11）"
created: 2026-11-11T09:26:57Z
updated: 2026-11-11T09:45:17Z
summary: "四个工具的真正差异不是「检索 vs 编译」，而是编译的触发点：摄入时 / 提问后 / 整理时。触发点越靠前，维护越前置、查询越便宜——这是对初版二分法的修正。"
tier: supporting
lifecycle: reviewed
lifecycle_reason: "外部事实逐条复核：7 条中 3 条确认、4 条修正；核心二分按本页自设的检验条件改写为「编译触发点」连续谱"
lifecycle_changed: "2026-11-11"
valid_until: 2027-05-11
base_confidence: 0.65
provenance:
  extracted: 0.55
  inferred: 0.35
  ambiguous: 0.1
relationships:
  - target: "[[entities/obsidian-wiki-framework]]"
    type: derived_from
  - target: "[[references/vault-metrics-2026-11]]"
    type: related_to
  - target: "[[references/obsidian-wiki-architecture-diagrams]]"
    type: related_to
---

# obsidian-wiki × AI 知识库工具

> 对比对象：[[entities/obsidian-wiki-framework]]（本 vault 运行时）、Logseq、Notion AI、Obsidian 第三方 AI 插件（Smart Connections / Copilot）。
> **证据状态**：obsidian-wiki 侧全部来自本 vault 实测（[[references/vault-metrics-2026-11]]）；外部工具的事实已于 2026-11-11 逐条对照一手来源复核（GitHub README / Releases、官方定价页、changelog），7 条中 3 条确认、4 条修正。逐条证据见文末「证据附录」。仍标 ^[ambiguous] 的只剩无法由一手来源证实的判断。

## The Connection

四个工具常被放进同一个「AI + 笔记」的框里比参数，但它们对**「谁负责把原始材料变成三个月后还能用的知识」**这个问题给出了不同答案：

| 维度 | obsidian-wiki | Logseq | Notion AI | Obsidian 插件<br/>（Smart Connections / Copilot） |
|---|---|---|---|---|
| **真相源** | 本地 markdown + frontmatter + git | 最新文件版 0.10.15（2025-12-01）；DB 版 2.0.x（2.0.2，2026-10-07）改用 SQLite，官方标注 **beta**、移动端与 RTC 为 alpha、警告可能丢数据；65+ 插件支持 DB 图 ^[extracted] | 云端块数据库 | 本地 markdown；插件另建可重建的嵌入索引 |
| **知识形态** | 编译后的原子知识页（585 页 / 129 源） | 大纲块 + 日志，靠人整理 | 页面 / 数据库，AI 在其上问答 | 原笔记不动，索引与聊天为辅 |
| **Agent 接入** | SKILL.md + Python CLI + `obsidian-wiki mcp` + 12 agent 共享 bootstrap | 插件 JS；DB 版插件生态 65+，web 端仅限无副作用插件 ^[extracted] | Custom Agents（Business $20/人/月，含 Notion Agent；额度 1,500 Standard + 500 Select credits/月，Custom Agents 另按 $10/1,000 credits）；可连 Slack / MCP，创建与编辑页面、数据库 ^[extracted] | V4 Agent 可检查笔记、调用工具、创建 Obsidian 文件；多 agent 需 Plus；含本地 Miyo 语义搜索 ^[extracted] |
| **检索 vs 编译** | **编译优先**：ingest 时 distill，查询读编译产物 | **查询优先**：Datalog 块查询，无 LLM 编译层 | **检索优先，可写回**：RAG 现算；Agent 可把结果创建/编辑为页面 | **检索优先，可写回**：Miyo 语义搜索；Agent 可创建文件 |
| **维护成本**（本 vault 实测） | 222 条操作中 **36% 维护** | 低 | 极低（代价是云端锁定） | 中（索引重建 + API 成本） |
| **可迁移性** | 完全本地，git 即迁移 | 文件版 markdown/org 可迁移；DB 版有 Graph Importer 与 SQLite 备份，但 beta 期官方警告可能丢数据 ^[extracted] | 云端锁定 | 本地 |

## Where They Co-occur

- **同一类提问**：「这个工具能帮我记住学过的东西吗」——四者都以此为目标，但答案分布在不同的时间点上（见下）。
- **同一类用户**：同时用 Obsidian + AI 插件 + agent 框架的人（本 vault 正是如此：Obsidian 是界面，插件是聊天，obsidian-wiki 是编译层，三者共存而非互斥）。
- **同一类风险**：外部工具的快速迭代（Notion Agents、Smart Connections v4、Logseq DB 2.0）都会让对比结论在半年内过时——这也是本页设置 `valid_until: 2027-05-11` 的原因。

## Cross-cutting Insight

**编译发生在什么时刻，决定了维护落在谁头上。**

2026-11-11 的复核推翻了初版的「检索 vs 编译」二分：Notion Agent 已经可以「创建和编辑页面与数据库」，Copilot V4 的 Agent 也能创建 Obsidian 文件（见「证据附录」第 3、6 行）。也就是说，检索型工具同样会编译，区别只剩下**触发点** ^[inferred]。

| 编译触发点 | 谁触发 | 代表 | 维护落在谁头上 |
|---|---|---|---|
| **摄入时** | 流程（ingest skill） | obsidian-wiki | 使用者：222 条操作中 36% 是维护 [[references/vault-metrics-2026-11]] |
| **提问后** | 人（看到答案，决定写回） | Notion Agent / Copilot Agent | 人，按需（证据附录 #3、#6） |
| **整理时** | 人（大纲 + 双链） | Logseq | 人的整理习惯 |
| **不编译** | 无 | 纯 RAG 模式 | 模型与索引 |

于是结论改成：**编译触发点越靠前，维护越前置、查询越便宜；触发点越靠后，维护越轻、但对模型与索引的依赖越强。** obsidian-wiki 的独特之处不是「会编译」，而是把编译设成了默认路径；Notion 与 Copilot 把编译留在「人看完答案之后」这一个可选动作上 ^[inferred]。

失败模式也随之改写：流程触发的编译，风险是「产物腐烂」（36% 维护）；提问触发的编译，风险是「写回的是一次性答案，而非可复用知识」^[inferred]；不编译的检索，风险是「答案随模型漂移」。

## Tensions and Trade-offs

- **边界已经收敛，不是「两年内可能」**：Notion Agent 可创建/编辑页面与数据库，Copilot V4 Agent 可创建 Obsidian 文件（证据附录 #3、#6）；编译型框架也在接入语义检索（QMD）。真正的差异因此从「有没有编译」变成「编译由谁在什么时候触发」。
- **同一 vault 可以全都要**：本 vault 就是实证——Obsidian 提供界面与图谱，Copilot 类插件提供即兴问答与 agent，obsidian-wiki 提供摄入时编译。三者不互斥，冲突只在「哪一层是真相源」（答案：文件）。
- **维护预算的不可见性**：编译型工具的 36% 维护成本发生在后台（lint / link / tag），用户感知不到；检索型工具的成本发生在每次提问的 API 账单或 credit 消耗里。两种成本都容易被低估。
- **默认路径 vs 能力清单**：四个工具都同时支持多条路径，能力表看不出实际行为；决定日常体验的是默认路径，而默认路径由产品版本决定，会漂移。

## Strongest Objection

**初版的核心二分已被本页自己的检验条件推翻。** 2026-11-11 的复核确认：Notion Agent 可以创建/编辑页面与数据库，Copilot V4 Agent 可以创建 Obsidian 文件——「把问答固化成知识页」不再是编译型工具独有的原语。因此本页已把它改写为「编译触发点」连续谱（见上节）。

剩下的反对意见是：**「触发点」这个轴可能仍然太粗。** 大多数工具同时支持多种模式（Notion 既有 AI 问答也有 Custom Agents；Copilot 既有 Quick Chat 也有 Agent），真正决定行为的是**默认路径**，而不是能力清单 ^[inferred]。若默认路径随版本变化，触发点轴也会漂移。

> test: 对每个工具做一次「首次使用」测试——不读文档，直接完成一个知识整理任务，记录它默认走了哪条路径（检索 / 提问后写回 / 摄入时编译）。若默认路径与官方能力清单不一致，本页应把「编译触发点」进一步收窄为「默认编译触发点」。

## Open Questions

- Logseq DB 版已提供 Graph Importer 与 SQLite 备份；待确认的是**持续导出为 markdown** 是否保留——这决定「可迁移」维度的最终结论。
- Notion Custom Agents 已可连接 MCP servers（管理员控制）；问题变成它能否读取本机文件系统上的 vault。
- Obsidian 1.15.1（2026-11-03）的 changelog 仍未见一方 AI；官方 2025-03 声明的 private-first 路线落地后，第三方插件的生态位会怎么变？

## 证据附录

复核时间：2026-11-11T09:45Z。方法：GitHub 原始 README / Releases API + 官方定价页与 changelog 正文，未使用搜索摘要。判定：✅ 确认 / ✏️ 修正。

| # | 页面原说法 | 一手来源（抓取于 2026-11-11） | 观测值 | 判定 |
|---|---|---|---|---|
| 1 | Logseq DB 版 beta；插件兼容是主要阻塞 | `github.com/logseq/logseq` README（master）；`docs/db-version.md` | README 明写 DB 版 beta、移动端与 RTC alpha、可能丢数据；**65+ 插件支持 DB 图**，web 端仅限无副作用插件 | ✏️ 前半确认；「插件是主要阻塞」不成立，改为「插件生态受限」 |
| 2 | Logseq 稳定版 v0.11.x | GitHub Releases API | 最新文件版 **0.10.15（2025-12-01）**；主线为 **2.0.2（2026-10-07，DB beta）** | ✏️ 版本号修正 |
| 3 | Notion AI Agents 3.0（2025-09），Business/Enterprise 约 $24/人/月 | `notion.com/pricing`；`notion.com/product/ai` | **Business $20/人/月**，含 Notion Agent；Custom Agents 另按 **$10 / 1,000 credits**；另有 1,500 Standard + 500 Select credits/月 | ✏️ 价格与计量方式修正 |
| 4 | Notion agents 可创建/编辑文档 | `notion.com/product/ai` | 原文：「create and edit pages and databases」「build, edit, and take action」 | ✅ 确认 |
| 5 | Smart Connections v3 / Smart Environments 重写，本地 embedding | `brianpetro/obsidian-smart-connections` README（v4）；Releases | README 标题为 **v4**；本地 embedding 默认开启；高级功能移入 Pro 插件；最新 4.7.2（2026-08-06） | ✏️ v3 → v4 |
| 6 | Copilot：VaultQA + BM25/向量混合 + Plus | `logancyang/obsidian-copilot` README（v4）；`obsidiancopilot.com/en/pricing` | 当前 README 不再以 VaultQA 为主叙述；**V4 Agent 可创建 Obsidian 文件**、多 agent 需 Plus；免费层含 Miyo 本地语义搜索、可用 Claude/ChatGPT 订阅 | ✏️ 能力描述修正 |
| 7 | Obsidian 无一方 AI（1.10 无 AI） | `obsidian.md/changelog` | 最新 **1.15.1（2026-11-03）**；1.11–1.15 changelog 未见 AI 功能；`/ai` 页面 404 | ✅ 无一方 AI 确认；版本号更新 |

**仍未解决**：
- Copilot VaultQA 是否彻底移除：当前 README 不再提及，但旧功能可能仍留在设置中，未验证。
- Obsidian 未来是否内置 AI：官方 2025-03 的 private-first 声明只是方向，无版本承诺。
- Notion 的 1,500 / 500 credits 属于哪一档：定价页与 AI 页排版未明确标注档位，按上下文推测为 Business / Enterprise ^[ambiguous]。

## Related

- [[entities/obsidian-wiki-framework]] — 被对比的一方
- [[references/vault-metrics-2026-11]] — obsidian-wiki 侧的全部数字
- [[references/obsidian-wiki-architecture-diagrams]] — 架构图，配文章使用
- [[synthesis/concepts-mcp-server-protocol-quirks × concepts-ai-cli-hard-limits]] — 检索型失败模式的修复手段
- [[synthesis/concepts-obsidian-wiki-vault-structure × entities-obsidian-wiki-framework]] — 编译型失败模式的实例
