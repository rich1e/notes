---
title: "DeepSeek Harness (dsh) — Plugin-Based Agent Harness"
category: entities
tags:
  - deepseek
  - agent-harness
  - typescript
  - cordis
  - entity
summary: "DeepSeek-AI 开源 agent harness（命令行工具 dsh），MIT 许可，root 版本 0.3.0-rc.4，基于 vendored Cordis 的「everything is a plugin」架构，TypeScript + pnpm monorepo，55 个 package group + CLI / Web / Electron Desktop / JSON-RPC / ACP 入口，仍在 developer preview。"
sources:
  - "https://github.com/deepseek-ai/deepseek-harness"
  - "https://github.com/deepseek-ai/deepseek-harness/blob/master/AGENTS.md"
  - "https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/README.md"
source_url: "https://github.com/deepseek-ai/deepseek-harness"
created: "2026-08-14T01:28:00Z"
updated: "2026-12-21T09:19:17Z"
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.78
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream README + AGENTS.md + packages/README.md + package.json (0.3.0-rc.4) on 2026-12-21"
tier: supporting
relationships:
  - target: "[[entities/cordis]]"
    type: uses
  - target: "[[concepts/cordis-plugin-framework]]"
    type: related_to
---

# DeepSeek Harness (dsh) — Plugin-Based Agent Harness

> DeepSeek-AI 开源的 **agent harness**（命令行 `dsh`），MIT 许可，基于 vendored [Cordis](https://github.com/cordiverse/cordis) 框架。「everything is a plugin」架构 — 模型适配、工具注册、session log、agent 循环本身**全部是可替换的 plugin**。

## 关键事实

| 维度 | 值 |
|---|---|
| **版本** | root `package.json` = **`0.3.0-rc.4`**;README 仍明示 **developer preview**「THERE WILL BE COMPATIBILITY-BREAKING CHANGES」 |
| **许可** | MIT + THIRD_PARTY_NOTICES.md 披露 |
| **运行时** | Node.js **`^24.22.3 \|\| >=26.13.1`**(2026-12-21 修正;旧版页写 `^22.19 \|\| >=24`)|
| **包管理** | **pnpm@11.28.5** + workspaces:`vendor/*`、`vendor/im/*`、`packages/*/*`、`native/system`、`native/system/packages/*`、`apps/*`、`website` |
| **语言** | TypeScript(strict + noImplicitAny),ESM everywhere;root devDeps 用 `typescript ^6.0.3`,并另有 `typescript7 npm:typescript@7.1.0-beta` 与 `tsrs 7.1.0-beta.tsrs5` |
| **package group** | **55 个**(2026-12-21 修正;旧版页写 24 个)—— 见下方完整表 |
| **vendor/** | 内嵌 Cordis 源码,**已 rescope 并发布**;harness 包在 peer/devDependencies 里声明 `@deepseek-ai/cordis` |
| **入口** | `dsh` CLI profile:`web` / `headless` / `acp` / `jsonrpc` 等;**另有 Electron Desktop app**(`@deepseek-ai/dsh-desktop`,macOS arm64/x64 + Linux x64 打包) |
| **文档站** | `https://deepseek-harness.github.io/deepseek-harness/` |
| **默认分支** | **`master`**(不是 `main`)—— 旧版页的 `blob/main/AGENTS.md` 链接是死链 |
| **安全** | 运行前先读 `SAFETY.md` |

## 运行方式

```sh
# npm
npx @deepseek-ai/dsh web    # Web UI @ http://127.0.0.1:3080

# 从源码
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build      # 准备仓库 artifacts
pnpm dsh web        # 用已构建的 artifacts,不重新 build
```

**2026-12-21 补充**:

- 本地启动时 `npx @deepseek-ai/dsh web` **会自动用默认浏览器打开** UI;**SSH 启动只打印 host URL**(转发地址归 SSH client / 编辑器管);`--no-open` 只起 server 不开浏览器
- `pnpm run dev:web` 在**一个终端里**完成 build + serve + 源码改动重建 client bundle;`make help` 列出对应的 Web / Desktop Make target
- **Application launch 规则**:只有 `dsh` profile 能启动受支持的 Node app;**package bin、demo、公开 SDK argv escape 一律禁止**

## 运行方式

```sh
# npm
npx @deepseek-ai/dsh web    # Web UI @ http://127.0.0.1:3080

# 从源码
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

## Package Groups（55 个,2026-12-21 修正）

权威来源是 `packages/README.md` 的 group 表(不是 AGENTS.md)。**每个 package 恰好属于一个 group;新 package 进已有 group,新 group 要同时更新自己的 README 和这张表。**

### 脊柱与运行时

| Group | 角色 |
|---|---|
| `core/` | Product API spine:sessions、prompts、tools、agent services、具体 loop |
| `api/` | Remote BFF assembly + Typert RPC gateway |
| `typert/` | Type graph generation、artifact loading、runtime registry |
| `boot/` | Shared app-bin boot glue |
| `host/` | Web GUI host services、目录选择、application launch、plugin inventory、product telemetry |
| `client/` | Web-GUI 浏览器半边:shell、wire、object services、slots、`ui-*` plugins |
| `shared-texture/` | 共享 GPU texture 与到 Desktop 的原生帧转发 |

### 会话与状态

| Group | 角色 |
|---|---|
| `session/` | Durable session data plane:persistence seam + backends、projection seam、log-backed titles、session reporting |
| `session-query/` | Session retrieval:logical corpus、bounded reads、lineage、semantic filtering、SQLite full-text search |
| `storage/` | Non-session storage hub + backends + domain form |
| `workspace/` | Workspace entity |
| `goal/` | 同会话 goal 持久化与生命周期 |
| `schedule/` | Host 拥有的定时 follow-up |
| `feedback/` | 人类反馈捕获与命令 |
| `telemetry/` | 共享 Cordis OTel reporting channels |
| `identity/` | 共享匿名身份 |
| `account/` | DeepSeek 账号登录与 Host-only 请求凭据 |
| `settings/` | User-settings seam + file-backed provider |
| `credentials/` | Credential-reference / credential-record seam + env-over-`.env` provider + 会问人的授权流程 |
| `attachment/` | Durable attachment identity、校验、本地 content-addressed 存储 |
| `spill/` | Spill capability:storage seam、local impl、tool-result spill policy |

### 模型能力

| Group | 角色 |
|---|---|
| `llm/` | LLM capability family:抽象 service + provider adapters |
| `compaction/` | Compaction capability:Service Definition + basic provider + command Consumer |
| `context/` | Model-visible request context:workspace instructions、time context、references |
| `subagent/` | Subagent capability:provider-registry contract + model-facing delegation tools |
| `team/` | Team coordination:共享 task board + model-facing task tools |
| `jobs/` | 通用 background-job runtime + model-facing job control tools |
| `todo/` | model-facing `todo_write` 工具 + opt-in stale-list 更新提醒 |
| `plan/` | Plan 协作状态,带直接入口命令与受审出口 |
| `preset/` | 从 preset `cordis.yml` 做 per-session agent 组合 |
| `guard/` | Loop-hygiene guard:advisory repeat-call 提醒 + `tools/execute` deadline enforcer |
| `extensions/` | Agent runtime 自我修改:live plugin/service 检视 + 模型写的 mount/unmount(旧名 `self-modification/`) |
| `experimental/` | 评估中的能力,有自己的 status 与支持策略 |

### 执行与沙箱

| Group | 角色 |
|---|---|
| `shell/` | Bash capability:executor seam、local impl、model-facing tools |
| `subprocess/` | Subprocess capability:Service Definition + local process-tree provider |
| `terminal/` | 持久 PTY service,owner-scoped session + local shell backend |
| `ssh/` | POSIX 远程连接,配对的 filesystem / subprocess / sandbox provider |
| `ptc-runtime/` | PTC execution capability:Service Definition + sandboxed Node provider + PTC mode Consumer |
| `sandbox/` | Process-confinement seam;**bwrap / Landlock / Seatbelt** backends |
| `fs/` | Filesystem capability:seam、local impl、model-facing file tools、discovery tools |
| `lsp/` | LSP capability:seam、generic stdio provider、`lsp` 工具 |
| `computer-use/` | macOS / Windows 原生 computer use、窗口预览、独立 MCP profile |
| `browser-use/` | Exclusive named browser-provider registration |
| `deliverables/` | Turn deliverables:显式文件投递 + 记录的 workspace 变更 |

### 外部能力

| Group | 角色 |
|---|---|
| `web/` | Web capability:seam、search/fetch providers、model-facing web tools |
| `skill/` | Skill capability:provider registry、local provider、model-facing catalog/loader |
| `connector/` | 通过既有 capability 接第三方服务的 plugin |
| `mcp/` | 外部 Model Context Protocol server 暴露为原生工具 |
| `document/` | 共享 Host Office 渲染 / 转换 / 重算、Office 工具、Kit engine 解析 |
| `bundle/` | 可安装的 `dsh --profile` patch layer |
| `sdk/` | Out-of-process SDK:JSON-RPC 协议 + TypeScript client/server |
| `acp/` | Automation-only Agent Client Protocol server |
| `interaction/` | Human-collaboration plane:approval/interaction seam、permission preset、commands、ask-user 工具 |

### 基础设施

| Group | 角色 |
|---|---|
| `test-support/` | 测试基础设施(testkit、replay、Loader smokes)(旧名 `support/`) |
| `util/` | 跨 group 共享的底层工具与纯数据 package 列表(`Branded<B>`、home/path helper、timeout、retention、official bundle 列表) |

### 相对旧版页（24 个）的变化

**已不在 group 表里**:`e2b/`(E2B POC,已被 `sandbox/` + `ssh/` 取代)、`workflow/`、`hooks/`(Claude Code / Codex hook bridge)、`examples/`(demo bundles)、`support/`(→ `test-support/`)。

**新增**:`goal`、`schedule`、`feedback`、`telemetry`、`ssh`、`ptc-runtime`、`computer-use`、`browser-use`、`sandbox`、`deliverables`、`connector`、`team`、`jobs`、`experimental`、`document`、`attachment`、`spill`、`mcp`、`session-query`、`account`、`storage`、`workspace`、`shared-texture`、`host`、`client`。

### 依赖规则与 README 契约

- **Extension plugin 只依赖 Service Definition,绝不依赖具体 provider。** `dsh-agent-loop` 可替换;UI / hook / tool plugin 用 `dsh-agent`。组合 bundle 可以依赖 spine plugin
- 用 `pnpm run gen-module-graph` 按需生成 peer 依赖图(`--out <path>` 写文件)
- **每个 package README 必须覆盖** purpose、configuration、extension points、**Model Experience**(除非在 model-agnostic omission allowlist 里),并且必须带 `## Known Limitations and Deferred Work`(或走 allowlist)
- **Release expectations**:product group 有维护中的产品角色,但**公开 API 仍是 pre-stable**。**Experimental 状态与「是否发布 / 安装 / 可选投递」无关**。非实验的 runtime package 必须有产品用途或显式 package classification

→ 完整 package hierarchy 见 [[references/dsh-package-hierarchy]](该页仍按旧的 24 group 口径,需同步)

## 开发约定（来自 AGENTS.md）

### 核心原则

1. **「everything is a plugin」** — 无 privileged core；每个贡献通过 `ctx.effect()` / `ctx.on()`
2. **Registrations are effects** — registry `register()` 返回 disposer；plugin unload 时自动 unwind
3. **Runtime invariants assert owned relationships** — 检查 authoritative event streams 或 mutable data，不靠 service 存在与否
5. **Typed events use declaration merging** — `SessionEventMap` 默认 required-on-read
6. **Switch on discriminant tags** — 关闭 union 末尾用 `assertNever`
7. **Waterfall listeners MUST call `next()`** — 不调就 short-circuit 链路
8. **Model-visible ⟺ logged** — 任何到模型的内容必须能从 session log 重建
9. **Plugins, not loop changes** — 新行为在文档化的 extension points
10. **Capability seam 三件套** — Service Definition / Service Provider / Consumer 必须完整
11. **Explicit > implicit at package boundaries** — `resolve(request): Spec` 显式步骤
12. **No hardcoded tunables in plugins** — 部署相关用 Config 字段
13. **Misconfiguration fails loud** — 永远不静默跳过缺失的引用
14. **Branded opaque cross-boundary ids** — `Branded<B>` from `dsh-brand`

### CI Gates（`pnpm run`）

| 命令 | 作用 |
|---|---|
| `pnpm run test` | `build:native-system && vitest run`(2026-12-21:先建 native system) |
| `pnpm run test:coverage` | **CI coverage gate**(`build:native-system && vitest run --coverage`);另有 `test:coverage:partitioned` / `test:coverage:merge-shards` 分片 |
| `pnpm run test:e2e` | real-API 测试(`vitest.e2e.config.ts`) |
| `pnpm run test:snapshot` | keyless recorded-session replay;`-t <name>` 过滤。配套 `test:snapshot:record`(`DSH_SNAPSHOT=record`)/ `test:snapshot:refresh`(`DSH_SNAPSHOT=refresh`) |
| `pnpm run test:expected` | 另一套 expected-output 套件;`test:expected:refresh` 用 `DSH_SNAPSHOT=refresh` |
| `pnpm run test:web` / `test:web:built` / `test:web:ci` / `test:web:perf` / `test:web:stress` / `test:web:refresh` | Web 快照与性能/压力套件 |
| `pnpm run test:bench` / `test:bench:built` / `test:bench:memory` | benchmark 套件与内存压力 bench |
| `pnpm run test:gui` | `vitest run packages/client packages/host` |
| `pnpm run test:docs` | 快速 doc gate(`run-gates.ts doc-quick`) |
| `pnpm run typecheck` | `build.ts --scope typecheck`;另有 `typecheck:cross-check`、`typecheck:contracts-ready` |
| `pnpm run lint` | `compile-referenced-projects.ts host-contracts` + `run-oxlint.ts .`(oxlint) |
| `pnpm run duplication` | `jscpd --config .jscpd.json packages scripts` |
| `pnpm run build` | `build:artifacts` + `build:check` **并发**;`build:official` 带 `--profile official` |
| `pnpm run hygiene` | `run-gates.ts hygiene` —— **2026-12-21 修正:已经不用 knip**(package.json 里 0 处 knip),现在是 publint + workspace/package/dependency + NodeNext consumer 检查 |
| `pnpm run doc-sync` | 完整 doc + website build gate |
| `pnpm run dev:web` / `dev:desktop` | 先 `build:artifacts` 再启动;`start:*` 跳过 build;或用 `make web\|dev-web\|desktop\|dev-desktop\|build` |
| `pnpm dsh --profile headless "task"` | 从源码跑(需要 `DEEPSEEK_API_KEY`) |
| `pnpm run check:windows-wine` | **只在诊断已知 Windows 失败时跑**(需要 wine;CI 拥有这个信号) |
| `pnpm run check:ci:*` | CI gate 矩阵,全部经 `scripts/run-gates.ts`:`ci-primary` / `ci-artifacts` / `ci-bench` / `ci-bench-prebuilt` / `ci-build` / `ci-consumers` / `ci-consumers-prebuilt` / `ci-coverage` / `ci-coverage-shard` / `ci-lint-contracts-ready` / `ci-linux-primary` / `ci-snapshot` / `ci-static` / `ci-unit` / `ci-web-snapshot-prebuilt` / `ci-windows-blocking` / `ci-windows-complete` / `ci-windows-observational-ready`;另有 `check:all` / `check:i18n` / `check:node-compat` |

**重要**:CI coverage gate 是 `test:coverage` 而非 `test`。

**本地跑检查的规矩**(AGENTS.md「Run relevant checks locally」):

- 推送前走 `dsh-pre-push-checks` skill,**只报告实际跑过的命令**
- **绝不默认跑全套,也不为 commit / push 重复跑已通过的检查**。CI 拥有穷尽覆盖与平台矩阵;只有显式要求、为诊断 CI、或变更确实仓库级时才在本地全量预演
- 按 surface 匹配证据:focused behavior test、model/user-output snapshot、doc 用 `doc-sync`、已发布路径用 built smoke、provider 用 real-API e2e
- 开发时用 `build:artifacts`;**声称完成前**必须在最近一次 `build:artifacts` 之后跑 `build:check`(或直接 `build`)
- **Web 浏览器自动化与 GIF 录制**:用 `pnpm dsh web --patch apps/web/tests/pin-browse-picker.overlay.yml` 启用 in-page 目录选择器;只有明确要测原生 picker 行为时才省略这个 override

## Pre-stable API 与已发布 Session 数据（2026-12-21 修正）

> **旧版页引用的「Pre-release stance」小节已从 AGENTS.md 消失** —— 原文「Remove this section at the first tagged release. With no external consumers, prefer the correct foundation over compatibility shims.」在当前 AGENTS.md 里**已不存在**。root 版本现在是 `0.3.0-rc.4`,但 README 仍自称 developer preview。

取代它的是 **「Pre-stable APIs and released Session data」** 一节:

- 公开 API 是 **pre-stable**;改了就要**更新每一个 consumer**
- 遵循 `docs/session-format-status.md` 的 version/status 与 `docs/cookbook/reviewing-persistence-type-changes.md` 的 type acknowledgements
- **相邻迁移**可以加一个带版本号的继任者,但**绝不移动、覆盖或删除已提交的 generation**;前身既不意味着 fallback 也不意味着降级支持
- **SQLite 用单调 `SCHEMA_VERSION`**
- 每个外部可感知的 breaking change 要**立即**记进 upgrade guide(`.agents/skills/dsh-create-upgrade-guide/SKILL.md`)

## Cordis 框架背景

dsh 完全基于 vendored Cordis（框架名 =「Core Dispatch System」）：

> "Cordis: plugins contribute services, typed events, and reversible effects to a shared context. Every part of the product is a plugin, including the model adapter, the tool registry, the session log, and the agent loop itself."

- [Cordis 论文](https://arxiv.org/abs/2608.25512) — _A Programming Paradigm for Spatiotemporal Composability_(README 现在直接引 arXiv;旧版页引的 `github.com/cordiverse/paper` 也仍可用)
- `vendor/` 是 pinned source copies（manifest 含 upstream SHAs），**已 rescope 并发布**
- vendor 与 native 的 workspace 依赖用 **`workspace:~`**,DSH 自己的包用 **`workspace:*`**
- `cordis.yml` 里用 **`!!js`**(绝不用 `!js`);Raw/Web 的裸 plugin 必须出现在其 resolver manifest 的 `dependencies` 里,`verify-cordis-config` 强制
- **`pnpm run gen-module-graph`** 按需生成 peer 依赖图

→ 详细机制见 [[concepts/cordis-plugin-framework]]

## 文件组织（顶层）

```
vendor/      Vendored Cordis（vendor/README.md）
packages/    @deepseek-ai/dsh-<pkg>，位于 packages/<group>/<pkg>/（权威 group map: packages/README.md）
apps/        Shipped CLI、Web frontend、Electron Desktop apps
python/      Python SDK/runtime（python/README.md）
native/      @deepseek-ai/node-addon-system 源（native/README.md）
benchmarks/  Performance gates（benchmarks/AGENTS.md）
.agents/     Agent workflows + Agent Notes（.agents/notes/README.md）
docs/        Documentation（docs/AGENTS.md）
scripts/     Gates and generators（scripts/AGENTS.md）
website/     VitePress documentation projection（website/AGENTS.md）
```

**2026-12-21 修正**:相对旧版页,**新增 `apps/`(CLI + Web frontend + Electron Desktop)与 `benchmarks/`**;**顶层不再有 `examples/`**(它是 `packages/examples/` 下的 group,而该 group 现在也不在 group 表里了)。`native/` 的包名从 `node-addon-landlock-run` 变成 **`node-addon-system`**。

**Windows 打包/签名**必读 `apps/desktop/windows-signing/README.md`。

## 开发约定（2026-12-21 新增条目）

除旧版页已有的 14 条核心原则外,AGENTS.md 现在还要求:

- **Trust TypeScript at typed same-process boundaries** —— 不要为静态接口已经保证的值加运行时校验、fallback 或 hostile-input 测试;**只在 parser/config、queued、model/tool JSON、durable/file、worker、process、wire 这些边界做校验**
- **No new assertions to `unknown`** —— `as unknown` / `<unknown>` 都不行,保持或降低既有 legacy baseline;检查器 `scripts/verify-no-unknown-casts.ts`
- **Source plane vs artifact plane, never mixed** —— 静态 gate 与测试通过 tsconfig `paths` 解析到 `src` 并在干净树上通过;消费已构建 `lib/` 的 gate 必须声明该依赖
- **Keep compiler faces explicit** —— 同时有 Host 与 Client program 的 package 暴露 face-specific leaf config 与 solution-only root;仓库级 program seed 一个 face config,**绝不 seed root solution**
- **Error handling** —— 用 typed、structured failure 与 localized、actionable report。**Coded error 与预期 tool 失败用 `HarnessError`**;定义处理归属、containment 与失败保证;停止依赖的工作并显式报告不可信状态或未知结果
- **空 `catch` 必须点名错误**并说明原因,`try` 只包一条语句;检查器 `scripts/verify-empty-catch.ts`
- **Ban `prove` + `nance`**;检查器 `scripts/verify-concrete-terms.ts`
- **Client UI copy 归 locale 所有** —— 产品文案走 typed dictionary 与 `t` 或 localized primitive prop;`verify-client-ui-i18n` 拒绝硬编码文案。英文文案(含 plugin 标题)用 **sentence case**
- **Both SDKs project the loop** —— agent-loop、session-lifecycle、`SessionEventMap` 的改动要在**同一个 PR 里同时更新 TypeScript 与 Python SDK 的 expected output**;`pnpm run test` 两个都不覆盖
- **每个非平凡的 model- 或 product-user-visible 变更都要更新 keyless recorded-session snapshot**;`snapshots/AGENTS.md` 把顶层树留给 session-driven case
- **文件末尾恰好一个换行**;pre-commit 与 CI 用 `git diff --check` 把关
- **PR label**:一个 PR 一个 `kind/*`,所有 material 的 `area/*`,加原生 Issue Type
- **Prefer maintained dependencies over hand-rolling** —— 当它真的能删掉自有代码与测试时
- **Design complete capability seams**;只有角色独立演进时才拆
- **Secret**:绝不提交凭据。real-API 测试与 demo 从环境或 root `.env` 读 `DEEPSEEK_API_KEY` 与可选 `DEEPSEEK_BASE_URL`

## 社群与引用

- 反馈 / bug 走 [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions)
- plugin 仓库加 [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic 便于发现
- [DeepSeek Harness Discord](https://discord.gg/4MrtZUhpxg)
- 引用 bibtex:`@misc{deepseek-harness2026, title={DeepSeek Harness: Everything is a Plugin}, author={DeepSeek-AI}, year={2026}, publisher={GitHub}}`

## 与 vault 已有页面的呼应

- [[entities/cordis]] — vendored framework（vault 暂无，新页将补）
- [[concepts/ai-agent]] — dsh 是 agent 框架的工业实现
- [[concepts/deterministic-agent-memory]] — dsh 的 session log = 跨会话持久化的工程实现
- [[concepts/capability-seam]] — dsh 的核心抽象（三件套：Service Definition / Provider / Consumer）
- [[references/kimi-k3-official-blog]] — Kimi K3 也是 Moonshot 的 agent 路线，与 dsh 同类

## Open Questions

1. **dsh 与 Claude Code / Codex CLI / Gemini CLI 的关系** — 竞品 / 互补 / 同源？^[ambiguous]
2. **何时去掉 pre-stable 状态** — root 已是 `0.3.0-rc.4`,README 仍自称 developer preview;AGENTS.md 的「Pre-release stance」小节已删除 ^[ambiguous]
3. **沙箱后端** — `sandbox/` group 现在明确是 **bwrap / Landlock / Seatbelt** 三后端;`native/` 从 `node-addon-landlock-run` 变成 `node-addon-system`。旧版页问的「macOS / Windows 等价物」已由 **Seatbelt(macOS)** 回答,Windows 侧仍待查 ^[inferred]
4. **Typert RPC gateway 的类型传播** — TypeScript 之外的客户端（Python SDK）如何处理 ^[ambiguous]
5. **`hooks/` group 去哪了** — 旧版页列的「Claude Code / Codex hook bridges + wire-protocol library」不在当前 group 表里;是并入 `connector/` / `extensions/` 还是删了,未查 ^[ambiguous]

## 相关页面

- [[entities/cordis]] — 框架本体
- deepseek-ai — 母公司
- [[concepts/cordis-plugin-framework]] — dsh 的架构基础
- [[concepts/capability-seam]] — 三件套抽象
- [[references/dsh-package-hierarchy]] — 24 个 package group 全景
- [[skills/deepseek-harness-dev-loop]] — 开发 loop 操作 skill

## Related

- [[synthesis/concepts-cordis-plugin-framework × entities-deepseek-harness]] — synthesis
