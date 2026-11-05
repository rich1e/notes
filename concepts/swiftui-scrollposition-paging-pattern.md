---
title: "SwiftUI scrollPosition 程序驱动分页模式 —— scrollDisabled + 只读绑定 + 多视图状态同步"
category: concepts
tags:
  - swiftui
  - ios
  - animation
  - state-management
  - concept
sources:
  - "https://www.youtube.com/watch?v=IoLPClPxgsY"
created: "2026-10-30T00:00:00Z"
updated: "2026-10-30T00:00:00Z"
summary: "把 ScrollView 降级为纯渲染容器：scrollDisabled(true) 禁止手滑，scrollPosition(id:) 只读绑定外部 currentIndex（get 返回、set 忽略），翻页只能由 withAnimation 改状态驱动；多个 ScrollView 共享同一状态即获得严格同步的联动分页，文本用 .paging、带间距的截图用 .viewAligned + scrollTargetLayout。"
affinity:
  ios: 0.95
  swiftui: 1.0
provenance:
  extracted: 0.70
  inferred: 0.25
  ambiguous: 0.05
base_confidence: 0.65
lifecycle: draft
lifecycle_changed: "2026-10-30"
tier: supporting
snapshots:
  - "[[_raw/_archived/youtube-IoLPClPxgsY|youtube-IoLPClPxgsY]]"
---

# SwiftUI scrollPosition 程序驱动分页模式

## Context

Onboarding、引导页、轮播展示常需要"只能点按钮翻页、不许手滑"的分页容器，且文案、图片、指示器等多个视图必须严格同步。`TabView(.page)` 不支持禁止手滑，自行用 `scrollOffset` 计算页码又容易出现状态与滚动位置漂移。iOS 17 引入的 `scrollPosition(id:)` 提供了另一条路：**把滚动位置变成状态的投影，而非独立事实来源**。^[inferred]

## Pattern

四个要件（实例来自 Kavsoft iOS 26 Onboarding 教程）：

```swift
ScrollView(.horizontal) {
    HStack(spacing: 0) {
        ForEach(items.indices, id: \.self) { index in
            PageView(item: items[index])
                .frame(width: containerWidth)   // 每页宽 = 容器宽
        }
    }
}
.scrollIndicators(.hidden)
.scrollDisabled(true)                            // ① 禁止手滑
.scrollTargetBehavior(.paging)                   // ② 分页对齐
.scrollPosition(id: .init(get: {                 // ③ 只读绑定
    currentIndex
}, set: { _ in }))                               //    set 空实现，状态只出不进

// ④ 翻页 = 改状态 + 动画，ScrollView 被动跟随
withAnimation(animation) {
    currentIndex = min(currentIndex + 1, items.count - 1)
}
```

**本质**：ScrollView 被降级为"状态的动画渲染器"。`currentIndex` 是唯一事实来源，任何视图（文本、截图、指示器、按钮文案）读取同一状态，天然同步——不需要页码回调、不需要协调两个滚动偏移。^[inferred]

## .paging 与 .viewAligned 的选择

| 内容形态 | 选择 | 原因 |
|---|---|---|
| 页宽 = 容器宽、零间距（文本页） | `.paging` | 整页翻转，一页一停 |
| 页宽 < 容器宽、带间距（截图卡片） | `.viewAligned` + `.scrollTargetLayout()` | 按对齐目标停驻，允许露出相邻页边缘 |

截图页若误用 `.paging`，分页宽度与卡片宽度不匹配会导致停驻位置错乱。`.viewAligned` 需要 `.scrollTargetLayout()` 标记 HStack 以声明哪些子视图是对齐目标。^[inferred]

## 多视图联动实例

Kavsoft Onboarding 中两个 ScrollView 各自只读绑定同一 `currentIndex`：

- `TextContentView`：`.paging`，非活动页 `.compositingGroup() + .blur(radius: 30) + .opacity(0)`
- `ScreenshotView`：`.viewAligned`，外层再叠加 `scaleEffect(items[currentIndex].zoomScale, anchor:)` 做每页独立推近

指示器、Continue/Get Started 文案、完成回调也全部由 `currentIndex` 派生，无一分支需要监听滚动事件。完整实现见 [[misc/web-youtube-com-watch-v-iolpclpxgsy]]。

## 适用与边界

**适用**：onboarding / 功能引导、步骤流（Stepper 式）、禁止手滑的展示轮播、多视图精确联动。

**边界与代价**：

- 放弃手滑即放弃滚动的直接操纵感，用户只能按按钮顺序前进/后退；页数多时应提供指示器点按跳转等补偿路径。^[inferred]
- `set: { _ in }` 丢弃了滚动位置回写，意味着状态机不感知滚动——若日后允许手滑，需要改成双向绑定并处理页码取整。^[inferred]
- 无障碍：scrollDisabled 后 VoiceOver 的滚动手势同样失效，需验证辅助功能下的翻页路径。^[ambiguous]
- 本模式是"状态驱动视图"的声明式路线，与 [[concepts/swiftui-animatablemodifier-pattern]] 的"animatableData 数值插值"路线互补：前者适合页级离散状态，后者适合连续进度动画。^[inferred]

## 相关页面

- [[misc/web-youtube-com-watch-v-iolpclpxgsy]] — 模式来源：Kavsoft iOS 26 Onboarding 完整实现
- [[concepts/swiftui-framework]] — 状态驱动声明式 UI 的框架基础
- [[references/kavsoft-swiftui-custom-keyboard-toolbar]] — 同作者另一教程，采用 Animatable 连续插值路线作对照
- [[concepts/swiftui-animatablemodifier-pattern]] — 互补的连续动画路线
- [[synthesis/concepts-swiftui-scrollposition-paging-pattern × concepts-animation-easing-functions]] — 状态空间对时间轴 seek 问题的消解 + 曲线分工
- [[synthesis/misc-web-youtube-com-watch-v-iolpclpxgsy × projects-dayfold-concepts-drawer-architecture]] — 连续视差对本模式的边界与张力的姊妹分析

## Sources

- [[_raw/_archived/youtube-IoLPClPxgsY]] — 抽帧转录快照（360s / 540s / 720s / 770s 帧为本模式直接依据）
- 原视频：[Kavsoft — New iOS 26 Style OnBoarding Animation Using SwiftUI](https://www.youtube.com/watch?v=IoLPClPxgsY)
