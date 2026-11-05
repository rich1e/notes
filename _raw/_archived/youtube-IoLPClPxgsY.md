---
title: "YouTube 快照：New iOS 26 Style OnBoarding Animation Using SwiftUI (Kavsoft)"
source: "https://www.youtube.com/watch?v=IoLPClPxgsY"
captured: "2026-10-30"
capture_method: "chrome 浏览器 720p 播放 + video.currentTime 跳帧截图视觉转录（无字幕轨）"
---

# 来源元数据

- **标题**：New iOS 26 Style OnBoarding Animation Using SwiftUI | Complex Animations | Xcode 26
- **频道**：Kavsoft（约 5.6 万订阅）
- **上传日期**：2026-02-19
- **时长**：17:00（1020 秒）
- **描述环境**：Xcode 26.3 / macOS 26.3；源码经 Patreon 提供（未访问）
- **字幕**：无官方字幕、无自动字幕（yt-dlp --list-subs 确认为空）；fabric 字幕模式报 `no VTT files found`；视觉模式与格式 18 直下载均失败（403）。最终用浏览器跳帧提取。

# 抽帧视觉转录笔记

> 以下代码均由视频画面视觉转录，可能有微小字面差异；未获得源码、未编译验证。

## 60s — Item 模型（初版）

```swift
struct Item: Identifiable {
    var id: Int
    var title: String
    var subtitle: String
    var screenshot: UIImage?
    var zoomScale: CGFloat = 1
    // zoomAnchor 在后续编辑中加入（790s 帧可见用法）
}
```

## 120s — 主 View 属性与 Continue 按钮

- `iOS26StyleOnBoarding: View`，`var tint: Color = .blue`、`var items: [Item]`
- 根布局 `ZStack(alignment: .bottom)`，`.preferredColorScheme(.dark)`
- Continue 按钮：`.tint(tint)`、`.buttonStyle(.glassProminent)`、`.buttonSizing(.flexible)`、`.padding(.horizontal, 30)`

## 240s — 页码指示器

```swift
let isActive: Bool = currentIndex == index
Capsule()
    .fill(.white.opacity(isActive ? 1 : 0.4))
    .frame(width: isActive ? 25 : 6, height: 6)
```

活动页胶囊从 6pt 圆点拉伸为 25pt 长条。

## 300s — 翻页状态驱动

```swift
withAnimation(animation) {
    currentIndex = min(currentIndex + 1, items.count - 1)
}
// Back:
withAnimation(animation) {
    currentIndex = max(currentIndex - 1, 0)
}
```

- Back 按钮：`chevron.left`、`.buttonStyle(.glass)`、`.buttonBorderShape(.circle)`
- `animation` 为组件内属性（withAnimation(animation) 两处使用；其默认值的定义帧未捕获）

## 360s — 文本分页 ScrollView

```swift
ScrollView(.horizontal) {
    HStack(spacing: 0) {
        ForEach(items.indices, id: \.self) { index in
            // 每个文本页宽度 = GeometryReader 宽度
        }
    }
}
.scrollIndicators(.hidden)
.scrollDisabled(true)
.scrollTargetBehavior(.paging)
.scrollPosition(id: .init(get: {
    currentIndex
}, set: { _ in }))
```

核心手法：禁止手滑，scrollPosition 只读绑定 currentIndex，翻页完全由按钮 + withAnimation 驱动。

## 420s — 文本页过渡与底部组合

- `@State private var currentIndex: Int = 0`
- 底部 VStack：`TextContentView()` + `IndicatorView()` + `ContinueButton()`，`.frame(height: 210)`，另有独立 `BackButton()`
- 非活动文本页效果：

```swift
.compositingGroup()
.blur(radius: isActive ? 0 : 30)
.opacity(isActive ? 1 : 0)
```

## 540s — ScreenshotView 分页

```swift
ScrollView(.horizontal) {
    HStack(spacing: 12) {
        // Image(uiImage:).resizable().aspectRatio(contentMode: .fit)
        // 无图时 Rectangle() 黑色占位
    }
}
.scrollTargetLayout()
.scrollDisabled(true)
.scrollTargetBehavior(.viewAligned)
.scrollIndicators(.hidden)
```

与文本分页的差异：截图页带 12pt 间距，用 `.viewAligned`（配合 scrollTargetLayout）而非 `.paging`。

## 600s — 截图尺寸测量

- 图片上 `onGeometryChange(for: CGSize.self)` 把显示尺寸写入 `@State screenshotSize`
- ScrollView `.frame(maxWidth:maxHeight:)` 依 screenshotSize 约束（尺寸为 0 时传 nil 不约束）

## 660s — 设备圆角按比例缩放（核心 insight）

固定圆角在小设备显得过圆、大设备显得过方，因此按"当前显示高 / 原图高"缩放：

```swift
var deviceCornerRadius: CGFloat {
    if let imageSize = items.first?.screenshot?.size {
        let ratio = screenshotSize.height / imageSize.height
        let actualCornerRadius: CGFloat = 190
        return actualCornerRadius * ratio
    }
    return 0
}
```

视频明确提醒：`190` 是示例截图（iPhone 17 Pro 截图）本身的圆角值，应随实际截图调整。

## 720s — 截图联动与设备框

- ScreenshotView 的 scrollPosition 同样绑定 `currentIndex`（与文本分页共享同一状态）
- screenshotSize 非零时 overlay 设备框（三层 shape stroke，详见 745s）

## 745s — ScreenshotView 完整尾部

```swift
.scrollTargetLayout()
// ...
.scrollDisabled(true)
.scrollTargetBehavior(.viewAligned)
.scrollIndicators(.hidden)
.scrollPosition(id: .init(get: {
    return currentIndex
}, set: { _ in }))
.clipShape(shape)
.overlay {
    if screenshotSize != .zero {
        // Device Frame UI
        ZStack {
            shape.stroke(.white, lineWidth: 6)
            shape.stroke(.black, lineWidth: 4)
            shape.stroke(.black, lineWidth: 6).padding(4)
        }
        .padding(-6)
    }
}
.frame(
    maxWidth: screenshotSize.width == 0 ? nil : screenshotSize.width,
    maxHeight: screenshotSize.height == 0 ? nil : screenshotSize.height
)
.containerShape(RoundedRectangle(cornerRadius: deviceCornerRadius))
.frame(maxWidth: .infinity, maxHeight: .infinity)
```

设备框 = 白 6pt 外描边 + 黑 4pt 中描边 + 黑 6pt 内缩 4pt 描边，整体 padding(-6) 向外扩，模拟真机边框层次。

## 770s — 主 body 组合与 zoom 应用

```swift
@State private var currentIndex: Int = 0
@State private var screenshotSize: CGSize = .zero
var body: some View {
    ZStack(alignment: .bottom) {
        ScreenshotView()
            .compositingGroup()
            .scaleEffect(
                items[currentIndex].zoomScale,
                anchor: items[currentIndex].zoomAnchor
            )
            .padding(.top, 35)
            .padding(.horizontal, 30)
            .padding(.bottom, 220)

        VStack(spacing: 10) {
            TextContentView()
            IndicatorView()
            ContinueButton()
        }
        .padding(.top, 20)
        .padding(.horizontal, 15)
        .frame(height: 210)

        BackButton()
    }
    .preferredColorScheme(.dark)
}
```

- zoomScale/zoomAnchor 按当前页读取，切页时 scaleEffect 随 withAnimation 插值 → 每页可有独立"推近镜头"
- 截图区 bottom padding 220 给底部 210 高控制区让位

## 790s — 每页独立 zoom 参数（ContentView 调用侧）

```swift
// 第 3 页：
zoomScale: 1.3,
zoomAnchor: .bottom
// 第 4 页：
zoomScale: 1.2,
zoomAnchor: .init(x: 0.5, y: -0.1)
```

## 800s — ContentView 完整调用

```swift
let image = UIImage(named: "Screen")
let title = "Welcome to iOS 26"
let subtitle = "Introducing a new design with\nLiquid Glass."

iOS26StyleOnBoarding(items: [
    .init(id: 0, title: title, subtitle: subtitle, screenshot: image),
    .init(id: 1, title: title, subtitle: subtitle, screenshot: image),
    .init(id: 2, title: title, subtitle: subtitle, screenshot: image,
          zoomScale: 1.3, zoomAnchor: .bottom),
    .init(id: 3, title: title, subtitle: subtitle, screenshot: image,
          zoomScale: 1.2, zoomAnchor: .init(x: 0.5, y: -0.1)),
    .init(id: 4, title: title, subtitle: subtitle, screenshot: image)
])
```

## 810s — 裁剪与容器形状

- 截图区域 `.clipShape(shape)`（shape 为 RoundedRectangle(cornerRadius: deviceCornerRadius)）
- 外层 `.containerShape(RoundedRectangle(cornerRadius: deviceCornerRadius))`

## 900s — VariableGlassBlur（可选效果层）

```swift
func VariableGlassBlur(_ radius: CGFloat) -> some View {
    let tint: Color = .black.opacity(0.5)
    Rectangle()
        .fill(.clear)
        .glassEffect(.clear.tint(tint), in: .rect)
        .blur(radius: radius)
        .padding([.horizontal, .bottom], -radius * 2)
        .opacity(items[currentIndex].zoomScale != 1 ? 1 : 0)
        .ignoresSafeArea()
}
```

注释说明：仅在截图被放大的页面显示（zoomScale != 1 时 opacity 为 1），给放大截图边缘补玻璃模糊过渡。

## 960s — 完成回调与按钮文案

```swift
if currentIndex == items.count - 1 {
    onComplete()
}
Text(currentIndex == items.count - 1 ? "Get Started" : "Continue")
    .contentTransition(.numericText())
```

最后一页 Continue 变为 Get Started，点击触发 onComplete()；文案切换用 numericText 内容过渡。
