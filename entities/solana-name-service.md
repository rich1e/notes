---
title: >-
  Solana Name Service (SNS)
category: entities
tags: [web3, solana, mcp]
sources:
  - https://mcp.sns.id/mcp
  - https://docs.sns.id/collection/sns-v2/sol.site/website-configuration.md
  - session 2026-12-24（rich-1e.sol 记录更新实测）
summary: >-
  Solana 上的 .sol 域名体系：Name Service 与 Records 两套链上程序，记录按类型各占一个 PDA；官方 MCP 服务器 sns-agent 只构造未签名交易，签名与广播一律由用户钱包完成。
created: 2026-12-25T05:41:04Z
updated: 2026-12-25T05:41:04Z
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-12-25"
base_confidence: 0.7
provenance:
  extracted: 0.8
  inferred: 0.15
  ambiguous: 0.05
---

# Solana Name Service (SNS)

- 链上域名后缀是 `.sol`；Sol.site 与个人主页把显示名写成 `<name>.sns`，两者是同一个域。（实测：`rich-1e.sol.site` 页面标题为 `rich-1e.sns`）^[extracted]
- 两套程序分工：**Name Service**（`namesLP…awRkX`，持有域名账户，96 字节）与 **Records**（`HP3D4…FuFjZ`，每条记录一个独立 PDA）。^[extracted]
- 记录类型不是自由文本，是固定枚举：`IPFS / ARWV / SOL / ETH / BTC / LTC / DOGE / email / url / discord / github / reddit / twitter / telegram / pic / SHDW / POINT / BSC / INJ / backpack / A / AAAA / CNAME / TXT / background / BASE / IPNS / bio`。^[extracted]
- 记录指令的 data 编码为 `[tag][u32 字段长度][u8 名称长度][名称][u32 内容长度][内容]`，名称仍是字符串（`url`、`CNAME`），长度前缀自洽。^[inferred]

## 官方 MCP 服务器

- 地址 `https://mcp.sns.id/mcp`，流式 HTTP + SSE，Cloudflare 前置；`serverInfo` 为 `sns-agent 0.1.0`。^[extracted]
- 五个工具：`check_domains`、`register_domain_tx`、`set_primary_domain_tx`、`get_domain_records`、`manage_record_tx`。^[extracted]
- **所有 `*_tx` 工具只返回未签名交易**（base58 + base64），从不签名也不广播；费用的支付方固定是域名 owner。^[extracted]
- `get_domain_records` 实测不可靠：对 `rich-1e` 和 `bonfida` 都返回空 `records: {}`。要判断记录是否存在，直接读链上记录账户。^[inferred]
- `manage_record_tx` 会自己纠偏 `effective_action`：传 `update` 但记录不存在时，返回的交易是 `create`。^[extracted]

## 身份与费用

- owner 是域名的 Possession 地址，同时是签名者和手续费支付方；换钱包前先核对地址，否则交易签不出来。^[extracted]
- 记录写入的手续费量级约 0.00001 SOL，属于常规账户租金，不是交易费大头。^[inferred]

相关：[[concepts/sol-site-dns-bridge]]、[[skills/sns-record-update-without-web-ui]]
