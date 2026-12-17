---
title: "magpie 的 docs/ 体系：26 个文件怎么分工与互链"
category: references
tags: [ai-coding, ai-agents, documentation, reference]
sources:
  - "repo:github.com/yetone/magpie"
summary: >-
  magpie docs/ 的设计不是按代码结构，而是按读者分两层：根目录 6 份面向不同角色的流程文档，subsystems/ 19 份按子系统切的设计参考 + 1 份索引。单一真相、链接而非复制、与 PR 同生共死。
valid_from: 2026-12-17
provenance:
  extracted: 0.84
  inferred: 0.14
  ambiguous: 0.02
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T07:29:27Z
updated: 2026-12-17T07:29:27Z
relationships:
  - target: "[[concepts/subsystem-doc-four-sections]]"
    type: related_to
  - target: "[[references/magpie-agent-engineering]]"
    type: derived_from
  - target: "[[entities/magpie]]"
    type: related_to
  - target: "[[concepts/obsidian-large-markdown-renderer-oom]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/magpie-docs-inventory-2026-12-17|magpie-docs-inventory]]"
---

# magpie 的 docs/ 体系

26 个 markdown 文件 + 1 张截图，总量约 3.6MB。**分两层，但不是按代码目录分，而是按「谁在读」分。** 规模与互链数据见 [[_raw/_archived/magpie-docs-inventory-2026-12-17|清点快照]]。

## 一、设计方式：三条原则

### 1. 根目录面向角色，subsystems 面向结构

根目录 6 份文档各自服务一类人，彼此不重叠；`subsystems/` 才卖给代码结构。这与常见做法（一个 README 装所有事）相反：**入口文档回答「我该按什么规矩干活」，子系统文档回答「这块怎么运作」**。

### 2. 单一真相 + 链接而非复制

`subsystems/README.md` 明文规定：

> *"Keep each fact in one reference and link to it from agent instructions or other pages. Link to source files and named symbols rather than copying implementation details that change frequently."*

同一句话还有一条互补约束：**内部重构若保持契约不变，不需要改散文**。这两条合起来，让文档只在「契约变了」时才被迫更新。

### 3. 文档与 PR 同生共死，且不替代证据

- **Maintain**：改到职责 / 接口 / 状态转换 / 运行时路径 / 兼容规则 / 失败行为 → 同一个 PR 内更新对应参考。
- **Describe**：PR 要逐子系统写清可观察变化、触发条件、before/after，并链到实现与验证证据。
- **Review**：定位真实运行时路径 → 对比 base/head → 查契约是否进了对应参考、源码链接是否仍解析 → 查所引测试是否真覆盖该行为。
- **边界声明**：*"A documentation update alone does not prove the implementation."*

## 二、每个文件的作用

### 根目录（6 份，流程与契约）

| 文件 | 规模 | 作用 |
|---|---|---|
| `code-standards.md` | 332 行 | 写代码/审代码的硬性标准：变更包含什么、测试、**验收标准**、PR 审查、Go 与 GUI 规范、提交信息 |
| `contributors.md` | 125 行 | 社区 PR 政策：先查害（改 `.github/`、加遥测、读凭据等即停审）、什么直接关、署名规则、作者封禁 |
| `integrating.md` | 215 行 | 给外部 app/agent 作者的接入指南：怎么跟网关说话、怎么在 Agents 页加一行、插件机制、以及「不做什么」 |
| `reference.md` | 5,686 行 | 面向使用者的完整参考：agents 清单、providers 与网关、安装（macOS/Windows/Debian/Node）、用法、OTLP、镜像、文件位置、许可 |
| `session-relocation.md` | 59 行 | 操作手册：迁移 Claude Code 的项目会话，含安全边界与恢复步骤 |
| `translating.md` | 282 行 | 翻译流水线：必需/可选配置、管道策略、韩语词表、KEEP 规则、报告策略 |

### `subsystems/`（19 份设计参考 + 1 份索引）

索引是 `subsystems/README.md`（52 行）：一张 19 行表格把「子系统的职责」映射到「参考文件」，再加上述三段流程。19 份参考按仓库自己的措辞：

| 文件 | 子系统职责（仓库原文摘要） |
|---|---|
| `provider-plugins.md` | 内置订阅迁往插件；provider 与插件的所有权归属 |
| `plugin-runtime.md` | 内置插件注册表、生命周期、`plugins.yml`、预设、设置 schema、窗口内核（slots、错误边界、kit） |
| `gateway-middleware.md` | 在网关的请求与回复上运行的插件 |
| `plugin-tools.md` | 插件提供的工具，以 MCP server 形式给每个 agent |
| `gateway-request-hooks.md` | 等待上下文召回、观察已完成回复的异步网关钩子 |
| `claude-subscription-bridge.md` | 跨 Claude Code run 的订阅回合 |
| `tui-driving.md` | 在 magpie 自带的伪终端里驱动某个 agent 的交互界面 |
| `gateway-routing.md` | 网关如何选 provider / key / 账号，以及回退 |
| `gateway-sessions.md` | 网关会话聚合 |
| `agent-wiring.md` | 把 agent 的配置接到网关：漂移、断开、WSL 双胞胎 |
| `providers-accounts.md` | provider、key、订阅账号、刷新与额度 |
| `library.md` | 写进各 agent 的指令、MCP server、skill 与 RTK |
| `mcp-router.md` | 用一个 `magpie` MCP server 取代 Library 里的各 server |
| `memory.md` | 全 agent 共享记忆：memory MCP server、指令中的摘要、Memory 面板 |
| `artifacts.md` | agent 为用户生成的页面：artifacts MCP server、沙箱页面、Work › Artifacts |
| `fast-tools.md` | Antigravity 的 fast-tools 插件：批量搜索/读/改/校验、工作区快照钩子、规则 |
| `skill-router.md` | 一个 `magpie-skills` 汇总 Library 里的 skill，替代各 agent 自己的 |
| `gui-shell.md` | 托盘、面板、窗口、`magpie web` 与页面 JSON API |
| `sync-backup.md` | 经 WebDAV / S3 / GitHub 的加密备份与设置同步 |

README 另有一条边界声明：**一个子系统可以横跨多个包甚至多个仓库，它的参考描述的是这些部分共同提供的行为，不需要列出每个函数。**

## 三、文件之间怎么组织

### 入口有两处，不是一个

- `subsystems/README.md` 是**子系统入口**：19 条全收录，无遗漏无多余（实测）。
- 根 `AGENTS.md` 是**流程入口**：它路由到 `code-standards.md`、`contributors.md`、`translating.md`、`LESSONS.md`。

这解释了实测数据里唯一的反常：**`contributors.md` 与 `translating.md` 在 docs 内部入链为 0**——它们不是孤儿，只是入口挂在仓库根而不是 docs 里。^[inferred]

### 真正的枢纽是 `provider-plugins.md`，不是「网关」

按 docs 内部被引用次数：`provider-plugins.md` 12 次、`gateway-routing.md` 10 次、`gateway-sessions` / `mcp-router` / `claude-subscription-bridge` 各 8 次。

而按出链：`subsystems/README` 19 条（索引本身）、`gateway-routing.md` 13 条、`library.md` 10 条、`gui-shell.md` 9 条。

> 也就是说：`gateway-routing.md` 是**最大的读者**（出链多、需要别人来解释上下文），`provider-plugins.md` 是**被最多人依赖的契约**（入链多、改它牵连最广）。二者角色相反，这点在文件大小上完全看不出来——`provider-plugins.md` 780 行，`gateway-routing.md` 5,993 行。

### 引用密度呈「各写各的 + 一个索引」

19 份参考之间平均只有 3–4 条互链，主要靠索引和少数枢纽文件串联，而不是互相逐条引用。配合「单一真相」原则，这是刻意压低的：**互链越多，同一事实被复制进多处散文的机会越大。**

## 四、代价与边界

| 代价 | 证据 |
|---|---|
| **单文件可以长到不可用** | `gateway-routing.md` 5,993 行 / **1.26MB**。GitHub 能渲染，Obsidian 打开这类文件会白屏——详见 [[concepts/obsidian-large-markdown-renderer-oom]] |
| **只写「当前行为」** | README 明确要求把提案留在 issue/PR，文档不记历史。想知道「为什么当初这么选」，只能去 `LESSONS.md` 或 git |
| **依赖入口存活** | 两份流程文档在 docs 内部无入链，一旦根 `AGENTS.md` 的指向被删，它们就真的失联 |
| **纪律不可自动检查** | 「契约变了才改散文」是判断题；能自动查的只有「源码链接是否仍解析」这一条 |

## Related

- [[concepts/subsystem-doc-four-sections]] — 单篇参考的写法范式（职责/运行时/约束/验证）
- [[references/magpie-agent-engineering]] — 这套文档在开发体系里的位置（错题本、三振晋升）
- [[references/magpie-code-architecture]] — 同样按「谁依赖谁」而不是「谁大」来判断枢纽
- [[concepts/obsidian-large-markdown-renderer-oom]] — 1.26MB 单文件在 Obsidian 的后果

## Sources

- 仓库 `docs/`（checkout `e10b0f3`，26 个 md + 1 png）
- 清点与互链数据：[[_raw/_archived/magpie-docs-inventory-2026-12-17|magpie-docs-inventory-2026-12-17]]
- https://github.com/yetone/magpie/tree/main/docs
