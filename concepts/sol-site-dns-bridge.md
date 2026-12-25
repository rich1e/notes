---
title: >-
  Sol.site — 把链上记录翻译成 DNS
category: concepts
tags: [dns, web3, solana]
sources:
  - https://docs.sns.id/collection/sns-v2/sol.site/how-it-works.md
  - https://docs.sns.id/collection/sns-v2/sol.site/website-configuration.md
  - session 2026-12-24（rich-1e.sol.site 实测）
summary: >-
  SNS 给出的 <name>.sol.site 子域由自建权威 DNS 按需读链上记录回答；只认 A/AAAA/CNAME/TXT/MX，通配 A 默认指向 SNS 自家托管，通用的 url 记录不参与解析。
created: 2026-12-25T05:41:04Z
updated: 2026-12-25T05:41:04Z
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-12-25"
base_confidence: 0.68
provenance:
  extracted: 0.6
  inferred: 0.35
  ambiguous: 0.05
---

# Sol.site — 把链上记录翻译成 DNS

## 解析路径

- `<name>.sol.site` 的权威服务器是 `ns1.sns.id` / `ns2.sns.id`；解析层收到查询后按域名取出链上记录账户，翻译成标准 DNS 应答，不依赖浏览器插件。^[extracted]
- 支持并**只支持** `A` / `AAAA` / `CNAME` / `TXT` / `MX` 五类。IPFS 托管要 CNAME 指向网关 + `_dnslink` 的 TXT 两条配合。^[extracted]
- 托管静态站的三条路：VPS 给 A/AAAA；GitHub Pages / Vercel / Netlify 给 CNAME（必要时加验证 TXT）；IPFS 给 CNAME + `_dnslink`。^[extracted]

## url 记录不是 DNS

- `url`、`twitter`、`bio` 这类是 profile 页的展示字段，**不参与 DNS 解析**。写了 `url` 不会让 `<name>.sol.site` 跳转或改变解析。^[extracted]
- 实测：给 `rich-1e.sol` 写入 `url = https://rich-1e-blog.pages.dev` 后，`rich-1e.sol.site` 仍是 HTTP 200 的 profile 页，响应无 `Location` 头，也没有任何跳转能力。^[inferred]

## 通配 A 与发布延迟

- 实测 `rich-1e.sol.site` 与 `bonfida.sol.site` 返回同一个 IP、TTL `21600`（6 小时）→ `*.sol.site` 是通配 A，默认指向 SNS 自家托管。^[inferred]
- 实测：链上 `CNAME` 记录账户已创建成功（191 字节，数据内含 `rich-1e-blog.pages.dev`），但几分钟内权威 NS 仍返回通配 A。说明记录上链 ≠ DNS 立即变更；官方口径是「几分钟到 48 小时」。^[inferred]
- 推论：即便生效，6 小时 TTL 意味着改错一次会在解析层缓存很久，改之前先确认内容。^[inferred]

相关：[[entities/solana-name-service]]、[[concepts/cloudflare-pages-custom-domain-ownership]]、[[skills/sns-record-update-without-web-ui]]
