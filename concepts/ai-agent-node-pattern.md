---
title: "AI Agent 节点模式"
category: concepts
tags: [ai-agents, llm, mcp, n8n, automation]
sources:
  - "https://docs.n8n.io/build/integrate-ai/"
  - "https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/"
  - "https://docs.n8n.io/build/build-and-manage-agents/"
  - "https://docs.n8n.io/build/build-and-manage-agents/guardrails-and-approvals/"
  - "https://docs.n8n.io/build/integrate-ai/mcp-servers/"
  - "https://docs.n8n.io/build/integrate-ai/build-custom-mcp-servers/"
  - "https://docs.n8n.io/build/work-with-data/data-tables/"
  - "https://docs.n8n.io/changelog/v30-breaking-changes/"
created: "2026-07-30"
updated: "2026-12-23T10:00:35Z"
summary: "把 LLM 调用 + 工具调用 + 记忆 + 检索 + 多 agent 编排作为工作流一等公民的模式。n8n 现在有两条落地路径：workflow 里的 AI Agent 节点（自 3.0 起只剩 Tools Agent），以及 project 里的一等 Agent 制品（Preview，带 channels / schedules / sub-agents / guardrails）。"
provenance:
  extracted: 0.82
  inferred: 0.13
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 docs.n8n.io 的 AI Agent 节点页、build-and-manage-agents、guardrails-and-approvals、mcp-servers、custom MCP servers、data-tables 与 v3.0 breaking changes 重写；删除已不存在的 5 类 agent 节点表"
tier: supporting
relationships:
  - target: "[[sources/n8n-2-0-release]]"
    type: derived_from
  - target: "[[entities/czlonkowski-n8n-mcp]]"
    type: related_to
---

# AI Agent 节点模式

## 概念

在**工作流自动化平台**（[[concepts/workflow-automation-platform]]）里，把「LLM 调用 + 工具调用 + 记忆 + 检索 + 多 agent 编排」作为可视化一等节点暴露出来，让用户画 canvas 即可拼出 agent 应用——而不是写代码调 LangChain。

n8n 现在有两条落地路径（as of 2026-12-23）：

- **workflow 内的 AI Agent 节点**：接一个 chat model + 至少一个 tool sub-node，节点自己决定调哪个工具
- **project 内的一等 Agent 制品**（Preview）：有 model / instructions / tools / guardrails / skills / channels / schedules / sub-agents / knowledge base / collections / memory，draft 与 published 两态，发布后由 chat、channel、schedule、MCP、evaluations 触发

## workflow 内的 AI Agent 节点

| 项 | 现状（as of 2026-12-23） |
|---|---|
| 节点数量 | 只有 1 个 AI Agent 节点 |
| agent type 设置 | 自 n8n 1.82.0 起 deprecated；n8n 3.0 移除 v1 节点及其模式，全部行为等同 Tools Agent |
| 被移除的模式 | SQL Agent、Conversational Agent、OpenAI Functions Agent、Plan and Execute Agent、ReAct Agent |
| SQL 场景替代 | Postgres / MySQL tool sub-node + 新版 AI Agent 节点 |
| 硬约束 | 必须接至少一个 tool sub-node |
| MCP 作为工具 | 节点面板内置 MCP registry，一键把 registry server 接成 tool；手动连接用 MCP Client Tool 节点 |
| MCP 节点 | 核心节点有 MCP Client 与 MCP Server Trigger |

## 一等 Agent 制品（Preview）

- **可用范围**：n8n Cloud 全部档位；自托管自 n8n 2.32.3 起全部档位（as of 2026-12-23）
- **组成**：Model、Instructions、Tools、Guardrails、Web search、Skills、Channels、Schedules、Sub-agents、Knowledge base、Collections、Memory
- **版本**：draft 自动保存，publish 打快照，可回滚到历史版本；published 版本才对外响应
- **运行**：reasoning loop 反复「读指令 → 决定调工具 / 搜知识库 / 转交其他 agent / 反问」，直到给出最终回复；每次对话是一个 session，可恢复
- **触发面**：chat、channels（Slack / Telegram / Linear / Microsoft Teams / WhatsApp / API）、schedules、MCP、evaluations、Message an Agent 节点
- **委派**：把 Message an Agent Tool 接到 AI Agent 节点的 Tool 输入即可做 sub-agent 交接
- **开关**：Instance settings > Agents 可整体关掉，不影响 workflow 里的 AI Agent 节点

## 标准 RAG 流水线（在 n8n 上的画法）

```
Trigger (Chat/Schedule/Webhook)
    │
    ▼
Document ingestion (Default Data Loader + text splitter)
    │
    ▼
Embeddings node (OpenAI / Cohere / Mistral / Ollama / HuggingFace / Google / AWS Bedrock 等)
    │
    ▼
Vector Store root node (Simple / PGVector / Pinecone / Qdrant / Supabase / Chroma /
                        Milvus / Weaviate / Redis / MongoDB Atlas / Azure AI Search /
                        Oracle Database / Databricks)
    │
    ▼
Retrieval: Vector Store Retriever 或 Vector Store Question Answer Tool
    │
    ▼
LLM 生成（带 source 引用）
    │
    ▼
Chat memory 节点（Simple / Postgres / Redis / MongoDB / Xata / Databricks Lakebase）
```

**3.0 对这条流水线的改动**（as of 2026-12-23）：

- Insert / Load 分离的 vector store 节点合并成单一节点，用 operation 选 Insert Documents / Get Many / Retrieve Documents
- In Memory Vector Store Insert / Load、Pinecone: Insert / Load、Supabase: Insert / Load 节点被移除
- Zep Vector Store、Zep memory、Motorhead memory 被移除且无直接替代
- GitHub Document Loader 被 Default Data Loader 取代（GitHub 内容先用 GitHub 节点取）
- LangChain Code 节点被移除且无直接替代

## 与「裸 LangChain」的差异 ^[inferred]

- **可视化**：trace、retrieval 结果、工具调用都画在 canvas 上，可解释性强；自托管实例可再接 LangSmith 做 tracing
- **集成现成**：节点即工具（Slack、Notion、Airtable、Google Sheets、Gmail 等），不必为每个 SaaS 写工具封装
- **短板**：复杂链路由、自定义 retriever 受限；LangChain Code 节点在 3.0 已无替代，需要时仍要 wrap Python / 调外部服务

## MCP 的四种接法

| 方向 | 做法 | 适用（as of 2026-12-23） |
|---|---|---|
| agent 调外部 MCP | 节点面板 MCP registry 一键接入，或 MCP Client Tool 节点手动连 URL | 需要一整组工具、且能接受更大上下文 |
| 内置 tool vs MCP server | 内置 tool 锁死 operation 与参数，只把留空的字段交给模型；MCP server 把整个 server 的工具都交出去 | 要精确控制选内置 tool，要广度选 MCP |
| 把 n8n 能力暴露出去 | Custom MCP server（自 n8n 3.6.0，Preview，Cloud Starter/Pro 与自托管 Community/Registered Community/Business）、Instance-level n8n MCP server、MCP Server Trigger 节点 | 团队用 Claude / ChatGPT / Cursor 直接消费 n8n 工具 |
| 从 MCP client 管 n8n | Instance-level MCP server | 让 Claude Desktop / Claude Code 建、改、跑 workflow 与 agent |

## 治理：guardrails 与 approvals

- **可用性**：agent guardrails 与 budgets 自 n8n 3.7.0 起可用，仍是 Preview（as of 2026-12-23）
- **默认 guardrail 类型**：Blocked keywords、PII detection、Secret keys、URL control、Jailbreak detection、NSFW detection
- **触发响应**：Block execution、Redact the match、Send to review
- **作用范围**：四个事件里至少保留一个——user messages agent、agent responds to user、agent calls a tool、tool responds to agent；可限定只对部分 tool 生效
- **与 workflow 的关系**：agent guardrails 独立于 workflow 内的 Guardrails 节点，后者只检查 workflow 里的文本
- **approvals**：guardrail review 只能走 approval workflow；tool approval 可路由到 channel 里的指定人或频道、chat 里的用户，或 approval workflow（Request from agent → 审批逻辑 → Respond to agent）
- **审计**：每次 guardrail 命中都记在 agent session 里，能看到哪条规则、匹配了什么、用了哪种响应
- **两个坑**：实例关掉 human review 时 agent guardrails 不运行；审批请求送不到 reviewer 时 tool call 会继续执行

## 轻量 state：Data Tables

- **用途**：跨 workflow 持久化数据、防重复运行的 marker、复用 prompt / message、存 AI workflow 的 evaluation 数据
- **三个操作面**：Data Table 节点、n8n API 的 `/datatables`、Data tables tab（可视化编辑 + CSV 导入导出）
- **边界**（as of 2026-12-23）：全实例 data table 总存储默认上限 200 MiB；每张表属于单个 project，Data Table 节点拒绝跨 project 的表；Code 节点不能直接读写 data table

## 设计取舍

- **可视化优先**：易调试、易审计，但牺牲一些表达力
- **LLM 多供应商切换**：官方支持 OpenAI、Anthropic、Google 与开源模型，换 provider 不必重画 workflow
- **human-in-the-loop**：tool 级 Require approval + agent 级 guardrails，适合 AI governance 场景
- **agent 制品 vs workflow 节点**：任务开放、需要自己推理选工具就用 agent；流程固定就用 workflow，两者可互相调用

## 相关

- [[entities/n8n]]
- [[concepts/workflow-automation-platform]]
- [[sources/n8n-2-0-release]]
- [[entities/czlonkowski-n8n-mcp]]（反向应用：让 Claude 帮你搭 n8n workflow）
- [[synthesis/Research: n8n]]
