---
title: App Store Connect API 的隐性陷阱
category: references
tags: [ios, app-store, api-design, reference]
aliases: [ASC API pitfalls, App Store Connect API traps]
sources:
  - "repo:github.com/erayendes/app-store-connect-mcp"
summary: >-
  App Store Connect API 常在“看似成功”时给出错误答案：三字母地区码、403/409 的两种含义、送审顺序、部分失败的批量写入，以及只能去网站完成的操作。按类别整理的避坑清单。
valid_from: 2026-11-26
provenance:
  extracted: 0.94
  inferred: 0.05
  ambiguous: 0.01
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:21:46Z
updated: 2026-12-02T09:21:46Z
relationships:
  - target: "[[entities/heimdall-asc-mcp]]"
    type: related_to
  - target: "[[skills/ios-app-store-publishing]]"
    type: related_to
---

# App Store Connect API 的隐性陷阱

App Store Connect API 很少大声失败；更常见的是**对错误的问题给出一个看起来合理的答案**。以下陷阱来自 Heimdall 在真实账号上的开发记录（2026-11 的 3.4.0 文档），与是否使用 Heimdall 无关。

## 一、不是错误的错误答案

| 陷阱 | 表现 | 应对 |
|---|---|---|
| **地区码是三字母** | Apple 要 `USA` / `TUR` / `DEU`；传 `US` / `TR` / `DE` 不报错，返回 200 + 空列表，读起来像“该国无数据” | 调用前统一转成 ISO-3166 alpha-3 |
| **列表返回链接而不是值** | 订阅的 `/prices` 不带价格；不对 price point 做 `include` 只能拿到关系 ID | 用宏工具直接返回价格与数值 |
| **Apple 从不返回国家名** | 价格行和 `/v1/territories` 都只有代码 | 自己维护代码→名称映射 |
| **报告请求不是报告** | Analytics 新建 report request 只是启动流水线，一天以上没有产出；“No instances” 是新请求的正常状态 | 不要把空实例当失败；查询不应顺带创建请求 |
| **一份报告可能分多段** | 单个 instance 可拆成多个 segment，只读第一段会得到“看起来完整”的部分答案 | 拼接所有 segment 并报告段数 |
| **空 StoreKit 列表 ≠ 没有购买** | `lookup_order` 返回 status 1，表示 Apple 不认识这个 order ID | 在工具说明里写清楚 |
| **“没有”有时是 404** | 空 to-one 关系返回 404 或 `data: null`；从未设置的 retention message URL 也是 404 | 当作“无”，但 403/5xx/网络错误仍是错误 |
| **key 的角色永远读不回来** | 团队 key 的角色创建时确定，任何响应都不返回；个人 key 静默继承创建者的角色与 app 限制 | 用 `asc__status(check_capabilities:)` 逐区探测，403 才知道不够 |

## 二、被接受但静默错误

- **平台错误的送审会被接受。** 以 iOS 创建的 submission 可以装进 macOS / visionOS 版本，直到发布时才发现不对。应从版本读取平台，读不到就停止而不是猜。
- **过期文本不会阻止送审。** “What's New” 写的是上一版、促销文案提的是已结束的折扣、某语言在线上有译文而新版是空白——提交仍然“完整”，App Review 才会发现。
- **批量写入中途失败不告诉你写到哪。** 第 11 个 locale 返回 409 时，前 10 个已经写入，错误里没有说明。应在发送前按 Apple 限制校验：description 4000、keywords 100、What's New 4000、promotional text 170、URL 255 字符。

## 三、指向错误方向的错误码

| 错误 | 两种含义 | 如何区分 |
|---|---|---|
| **403** | ① key 角色不够；② 账号有未签署/过期的协议 | 读错误码 `FORBIDDEN.REQUIRED_AGREEMENTS`；协议问题只有 Account Holder 能在 developer.apple.com 接受，换 key 无用。“Agreements, Tax, and Banking” 是另一个协议 |
| **409** | ① 资源在当前状态不可改（审核中/已发布）；② 传了非法值（`ENTITY_ERROR`） | 两者分开提示；发送前按 schema 校验 body，字段错误带路径返回 |
| **401（Production）** | key 坏了；或 app 尚未在 App Store 发布 | App Store Server API 对未发布 app 在 Production 返回 401，Sandbox 可用 |
| **4000015** | 通知历史缺少日期范围 | 必须提供 start / end，且每次最多 20 条 |

还有一些错误只说了“哪里错”，没说“接下来做什么”：`Entity with locale: en-US already exists`、introductory offer 缺 `territory`、`another build is already in beta review`。成熟客户端应把已知错误的下一步写进返回信息。

## 四、顺序与组合规则

- **App 的第一个 IAP/订阅不能单独送审**，必须与一个新 app 版本放在同一个 submission；第一个订阅版本要与订阅组版本一起。
- **截图仍在处理时会阻止送审**：Apple 返回 409，直到每个 placement 处理完成。
- **截图与预览的排序是分开的**：把两者当一个列表重排会 409。
- **IAP 版本只接受一张图**：schema 暴露 `images` 列表，但第二张会 409。
- **schema 里的 checksum 算法可能不工作**：build 上传 commit 提供 SHA-256，但 2026-10 的实测中 Apple 返回 409 并接受 MD5。
- **submission item 不能同时 include 两种 experiment 关系**：同时请求返回 400，V2 才是线上版本。
- **v1 端点已下线**：订阅与 IAP 的 localization / image / submission，以及 v1 的 product page test。
- **除每小时 3,600 次外还有每分钟上限**：Apple 文档只写每小时，实测每分钟约 300 次；应同时按两个窗口节流。

## 五、API 根本做不到的事

这些必须去 App Store Connect 网站：

- **App Privacy 数据收集问卷**：无端点，但每个 app 送审前都必须发布。
- **EU trader 状态**：在欧盟销售的前提，每账号由 Account Holder 或 Admin 设置一次。
- **协议状态**：Apple 移除了报告该状态的端点。
- **审核拒绝原因**：不在 API 中，只能在 Resolution Center 查看。
- **某类分析报告的首次请求**：仅 Admin 可做，且 App Store Connect UI 没有入口，只能走 API。
- **创建全新的 app 记录**：许多账号无法通过 API 创建；先在网站建一次，之后用 API 管理。

因此，任何“可以送审了吗”的自动检查都应把前几项放进 `manualChecks`，不能因为 `ready: true` 就宣称完全就绪。

## Related

- [[entities/heimdall-asc-mcp]] — 上述陷阱的实现方与出处
- [[skills/ios-app-store-publishing]] — 手工发布流程，可与本页对照
- [[references/apple-developer-nstextattachment-docs]] — Apple 官方文档的另一种一手来源

## Sources

- <https://github.com/erayendes/app-store-connect-mcp/blob/main/docs/PITFALLS_en.md> — 原文 `docs/PITFALLS_en.md`（随仓库 v3.4.0，2026-12-02 克隆读取）
