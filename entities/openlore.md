---
title: OpenLore — AI 编码 agent 的静态分析记忆层
category: entities
tags:
  - cli
  - ai-agents
  - static-analysis
  - openlore
  - mcp
sources:
  - https://github.com/clay-good/OpenLore
  - https://github.com/clay-good/OpenLore/blob/main/README.md (v3.11.0, 2026-12-16)
  - https://github.com/clay-good/OpenLore/blob/main/docs/mcp-tools.md
  - https://github.com/clay-good/OpenLore/blob/main/docs/AGENT-BENCHMARKS.md
  - _raw/_archived/github-clay-good-OpenLore.txt (gitingest export, clay-good/OpenLore, commit d3393fa2, 2026-08-03)
created: 2026-08-03T12:05:00Z
updated: 2026-12-21T08:56:05Z
summary: TypeScript 编写的本地优先代码情报与治理工具(v3.11.0):静态分析生成代码图谱(call graph / types / tests / decisions / IaC / API 契约),MCP 全量 84 个工具、默认 substrate 预设 15 个,hot path 无 LLM,确定性输出,五时机推送 + freshness lease,enforce 做 commit gate。
tier: core
lifecycle: reviewed
base_confidence: 0.88
lifecycle_reason: "2026-12-21 复核 v3.11.0 README / mcp-tools / AGENT-BENCHMARKS 后更新版本、预设、benchmark 与 hook 面"
lifecycle_changed: 2026-08-03
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0
relationships:
  - target: "[[concepts/static-analysis-knowledge-graph]]"
    type: derived_from
  - target: "[[concepts/deterministic-agent-memory]]"
    type: derived_from
  - target: "[[concepts/no-llm-hot-path]]"
    type: derived_from
  - target: "[[concepts/commit-gate-guardrails]]"
    type: derived_from
  - target: "[[concepts/agent-operating-system]]"
    type: related_to
  - target: "[[concepts/claude-mem-memory-architecture]]"
    type: related_to
  - target: "[[concepts/ai-agent-sandbox]]"
    type: related_to
  - target: "[[entities/claude-code]]"
    type: related_to
  - target: [[concepts-agent-operating-system × concepts-deterministic-agent-memory]]
    type: related_to
---

# OpenLore — AI 编码 agent 的静态分析记忆层

**OpenLore**(`clay-good/OpenLore`,npm 包名 `openlore`,MIT 协议,**v3.11.0 / 2026-12-16**,Node ≥ 22.22)是面向 AI 编码 agent 的**本地优先、无 API key** 的代码情报与治理层。它通过**一次离线静态分析**把仓库编译成可查询的知识图谱,然后通过 **MCP** 把导航 / 治理工具暴露给 Claude Code / Codex / Pi / Cursor / Cline / Continue 等 agent,hot path 全部确定性,不消耗 LLM 配额。

> "Deterministic, local-first code and contract intelligence and guardrails for AI coding agents, with no LLM in the hot path."

> 复核说明(2026-12-21):本页 2026-08-03 写于 v2.x 快照之上。v3 把默认 MCP 面从 substrate 13 改成 **15**、全量从 73 改成 **84**、Node 要求从 22.13 提到 **22.22**、语言从 18+12 扩到 **21+13 并加 API 契约**,并新增"五时机推送 + freshness lease"。旧性能数字(430µs / 13.6s / 27 MB)当前文档已不再公布,按快照保留并标注。

## 一句话定位

把 `git grep` 升级为 **"agent 一句话问到代码位置 + 影响半径 + 公共 API 契约 + spec 是否落后"** 的查询层。

## 关键事实

| 项 | 值 |
|---|---|
| 包名 | `openlore`(npm / Homebrew / npx / Nix flake) |
| 语言 | TypeScript(Commander.js CLI + 纯函数 API) |
| 协议 | MIT |
| 当前版本 | v3.11.0(2026-12-16);engines `^22.22.0 \|\| >=23.5.0` |
| 节点要求 | Node ≥ 22.22 |
| 测试规模 | 5500+(badge 自报) |
| 支持语言 | 21 种代码语言 + 13 种基础设施格式 + API 契约(OpenAPI / protobuf / GraphQL);书面意图读 OpenSpec / Spec Kit / BMAD / ADR 目录 / 普通需求文件 |
| MCP 工具数 | 全量 **84** 个(`--preset full`),按 6 capability family 分组;默认 `substrate` 预设 **15** 个;`navigation` 10 / `plugin` 11 / `minimal` 6 / `memory` 3 / `verify` 5 / `federation` 10 / `coordination` 8 / `configuration` 1 |
| 常驻上下文成本 | 实测 `tools/list`:substrate 5,435 token(预算 5,500)、navigation 3,755、full 27,859(预算 29,000);CI 超预算即 fail |
| 索引存储 | `.openlore/` 目录下 JSON 文件(可 .gitignore,可重建,无锁) |
| 关键命令 | `install` / `connect` / `orient` / `review` / `prove` / `enforce` / `drift` / `blast-radius` / `decisions` / `hook` / `features` / `doctor` / `mcp` |
| 数据流 | 全本地;两个诊断默认关闭且只落本地——`OPENLORE_TELEMETRY=1` → `.openlore/telemetry/`,`OPENLORE_LLM_LOGS=1` → `.openlore/logs/` |
| 检索默认 | 关键词 **BM25 是一等默认**;语义检索是 opt-in(`openlore embed --local` 打包 CPU 模型 ~23 MB,或远程 `EMBED_*`),无 embedding 时 `search_code` / `suggest_insertion_points` 自动回落 BM25 |
| 哲学 | "Archaeology over Creativity"——只记录代码事实,不发明意图 |

## 一次完整生命周期

```bash
npm install -g openlore && openlore install
cd your-project
openlore install        # 自动检测 agent、接好 MCP(substrate 预设)+ hook、构建本地索引
openlore connect claude # 只给某个 agent 接线
openlore doctor         # 检查 config / index / MCP / embeddings
openlore features       # 列出所有可选能力(embeddings / commit gate / spec store...)是否开启、及一条命令启用
```

其他装法:Claude Code 插件市场 `claude plugin marketplace add clay-good/OpenLore` → `claude plugin install openlore@openlore`;Pi 用 `pi install npm:openlore`;任意 MCP 客户端直接 `npx -y openlore mcp`。新仓库第一次进去会自己建索引。

首次构建耗时"秒到分钟,按仓库大小"(当前 README 措辞)。**13.6 秒 / 27 MB 磁盘是 2026-08 快照在 ripgrep 上的实测值**,当前文档不再公布这两个数字。

## 核心抽象:一个结构性子基 + 两个面

OpenLore 不是两个产品,是**一个统一结构性子基**(call graph + types + tests + decisions + IaC + specs) 暴露成两个面:

- **Read 面**(navigation / governance reads):`orient`、`search_code`、`get_subgraph`、`trace_execution_path`、`blast_radius`、`verify_claim`、`recall`
- **Write/Check 面**(anchored notes / decision gate):`remember`、`record_decision`、`certify_public_surface`、`change_impact_certificate`、`check_architecture`

默认暴露 `substrate` preset(**15 tools**:navigation 图遍历核心 + 三个治理读 `recall` / `verify_claim` / `blast_radius` + `prepare_spec_generation` / `prepare_spec_repair`),**只读、无内部 LLM、无写盘、无 commit gate**。write/check 面用 `--preset memory` / `minimal` / `full` 显式 opt-in;`--preset navigation`(10 tools)是再降一档的逃生口;`--preset plugin`(11 tools)给 Claude Code 插件用。

工具面的成本在客户端:MCP 每次请求都要发全部 schema,所以更优解是**延迟 schema**(Claude Code `alwaysLoad: false` 的双 server 装法)——84 个工具都在,但不预付 schema 成本。Spec 28 实测服务端无损压缩只有约 2% 空间,真正的杠杆是工具数与客户端。

### 五时机推送 + freshness lease(v3 新增)

OpenLore 不只是"被调用才回答",它在 agent 循环的**五个时机**主动推相关结论:

| 时机 | 推给 agent 的东西 |
|---|---|
| 发出 prompt | 你点名的代码背后的函数、调用者与测试 |
| 第一次碰某个文件 | 谁调用它、哪些决策绑在它上面、哪些测试断言它 |
| 编辑前 | 解析不掉的 import / 调用;对生成文件或 vendored 文件的编辑 |
| 编辑后 | 被削弱的测试:skip 的测试、删掉的断言、新加的 `@ts-ignore` |
| 停下之前 | 一张 receipt:改了什么、哪些测试够得着、破坏了哪些 export 与 API 契约 |

新会话开头给一份短 brief,compaction 结束时交接在途工作。**每个答案都带 lease**:代码变了就给一条事实性的 freshness note 让 agent 复查;笔记与决策锚在符号上,重命名会跟着走,改动会标记为 stale。默认全部 advisory,直到你用 `openlore enforce` 按 finding 配策略开闸。

**诚实边界**:五时机依赖客户端支持,官方明确写"目前没有任何一个时机有存档的实跑记录,因此没有一个被列为 supported",只有回放测试(Claude Code 7 个时机、Codex 4 个、Pi 2 个)。所有 MCP 客户端都能拿到工具本身。

### 6 个 capability family

每个工具声明**且仅声明一个** capability family,在 MCP `annotations.family` 暴露:

| Family | 回答 | 代表工具 |
|---|---|---|
| `navigate` | 读结构 / spec 图,返回结论 | `orient`、`find_path`、`analyze_impact`、`select_tests`、`find_dead_code`、`get_map` |
| `change` | 推演某次 diff 的影响 | `structural_diff`、`blast_radius`、`change_impact_certificate`、`certify_public_surface` |
| `remember` | 记录 / 取回 code-anchored 事实 | `remember`、`recall`、`record_decision` |
| `verify` | 在断言触达人类之前裁决 | `verify_claim` |
| `coordinate` | 并行任务的排程与冲突消解 | `plan_parallel_work`、`map_in_flight_conflicts` |
| `federate` | 跨仓库 / spec store | `federation_status`、`spec_store_status`、`working_set_context` |

每个工具在描述里点名其"近邻兄弟"(如 `find_clones` ↔ `get_duplicate_report`、`blast_radius` ↔ `structural_diff` ↔ `change_impact_certificate`),让 agent 一次会话能选准工具而不是混着调。CI guard `tool-contract.test.ts` 在工具漏声明 family 或漏点兄弟时 fail。

## orient() — 单调用入口

`orient("add a payment method")` 一次调用返回:

```json
{
  "relevantFiles": [...],
  "relevantFunctions": [{"name": "...", "fanIn": 5, "isHub": true, "language": "TypeScript"}],
  "callPaths": [{"function": "...", "callers": [...]}],
  "insertionPoints": [{"rank": 2, "strategy": "cross_cutting_hook", "reason": "..."}],
  "suggestedTools": ["record_decision", "analyze_impact", ...]
}
```

约 430µs p50 on a 15k-node graph(进程内,经 MCP);一次冷 CLI 调用 ~2s,大多花在 Node 启动——**这是 2026-08 快照数字,当前 README / docs 已不再公布 orient 延迟**。当前 README 只承诺"首次建索引秒到分钟"。

## 治理(governance)三件套

> 三个工具回答 agent 在 commit 前必须被告知的事。

| 工具 | 用途 |
|---|---|
| `certify_public_surface` | 把每次 export 变化分类成 `breaking / non-breaking / potentially-breaking`,**点名每个被破坏的消费者**;保守判定,绝不悄悄给"safe"。 |
| `change_impact_certificate` | 当 diff **打开一条新路径**到你声明的"敏感边界"时报警(改动后才可达,改动前不可达)。 |
| `verify_claim` | 对断言返回 `confirmed / refuted / unverifiable` + 代码引用,挡住 agent "X 是 dead code"或"Y 可安全改"之类猜测。 |

外加 `openlore enforce`:commit gate,策略写在 `enforcement.policy` 这一个块里(旧 `block` 语法是它的糖),默认 advisory。v3 把这条治理线扩到更多工具:`certify_service_contract`(服务契约)、`certify_merge`(文本能干净合并但语义冲突)、`certify_provenance`(可复算的 SLSA / in-toto 未签名 statement)。`change_impact_certificate` 现在只在 `--preset federation` 下暴露,锚在 freshness lease 上会衰减,符号挪动后由 `spec_store_status` 重发 `certificate-stale`。

## 架构不变量 guardrail(`check_architecture`)

> "Spec 23 — deterministic, offline, no network."

让仓库在 `.openlore/architecture.json` 声明架构约束(layer / forbidden / allowedOnly),agent 在**编辑前**询问"这里能不能加这条 import",给确定性 yes / no + 规则 + 原因。运行时叠加在 `orient` 的 `architectureViolations` 块。

与 ArchUnit(Java)/ dependency-cruiser(JS)/ import-linter(Python)互补:**编辑时**(不是 CI 后置)**、跨语言**(而不是某一语种 AST)判定。

- **完全 opt-in**:无 rules 文件时工具完全 inert(无输出、无副作用)。
- **作者声明**:规则只在 `.openlore/architecture.json` 或 synced ADR 的 `Invariant:` 标记里。LLM 永不发明规则。
- **确定性词汇**:只对图能判的规则生效,无"语义"模糊规则。

## hook 面(原"pre-commit 双 hook")

| Hook | 方向 | 速度 | 关注点 |
|---|---|---|---|
| **Drift hook**(`openlore drift --install-hook`) | Reactive | 毫秒,无 API key | 代码改了 spec 没改 |
| **Decisions gate**(`openlore setup --tools claude`) | Proactive | 瞬时,无 LLM | pending 决策未经人审 |
| **Blast-radius hook**(`openlore blast-radius --install-hook`) | Pre-flight | 无 LLM | 当前 diff 的结构影响半径 |
| **Enforce gate**(`openlore enforce --install-hook`) | Blocking(按策略) | 无 LLM | 统一 `enforcement.policy` 决定哪些 finding 拦提交 |
| **Agent-loop hook**(`openlore hook <moment>`) | In-session | 无 LLM | `before-edit` / `after-tools` / `before-stop` / `after-compact` / `before-subagent` / `subagent-start` 的 receipt |
| **Panic / Gryph**(`openlore setup --hooks`) | Opt-in,默认关 | — | agent 行为治理(`panic-check` 等)与后台行为观察 |

drift 看 spec 覆盖、decisions gate 看决策审批、enforce 看策略闸门,三者关注点正交;agent-loop hook 走会话内 receipt,不是提交闸门。

## 性能与诚实

当前 `docs/AGENT-BENCHMARKS.md` 的口径(Round 2,2026-06-01,N=4 中位数,5 个 deep trace,`--preset navigation`):

| 指标 | WITHOUT | WITH |
|---|---|---|
| 成本 | $0.159 | **$0.147(−7%)** |
| round-trips | 17 | **13(−26%)** |
| fresh input tokens | 21,885 | 21,961(≈持平) |
| 正确率 | 100% | 100% |

赢面随仓库变大:excalidraw(~640 文件)**−21%**、tokio(~790)**−21%**、okhttp **−13%**、django(~3k)**−7%**、gin(110 文件,最小)**+4% ≈ 持平**。

同时公布的亏(Round 3,2026-06-03,小样本方向性):

- okhttp 复现 **−13%**(14 → 10)——deep 任务的赢可复现。
- 小仓库浅任务**方向不定**:chalk **−32%**(6 → 3)vs express **+59%**(4 → 6),同 repo 类反向结果。
- 官方在自己仓库跑 `openlore prove`:**+27% 成本、round-trips 持平、正确率 67%↔67%**,verdict 直接写 "doesn't help here"。
- Round 4 的 lean orient 把 payload 从 2269 降到 1357 token(**−40%**),但**没有消除**小仓库亏损——成本来自那次冗余的 orient 往返,不是 schema 字节。

**Honesty contract**:不发布 benchmark 没给出的节省数字,亏损挨着赢一起发,每个 token claim 都有可执行命令追源。`openlore prove --estimate`(秒级、无 key)在自己的仓库里预测 orientation tax。

## 工程态度(摘自 `docs/PHILOSOPHY.md`)

> "Archaeology over Creativity"

只记录代码事实,不发明意图。生成 spec 时必须每条 requirement 都能追到一段代码(Evidence 字段)。当代码行为不明确时,显式标 `Confidence: Low` 或 `needs verification`。**Incomplete is better than wrong**。

## 与 vault 已有页面的关系

- **vs [[concepts/claude-mem-memory-architecture]]**:claude-mem 用 hook 捕获工具调用 → haiku 压缩成 observation → 存 SQLite(FTS5 + 本地 embedding,Chroma 已移除)。OpenLore 用 **静态分析 + 图算法**,**完全不动 LLM**。两者互补:claude-mem 补 session 间的**经验记忆**,OpenLore 补**代码结构记忆**。
- **vs [[concepts/agent-operating-system]]**:AOS 五层 memory 框架的"Knowledge Memory"层是 OpenLore 的目标地。
- **vs [[entities/treehouse]]**:treehouse 提供"agent 在哪里写"——worktree 池;OpenLore 提供"agent 该写哪里"——静态分析 orient。两者都是 AI agent 的本地基础设施 runtime,互不重叠,常组合使用。
- **vs [[concepts/design-system-as-ai-context]]**:DESIGN.md 把设计系统升级为 agent 硬约束;OpenLore 把代码结构升级为 agent 硬约束。同一种思路的不同对象。

## 演进摘要(CHANGELOG 关键节点)

- 早期:5 阶段 pipeline(init → analyze → generate → verify → drift)反向工程 OpenSpec
- v2.x:加入 ADR、决定(decision)生命周期、cross-domain impact、structural change analysis、architecture invariants(SPEC 23)、governance dogfooding(SPEC 15)、lean tool surface(SPEC 28)
- v3.x(当前 v3.11.0):默认面改 substrate **15** tools、全量 **84**;新增五时机推送、freshness lease、`verify_change` receipt、API 契约入图、`certify_merge` / `certify_provenance`、统一 `enforcement.policy`;Node 要求提到 22.22
- 当前:**hot path 0 LLM**, BM25 一等默认(语义 opt-in),watch 需显式 `--watch-auto`(默认只读上次 `analyze` 的 `llm-context.json`)

## 引用

- 仓库:<https://github.com/clay-good/OpenLore>
- npm:<https://www.npmjs.com/package/openlore>
- 原始抓取(v2.x 快照,2026-08-03):`_raw/_archived/github-clay-good-OpenLore.txt`
- 当前 README(v3.11.0):`README.md`;工具与预设:`docs/mcp-tools.md`;配置与 enforcement:`docs/configuration.md`;CLI:`docs/cli-reference.md`
- 设计哲学:`docs/PHILOSOPHY.md`(本文档最值得引用的 41 行)
- 算法细节:`docs/ALGORITHMS.md`
- Benchmark 公开数据:`docs/AGENT-BENCHMARKS.md`

## Related

- [[synthesis/concepts-deterministic-agent-memory × entities-openlore|确定性 Agent 记忆 × OpenLore]] — synthesis(哲学 vs 参考实现的成熟路径)
