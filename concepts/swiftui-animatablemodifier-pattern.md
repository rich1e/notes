---
title: "SwiftUI AnimatableModifier 协议 —— 自定义 modifier 与动画"
category: concepts
tags:
  - swiftui
  - animation
  - animatable
  - animatablemodifier
  - viewmodifier
sources:
  - "https://developer.apple.com/documentation/swiftui/animatablemodifier"
  - "https://www.hackingwithswift.com/quick-start/swiftui"
  - "https://sarunw.com/posts/"
  - "https://swiftuifoundation.com/"
created: "2026-09-06T16:00:00Z"
updated: "2026-12-21T09:29:26Z"
summary: "让自定义 ViewModifier 的内部状态可被 SwiftUI 动画管线插值：ViewModifier 直接 conform Animatable（AnimatableModifier 已在 iOS/macOS 27.3 弃用），或用 @Animatable 宏自动合成 animatableData。是 toolbar 工具类弹跳/进度/路径动画的基石。"
affinity:
  ios: 0.95
  swiftui: 1.0
promotion_status: project
provenance:
  extracted: 0.55
  inferred: 0.35
  ambiguous: 0.10
base_confidence: 0.72
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
---

# SwiftUI AnimatableModifier 协议

## Context

`ViewModifier` 默认只渲染静态外观 —— 当 modifier 内部状态改变时，SwiftUI 直接重绘，不做插值。要让自定义 modifier **响应动画**（比如按下时弹一下、拖动时缩放、进度条平滑增长），需要实现 `Animatable` 或 `AnimatableModifier` 协议。

## ⚠️ `AnimatableModifier` 已弃用（iOS / iPadOS / Mac Catalyst / macOS / tvOS / visionOS / watchOS 27.3）

Apple 文档现在给 `protocol AnimatableModifier : Animatable, ViewModifier` 打了 deprecated 标记，message 是 **"use Animatable directly"**，deprecationSummary 是 **"Use `Animatable` instead."**

也就是说：**不要再写 `AnimatableModifier`**，直接让 modifier conform `Animatable` 即可。弃用从 27.3 起（各平台一致），`Animatable` 本身自 iOS 13.0 起未弃用。

现行两条路径：

1. **`View, Animatable`** — 让整个 view 可动画（用于自绘 view）
2. **`ViewModifier, Animatable`** — 让 modifier 可动画（**核心场景**：toolbar 工具按钮、菜单项、可复用 modifier）

## `@Animatable` 宏（自动合成 `animatableData`）

手写 `animatableData` 的 getter/setter 现在可以省掉：

```swift
@Animatable
struct CoolShape: Shape {
    var width: CGFloat
    var angle: Angle
    @AnimatableIgnored var isOpaque: Bool
    // ...
}
```

`@Animatable` 是 **member + extension macro**，作用在 struct / class / enum 声明上，用该类型**已有的 animatable 属性**合成 `Animatable` conformance 与 `animatableData` 要求。上面例子里 `animatableData` 由 `width` + `angle` 合成；`isOpaque` 不可动画，所以标 `@AnimatableIgnored`。

三条限制（Apple 文档原文要点）：

- 类型**已 conform `Animatable`** 时，宏不会再生成 conformance
- 只能贴在**带属性**的类型上
- **不包含 computed property** —— 计算属性不会进合成的 `animatableData`

`@AnimatableIgnored` 是 accessor macro（`@attached(accessor, names: named(willSet))`），把单个属性排除在合成之外。

## Finding

核心要求（`ViewModifier` + `Animatable`）：

```swift
struct BounceModifier: ViewModifier, Animatable {
    var bounce: CGFloat
    var animatableData: CGFloat {
        get { bounce }
        set { bounce = newValue }
    }

    func body(content: Content) -> some View {
        content
            .scaleEffect(1 + (bounce * 0.38))
            .blur(radius: bounce * 5)
    }
}
```

**关键**：`animatableData` 把 modifier 内部的 `CGFloat` 暴露给 SwiftUI 动画管线。当外部状态用 `.animation(.bouncy, value: ...)` 驱动时，SwiftUI 会在每帧重新调用 `body(content:)`，传入新插值后的 `animatableData`。

协议签名是 `var animatableData: Self.AnimatableData { get set }`（iOS 13.0+，未弃用）。

## 与 vault 既实现的对照

| Vault 实现 | 位置 | AnimatableData 类型 | 动画来源 |
|------------|------|---------------------|----------|
| `ExpandableGlassMenu` | [[references/kavsoft-swiftui-custom-keyboard-toolbar]] | `CGFloat progress` (0→1) | `.animation(.interactiveSpring(...), value: isExpanded)` |
| `ScaleModifier` | [[references/daniill12321-customtoolbar-ios26-package]] | `CGFloat bounce`（循环三角波）| `withAnimation(.bouncy) { bounce += 1 }` |

两个仓库独立设计但同架构 —— vault 既有 cluster 已隐含此模式，本页把模式抽象升华为概念。

## iOS 26 增强

- **`PhaseAnimator`** (iOS 17+ / macOS 14+ / tvOS 17+ / watchOS 10+ / visionOS 1+) — 不需 manual `animatableData` 的 high-level 抽象。声明是 `struct PhaseAnimator<Phase, Content> where Phase: Equatable, Content: View`，两个 init：`init(_:content:animation:)` 与 `init(_:trigger:content:animation:)`。**"强化于 iOS 26" 无官方依据**——Apple 文档里 `PhaseAnimator` 平台矩阵从 iOS 17.0 起未变、未弃用
- **`.symbolEffect` / `contentTransition(.symbolEffect)`** — SF Symbol 切换自动动画（参考 [[references/swiftui-ios26-toolbar-transitions-morphing]] 中 `.contentTransition(.symbolEffect)` 用法）
- **`@Animatable` / `@AnimatableIgnored` 宏** — 见上文，自动合成 `animatableData`

## 何时用 AnimatableModifier vs 普通 ViewModifier

| 场景 | 推荐 |
|------|------|
| 静态 modifier（边距、圆角固定）| 普通 `ViewModifier` |
| 弹跳/缩放/旋转类交互反馈 | `ViewModifier, Animatable` |
| 自定义进度条/路径动画 | `ViewModifier, Animatable` |
| 整个 view 都是手画（如波形图）| `View, Animatable` |
| iOS 17+ 想避免手写 `animatableData` | `Phase Animator` |
| 多个 animatable 属性不想手写 pair | `@Animatable` 宏 |
| 新代码想写 `AnimatableModifier` | ❌ 27.3 起已弃用，改 `ViewModifier, Animatable` |

## 性能要点

- **保持 `animatableData` 计算轻量** — `body(content:)` 在每帧调用，避免在内部做 expensive layout
- **GPU-friendly 属性** — `opacity`, `scale`, `rotation`, `blur`, `offset` 都走 Render Server；`frame`, `padding`, layout-affecting 改动走 layout pass
- **避免在 `body` 里创建 `Formatter` 或 Date components**（每帧重建）

参考 [[concepts/swiftui-rich-text-rendering-comparison]] 关于布局与渲染 pipeline 的拆解。

## Open Questions

1. `PhaseAnimator` 与手写 `Animatable` 在性能上有无差异？^[ambiguous] —— Apple 文档无对比数据
2. ~~`animatableData` 支持多字段组合吗？~~ **已解决（2026-12-21 核对）**：支持。`Animatable` 的 `seeAlso` 明确列出 `AnimatableValues`、`AnimatablePair`、`VectorArithmetic`、`EmptyAnimatableData`；`@Animatable` 宏直接用类型上多个 animatable 属性合成 `animatableData`

## 相关页面

- [[references/kavsoft-swiftui-custom-keyboard-toolbar]] — 实战：`ExpandableGlassMenu`
- [[references/daniill12321-customtoolbar-ios26-package]] — 实战：`ScaleModifier`
- [[references/swiftui-ios26-toolbar-transitions-morphing]] — iOS 26 工具栏 API 主题
- [[concepts/swiftui-rich-text-rendering-comparison]] — 渲染 pipeline 拆解
