---
title: "Kavsoft：iOS 26 风格 Onboarding 动画（SwiftUI 同步分页 + 截图缩放 + Liquid Glass）"
category: misc
tags:
  - swiftui
  - ios
  - xcode
  - animation
  - reference
sources:
  - "https://www.youtube.com/watch?v=IoLPClPxgsY"
source_url: "https://www.youtube.com/watch?v=IoLPClPxgsY"
created: "2026-10-30T00:00:00Z"
updated: "2026-10-30T00:00:00Z"
summary: "Kavsoft 17 分钟教程：用 SwiftUI 复刻 iOS 26 首次启动 Onboarding 动画。核心是 scrollPosition 只读绑定 + scrollDisabled 的程序驱动分页（文本 .paging / 截图 .viewAligned 双 ScrollView 共享 currentIndex）、非活动文本 blur+opacity 过渡、按截图显示比例缩放设备圆角、每页独立 zoomScale/zoomAnchor 推近镜头，以及 glassProminent 按钮与完成回调。"
affinity:
  ios: 0.9
  swiftui: 1.0
promotion_status: misc
stub: false
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: "2026-10-30"
tier: supporting
snapshots:
  - "[[_raw/_archived/youtube-IoLPClPxgsY|youtube-IoLPClPxgsY]]"
---

# Kavsoft：iOS 26 风格 Onboarding 动画

Kavsoft 2026-02-19 发布的 17 分钟教程，用 SwiftUI 复刻 iOS 26 首次启动（First Time Onboarding）动画：底部文案分页切换 + 上方手机截图同步翻动 + 特定页面向截图局部推近（zoom），最后以 Get Started 按钮收尾。组件名为 `iOS26StyleOnBoarding`，演示环境 Xcode 26.3 / macOS 26.3。

> **提取方式**：视频无字幕轨（fabric / yt-dlp 均失败），本页内容由浏览器 720p 跳帧视觉转录（14 个关键时间点）。代码可能有微小字面差异，**未获得源码、未编译验证**；`animation` 属性的默认值定义帧未捕获。

## 整体结构

```swift
ZStack(alignment: .bottom) {
    ScreenshotView()                 // 截图分页（共享 currentIndex）
        .compositingGroup()
        .scaleEffect(items[currentIndex].zoomScale,
                     anchor: items[currentIndex].zoomAnchor)
        .padding(.top, 35)
        .padding(.horizontal, 30)
        .padding(.bottom, 220)       // 给底部控制区让位

    VStack(spacing: 10) {            // 底部控制区，固定 210 高
        TextContentView()
        IndicatorView()
        ContinueButton()
    }
    .frame(height: 210)

    BackButton()
}
.preferredColorScheme(.dark)
```

`Item` 模型：`id / title / subtitle / screenshot: UIImage? / zoomScale: CGFloat = 1 / zoomAnchor`（默认居中）。状态仅两个：`currentIndex: Int` 与 `screenshotSize: CGSize`。

## 核心机制

### 1. 双 ScrollView 共享 currentIndex 的程序驱动分页

文本与截图是两个独立的水平 ScrollView，都 **禁止手滑**（`.scrollDisabled(true)`），都用 `scrollPosition(id:)` **只读绑定**同一个 `currentIndex`（get 返回状态，set 空实现）。翻页只能由 Continue / Back 按钮经 `withAnimation` 改写状态，两个视图因此严格同步。抽象与适用边界见 [[concepts/swiftui-scrollposition-paging-pattern]]。

两者的分页行为按内容形态分别选择：

| 视图 | 布局 | scrollTargetBehavior |
|---|---|---|
| 文本 | `HStack(spacing: 0)`，每页宽 = 容器宽 | `.paging` |
| 截图 | `HStack(spacing: 12)`，图片 `.aspectRatio(.fit)` | `.viewAligned` + `.scrollTargetLayout()` |

### 2. 文本页：compositingGroup + blur/opacity 过渡

```swift
.compositingGroup()
.blur(radius: isActive ? 0 : 30)
.opacity(isActive ? 1 : 0)
```

非活动页 30pt 高斯模糊 + 全透明，切页时由 withAnimation 插值，形成"模糊淡出、清晰淡入"的纵深切换。`compositingGroup()` 先把整页合成离屏位图再做模糊，避免逐子视图模糊的性能与视觉问题。

### 3. 设备圆角按截图显示比例缩放（本教程最可迁移的 insight）

固定圆角值在小屏设备上显得过圆、大屏上显得过方。教程用 `onGeometryChange(for: CGSize.self)` 测出截图当前显示尺寸，再按比例换算：

```swift
var deviceCornerRadius: CGFloat {
    if let imageSize = items.first?.screenshot?.size {
        let ratio = screenshotSize.height / imageSize.height
        let actualCornerRadius: CGFloat = 190   // 原截图本身的圆角，需按素材调整
        return actualCornerRadius * ratio
    }
    return 0
}
```

`190` 是示例 iPhone 17 Pro 截图的原始圆角，**换素材必须改**。截图区 `.clipShape(shape)` 裁剪、外层 `.containerShape(...)` 提供玻璃交互形状。设备框用三层描边模拟真机：白 6pt（外）+ 黑 4pt（中）+ 黑 6pt 内缩 4pt（内），整体 `.padding(-6)` 外扩。

### 4. 每页独立 zoomScale / zoomAnchor 推近镜头

`scaleEffect` 作用在整个 ScreenshotView 上，参数按当前页读取，因此切页时缩放随动画插值：

```swift
// 调用侧示例（ContentView）：
.init(id: 2, ..., zoomScale: 1.3, zoomAnchor: .bottom),
.init(id: 3, ..., zoomScale: 1.2, zoomAnchor: .init(x: 0.5, y: -0.1))
```

`zoomAnchor` 决定放大时聚焦截图哪个部位（底部 / 顶部偏外），让不同页面展示 App 的不同区域。配套的 `VariableGlassBlur` 层只在 `zoomScale != 1` 的页面显示（`.glassEffect(.clear.tint(.black.opacity(0.5)), in: .rect)` + blur + 负 padding 扩展），给放大截图边缘补玻璃模糊过渡，属可选装饰。

### 5. Liquid Glass 控件与完成回调

- Continue：`.buttonStyle(.glassProminent)` + `.buttonSizing(.flexible)` + `.tint(tint)`，横向撑满
- Back：`.buttonStyle(.glass)` + `.buttonBorderShape(.circle)`，`chevron.left`
- 指示器：活动页 Capsule 从 6pt 圆点拉伸为 25pt 长条（`width: isActive ? 25 : 6`）
- 最后一页按钮文案 `Continue → Get Started`，`.contentTransition(.numericText())` 过渡；点击调用 `onComplete()` 回调，由调用方决定结束 onboarding 后的去向

## 与 vault 既有知识的关系

- 与同作者 [[references/kavsoft-swiftui-custom-keyboard-toolbar]] 同属 iOS 26 Liquid Glass 系列：那篇用 `View, Animatable` + `animatableData` 做数值插值（见 [[concepts/swiftui-animatablemodifier-pattern]]），本篇**没有用** AnimatableModifier——所有动画都是"状态 → withAnimation → 视图属性插值"的声明式路径，两种路线可按复杂度选择。^[inferred]
- 双 ScrollView 状态同步是 [[concepts/swiftui-framework]] 状态驱动声明式 UI 的典型应用；`glassProminent` / `glassEffect` 与 [[references/swiftui-ios26-toolbar-transitions-morphing]] 记录的 iOS 26 新 API 同代。

## 复用场景

- App 首次启动引导页 / 新功能介绍页（What's New）
- 需要"文案 + 产品截图"联动翻页且禁止用户手滑的展示流
- 截图/ mockup 展示中按缩放比例保持设备圆角、描边视觉一致的场景

## Open Questions

- `animation` 属性默认值未捕获（抽帧缺口）；Kavsoft 惯用 `.snappy` / `.smooth`，本页不作断言。^[ambiguous]
- `.scrollDisabled(true)` 下 VoiceOver 等辅助功能如何翻页，视频未涉及；生产使用需补无障碍路径。^[inferred]
- `deviceCornerRadius` 取 `items.first` 的截图尺寸，若各页截图尺寸不同会有误差；教程假设同素材。^[inferred]

## Related

- [[synthesis/concepts-swiftui-scrollposition-paging-pattern × concepts-animation-easing-functions]] — 本组件分页动画的状态空间/曲线分工分析
- [[synthesis/misc-web-youtube-com-watch-v-iolpclpxgsy × projects-dayfold-concepts-drawer-architecture]] — 几何测量驱动视觉的推广（视差/动态渐变构造路径）

## Sources

- [[_raw/_archived/youtube-IoLPClPxgsY]] — 本次入库的抽帧转录快照（含全部时间戳与代码帧）
- 原视频：[New iOS 26 Style OnBoarding Animation Using SwiftUI — Kavsoft](https://www.youtube.com/watch?v=IoLPClPxgsY)（2026-02-19，17:00；源码经 Patreon 提供，未获取）
