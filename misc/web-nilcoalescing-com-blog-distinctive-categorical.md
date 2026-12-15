---
title: Distinctive patterns for categorical data in Swift Charts
category: misc
tags: [swiftui, ios, ux, swift]
sources:
  - "https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts/"
source_url: "https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts/"
summary: >-
  用程序化绘制的平铺图案（斜线/圆点/棋盘）给 Swift Charts 的分类柱状图补充颜色之外的第二通道，并只在「Differentiate Without Color」开启时通过 ShapeStyle.resolve 生效。
affinity: {}
promotion_status: misc
stub: false
provenance:
  extracted: 0.92
  inferred: 0.07
  ambiguous: 0.01
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:24:06Z
updated: 2026-12-02T09:24:06Z
---

# Distinctive patterns for categorical data in Swift Charts

Nil Coalescing（Natalia Panferova 团队）的 Swift Charts 技巧文：分类图常用颜色区分数据系列，但不同人对颜色的感知差异很大；仅靠颜色时，某些系列对色觉差异用户几乎无法区分。文章给每个类别增加**可重复的填充图案**，并只在用户开启系统的 **Differentiate Without Color** 时启用。

## 核心思路

Swift Charts 的 `foregroundStyle` 接受任意 `ShapeStyle`，包括 **`ImagePaint`**——用一张小图在形状内平铺。于是可以：

1. 程序化画一个 8×8 pt 的 tile（不打包任何图片资源）；
2. 每个类别一个图案：斜线、圆点、棋盘；
3. 通过 `chartForegroundStyleScale(range:)` 把图案交给图表，图例符号自动跟着变；
4. 让这个 `ShapeStyle` 读取环境，只在无障碍设置开启时返回图案。

## 平铺 tile 的构造

用 `Image(size:label:opaque:colorMode:renderer:)` 拿到 `GraphicsContext`，先以类别原色填满 tile，再用 multiply 混合的 30% 黑色画“墨迹”：

```swift
let size = CGSize(width: 8, height: 8)

let image = Image(size: size) { context in
    context.fill(Path(CGRect(origin: .zero, size: size)), with: .style(base))
    context.blendMode = .multiply
    let ink = GraphicsContext.Shading.color(.black.opacity(0.3))

    var stripes = Path()
    for offset in [-size.width, 0, size.width] {
        stripes.move(to: CGPoint(x: offset - size.width, y: size.height * 2))
        stripes.addLine(to: CGPoint(x: offset + size.width * 2, y: -size.height))
    }
    context.stroke(stripes, with: ink, lineWidth: 2)
}
```

关键细节是**接缝连续**：同一条对角线画三次、每次偏移一个 tile 宽度，并让线段伸出 tile 边界，这样相邻 tile 的线能接上，不会在边缘断头。

另外两种图案：

| 图案 | 画法 | 视觉特征 |
|---|---|---|
| `diagonalStripes` | 三条偏移的对角线，线宽 2 | 连续斜纹 |
| `dots` | 在 tile 中心 (2.5, 2.5) 填 3×3 圆 | 规则点阵 |
| `checkerboard` | 在 (0,0) 与 (half,half) 各填半宽方块 | 明暗交替棋盘 |

## 封装成可复用的 ShapeStyle

```swift
struct PatternFill<Base: ShapeStyle> {
    enum Pattern { case checkerboard, dots, diagonalStripes }
    let base: Base
    let pattern: Pattern

    var patternPaint: ImagePaint {
        // ... 按 pattern 画 tile ...
        return ImagePaint(image: image)
    }
}

extension ShapeStyle {
    var checkerboard: PatternFill<Self> { PatternFill(base: self, pattern: .checkerboard) }
    // ... dotted / striped ...
}
```

这样任何 `ShapeStyle`（包括每个 `Color`）都获得 `.checkerboard`、`.dotted`、`.striped` 属性。

```swift
Chart(usage) { entry in
    // ... Bar marks ...
}
.chartForegroundStyleScale(
    domain: ["Grid", "Battery", "Solar"],
    range: [
        Color.indigo.checkerboard.patternPaint,
        Color.green.dotted.patternPaint,
        Color.yellow.striped.patternPaint
    ]
)
```

因为图案是通过图表的 foreground style scale 提供的，**图例符号会自动采用相同图案**，与柱子的填充保持一致。

## 只在需要时显示

比起在调用处根据环境值分支，更干净的做法是让 `PatternFill` 自己遵循 `ShapeStyle`：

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

之后图表直接传 `Color.indigo.checkerboard` 即可：设置关闭时是纯色，开启时是图案，而调用方不需要知道这个差异。

## 验证方法

用 **Sim Daltonism**（macOS 应用）在屏幕上模拟 protanopia / deuteranopia / tritanopia，比较各颜色在模拟后的对比度。文章展示的能源使用堆叠柱状图在三种模拟下，部分颜色几乎无法区分，而加上图案后仍能分辨。

## 设计取舍

- **颜色映射对所有用户保持一致**，只是增加第二通道；不是为无障碍用户换一套配色。^[inferred]
- 图案由 tile 平铺生成，不需要资源文件，也不需要为每个尺寸导出图片。
- 图案的“语义”应与类别稳定绑定（例如 Grid=棋盘、Battery=点、Solar=斜线），否则图例与柱子的对应关系会漂移。

## Open Questions

- 大量 mark、频繁重绘或滚动时，`ImagePaint` 平铺的渲染成本如何？文章未给出性能数据。
- 只有三种图案示例；类别更多时如何保证图案之间也足够可区分（尤其是小尺寸柱）？
- 图案密度（8 pt tile、2 pt 线宽）在不同屏幕尺度与 Dynamic Type 下的适配未讨论。

## Related

- [[concepts/accessibility-aware-shapestyle]] — 从本文抽象出的「样式自己读环境」模式
- [[concepts/swiftui-framework]] — SwiftUI 的 View/修饰符与 ShapeStyle 基础
- [[concepts/emotion-wave-visualization]] — 另一个 Swift Charts 可视化案例
- [[entities/swift-markdown]] — 同属 Swift 生态的解析/渲染库参考

## Sources

- <https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts/> — 原文（2026-12-02 通过 defuddle 抓取，无本地快照）
- 示例代码：<https://gist.github.com/hishnash/e6852f893bd6f8ffcf722bb6e93f7b16>
