---
title: magpie
category: entities
tags: [llm, ai-agents, ai-tools, entity]
aliases: [magpie, usemagpie, yetone-magpie]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  yetone 的 MIT 开源 LLM 订阅池化网关（Go 单体，49.6k stars）：把你付过的 Claude / ChatGPT / Copilot / GLM / Kimi 订阅聚成一个池，任何 agent 都能挑任一模型用，配额耗尽自动切下一个账号。
valid_from: 2026-12-17
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: core
created: 2026-12-17T03:12:37Z
updated: 2026-12-18T02:12:02Z
relationships:
  - target: "[[concepts/llm-subscription-pooling]]"
    type: implements
  - target: "[[concepts/llm-gateway-routing-modes]]"
    type: implements
  - target: "[[concepts/agent-identity-attribution]]"
    type: uses
  - target: "[[references/magpie-cli]]"
    type: related_to
  - target: "[[references/magpie-code-architecture]]"
    type: related_to
  - target: "[[skills/magpie-usage]]"
    type: related_to
  - target: "[[references/magpie-agent-engineering]]"
    type: related_to
  - target: "[[concepts/agent-environment-engineering]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
  - "[[_raw/_archived/wechat-2026-12-08-magpie-170-versions|wechat-2026-12-08-magpie-170-versions]]"
---

# magpie

## 一句话

**「All your plans, one pool. Any agent.」** magpie 是一个跑在本机的 LLM 网关：它把你在各家买的订阅（Claude Max、ChatGPT Pro、Copilot、GLM Coding Plan、Kimi Code…）和 API key 聚成一个池子，再以 OpenAI / Anthropic / Gemini 兼容端点的形式暴露给你装的每一个 agent。Claude Code 可以跑在 ChatGPT Pro 的模型上，Codex 可以跑在 Claude Max 上，一个配额耗尽就切到下一个账号。

它解决的不是「模型能力」问题，而是**订阅与 agent 的绑定关系**问题：你买的是「某某 plan」，但真正值钱的是 plan 背后那批模型；magpie 把这两件事拆开^[inferred]。

## 形态

| 形态 | 入口 |
|---|---|
| 菜单栏 / 窗口（桌面 GUI） | 主入口，Providers / Agents / Usage / Routing 页面 |
| TUI | `magpie tui`，可兼作 gateway |
| Web UI | `magpie web [--lan]` |
| CLI | 全部设置都能落命令（见 [[references/magpie-cli]]） |
| Docker | `ghcr.io/yetone/magpie`，跑在服务器 / NAS 上由 web UI 管 |
| Termux | Android 上可用 |

平台：macOS / Windows / Linux。许可证 MIT。截至 2026-12，GitHub 49.6k stars，作者 yetone（与 Apache Magpie 无关，README 特别声明）。

## 核心能力（按子系统）

- **模型池**：[[concepts/llm-subscription-pooling]] —— 把 agent 的登录态当作可复用 provider；同一定阅可挂多个账号做 failover。模型目录来自 [models.dev](https://models.dev/)，厂商当天发的新模型下次刷新就能选中。
- **路由**：[[concepts/llm-gateway-routing-modes]] —— 路由组（routing group）把多个模型当成一个来选，五种策略；组可嵌套；会话在 prompt cache 还值钱时粘在同一账号上。
- **中间件**：[[concepts/llm-gateway-middleware-hooks]] —— 网关插件即 JS 中间件，`onRequest` / `onEvent` / `onResponse` 三个钩子，抛错或超时就当没发生过。
- **隐私**：[[concepts/privacy-masking-local-redaction]] —— 请求出本机前把 `.env`、token 之类换成占位符，回包再换回来；另带基于 ggml 的本地 NER（`native/privacy-filter`，C++）。
- **归因**：[[concepts/agent-identity-attribution]] —— 判断「这个请求是哪个 agent 发的」决定用量记账、限流与密钥，而客户端会谎报身份。
- **接线**：MCP router 给每个 agent 只写一条 `magpie` 条目，代替逐个 server 条目；Library 把指令、MCP server、skill 统一写进每个 agent。
- **同步**：WebDAV / S3 / GitHub 加密仓库 / Azure Blob / Google Drive 任选其一，多机共享同一份配置。
- **WSL**：Windows 上 WSL 发行版内的 agent 也会被接线并计入会话。

## 代码形状

Go 单体，`internal/` 下 9,554 个 `.go` 文件、159 个包。**按体积和按依赖中心是两件事**：

- 体积最大：`gateway`（2,513 文件 / 23MB）> `provider`（1,469）> `gui`（986）> `agent`（938）> `library`（556）
- 依赖最重（fan-in）：`settings`(47 个包) `lazyre`(43) `appdir`(43) `proc`(33) `edit`(29) `provider`(27)
- 依赖最多（fan-out）：`gui`(85) > `gateway`(67) > `cli`(58)
- 真神节点不是 `gateway`（它在调用图里是消费者），而是两文件的 `lazyre.New`：**994 次调用、42 个包**

完整包依赖表、656 条跨包调用边与测法见 [[references/magpie-code-architecture]]。

内置插件以 Go 包形式挂在 `plugins/`：`budget`、`gateway`、`groups`、`middleware`、`otel`、`redact`、`rotation`、`routing`、`search`、`sessions`、`tools`、`usage`、`warmups`。`plugins/all` 只被 `main.go` 引入，所以核心代码和测试可以在完全不带插件的情况下跑。

`docs/subsystems/` 下有 19 篇架构文档（另有 1 份索引 `README.md`），每篇固定四段式（职责与真相来源 / 运行时路径 / 约束与失败行为 / 验证），这个写作范式本身值得单独记：[[concepts/subsystem-doc-four-sections]]。

## Agent 工程实践（比产品本身更值得学）

magpie 出名的另一个原因是它的**开发体系**：曾一天合并 220 个 commit、发 170 多个版本。逆向观察（[[references/magpie-agent-engineering]]）显示这套速度来自环境约束而非模型能力：

- **约束系统**：零信任入口（关闭外部 PR，只收 Issue 并先扫补丁）、[[concepts/anti-fake-green-verification|反假绿验收]]、并发压测与真机 E2E、AST 架构守卫、把审美压成 Playwright 几何断言
- **自参考反馈**：夜间独立 Agent 复盘「当天发布、当天返工」的提交，按 [[concepts/three-strikes-promotion-rule|三振晋升]] 从 `LESSONS.md` 升进 `docs/code-standards.md` 并写成测试
- **AGENTS.md 是路由表**，按任务加载单份子系统契约——这正是 [[concepts/subsystem-doc-four-sections]] 的物理形态

作者把这类实践归为 [[concepts/agent-environment-engineering]]（业务侧的第三层），并指出 magpie 只做了约束的单向升维，缺降级与回收。

## 不适用场景

README 自己划的线：**如果你只用一两个 agent、只买一家厂商的 plan，且够用，你不需要 magpie。** 它的价值随「agent 数 × provider 数 × 账号数」超线性增长^[inferred]。

## 本机现状

这台机器已安装并举在使用：`/Users/rich1e/.local/bin/magpie`，版本 `0.1.6499`，配置目录 `~/.config/magpie`。本会话中 magpie 还以 MCP 聚合器的形式出现（`magpie__find_tools` / `call_tool` / `run_code` 背后挂着 claude-code-docs、figma、stitch 等 server），对应的正是 Library 的 MCP router 能力^[inferred]。

## Related

- [[concepts/llm-subscription-pooling]] — 它凭什么能把订阅借给别的 agent
- [[references/magpie-docs-system]] — 它的 docs/ 怎么分工（6 份流程文档 + 19 份子系统参考）
- [[concepts/ai-tool-specialization]] — 池化统一接线，与「工具专业化」之间的张力
- [[skills/claude-code-token-optimization]] — 跨账号路由时 prompt cache 的经济学
- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] — 三层控制平面
- [[references/magpie-agent-engineering]] — 它的开发体系（一天 170 版怎么来的）
- [[skills/agent-engineering-guardrails]] — 把这套护栏搬到自己的仓库
- [[synthesis/concepts-agent-identity-attribution × entities-magpie]] — synthesis：零侵入接线与可信归因是同一根滑杆的两端
- [[synthesis/entities-magpie × concepts-subsystem-doc-four-sections]] — synthesis：四段式是静态依赖图的补集

## Sources

- 仓库首页与 README：https://github.com/yetone/magpie
- 本地安装：`magpie --version` → `magpie 0.1.6499`
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]（README 全文 + git tree 汇总）
