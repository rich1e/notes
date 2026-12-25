---
title: >-
  Cloudflare Pages 自定义域要求 DNS 托管在 Cloudflare
category: concepts
tags: [cloudflare, dns]
sources:
  - https://developers.cloudflare.com/pages/configuration/custom-domains/
  - session 2026-12-24（rich-1e.sol.site 绑定实测）
summary: >-
  给 Pages 项目绑外部权威的域名时，仪表盘会强制「转移 DNS」并走进死路；用 Pages domains API 可以只绑域名不碰 DNS，再在外部提供商加 CNAME。
created: 2026-12-25T05:41:04Z
updated: 2026-12-25T05:41:04Z
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-12-25"
base_confidence: 0.72
provenance:
  extracted: 0.6
  inferred: 0.35
  ambiguous: 0.05
---

# Cloudflare Pages 自定义域要求 DNS 托管在 Cloudflare

## 现象

- 在 Pages 项目 → 自定义域里添加一个权威 NS 不在 Cloudflare 的主机名（例：SNS 管的 `x.sol.site`），界面直接跳到「DNS 转移管理」，要求先把 DNS 迁到 Cloudflare。^[extracted]
- 这一步对 `.sol.site` 是死路：权威 NS 固定在 `ns1/ns2.sns.id`，用户改不了，zone 会永远停在 pending。^[inferred]
- 前置诱因：如果此前把同一个主机名当成一个站点加进过 Cloudflare 账号，Pages 更会认定这个 zone 应该归它管。先删掉那个空 zone 再试是第一个排除项。^[inferred]

## API 绕过

```
POST /accounts/{account_id}/pages/projects/{project}/domains
{"name": "x.sol.site"}
```

- 这个端点**只把域名挂到项目上，不创建也不要求任何 DNS 记录**（文档明确写明：仪表盘流程才会自动建 CNAME，API 不会）。^[extracted]
- 绑定后返回 `status: initializing`，随即变 `pending`，`verification_data.error_message` 为 `CNAME record not set`；证书 CA 是 Google，验证方式是 HTTP。^[inferred]
- 之后在真正的 DNS 提供商加 CNAME → `<project>.pages.dev`，Pages 会自己往下走验证与签证书。^[inferred]

## 限制与取舍

- 手工在外部 DNS 加 CNAME、但**没有先在 Pages 里关联域名**，会稳定得到 522。绑定必须先于 DNS。^[extracted]
- 只给 Cloudflare 用的项目该优先选 Vercel / Netlify：它们原生接受外部 DNS 的 CNAME，不需要 zone 归属。^[inferred]

相关：[[concepts/sol-site-dns-bridge]]、[[concepts/fake-ip-dns-hijack]]
