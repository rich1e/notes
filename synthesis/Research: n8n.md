---
title: "Research: n8n"
category: synthesis
tags: [workflow-automation, n8n, ai-agents, mcp, research]
sources:
  - "https://github.com/n8n-io/n8n"
  - "https://n8n.io/"
  - "https://docs.n8n.io/hosting/scaling/queue-mode/"
  - "https://github.com/n8n-io/n8n-hosting"
  - "https://blog.n8n.io"
  - "https://github.com/czlonkowski/n8n-mcp"
created: "2026-07-30"
updated: "2026-12-21T09:32:41Z"
summary: "n8n 三轮调研综合：fair-code + 自托管 + AI 原生的工作流自动化平台。2.0 升 multi-agent + MCP + Data Tables，3.0（2026-10-27）升 NODES_API_VERSION=3 + Agent Builder + v3 迁移报告，当前 3.7.0；自托管 Queue Mode 支持 multi-main 选主。"
provenance:
  extracted: 0.70
  inferred: 0.20
  ambiguous: 0.10
base_confidence: 0.74
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: core
relationships:
  - target: "[[sources/n8n-github-repo]]"
    type: derived_from
  - target: "[[sources/n8n-2-0-release]]"
    type: derived_from
  - target: "[[sources/n8n-mcp-repo-readme]]"
    type: derived_from
---

# Research: n8n

## Overview

n8n 是一款以「**fair-code 开源 + 自托管 + AI 原生**」为核心定位的工作流自动化平台。三轮调研覆盖：①产品定位与生态（n8n.io / GitHub / 主流对比），②生产架构（Queue Mode 三角色 + Redis + Postgres），③AI agent 与 MCP 集成（n8n 2.0）。n8n 在 2025 年中估值 4 个月涨 6.5× 至 $2.3B，反映 AI agent 浪潮把工作流自动化从「SaaS 替代」重定义为「**AI agent 编排底座**」。

## Key Findings

- **三主流差异化清晰**——Zapier 集成最多最易用但纯云；Make 视觉最强但纯云；n8n 是唯一同时支持自托管、代码注入、AI 优先的开源选项 n8n-github-repo n8n-official-home
- **License 是关键决策点**——Sustainable Use License 不是 OSI 开源，可自托管、可改、可用于内部 / 咨询 / 工作流解决方案，但**禁止做同质化竞品**转售 [[concepts/fair-code-license]]
- **生产架构成熟**——Queue Mode 把 main + webhook processor + worker 解耦，Redis（Bull 队列，`queue.bull.redis.*` / `QUEUE_BULL_REDIS_*`）+ Postgres 元数据；**已支持 multi-main 选主**（`N8N_MULTI_MAIN_SETUP_ENABLED` + sticky session + `N8N_REDIS_KEY_PREFIX`）n8n-queue-mode
- **n8n 2.0 是「AI agent 平台化」分水岭**——multi-agent 编排 + MCP client/server 一等节点 + Data Tables，把 LangChain / MCP / 轻量 stateful 全包进 canvas n8n-2-0-release
- **n8n 3.0（2026-10-27）是「Agent Builder 化」分水岭**——`N8N_NODES_API_VERSION` bump 到 3（社区包 breaking）、移除 LangChain Code node、v3 迁移报告（含 "Executions might fail" 分级 / CSV 导出 / editor 自助 triage）、Agent Builder 支持 Microsoft Foundry（含 Claude on Foundry）、AI Agent span 加 OTel GenAI 属性、n8n Connect 进 MCP registry
- **n8n 自带 instance-level MCP server**——late 1.x 起就有，多数工具需 n8n 2.12+；它与社区的 czlonkowski/n8n-mcp **互补而非替代**（后者支持多实例、凭据 CRUD、autofix、错误分析、模板、安全审计）
- **AI agent 节点模式**是把 LLM + 工具 + 记忆 + RAG + 编排作为可视化节点，trace 与审计天然友好；n8n 是该模式的主流商业实现 [[concepts/ai-agent-node-pattern]]
- **反身性生态**：czlonkowski/n8n-mcp 让 Claude / ChatGPT / Cursor 用自然语言操作 n8n——n8n 不仅让用户搭 agent 工作流，自身工作流也可由 agent 来搭 [[entities/czlonkowski-n8n-mcp]]
- **数据点**（as of 2026-12-21）：**215k stars**（官网 214.7k，"Top 50 Github project"）· 500+ native 集成 / 1500+ 含社区节点 · 9000+ workflow 模板 · 250k+ 开发者社区 · 4.7/5 G2 · SOC 2 + GDPR [[entities/n8n]]
- **版本**（as of 2026-12-21）：仓库 `main` = **3.7.0**（2026-12-15），npm `n8n` dist-tag `latest` = 2.50.17；要求 **Node.js >= 26.0.0**、pnpm >= 12.29.0

## Core Concepts

- [[concepts/workflow-automation-platform]] — 工作流自动化平台：节点 + 连线 + DAG 的低代码抽象，主流三家对比
- [[concepts/fair-code-license]] — 受限源码可用许可：可自托管可改可商用，但禁同质竞品
- [[concepts/ai-agent-node-pattern]] — 把 LLM/工具/记忆/RAG/MCP 作为可视化节点

## Entities & Tools

- [[entities/n8n]] — 主体：n8n-io 开源项目，TypeScript 编写，fair-code 双许可
- [[entities/czlonkowski-n8n-mcp]] — 反身性 MCP 工具：让 Claude 用自然语言搭 n8n workflow

## Contradictions & Open Questions

- **C1 集成数（已澄清，2026-12-21）**：n8n.io 主页原文是 "**500+ native integrations**"，GitHub README 是 "**1500+ integrations**"。两者不矛盾——500+ 是官方原生节点，1500+ 含社区节点。czlonkowski/n8n-mcp 的内置库给出精确拆分：**4,213 节点 = 810 core + 3,403 community（其中 2,911 verified）**
- **C2 License 详细条款（已解决，2026-12-21）**：旧的 `docs.n8n.io/reference/license/` 确实 404，但正确地址是 <https://docs.n8n.io/n8n-community-license/>（README 的 License 段直接链它）。完整条款仍在 [LICENSE.md in repo](https://github.com/n8n-io/n8n/blob/master/LICENSE.md)。结论「不能做同质竞品 SaaS」仍属社区共识而非逐条法务解析
- **C3 MCP 协议成熟度（已过时，2026-12-21）**：n8n-mcp README 已不提协议版本分裂或 supergateway。现在有三条干净路径：① `claude mcp add --transport http n8n-mcp https://<your-n8n-domain>/mcp-server/http` 直连 n8n 自带 MCP server；② n8n-mcp 走 Public API（`N8N_API_URL` + `N8N_API_KEY`）；③ 设 `N8N_MCP_ACCESS_TOKEN` 让 n8n-MCP 把 Public API 做不到的操作（pinned data 测试跑、n8n 原生版本历史、live dropdown、n8n Agents、data-table 列变更）转发给 n8n 自带 server——assistant 仍只看到一个 MCP server
- **Q1 自托管 vs Cloud 的运维成本**：n8n 自托管需要 Queue Mode（Redis + Postgres + main/webhook/worker 三角色）+ 监控。$0 平台费 vs 数百美元/月云费 vs 运维工时，需个案测算
- **Q2 n8n 在「AI agent 工作流」与「裸 LangChain / LlamaIndex」的边界**：可视化与表达力取舍；何时该 wrap Python 调外部 LangChain，何时画 canvas，本研究未做定量比较

## Queue Mode 生产细节（2026-12-21 补充）

| 项 | 配置 |
|---|---|
| 执行模式 | `EXECUTIONS_MODE=queue`（或 `executions.mode`） |
| Redis | `queue.bull.redis.host/port/username/password/db` ↔ `QUEUE_BULL_REDIS_*`；默认 `localhost:6379`、db 0 |
| Redis 超时 | `queue.bull.redis.timeoutThreshold` ↔ `QUEUE_BULL_REDIS_TIMEOUT_THRESHOLD`，默认 10000ms |
| 优雅停机 | `queue.bull.gracefulShutdownTimeout` ↔ `N8N_GRACEFUL_SHUTDOWN_TIMEOUT`，默认 30s |
| 加密 key | main 的 encryption key 必须共享给所有 worker / webhook processor，否则读不到凭据 |
| worker 并发 | `n8n worker --concurrency=5` |
| 二进制数据 | queue mode 下**默认存数据库**；license 含外部存储时可切 AWS S3 / Azure Blob；filesystem 模式要求所有实例挂同一共享卷 |
| 大 webhook 响应 | `N8N_WEBHOOK_RESPONSE_RELAY_SIZE_MAX=64` + `N8N_WEBHOOK_RESPONSE_RELAY_OFFLOAD_ENABLED=true` + `N8N_DEFAULT_BINARY_DATA_MODE=s3` |
| multi-main | `N8N_MULTI_MAIN_SETUP_ENABLED=true` + 负载均衡 sticky session；`N8N_REDIS_KEY_PREFIX` 隔离共用 Redis 的多部署（**n8n 2.3.0 前该 prefix 不作用于 pub/sub 通道**，需各用独立 Redis）；leader key 可调 `N8N_MULTI_MAIN_SETUP_KEY_TTL=10` / `N8N_MULTI_MAIN_SETUP_CHECK_INTERVAL=3` |
| 数据库 | SQLite + queue mode **不推荐** |
| 事件日志 | worker 共享可写文件系统时，给每个 worker 进程独立 event log 路径 |

## Sources Consulted

### 一手

- [[sources/n8n-github-repo]] — GitHub 仓库 README（198.7K stars / 1500+ 集成 / 双许可声明，as of 2026-07-30）
- n8n-official-home — n8n.io 官方主页（产品定位 / 商业客户 / 合规）
- n8n-queue-mode — docs.n8n.io Queue Mode 文档 + n8n-hosting docker-compose（生产架构）
- [[sources/n8n-mcp-repo-readme]] — czlonkowski/n8n-mcp GitHub 仓库（反身性 MCP 工具）
- [[sources/n8n-2-0-release]] — n8n blog 2.0 release highlights + 二手汇编

### 二手

- [Zapier vs Make vs n8n 2025 Comparison — c-sharpcorner.com](https://www.c-sharpcorner.com/article/zapier-vs-make-vs-n8n-the-ultimate-comparison-for-workflow-automation-in-2025/#comments)
- [n8n AI Agents with LangChain & RAG Vector Stores](https://docs.n8n.io/ai-agents)
- [n8n blog 官方](https://blog.n8n.io)
- [n8n 估值 $350M → $2.3B（腾讯新闻 2025-08）](https://new.qq.com/rain/a/20250808A03TXP00)
- [n8n 2.0 发布（腾讯新闻 2025-12-15）](https://new.qq.com/rain/a/20251215A027VP00)

### 未直接获取（404 或无实质内容）

- `docs.n8n.io/reference/license/` —— 返回 404；**正确地址是 `docs.n8n.io/n8n-community-license/`**
- `docs.n8n.io/sitemap.xml` —— 仅是 sitemap 索引，无 license 实质内容
