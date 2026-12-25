---
title: >-
  不用 SNS 网页 UI 更新 .sol 记录
category: skills
tags: [web3, solana, mcp, dns]
sources:
  - https://mcp.sns.id/mcp
  - session 2026-12-24（rich-1e.sol url / CNAME 两次写入）
summary: >-
  MCP 生成未签名交易 → 本地解码校验 → 起一个本地 HTML 页签现拉 blockhash 后交给钱包签发的完整流程，含六个实测踩过的坑。
created: 2026-12-25T05:41:04Z
updated: 2026-12-25T05:41:04Z
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-12-25"
base_confidence: 0.7
provenance:
  extracted: 0.55
  inferred: 0.4
  ambiguous: 0.05
---

# 不用 SNS 网页 UI 更新 .sol 记录

**适用场景**：sns.id 的「Other records → 记录类型」编辑入口只在连接钱包后出现，找不到入口时，直接走 MCP 构造交易。

## 流程

1. **取 owner 公钥** —— `sns.id/domain/<name>` 页面的 `Ownership` 区块。这是唯一的必需外部输入。
2. **生成交易** —— `manage_record_tx`，参数 `action / domain（不带 .sol）/ record / owner / content`。`content` 对 `url` 是带 scheme 的完整 URL，对 `CNAME` 是裸主机名（`xxx.pages.dev`）。
3. **解码校验（不要跳过）** —— 解出指令链，确认三件事：记录名与内容逐字节正确、账户表里只有 System Program + Name Service + Records 程序、费用支付方等于 owner。第三方 MCP 构造什么，只有这一步能验。
4. **本地签名页** —— 起 `127.0.0.1` 静态页，`Transaction.from(bytes)` 后 **重新设置 `recentBlockhash`**，再 `provider.signAndSendTransaction(tx)`，轮询 `getSignatureStatuses` 到 `confirmed/finalized`。
5. **上链验证** —— 直接 `getMultipleAccounts` 读记录 PDA，确认 `data` 里含目标字符串。

## 实测踩过的坑

- **blockhash 约 60–90 秒过期**：把 base64 攒着稍后再签必然失败，`Transaction recentBlockhash required` 或静默超时。必须在签名瞬间现拉。
- **`api.mainnet-beta.solana.com` 对浏览器返回 403** `Access forbidden`。换 `https://solana-rpc.publicnode.com`（`Access-Control-Allow-Origin: *`），并留回退列表。
- **注入式钱包必须先 `connect()`**，否则报 `The requested method and/or account has not been authorized by the user`。OKX 注入在 `window.okxwallet.solana`。
- **`getLatestBlockhash` 的结果是 `{context, value}`**，直接解构外层会拿到 `undefined`，报同一句 `recentBlockhash required`，容易误判成钱包问题。
- **zsh 的 `read` 没有 `-p`**（那是 bash 的），写着会报 `no coprocess`，整条 `&&` 链直接中断。
- **调试自己的浏览器环境不可靠**：superpowers-chrome 用独立 profile，没有任何钱包扩展。签名只能在用户自己的浏览器里完成，只能把页面交付过去。

## 边界

- 私钥永远不经过 CLI。本地页只负责「拿到最新 blockhash + 转交钱包」，不碰密钥。
- 记录改完不等于业务生效：`.sol.site` 的 DNS 另行发布，见 [[concepts/sol-site-dns-bridge]]。

相关：[[entities/solana-name-service]]、[[concepts/fake-ip-dns-hijack]]
