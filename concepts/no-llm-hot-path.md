---
title: Hot path 不放 LLM — 确定性 + 可选增强
category: concepts
tags:
  - ai-agents
  - hot-path
  - determinism
  - openlore
  - safety
sources:
  - https://github.com/clay-good/OpenLore
  - _raw/_archived/github-clay-good-OpenLore.txt
created: 2026-08-03T12:20:00Z
updated: 2026-12-23T07:54:03Z
summary: 把昂贵 / 非确定性 / 依赖网络的 LLM 调用挪出 hot path(每次 agent 都跑):确定性算法跑 hot,LLM 只在生成 / 验证 / 整合等冷路径 opt-in 介入。
tier: supporting
lifecycle: reviewed
lifecycle_reason: "refreshed against OpenLore upstream v3.11.2 (HEAD 77eefd6, 2026-12-22)"
lifecycle_changed: 2026-12-23
base_confidence: 0.85
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0
relationships:
  - target: "[[entities/openlore]]"
    type: derived_from
  - target: "[[concepts/deterministic-agent-memory]]"
    type: extends
  - target: "[[concepts/static-analysis-knowledge-graph]]"
    type: related_to
  - target: "[[concepts/claude-mem-memory-architecture]]"
    type: related_to
  - target: [[concepts-agent-operating-system × concepts-deterministic-agent-memory]]
    type: related_to
---

# Hot path 不放 LLM — 确定性 + 可选增强

> OpenLore 设计原则:把 LLM 调用完全移到 cold path(generate / verify / consolidation),hot path(每次 agent 操作都跑的工具)全部确定性。

## 一句话定义

hot path = agent **每次会话每次任务**都会走的那条路(orientation / search / call graph query / impact analysis / freshness check)。LLM 一旦出现在 hot path,**每次任务都要付 token + 每次都拿"看起来对"的概率性回答**——这是性能 + 安全双输。

## 三个区分

| 路径 | 触发频率 | 理想特性 | OpenLore 的实现 |
|---|---|---|---|
| **Hot path** | 每个任务 N 次 | 确定性 + 廉价 + 离线 | 静态分析图 + BM25 + 签名比对 + git diff |
| **Cold path**(可选) | 项目级一次或人工触发 | 可消耗 token、引入语义理解 | `generate` (LLM spec 抽取) / `verify` / `consolidate` |
| **Decision gate** | commit 时一次 | 显式 yes/no + Evidence | `certify_public_surface` / `change_impact_certificate`（**都在 full surface，不在 lean default**） |

OpenLore 的 `docs/ci-cd.md` 直接列了对照表:

```text
            | Deterministic (Default) | LLM-Enhanced
API key     | No                       | Yes
Speed       | Milliseconds             | Seconds per LLM call
Commands    | analyze / drift / init / test / digest | generate / verify / drift --use-llm
Reproducibility | Identical every run | May vary
Best for    | CI / pre-commit / quick  | Initial generation / 减少 false positive
```

**版本基线**：本页原按 gitingest 快照 **v2.1.8**（2026-08-03）写，2026-12-23 对照上游 **v3.11.2**（HEAD `77eefd6`，2026-12-22，`package.json` `engines.node = ^22.22.0 || >=23.5.0`）重核。

**两个 pre-commit hook 方向相反、互不替代**（v3 新增的完整口径）：

| Hook | 方向 | 速度 | 安装 |
|------|------|------|------|
| **Drift** | Reactive——代码改了 spec 没改 | 毫秒，无 API key | `openlore drift --install-hook` |
| **Decisions gate** | Proactive——pending 决策等人审 | 瞬时，无 LLM | `openlore setup --tools claude` |

drift hook 只看 spec coverage（不知道有哪些决策）；decisions gate 只看决策是否人审过（不知道哪些 spec 覆盖哪些源文件）。纯重构会撞 drift 但没有 pending 决策；同步了决策也不代表满足 drift。**两个都要装**。详见 [[concepts/commit-gate-guardrails]]。

## 为什么 hot path 必须确定性

### 成本维度

一个中型 monorepo 的 agent 任务,可能调用 `orient` + `search_code` + `analyze_impact` + `find_path` 数十次。如果每次都走 LLM:

- 单次 LLM 调用 ~1-3 秒、$0.001-0.01
- 一个 session 几十次 = 几十秒延迟 + 几美元
- 月度量 100-1000 倍

### 可靠性维度

- LLM 输出不可重放,benchmark 无法复现
- "X 函数在 /src/foo.ts" 这种**事实问题**容错率为 0;概率回答 = 必然某次错
- model upgrade / model swap 让旧 benchmark 失效

### 离线能力

- airplane mode、保密环境、CI 无网络 —— hot path 挂 = 全员停摆
- LLM 服务 down = agent 全瘫

### 安全 / 诚实

- agent 拿到 LLM "X 是 dead code" 这种含糊回答会自信地改,review 时一起赔
- 确定性工具的失败是显式的(stale / unresolved / no-evidence),agent 必须回去查

## OpenLore 的具体实现

### 1. Watch mode 默认开,**纯本地增量更新**

```
per-file save → batched flush(400ms debounce)→ patched signatures 直接进 MCP read cache
                → vector index row-level ops(全表 rewrite 不需要)
                → call graph 反向依赖闭包重算
                → 超过 INCREMENTAL_CLOSURE_BUDGET(40 files)→ 显式 stale
```

零 API key、零网络、毫秒级。`--watch-debounce <ms>` 默认 **400**，`INCREMENTAL_CLOSURE_BUDGET` 默认 **40**（`src/constants.ts:842`）。

**v3 的两处修正**：

1. `--watch-auto` 增量重索引的是 **签名 + call-graph 边**（不只是签名）——`search_code` / `orient` / 图查询能反映最新编辑而不必等下一次 commit
2. **watcher 不重算全局指标**：`pageRank` / `betweenness` 是 O(graph)，留给下一次全量 `openlore analyze`；增量路径只保证签名与调用边新鲜（`src/core/services/mcp-watcher.ts` 明确注释）

默认（不加 `--watch-auto`）MCP server 只读上一次 `analyze` 产出的 `llm-context.json`，不监听文件变化。

### 2. 无 embedding 时 BM25 自动兜底

`search_code` / `orient` / `suggest_insertion_points` 在没配 embedding 服务时自动降级到 BM25 + 签名级 matching。结果弱于 embedding,但**确定 + 离线 + 0 成本**。

### 3. capability family 隔离

**默认 surface 是 `substrate`（15 tools）**——navigation 图遍历核心 + 3 个最高价值 governance 读（`recall` / `verify_claim` / `blast_radius`）+ `prepare_spec_generation` / `prepare_spec_repair`。只含读：无内部 LLM 调用、无文件写、无 `remember` / `record_decision` 写、无 commit gate。

| preset | tools | 说明 |
|--------|-------|------|
| `navigation` | **10** | navigate-only 核心（`orient` / `search_code` / `get_subgraph` / `trace_execution_path` / `analyze_impact` / `suggest_insertion_points` / `get_function_skeleton` / `get_landmarks` / `get_map` / `find_path`），是默认之下的**一键逃生口**，不含 governance 工具 |
| `substrate` | **15**（默认） | 保持低于 **21,000 字节** schema 预算 |
| `plugin` | — | Claude Code 插件需要的证据集 |
| `memory` / `verify` / `federation` / `coordination` / `minimal` | — | 各自 opt-in 的写能力或专用面 |
| `full`（或 `--all-tools`） | **84** | 全量，含 test selection、dead-code detection 等 |

要恢复旧的「全工具默认」：`openlore install --preset full`。

每次 MCP `tools/list` 客户端会取全部 tool schema，所以优化手段是**砍 surface 与 tool 数量**（`--preset`），不是压字节。schema 顺序固定、deterministic，provider KV-cache 可命中。默认 surface 激活时，server 通过 `instructions` 通道**一次性**声明广度（不额外发 tool schema），避免 agent 误判能力缺失。

### 4. Optional LLM 走冷路径

- `record_decision`:consolidation 阶段可 LLM,失败 fallback 到 git diff extractor
- `drift --use-llm`:LLM-based semantic filter(可选)
- `generate` / `verify`:**必须** LLM,且只跑一次(项目级)

LLM 从不在 hot path,但 cold path 可用,绝不被强制。

`drift --use-llm` 的精确语义：只**后处理 `gap` 类**问题——把每个文件的 diff 与匹配 spec 交给 LLM，判为 relevant 就保留告警、判为不 relevant 就降级到 `info`，用来压 false positive。

### 5. v3 新增的确定性加速路径

| 手段 | 作用 |
|------|------|
| `.openlore/index-bundle.olbundle` + `openlore import` | CI 顶部把冷索引换成**验证导入**：import 会对着 checkout 的 commit 校验、追一段有界的 clean-ancestor delta，证明不了安全就透明回退到 rebuild，所以可以无条件跑 |
| `openlore analyze --shard <pkg>`（可重复） | monorepo 分片：保留整张图并重解跨包 caller，但**不发布仓库级 freshness 指纹**、不重建仓库级产物；分片新鲜度与显式 stale 前沿记在 `.openlore/analysis/workspace-shards.json`；无既有索引时改为**披露式全量分析** |
| `verify_change`（opt-in `--preset verify`） | pre-commit **action receipt**：把 diff 信号压成一份按严重度排序的清单，每项点名主体、产出它的 check、严重度与事实（`nextAction`）外加要跑的测试。**advisory、grader-not-author**：只说该修什么、该跑什么，不跑不改 |

## 反面:LLM 在 hot path 的危害

| 症状 | 后果 |
|---|---|
| 每次 `orient()` 都调 LLM | 单次 1-3 秒 × N 次/任务 = agent 慢 + token 烧 |
| LLM "X 在 src/foo.ts" 报错位置 | agent 编辑失败 / 文件不存在 |
| LLM 答不出报"可能 stale" | agent 不知道是真 stale 还是 LLM 不会 |
| LLM 服务 down | hot path 全瘫,CI 红屏 |
| benchmark 不可重放 | 模型一升,赢变亏,无法 A/B |
| 私有代码 + LLM | 保密违规,法律风险 |

## 推广:任何"agent infra 工具"的 hot path 准则

```text
[ ] hot path 不调 LLM
[ ] hot path 不调外网(API / SaaS)
[ ] hot path 同一 query 同答案
[ ] hot path 每次 < 100ms(本地算)
[ ] 显式失败语义(stale / not-found / unresolved)
[ ] LLM 只在 cold path opt-in,且必须 fallback 到无 LLM 路径
[ ] schema / 描述输出 deterministic,顺序固定 → KV-cache 友好
[ ] benchmark 在模型升级后仍可重放
```

## 与 vault 已有架构的关系

- **claude-mem**:PostToolUse **async** hook(不阻塞主交互)+ 失败可降级 + 本地 [[entities/sqlite|SQLite]]（bun:sqlite + WAL + FTS5 + 本地 embedding，**Chroma 已移除**）——已经是 async 旁路而非 hot path 阻塞。OpenLore 是把同一原则推到更底层(graph)。
- **treehouse**:`get --lease` / `prune` / `destroy` 全是 hot path 操作,纯文件系统,无网络依赖。同源思路。
- **agent-os 五层**:Knowledge Memory 层应该是确定性 fact layer(OpenLore);Semantic Memory 可以是 claude-mem 这种轻量概率层;二者在 hot/cold 上的取舍不同。

## 上游自身的一处不一致（2026-12-23 核实）

`docs/ci-cd.md` 的 GitHub Actions 示例写 `node-version: '20'`，但 `package.json` 的 `engines.node` 是 `^22.22.0 || >=23.5.0`。照抄示例会装不上。**未抄进本页的 CI 片段**。

详见 [[concepts/deterministic-agent-memory]] 与 [[concepts/static-analysis-knowledge-graph]]。

## 相关

- [[entities/openlore]] —— 实现
- [[concepts/deterministic-agent-memory]] —— 为什么这层必须是确定性
- [[concepts/static-analysis-knowledge-graph]] —— hot path 的算法骨架
- [[concepts/commit-gate-guardrails]] —— decision gate 在 hot/cold 之间
- [[concepts/claude-mem-memory-architecture]] —— 异步概率记忆的互补方案
- [[concepts/agent-operating-system]] —— 五层框架
- [[entities/treehouse]] —— 同思路的另一基础设施
- [[concepts/image-to-threejs-reconstruction-pipeline]] —— 同原则：确定性脚本强制、模型只做视觉判断
- [[synthesis/concepts-database-as-platform × concepts-no-llm-hot-path]] — synthesis: 两种「以简驭复」原则的同构性
