---
title: >-
  Fake-IP 模式：本机 DNS 结果一律不可信
category: concepts
tags: [dns, security]
sources:
  - session 2026-12-24（Clash Verge TUN 实测）
summary: >-
  代理开启 TUN + fake-ip 后，所有域名（含不存在的）都被映射到 198.18.47.x 保留段；dig 与系统解析器同一结果，排查「解析到哪」必须改用 DoH。
created: 2026-12-25T05:41:04Z
updated: 2026-12-25T05:41:04Z
tier: peripheral
lifecycle: draft
lifecycle_changed: "2026-12-25"
base_confidence: 0.78
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
---

# Fake-IP 模式：本机 DNS 结果一律不可信

- Clash Verge（`verge-mihomo`，TUN 模式 + fake-ip，混合端口 7897）会把**任意**域名解析成 `198.18.47.x`，并按查询顺序递增分配。^[extracted]
- `198.18.0.0/15` 是 RFC 2544 的基准测试保留段，出现在生产解析里必然是人造的。^[extracted]
- 判定信号：连 `anything.invalid`、`test.sns`、`example.com` 都能拿到地址，且数值连续递增。^[extracted]
- `dig @1.1.1.1`、`@8.8.8.8` 同样被劫持 → 拦截发生在 TUN 层，不是 `/etc/resolv.conf` 配置问题，改 resolv.conf 无效。^[inferred]

## 正确验证方式

用 DoH 绕过 UDP 53：

```
curl -H 'accept: application/dns-json' 'https://1.1.1.1/dns-query?name=<domain>&type=A'
```

`Status: 3` 即 NXDOMAIN（根区 SOA 直接拒答）；`Status: 0` 的 `Answer` 才是真实记录。两个独立解析器（Cloudflare + Google）结果一致才可下结论。

注意 `dns.google/resolve` 会带 `Comment` 字段标明应答来自哪个权威服务器，排查「发布到底生效没有」时比 Cloudflare 的缓存视图更有用。^[inferred]

相关：[[concepts/sol-site-dns-bridge]]、[[skills/sns-record-update-without-web-ui]]
