---
title: "App Store 素材资源最佳做法：从产品页叙事到素材库提交"
category: misc
tags: [ios, app-store, ux, media, reference]
sources:
  - "https://developer.apple.com/cn/app-store/asset-best-practices/"
source_url: "https://developer.apple.com/cn/app-store/asset-best-practices/"
created: 2026-11-17T09:49:54Z
updated: 2026-11-17T09:49:54Z
summary: >-
  Apple 官方指南：App Store 素材应聚焦核心体验、符合全球与 4+ 年龄分级，以图标、顶部横幅、搜索结果、App 内活动、截屏和 App 预览组成一致的预下载叙事。
affinity:
  dayfold: 1
promotion_status: misc
stub: false
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: 2026-11-17
tier: supporting
relationships:
  - target: "[[concepts/app-store-asset-storytelling]]"
    type: related_to
  - target: "[[skills/ios-app-store-publishing]]"
    type: related_to
---

# App Store 素材资源最佳做法

## Overview

Apple 官方的 App Store 素材资源指南，覆盖 App 图标、产品页顶部横幅、搜索结果素材、App 内活动、截屏、App 预览与提交链路。其核心不是“把图片做得更漂亮”，而是让用户在下载前准确理解核心体验、建立合理预期，并形成一致的品牌印象。

页面同时给出政策底线、面向全球受众与 4+ 年龄分级的视觉标准。具体像素尺寸、视频时长和编码要求不在本页固化，应提交前查阅 App Store Connect 的当前规格。

## Key Points

### 素材资源是完整系统

- App 预览与截屏解释“实际使用是什么样”，创意素材资源用于品牌、季节性服务、新内容和活动推广。
- App 图标同时出现在商店、聚焦搜索和主屏幕，是最需要跨尺寸保持辨识度的品牌资产。
- 产品页顶部横幅决定第一印象；搜索结果素材决定用户是否愿意进入产品页；App 内活动素材覆盖限时内容。
- 在 iOS 27、iPadOS 27 及更高版本中，创意素材资源会出现在产品页、搜索结果和精选推荐位置。
- 所有素材应共享配色、图标、字体、文案和语气，形成连贯的故事，而不是一组彼此无关的广告图。^[inferred]

### 必须守住的内容边界

| 禁止项 | 原因 |
|---|---|
| 具体价格、折扣 | 避免对全球市场快速过期 |
| 网站 URL、版权符号 | 不属于商品页素材的表达职责 |
| 其他平台或市场标志 | 避免误导平台归属 |
| 无法核实的奖项或荣誉 | 素材必须真实可验证 |
| “编辑推荐”“今日 App”等 Apple 授予荣誉 | App Store 已在商品旁展示这些信号 |

App Store 上的素材必须符合 **4+ 年龄分级**的展示标准，即使 App 本身面向更高年龄。应避免露骨、仇恨、自残、毒品、性暗示、刻板印象及误导性宗教内容；含暴力的游戏可以使用动作画面，但不能出现血腥、露骨伤害或直接指向用户的武器。

### 图像与视频

- **图像**：使用当代摄影、插画或平面设计；文本只用于增强信息，必须简短并覆盖 App 支持的语言。
- **可读性**：关键元素与文字在不同位置、设备和方向下仍要清晰；核心图案放在安全区域内并靠近构图中心，避免意外裁切。
- **视频**：选择有冲击力的海报帧，开场直接呈现价值主张，控制剪辑节奏，避免频繁快切和快速移动。
- **循环**：视频会自动播放并循环，首尾必须无缝，音频循环也不能出现断裂。
- **静音优先**：多数场景默认静音，信息必须在无声音时仍能完整传达；声音用于氛围，不应成为理解内容的前提。

### 各展示位的关键规则

| 展示位 | 关键规则 |
|---|---|
| App 图标 | 独特、易记、在 App Store、聚焦搜索和主屏幕的各尺寸下都清晰；可用 Icon Composer 制作适配 Liquid Glass 的分层图标 |
| 产品页顶部横幅 | 聚焦一个清晰理念，优先考虑第一次接触 App 的访客；使用模板安全区域，并用产品页优化测试备选 |
| 搜索结果 | 用途要一眼可见，优先展示真实界面、内容或游戏画面；未配置搜索素材时会回退到 App 内活动、预览或截屏 |
| App 内活动 | 同时准备 16:9 横向活动卡与 9:16 纵向详情素材；活动徽章负责标识类型，素材应补充而非重复徽章 |
| 截屏 | 产品页最多 10 张，搜索结果按方向最多显示 3 张；展示实际体验，以最强功能开场并形成连贯故事 |
| App 预览 | 产品页最多 3 个，搜索结果也最多 3 个；使用真实 UI 或游戏画面，构建开头、中间、结尾的完整叙事 |

### 提交与验证

- 素材可随新版本提交，也可在素材库中单独提交。
- 可使用 App Store Connect、App Store Connect API 或产品页预览工具完成提交前检查。
- 已批准素材集中存放在素材库，可查看每个素材在 App Store 中的使用位置。
- 自定产品页面和产品页面优化适合承载不同受众或测试不同创意，但不应替代基础产品页的核心叙事。^[inferred]

## Open Questions

- 创意素材资源在 iOS 27 之前的具体回退组合，需要结合当前 App Store Connect 规格逐项验证。
- 不同地区、设备和语言下的安全区与裁切差异，页面只给原则，落地时仍须以预览工具和当前规格为准。

## Related

- [[concepts/app-store-asset-storytelling]] — 从本指南提炼的通用素材叙事模型
- [[skills/ios-app-store-publishing]] — 从证书、Archive 到 TestFlight 和审核的完整发布流程
- [[projects/dayfold/references/app-icon-resources-layout]] — 主图标与 alternate icon 在 Xcode 项目中的三处资源布局

## Sources

- [App Store 素材资源最佳做法和资源 — Apple Developer](https://developer.apple.com/cn/app-store/asset-best-practices/)
