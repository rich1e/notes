---
title: "Fair-code License（受限源码可用许可）"
category: concepts
tags: [licensing, open-source, fair-code, sustainable-use, n8n]
sources:
  - "https://docs.n8n.io/n8n-community-license"
  - "https://github.com/n8n-io/n8n/blob/master/LICENSE.md"
  - "https://github.com/n8n-io/n8n"
  - "https://faircode.io/"
created: "2026-07-30"
updated: "2026-12-23T10:00:35Z"
summary: "介于「完全开源」与「完全专有」之间的软件模型：源码可见、可自托管、可改，但作者保留商业化权。n8n 的代表实现是 Sustainable Use License 1.0（2022 年创建），使用限内部业务或非商业/个人，分发限免费且非商业。"
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 docs.n8n.io/n8n-community-license、仓库 LICENSE.md 与 faircode.io 重写；修正「禁止做竞品」的错误表述，补齐三条限制原文、终止与通知条款，并确认旧 404 路径现已可达"
tier: supporting
---

# Fair-code License（受限源码可用许可）

## 概念

**Fair-code 不是许可证，而是一种软件模型**（faircode.io 原文）：软件

1. generally free to use and can be distributed by anybody
2. has its source code openly available
3. can be extended by anybody in public and private communities
4. is commercially restricted by its authors

推动这个说法的是 n8n 创始人 Jan Oberhauser（faircode.io 联系人页写作 Berlin, Germany、CEO and creator of n8n.io）与 Paradigm 的 Kenneth Malac。faircode.io 明确声明与它列出的组织/项目**没有隶属关系**。

n8n 的代表实现是 **Sustainable Use License**（2022 年创建，现行 Version 1.0）。

## n8n 的两套许可（LICENSE.md 原文口径）

| 范围 | 许可 |
|---|---|
| 主仓库 master 分支里除 `.ee.` 文件名 / `.ee` 目录名之外的全部源码 | Sustainable Use License 1.0 |
| 文件名含 `.ee.` 或目录名含 `.ee` 的源码 | n8n Enterprise License（需单独持有） |
| master 以外的分支内容 | 不在授权范围内 |
| 第三方组件 | 沿用各自原始许可 |

## Sustainable Use License 的三条限制

1. 只能为**自己的内部业务目的**，或**非商业 / 个人用途**使用或修改软件
2. 只能**免费**且为**非商业目的**把软件分发或提供给他人
3. 不得改动、移除或遮蔽许可、版权及其他声明；商标使用依适用法律

配套条款：

- **Notices**：拿到副本的人也要拿到这些条款；改过的副本必须显著标注「已修改」
- **Termination**：违规即自动终止；收到通知后 30 天内停止违规可追溯恢复；再犯永久终止
- **Patents**：附专利许可；若你或你的公司书面主张软件侵权，专利许可立即终止
- **No Liability**：按现状提供，不担保

## 与常见许可证的关系

| 许可证 | 类型 | 可自托管 | 可改 | 可分发 / 提供服务 |
|---|---|---|---|---|
| MIT / Apache-2.0 | OSI 开源 | ✅ | ✅ | ✅ 任意形式 |
| AGPL | OSI 开源（强 copyleft） | ✅ | ✅ | ⚠️ 必须开源你的改动 |
| **Sustainable Use License** (n8n) | **fair-code / source-available** | ✅ | ✅ | ⚠️ 只能免费、非商业地分发；使用限内部业务或非商业/个人 |
| BSL / Business Source License | fair-code 兼容（time-delayed） | ✅ | ✅ | ⚠️ 限时后转开源 |
| 专有许可证 | 私有 | ❌ | ❌ | ❌ |

faircode.io 列出的 fair-code 兼容许可：Business Source License、Commons Clause + 任意 OSI 许可、Confluent Community License、Elastic License 2.0、Server Side Public License、Sustainable Use License。

faircode.io 列出的采用者：Airbyte、CockroachDB、Elastic、HashiCorp、inngest、Keygen、MongoDB、n8n、nango、OpenReplay、Sentry（as of 2026-12-23）。

本轮只逐条核对了 n8n 的两套许可；其余行是通用常识，未在本次刷新中重新取证。

## 实务含义

- **可以**：公司内部用、改、自托管；卖**基于 n8n 的工作流服务**（咨询 / 集成 / 支持）——2022 年从 Apache 2.0 + Commons Clause 换成 Sustainable Use License 时，官方明确说解除了对咨询与支持服务收费的限制
- **不可以**（除非另签商业协议）：把 n8n 做成托管 SaaS 让客户自己连账号搭 workflow——官方 FAQ 的判据是 not making n8n available to your customers for them to connect their accounts and build workflows
- **不可以**：收费分发 n8n 副本；改掉许可或版权声明
- **超出许可的用法**：与 n8n 另签商业协议并付费

## 选用时的判断

- **接受 fair-code**：自托管、内部工具、咨询服务、基于工作流的解决方案
- **必须 OSI 开源**：找替代品（如 Apache 2.0 的 Apache Airflow、MPL 2.0 的 Huginn 等）

## 限制与争议

- n8n 官方明确说：按 OSI 定义，open source 许可证不能包含使用限制，所以 n8n 不自称开源，只说「practically offers most users many of the same benefits」
- 贡献者要签 CLA，n8n 因此可以改许可而不必逐个征求同意
- fair-code 是自创术语，不是行业标准；faircode.io 声明与所列组织/项目无隶属关系
- 边界判断依赖具体条款细节；遇到法务边缘场景需查完整 LICENSE 文本

## 源可达性（as of 2026-12-23）

- `https://docs.n8n.io/reference/license/` 现在 301 到 `https://docs.n8n.io/n8n-community-license`，返回 200（旧记录的 404 已不成立）
- `https://n8n.io/blog/fair-code/` 现在 404，已从 sources 移除

## 相关

- [[entities/n8n]]
- n8n-github-repo
- [[synthesis/Research: n8n]]
