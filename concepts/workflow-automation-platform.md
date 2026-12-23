---
title: "工作流自动化平台"
category: concepts
tags: [workflow-automation, workflow, n8n, zapier, make]
sources:
  - "https://n8n.io/"
  - "https://n8n.io/pricing/"
  - "https://github.com/n8n-io/n8n"
  - "https://docs.n8n.io/changelog/v30-breaking-changes/"
  - "https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/enable-queue-mode/"
  - "https://www.c-sharpcorner.com/article/zapier-vs-make-vs-n8n-the-ultimate-comparison-for-workflow-automation-in-2025"
created: "2026-07-30"
updated: "2026-12-23T10:00:35Z"
summary: "用可视化拖拽 + 预制集成节点把跨应用任务流编排为 DAG 的低代码平台，主流代表：Zapier（纯云、按 task 计费）、Make（纯云 canvas、按 credit 计费）、n8n（fair-code 源码可见、可自托管、按 execution 计费）。"
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 n8n 官网与定价页、docs v3.0 breaking changes、queue mode 文档、C# Corner 2025-09-16 对比文重写；删除无源的并发与延迟数字，修正集成数、价格、计费单位与开源定性"
tier: supporting
---

# 工作流自动化平台

## 概念

**工作流自动化平台** = 把跨 SaaS / DB / API 的任务流用「节点 + 连线」的可视化方式编排为 DAG 的低代码工具。开发者/非开发者都能用，核心价值是**省下重复性集成代码**。

## 核心抽象

| 概念 | 含义 |
|---|---|
| **Trigger 节点** | 工作流起点（webhook / 定时 / 事件 / 手动） |
| **Action / Function 节点** | 执行步骤（HTTP / DB / 转换 / AI） |
| **Connections** | 数据流路径（节点之间的「电线」） |
| **Workflow** | 整个 DAG = 一次完整自动化 |
| **Credentials** | 各服务 API key / OAuth 集中管理（n8n 有专门 UI） |
| **Execution** | 整条 workflow 的一次完整运行；n8n 按它计费，步数与数据量不计 |

## 三主流对比（2026-12 口径）

| 维度 | Zapier | Make | n8n |
|---|---|---|---|
| 类型 | 纯云 SaaS | 纯云 SaaS | fair-code 源码可见（非 OSI 开源）+ 自托管 + 云 |
| 集成数 | 7,000+ apps（2025-09 第三方对比文） | 2,000+ apps（同上） | 官方三处口径不一：repo description 400+、官网首页 500+ native、README 1500+（as of 2026-12-23） |
| 上手难度 | 最易（线性 trigger→action） | 中等（canvas scenario） | 中等偏高（节点多 + Code 节点） |
| 灵活度 | 受限（预置 action，线性结构） | 高（router / filter / 自定义变量） | 最高（JS/Python Code 节点 + npm 包 + 自定义节点） |
| 并发 executions | 本轮未核实 | 本轮未核实 | Starter 5、Pro 20 或 50、Enterprise 200+（as of 2026-12-23） |
| 单次执行时长上限 | 本轮未核实 | 本轮未核实 | Starter 5 min、Pro 40 min、Enterprise 40 min（as of 2026-12-23） |
| 计费单位 | task（按步） | credit（2025 起替代 operation） | execution（整条 workflow 一次运行） |
| 价格 | Free $0（100 tasks/mo）→ Pro $19.99/mo（年付）→ Team $69/mo（年付）→ Enterprise 定制（2025-09 口径） | Free $0（1,000 credits/mo，2 个 active scenario）→ Core $9/mo → Pro $16/mo → Teams $29/mo → Enterprise 定制（2025-09 口径） | Community 自托管免费；Cloud Starter €20/mo（2.5K executions）、Pro €50/mo（10K）、Business €667/mo（40K，仅自托管）、Enterprise 定制（as of 2026-12-23） |
| 数据主权 | 无（云端） | 无（云端） | 有（自托管；Cloud 数据存 EU Frankfurt，as of 2026-12-23） |

**定性提醒**：第三方对比文把 n8n 写成 open-source，但 n8n 官方明确说按 OSI 定义它不算开源（见 [[concepts/fair-code-license]]）。

**版本锚点**：n8n 3.0 于 2026-10-27 发布；docs 写明 3.0 自 n8n 3.4.1（2026-11-26）起为 stable release，此前的 3.x 均为 beta。2026-12-23 当天 GitHub releases 发布了 n8n@3.7.5 与 n8n@3.8.1。

## 决策框架 ^[inferred]

- **非技术用户 / 简单线性场景**：Zapier
- **视觉建模 / 中等复杂度**：Make
- **开发者 / 数据敏感 / 成本敏感 / 复杂逻辑**：n8n
- **AI agent 工作流**：n8n 有官方 agent / tool / memory / MCP 节点体系且可自托管；Zapier 的 AI 产品（如 Agents）是付费附加项（2025-09 口径），Make 的 AI 能力绑定在 Enterprise 档 → 是否需要自托管与 MCP 决定选型

## 设计取舍

- **可视化 vs 代码**：n8n 的核心差异化是「同一画布支持 JS/Python Code 节点 + npm 包」——其他工具非此即彼
- **托管 vs 自托管**：n8n 3.0 起自托管必须走 Docker（npm / `npx n8n` 不再支持，也不再发布可运行的 npm 包）；Business / Enterprise 自托管需要 license key 每日 ping license server，遥测默认开启但可关闭（as of 2026-12-23）
- **线性 vs DAG**：Zapier 强制线性，n8n / Make 支持任意 DAG（含循环、分支、并行）
- **横向扩展**：n8n queue mode = main 实例接 trigger/webhook + Redis 排队 + worker 执行 + webhook processor；Starter / Pro 不含该能力，Business 档起提供（as of 2026-12-23）
- **计费可预测性**：n8n 按 execution 计费、步数与数据量不计；Zapier 按 task、Make 按 credit，多步大流量场景成本差异显著

## 相关

- [[entities/n8n]] · [[entities/zapier]] · [[entities/make]]
- n8n-github-repo · n8n-queue-mode
- [[synthesis/Research: n8n]]
