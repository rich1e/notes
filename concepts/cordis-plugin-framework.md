---
title: "Cordis Plugin Framework — Service/Event/Effect 三件套"
category: concepts
tags:
  - cordis
  - plugin-framework
  - typescript
  - registry
  - concept
summary: "Cordis 4.0.0-rc.16 插件框架三件套：Service（ctx.<key> 共享服务，无 ctx.get）/ Typed Events（cascade / emit / emitAsync / bail / bailAsync 五种 dispatch）/ Reversible Effects（注册即 disposer）。dsh 基于它实现「everything is a plugin」，agent loop 本身也是 plugin。"
sources:
  - "https://github.com/cordiverse/cordis"
  - "https://github.com/deepseek-ai/deepseek-harness/blob/main/docs/architecture.md"
  - "https://github.com/deepseek-ai/deepseek-harness/blob/main/docs/glossary.md"
created: "2026-08-14T01:28:00Z"
updated: "2026-12-21T09:33:11Z"
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.7
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream https://github.com/cordiverse/cordis (4.0.0-rc.16) and https://github.com/deepseek-ai/deepseek-harness (docs/cordis-primer.md, docs/architecture.md, docs/glossary.md) on 2026-12-21"
tier: supporting
relationships:
  - target: "[[entities/cordis]]"
    type: derived_from
  - target: "[[entities/deepseek-harness]]"
    type: extends
  - target: "[[concepts/capability-seam]]"
    type: related_to
---

# Cordis Plugin Framework — Service/Event/Effect 三件套

> Cordis 是 dsh 的 vendored 框架基础。其核心抽象：services（共享命名服务）、typed events（类型化事件流）、reversible effects（可逆注册）。

## 版本与稳定性（2026-12-21 复核）

| 项 | 值 |
|---|---|
| npm 包 | **`cordis`**（v4 起改名，v3 是 `@cordisjs/core` 3.18.1） |
| 当前版本 | **4.0.0-rc.16** |
| 自述 | "A Meta-Framework of Spatiotemporal Composability" |
| 稳定性 | README 明写 **"under active development. The API is not yet stable and may change without notice."** |
| 论文 | _A Programming Paradigm for Spatiotemporal Composability_ [arXiv:2608.25512](https://arxiv.org/abs/2608.25512)，配套仓库 `github.com/cordiverse/paper` |
| 官方文档 | [cordis-primer](https://deepseek-harness.github.io/deepseek-harness/reference/cordis-primer)（托管在 dsh 文档站，"official documentation is still under construction"） |
| 仓库 | monorepo，workspaces = `external/*` + `packages/*` + `packages/fs/*` + `packages/server/*`；根 README 只是指向 `packages/core/README.md` 的符号链接 |
| 工具链 | oxlint（lint）、yakumo + esbuild + tsc（build）、vitest（test）、`@cordisjs/unyaml`、`@cordisjs/tsx` |
| core 依赖 | `cosmokit ^1.8.1` + `@standard-schema/spec ^1.1.0` |
| core 可选 peer | `@cordisjs/fs ^2.0.0-rc.3`、`@cordisjs/fs-node ^1.0.0-rc.1`、`@cordisjs/include ^2.0.0-rc.3`、`@cordisjs/spec ^1.0.0-rc.1` |
| License | MIT |

**`packages/core/src` 只有 7 个模块**：`context.ts` / `events.ts` / `fiber.ts` / `reflect.ts` / `component.ts` / `service.ts` / `utils.ts`。

## 三件套

### Service — 共享上下文中的命名服务

```typescript
// 定义:abstract class,不是 interface
class ShellExecutor extends Service {}

// 注册:component 可以是 function / class / 带 apply(ctx) 的 object
ctx.plugin(ShellExecutor, { /* impl */ });

// 使用:按 key 拿,不按 class 拿
const shell = ctx.shell;          // ServiceRegistry 用 Proxy 暴露 ctx.<key>
await shell.run('ls -la');
```

**约定**：
- `Service` 是 **abstract class**（不是 TypeScript `interface`）— 这样可以承载状态 + 类型注册
- `ctx.<key>` 命名（小驼峰 → 复数：`ctx.tools`, `ctx.agents`）
- 可以是「纯抽象类」如 `ShellExecutor`，也可以是「具体注册表」如 `WebRuntime`

**cordis 4 的 `Service` 真实签名**（`packages/core/src/service.ts`）：

```typescript
export abstract class Service<out T = never> {
  constructor(protected ctx: Context, name: string)   // 实例自己 provide 到 ctx[name]
  static readonly init: unique symbol                // 构造后的可选实例方法,返回值收为 effect
  static readonly check: unique symbol               // @experimental 可用性谓词,admit 前在依赖方 ctx 求值
  static readonly invoke: unique symbol              // @experimental 让 service 可调用
  static readonly metadata: unique symbol            // @experimental 幻影 intercept 元数据类型参数 T
  static readonly extend: unique symbol              // @experimental 派生继承实例
  static readonly mergeIntercept / resolveIntercept  // @experimental 拦截元数据合并/解析
  static [Symbol.hasInstance](instance)              // 自定义 instanceof(兼容 proxy)
}
```

**没有 `ctx.get()`**。`ServiceRegistry`（`reflect.ts`）只有 `provide(name, value?, check?)`、`accessor(name, options)`、`namespace(name)`；`Context` 用 `ServiceRegistry._handler` 这个 Proxy 把 `ctx.<key>` 接到 registry。primer 的原话：**"other plugins find services via key instead of importing a concrete implementation."**

**`inject` 表达加载顺序**（primer 的第三条 idea）：plugin 声明依赖的 service，cordis 等那些 service 存在才挂载它 —— 加载顺序由 service 依赖表达，不靠手工 boot 序列。

```typescript
// 数组形式
{ inject: ['llm', 'tools'], apply(ctx) { /* ... */ } }
// 或用 Inject 装饰器:类上追加 static inject map;方法上延后到 ctx.inject() 直到依赖可用
@Inject('llm')
```

### Typed Events — 类型化事件流

dsh 用 TypeScript declaration merging 给每类事件定义类型化 map：

```typescript
// 在文件 declare.ts 中
declare module '@deepseek-ai/dsh' {
  interface SessionEventMap {
    'session/start': SessionStartEvent;
    'session/end': SessionEndEvent;
  }
}
```

**3 种事件语义**：

| 类型 | 调用模式 | 用途 |
|---|---|---|
| **Waterfall** | listener MUST call `next()` | 拦截 + 改写（`agent/pre-step`、`tools/execute`）|
| **Serial** | listener executes in order, no `next()` | 通知类（`agent/turn-stopping`）|
| **Registry-subject** | unfiltered dispatch | 容器自身变化（工具被注册 / 移除）|

→ 不调 `next()` 的 waterfall listener = short-circuit 链路（默认拒绝 / 跳过）

#### ⚠️ cordis 4 已把 dispatch 方法改名（2026-12-21 核对源码）

上面这张表是 **dsh 侧的概念分类**，cordis 4.0.0-rc.16 的 `packages/core/src/events.ts` 已经把其中三个方法标了 `@deprecated`：

| 旧名（deprecated） | 新名 | 语义 |
|---|---|---|
| `waterfall()` | **`cascade()`** | 最后一个参数是 `next` continuation；listener 从最外层往里包 |
| `parallel()` | **`emitAsync()`** | 所有 listener 并行，返回 `Promise<void>` |
| `serial()` | **`bailAsync()`** | 顺序 await，取第一个 non-nullish 返回值 |
| — | `emit()` | 同步通知全部 listener，**无返回值** |
| — | `bail()` | 同步顺序，取第一个 non-nullish 返回值 |

**`EventEmitter.Method` 类型别名**目前是 `'on' | 'once' | 'emit' | 'emitAsync' | 'bail' | 'bailAsync' | 'cascade'`。dsh 的 cordis-primer 仍在用旧的五模式表（`emit` / `waterfall` / `parallel` / `serial` / `bail`），因为它描述的是 dsh vendored 的版本。

**各模式精确语义**：

- **`emit`**：同步派发给所有匹配 listener。**先到的 listener 抛错不会阻止后面的 listener** —— 错误被收集后一起作为 `AggregateError` 抛出。
- **`bail`**：同步按注册顺序，直到某个 listener 返回 non-nullish；返回第一个 non-nullish，全无则 `undefined`。
- **`bailAsync`**：同上但逐个 `await`。
- **`cascade`**：listener 收到 `(...args, next)`，从**最外层**开始包住剩余链路；调 `next()` 进入下一个 listener，最终调到传入的回调；**不调 `next()` = short-circuit 剩余链路**。`next()` **调两次会抛 `Error('next() called multiple times')`**。

**「listener MUST call next()」需要放宽**：primer 明确说 "For single-decision events, short-circuiting is the design" —— 拥有决策权的 policy listener 可以不调 `next()` 直接返回；只做标注/观察的 listener 才必须 delegate。`prepend: true` 用于必须抢在普通注册之前跑的 listener。

**异步问题已答**（原 Open Question 3）：dispatch 的 await 行为由模式决定 —— primer 的表里 `parallel` / `serial` 是 awaited，`emit` / `waterfall` / `bail` 不是。**`cascade` 不 await**。

**`on()` 的选项**：`EventOptions = { prepend?: boolean; global?: boolean }`（`global` 绕过 `[Context.filter]`，标了 `@experimental`）。`EventEmitter.Options` 另有 `label`（effect 标签前缀，默认 `'ctx'`）与 `register`（拦截 listener 注册，`next()` 走默认注册，不调就替换）。listener 注册走 `ctx.fiber.effect(...)`，owner context 的 fiber 卸载时自动摘除。

**registry-subject 不是 cordis 的 dispatch 模式** —— 它是 **dsh** 的概念。dsh glossary：「Events about a registry itself (a tool was added) are *registry-subject* and stay unfiltered.」cordis 侧的对应机制是 `[Context.filter]` + `global: true`。

### Reversible Effects — 可逆注册

```typescript
ctx.effect(() => {
  // 注册动作
  const handle = ctx.tools.register(myTool);
  // 返回 dispose
  return () => handle.dispose();
});
```

**关键性质**：
- plugin unload 时 effect 自动 unwind
- 无需手动管理 cleanup 顺序
- **runtime invariants assert owned relationships** — 不靠 service 存在与否判定状态，查权威 event stream

primer 的实践规则：**每个注册都应该有 disposer** —— 要么从 `ctx.effect()` 返回一个，要么用帮你做了的 cordis helper。**teardown 顺序重要时，把相关工作放进同一个 effect**，让 disposal 按预期顺序 unwind。注册也可以用 `ctx.on()`（listener 走 `fiber.effect`，owner fiber 卸载即摘）。

### Context 的三个派生能力（cordis 4 新增，原 Open Question 1 的答案）

```typescript
ctx.extend(meta?)                    // 子 context,meta 的 own property 遮蔽继承的,不改父
ctx.isolate(name, label?)            // 为 service name 造隔离 realm
ctx.intercept(name, config)          // 给 service 加拦截元数据,只影响其下的 component
```

`isolate(name, label?)`：该 context 之下对 `name` 的读 / 写 / provide 都解析到 `label`（省略时是全新 unique symbol）；**给两次 `isolate()` 传同一个 `label` 会把两个 realm 并起来**。`Service` 的默认 `[symbols.filter]` 就是比较 `ctx[symbols.isolate][name]`。

所以：**Cordis 原生没有 dsh 那种「agent scope」** —— 它有的是 **service 级别的 realm 隔离**（`isolate`）+ **拦截元数据**（`intercept`）。dsh 的 `agent-scope`（global vs scoped 两层、按对象身份比 scope key、shadowing、restriction）是 dsh 在 cordis 之上叠的语义，glossary 明确写「Two levels, flat: scoped registrations do not inherit down to subagents」。

另有 `ctx.std` —— 暴露 `std:*` service 的 namespace proxy。

## Capability Seam — 三件套的具体应用

一个 capability = Service Definition + Service Provider + Consumer 三件套：

| 角色 | 抽象 | 实现示例 |
|---|---|---|
| **Service Definition** | `class ShellExecutor extends Service {}` | `dsh-shell` 包 |
| **Service Provider** | 实际实现 | `dsh-bash-local` / `dsh-bash-sandbox` |
| **Consumer** | 注入服务的代码 | `dsh-tool-bash`（model-facing tool）|

> "A seam is a swappable capability with three roles; adding a capability means designing all three."

**示例**：`packages/shell` 的 canonical 三件套：
- `dsh-shell` 抽象 + `ctx.shell`
- `dsh-bash-local` 提供本地 bash
- `dsh-bash-sandbox` 提供沙箱 bash
- `dsh-tool-bash` 模型侧 tool

**换实现 → 整个产品跟着换**：

> "Filesystem and subprocess providers share one execution world, so pointing them at a remote sandbox moves Bash, PTY, and LSP with them, with no provider forks."

→ 这是 capability seam 的核心价值：**接口统一 = 整个执行栈可平移**

## 「没有 privileged core」的工程含义

dsh 把这个哲学贯彻到底：

> "There is no privileged core to patch: you extend dsh by mounting a plugin beside the others, and registrations are effects that unwind when their plugin unloads."

- **agent loop 本身也是 plugin** — `core/agent-loop` 提供默认 driver，但用户可以挂自己的 loop 替代
- **session log 也是 plugin** — `core/session` 是默认实现，但 fork 时可以替换
- **model adapter 也是 plugin** — 不同 LLM provider 共享 `ctx.llm` 接口

dsh architecture 原文（2026-12-21 复核，一字未改）：

> "Cordis is the framework under dsh: plugins contribute services, typed events, and reversible effects to a shared context. Every part of the product is a plugin, including the model adapter, the tool registry, the session log, and the agent loop itself, so each is replaceable from configuration."

## dsh 侧的补充事实（2026-12-21 复核）

- **profile 叠加**：多数出厂 profile 在 [`dsh-base`] 之上叠一个 app-mode bundle；`dsh-base` 贡献 model adapters / tools / persistence / sandbox 与 approval policy / settings / credentials / telemetry / Plugin Manager。standalone profile 不用 `dsh-base`，自己拥有完整显式树
- **HMR**：最终 YAML composition 决定 `dsh-hmr` 是否 watch 配置；没有它，改配置要重启才生效
- **waterfall 事件清单**：`agent/pre-step`、`agent/request`、`llm/stream` 与三个 `tools/*` 是 waterfall（listener 必须调 `next()` 委派）；`agent/turn-stopping` 是 serial，无 `next()`
- **durable vs live**：`turn/*`、`step/*`、`system/message`、`user/message`、`assistant/message`、`assistant/attempt`、`tool/*` 是 durable session event，其余是 live extension point。`agent/assistant-stream` 发 process-local 的 start / transient chunk / end 帧
- **AgentLoop 生命周期**：初始化失败会 rollback，排队工作前会 await serial 的 `agent/created`；shutdown 会取消并 await 进行中的工作（即使 queue cleanup 失败）才释放资源
- **dsh 现状**：developer preview，"THERE WILL BE COMPATIBILITY-BREAKING CHANGES"；`npx @deepseek-ai/dsh web` 起 Web UI（默认 `http://127.0.0.1:3080`）；引用条目 _DeepSeek Harness: Everything is a Plugin_（2026）

## 与传统 plugin / DI framework 对比 (^[inferred])

| 维度 | Cordis + Service | NestJS DI | Spring Bean |
|---|---|---|---|
| **生命周期** | 显式 effect + dispose | 装饰器 + module | 容器 |
| **Cleanup 语义** | **自动 unwind** | 手动 (OnModuleDestroy) | 自动 (DisposableBean) |
| **事件模型** | **Typed events + waterfall** | 无 | ApplicationEvent (basic) |
| **上下文共享** | shared `ctx` | DI by token | DI by type |
| **嵌套 composition** | profiles + bundles + patches | modules | @Configuration |
| **Goal** | 长期 plugin composition | 完整应用骨架 | 完整应用骨架 |

Cordis 的独特之处：**typed events + waterfall 语义 + 自动 unwind** 三件套，比传统 DI 更适合「agent 系统这种长期运行的 plugin 树」。

## 反向论证

| 误区 | 实际 |
|---|---|
| 「plugin 多了性能差」 | Service 是 lazy lookup；events 是 dispatch 优化 |
| 「没有 core 等于没有设计原则」 | 三件套就是设计原则 |
| 「effect dispose 一定会失败」 | dsh 的 `register()` 返回 disposer，标准模式 |

## Open Questions

1. ~~**Cordis 是否有「scope」概念？**~~ **已答（2026-12-21）**：Cordis 4 有 `ctx.isolate(name, label?)`（service 级 realm 隔离）、`ctx.extend()`、`ctx.intercept()`，但**没有** dsh 那种 agent scope。dsh 的 `agent-scope` 是它自己在 cordis 之上叠的两层 flat 语义（global / scoped，按对象身份比 scope key，scoped 不向下继承给 subagent）
2. ~~**Waterfall 与 interceptor pattern 的关系**~~ **已答（2026-12-21）**：primer 直接说 `ctx.waterfall` **就是** around-middleware（"is around-middleware"）。硬约束比 AOP interceptor 更严的地方是 `cascade()` 的 `next()` 调两次会抛错
3. ~~**Cordis 是否支持异步 event？**~~ **已答（2026-12-21）**：支持，但是**按模式**。`emitAsync`（旧 `parallel`）与 `bailAsync`（旧 `serial`）是 awaited；`emit` / `bail` / `cascade`（旧 `waterfall`）不是

## 相关页面

- [[entities/cordis]] — 框架本体
- [[entities/deepseek-harness]] — 主要使用方
- [[concepts/capability-seam]] — 三件套的具体应用
- [[concepts/agent-scope-hierarchy]] — scope 概念扩展
- [[concepts/turn-step-flow]] — event 在 agent 循环中的应用

## Related

- [[synthesis/concepts-cordis-plugin-framework × entities-deepseek-harness]] — synthesis
