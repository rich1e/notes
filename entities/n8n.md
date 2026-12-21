---
title: "n8n"
category: entities
tags: [workflow-automation, open-source, ai-agents, mcp, langchain]
sources:
  - "https://github.com/n8n-io/n8n"
  - "https://n8n.io/"
created: "2026-07-30"
updated: "2026-12-21T09:31:47Z"
summary: "n8n-io/n8n：fair-code 工作流自动化平台，TypeScript/Node.js，1500+ 集成。当前 3.7.0（2026-12-15），2.0 起原生 multi-agent + MCP + Data Tables，3.0 起 N8N_NODES_API_VERSION=3 + Agent Builder + v3 迁移报告。"
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
base_confidence: 0.83
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: core
---

# n8n

## 基本信息

| 项 | 值 |
|---|---|
| 全名 | n8n (pronounced "nodemation") |
| 创始人 | Jan Oberhauser |
| 仓库 | github.com/n8n-io/n8n |
| 仓库统计 | **215k stars**（官网写 214.7k，"Top 50 Github project"）· TypeScript（as of 2026-12-21，实时数以 [n8n-io/n8n](https://github.com/n8n-io/n8n) 为准）|
| License | **Sustainable Use License**（fair-code）+ Enterprise License |
| 总部 | 德国柏林 |
| 估值（2025-08） | $2.3B（4 个月前 $350M） |
| 投资方 | Accel 领投，Insight Partners 等 |
| 当前版本 | **3.7.0**（2026-12-15，仓库 `main` 的 `package.json`） |
| npm `latest` | 2.50.17（npm dist-tag 落后于仓库 HEAD） |
| 运行时要求 | **Node.js >= 26.0.0**、pnpm >= 12.29.0 |
| 社区 | 250k+ developers |
| G2 评分 | 4.7/5 |

## 产品形态

- **自托管**（npm/Docker）—— 完全免费、完全数据主权
- **n8n Cloud**（app.n8n.cloud）—— 托管版，$20/mo 起
- **Enterprise**——加 SSO、审计、RBAC、SOC 2

### 自托管快速开始（README 当前口径）

```sh
# 一行安装脚本（需要 Docker）
curl -fsSL https://get.n8n.io | sh

# 或手动
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

编辑器在 `http://localhost:5678`。镜像仓库是 `docker.n8n.io/n8nio/n8n`。

## 关键能力

- **500+ native integrations**（n8n.io 官网口径）/ **1500+ integrations**（GitHub README 口径，含社区节点）^[extracted]
- 9000+ workflow 模板
- JS / Python 代码节点任意注入
- 自定义节点 + npm 包扩展
- AI agent（LangChain 集成） + RAG（PGVector/Pinecone/Qdrant/Chroma/Milvus/Weaviate/Zep 等）
- 2.0 起：multi-agent 编排 + MCP client/server 节点 + Data Tables
- 3.0 起（2026-10-27）：`N8N_NODES_API_VERSION=3`（社区包 breaking）、v3 迁移报告、Agent Builder / AI Assistant、OTel GenAI spans、n8n Connect 进 MCP registry
- 3.7.0（2026-12-15）：AI Agent Node 跨 tool round 累计 tracing、Assistant 默认走 agents runtime、standalone Agents 改用 ToolCatalog tool deferral、新增 workflow publication status 的 Public API 端点

## 3.0 迁移要点

| 项 | 变化 |
|---|---|
| `N8N_NODES_API_VERSION` | bump 到 **3** —— 社区包需要 `supportedNodesApiVersion v3` 兼容 |
| LangChain Code node | **已移除**，v3 迁移会检测并报告 |
| 迁移报告 | 新增 "Executions might fail" 影响分级、可按 project 过滤、可导出 CSV、workflow editor 可自行 triage |
| Agent Builder | 支持 Microsoft Foundry 模型（含 Claude on Foundry）、budget guardrail 停机显示在 agent session timeline |
| 可观测性 | AI Agent / chat model span 加 OTel GenAI 属性（`gen_ai.provider.name`、`gen_ai.agent.id`），自定义 attribute key prefix 可配 |
| MCP | n8n Connect server 进 MCP registry；Webhook 与 MCP Trigger 节点改走 trusted sources 鉴权 |
| 凭据 | granular credential sharing **默认常开** |
| chat hub | **默认关闭** |
| 编辑器 | 阻止使用 deprecated node；移除 legacy expression fallback（3.7.0） |

## 企业客户

Microsoft · NVIDIA · Meta · Deutsche Telekom · Vodafone · Mercedes-Benz · Dell · Novo Nordisk · Cummins · Amadeus · Fender

> 2026-12-21 复核：n8n.io 首页已不再列具体客户名，改为 "Running in production at Fortune 500 companies" + 四个匿名案例（Tom / Cécile / Konsti / Alicia）。上表为 2026-07-30 抓取的历史记录。

## 合规

SOC 2 · GDPR

License 说明文档现在在 <https://docs.n8n.io/n8n-community-license/>（旧的 `docs.n8n.io/reference/license/` 已 404）。

## 与同类对比

n8n 在 [[concepts/workflow-automation-platform]] 中是「自托管 + 代码注入 + AI 优先」定位的代表：

- vs Zapier：n8n 自托管 + 代码 + 数据主权；Zapier 集成最多但纯云
- vs Make：n8n 自托管 + 开源；Make 视觉化最强但仅云
- vs LangChain（裸库）：n8n 可视化 + 集成现成；LangChain 表达力最强但需自己拼

## 相关

- [[concepts/workflow-automation-platform]] · [[concepts/fair-code-license]] · [[concepts/ai-agent-node-pattern]]
- [[sources/n8n-github-repo]] · [[sources/n8n-official-home]] · [[sources/n8n-queue-mode]] · [[sources/n8n-2-0-release]]
- [[entities/czlonkowski-n8n-mcp]]
- [[synthesis/Research: n8n]]
