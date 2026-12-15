---
title: 让 ShapeStyle 自己读取无障碍环境
category: concepts
tags: [swiftui, ios, ux, concept]
aliases: [accessibility-aware ShapeStyle, environment-resolving style, PatternFill]
sources:
  - "https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts/"
summary: >-
  SwiftUI 的 ShapeStyle 可以在 resolve(in:) 里读取 EnvironmentValues，从而让「颜色 + 图案」这类无障碍替代方案随 Differentiate Without Color 自动切换，而调用方无需分支。
provenance:
  extracted: 0.60
  inferred: 0.38
  ambiguous: 0.02
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:24:06Z
updated: 2026-12-02T09:24:06Z
relationships:
  - target: "[[misc/web-nilcoalescing-com-blog-distinctive-categorical]]"
    type: derived_from
  - target: "[[concepts/swiftui-framework]]"
    type: related_to
---

# 让 ShapeStyle 自己读取无障碍环境

常见的无障碍适配写法是在 View 里读 `@Environment(\.accessibilityDifferentiateWithoutColor)`，再决定传哪个样式。这会把同一个条件散落到每个调用点，也让领域代码（例如图表的颜色映射）与呈现细节耦合。SwiftUI 提供了更内聚的位置：**让 `ShapeStyle` 自己在 `resolve(in:)` 里读取环境**。

## 机制

`ShapeStyle` 的协议要求实现：

```swift
func resolve(in environment: EnvironmentValues) -> some ShapeStyle
```

返回值可以是任意 `ShapeStyle`，用 `AnyShapeStyle` 擦除类型：

```swift
extension PatternFill: ShapeStyle {
    func resolve(in environment: EnvironmentValues) -> some ShapeStyle {
        guard environment.accessibilityDifferentiateWithoutColor else {
            return AnyShapeStyle(base)
        }
        return AnyShapeStyle(patternPaint)
    }
}
```

于是调用方只写 `Color.indigo.checkerboard`，不需要知道当前环境；样式在渲染时自行决定是纯色还是图案。

## 为什么这比在调用点分支好

| 调用点分支 | 样式内 resolve |
|---|---|
| 每个 View / 图表都要重复同一个 `if` | 只实现一次 |
| 领域映射（类别→颜色）与呈现条件混在一起 | 映射保持稳定，条件属于样式 |
| 新增一个使用场景就要记得加分支 | 任何使用该样式的地方自动生效 |
| 测试需要构造多个 View 状态 | 只需测试 `resolve` 的返回值^[inferred] |

## 具体案例：颜色之外的第二通道

分类图表仅靠颜色区分系列时，色觉差异用户可能无法分辨。图案填充提供了一个不改变颜色映射的第二通道：

1. **tile**：用 `Image(size:renderer:)` 程序化画 8×8 图案（斜线/点/棋盘），不需要图片资源。
2. **平铺**：`ImagePaint(image:)` 让图案在任意形状内重复；关键是让 tile 边缘的线条连续。
3. **接入图表**：`chartForegroundStyleScale(range:)` 接收 `patternPaint`，图例自动同步。
4. **按需启用**：`resolve(in:)` 读取 `accessibilityDifferentiateWithoutColor`，关闭时回退到原色。

设计上最重要的取舍是**保持颜色映射不变**，只在需要时叠加纹理；而不是为无障碍用户替换一套配色。这样图例、截图、用户认知都不需要两套解释。^[inferred]

## 适用与边界

- 适合：颜色承载分类语义、且颜色本身可能不够区分的场景——图表、地图分区、状态标签、热力图。
- 不适合：图案会与数据本身混淆的场景（例如图像缩略图、复杂纹理背景）；`ImagePaint` 在大量动态 mark 上的渲染成本需要实测。^[inferred]
- `resolve(in:)` 应该是纯函数、轻量；不要在其中做 I/O 或昂贵计算，因为它会随样式解析被调用。
- `AnyShapeStyle` 会擦除具体类型，若后续代码依赖具体样式类型（例如取 `Color` 做插值），需要在封装层保留原值。

## 验证

不要只凭肉眼判断“看起来够区分”。用色觉模拟工具（如 macOS 的 Sim Daltonism）分别模拟 protanopia / deuteranopia / tritanopia，检查模拟后各系列的对比度；图案应在这些模拟下仍可分辨。^[inferred]

## Related

- [[misc/web-nilcoalescing-com-blog-distinctive-categorical]] — 完整的 Swift Charts 图案填充实现
- [[concepts/swiftui-framework]] — SwiftUI 的 View、修饰符与 ShapeStyle 基础
- [[concepts/emotion-wave-visualization]] — 另一个图表可视化案例

## Sources

- <https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts/> — ShapeStyle.resolve 与图案填充的出处（2026-12-02 抓取）
