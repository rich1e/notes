---
title: 非滚动 UITextView 的 intrinsic 宽度反向撑宽 SwiftUI 层级
category: project
tags: [ios, swiftui, debugging, xcode, app-architecture]
relationships:
  - target: "[[projects/dayfold/skills/auto-expanding-texteditor-scroll]]"
    type: extends
  - target: "[[projects/dayfold/skills/entry-editor-image-dirty-tracking]]"
    type: related_to
  - target: "[[projects/dayfold/concepts/architecture-overview]]"
    type: uses
sources: [projects/dayfold, docs/subsystems/EDITOR_CARET_TRACKING.md]
summary: >-
  isScrollEnabled=false 的 UITextView 会把被超宽 NSTextAttachment 撑大的
  contentSize.width 报成 intrinsicContentSize.width，SwiftUI 父容器采纳后
  整个界面横向溢出；修复须 override intrinsicContentSize 锁死横向。
provenance:
  extracted: 0.82
  inferred: 0.16
  ambiguous: 0.02
base_confidence: 0.9
lifecycle: reviewed
lifecycle_changed: 2026-09-02
created: 2026-09-02T14:30:00Z
updated: 2026-12-25T03:26:14Z
---

# 非滚动 UITextView 的 intrinsic 宽度反向撑宽 SwiftUI 层级

## Context

图文混排编辑器把图片作为 `NSTextAttachment` 内联进 `UITextView`（`isScrollEnabled = false`，靠 `sizeThatFits` 回报高度给外层 SwiftUI `ScrollView`）。重开带图日记进入编辑时，顶部日期、标题、右上「完毕」按钮被推出屏幕两侧——表面看像"内容显示不完整"，实为**整个视图层级被横向撑宽**。

同一根因在插图场景下表现为另一副面孔：图片撑爆整屏、且每次 layout 逐次变大。二者是同一 bug 的两种外观。^[inferred]

## Finding

**非滚动 UITextView 会把被超宽内容撑大的 `contentSize.width` 当作 `intrinsicContentSize.width` 汇报给 SwiftUI**，父 `VStack` 采纳该 intrinsic 宽度后整个层级横向溢出。

运行时实测（iPhone 16 Pro，正确宽度应为 402pt）：

```
第1次 layoutSubviews: bounds=402.0  container=370.0  intrinsic=32.0   ← 图片未加载
第2次 layoutSubviews: bounds=454.7  container=422.7  intrinsic=454.7  ← 被撑宽 52.7pt
```

`intrinsic` 从 32 跃升至 454.7 且与 `contentSize` 完全同步，即为撑宽的传导路径。

### 修复

override `intrinsicContentSize`，横向返回 `noIntrinsicMetric`，只让高度参与自适应：

```swift
final class EditorTextView: UITextView {
    override var intrinsicContentSize: CGSize {
        let sup = super.intrinsicContentSize
        return CGSize(width: UIView.noIntrinsicMetric, height: sup.height)
    }
}
```

## Reasoning

关键在于**撑宽发生在下游的「尺寸汇报」环节，而非上游的「图片尺寸计算」环节**。

上游方向（改高度上限、改 `image(forBounds:)` 现绘、改宽度来源）在 `git log` 里只留下
`2843f9c5`「用 textContainer 可用宽度算 attachment，避免图片撑爆」一条可见记录，方向都在
上游，因此无效；只有拦住 UITextView 向 SwiftUI 汇报宽度这一步（`30975c87`「锁死 UITextView
横向 intrinsic」）才真正止住。^[inferred]

### 三条连带约束

1. **绝不回读 `textContainer.size.width` 来算 attachment 宽度。** 非滚动 UITextView 的 textContainer 会被超宽 attachment 反向撑宽，回读到的是「已被上一次超宽图污染」的值，拿去渲染下一张图 → 宽度每次 layout 递增。只能用 `bounds.width` 减去**自己设定的** `textContainerInset` 与 `lineFragmentPadding`。

2. **宽度未就绪时调用侧必须跳过；attachment 类自身只把 `UIScreen` 兜底当防御。** `SelectableTextEditor` 侧：`makeUIView` / `layoutSubviews` 阶段 `bounds.width == 0` 时不构建 attributedText，`reportHeight` 也直接 return —— 用假宽度会按错误尺寸预渲染图片，并把宽度缓存判据写成假值，导致真实宽度到位时反被判定为「无需重建」；`layoutSubviews` 必然带真实宽度回来触发。`ImageTextAttachment` / `ImagePlaceholderAttachment` 自身则保留 `containerWidth` 非有限或 ≤ 0 时回退 `UIScreen.main.bounds.width - 32`、再回退 `343` 的兜底，正常路径不会走到（`ImagePlaceholderAttachment` 当前零实例化）。

3. **竖图高度上限不能用容器宽度。** 原实现 `if height > safeWidth { height = safeWidth }` 拿宽度当高度上限，实测把 1668×2500 的竖图压成 282×422 严重变形。应改为宽度的 1.6 倍等合理倍数。

## Implications

- 任何 `UIViewRepresentable` 包裹的自适应高度 UIKit 视图，只要内容可能超宽（内联附件、长英文单词、宽表格），都应显式锁死横向 intrinsic。^[inferred]
- `NSTextAttachment` 的正确渲染路径是**构造期预渲染到 `self.image`**（`RichTextMarkdownParser.ImageTextAttachment`）：UIKit 优先用 `self.image`（带解码缓存），`image(forBounds:)` 仅在其为 nil 时作为 fallback 调用，且在其中现绘 4032×3024 原图会产生约 30MB 中间位图触发内存压力而静默失败。最终尺寸还要硬钳：宽度 `min(max(width, 1), safeWidth)`、高度 `min(max(height, 1), 10000)` —— 超宽 attachment 会反向撑宽非滚动 UITextView 的 textContainer，进而把整个 SwiftUI 层级横向推出屏幕。
- **富文本渲染仍自研，但解析已引入第三方 SPM 依赖 `swift-markdown`**（`dayfold.xcodeproj` 的 `XCRemoteSwiftPackageReference`）：`Services/Markdown/` 下的 `RichTextMarkdownParser` / `PreviewRunAttributedBuilder` / `MarkdownBlockRenderer` 都是自建渲染管线。`swift-markdown-ui` / `MarkdownView` 仅只读渲染；`RichTextKit` 底层同为 NSTextAttachment 且有 Backspace 删图已知 bug、作者考虑停止维护 —— 这三家**渲染库**仍未引入。

## Related
- [[synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework|图文混排尺寸协商链 × SwiftUI 布局系统]] — synthesis(本页是该链的一环;五页同源于「TextKit 只会撑大不会裁剪」)

- [[synthesis/Research: SwiftUI 图文混排]] — synthesis
- [[projects/dayfold/skills/auto-expanding-texteditor-scroll]] — 本页所修正的复合滚动架构（阶段 H 后 `imageFlow` 与 ScrollViewReader 均已移除）
- [[projects/dayfold/skills/entry-editor-image-dirty-tracking]] — 编辑器图片脏标记与持久化
- [[projects/dayfold/skills/dayone-photo-library-picker]] — 图片来源的多选选图器
- [[projects/dayfold/concepts/architecture-overview]] — Dayfold 架构概览
- [[projects/dayfold/skills/simulator-runtime-log-capture]] — 定位本 bug 所用的运行时日志抓取方法

## 复核记录（2026-12-25，对照 dayfold 仓库 HEAD cf93476e）
- 源：`dayfold/dayfold/Views/Entry/Components/SelectableTextEditor.swift:27-30,66-72,285-297,754-759` · `dayfold/dayfold/Services/RichTextMarkdownParser.swift:6-12,20-29,49-65` · `dayfold/dayfold/Services/ImagePlaceholderAttachment.swift:26-35` · `dayfold/dayfold.xcodeproj/project.pbxproj:239,687-689`
- 修正 4 条：
  - 「宽度未就绪时不要用 `UIScreen.main.bounds.width` 兜底」→ 分层表述：调用侧（`SelectableTextEditor`）确实只在 `bounds.width > 0` 时构建 / 回报；`ImageTextAttachment` / `ImagePlaceholderAttachment` 自带 `UIScreen.main.bounds.width - 32` → `343` 兜底（后者当前零实例化）
  - 「已确认不引入第三方富文本库」→「已引入 SPM 依赖 `swift-markdown` 解析器 + 自建 `Services/Markdown/` 渲染管线；三家**渲染库**仍未引入」
  - 「该 bug 前后返工 5 轮，前 4 轮全部在改上游宽度」→「`git log` 可见 `7e21f0c8` → `2843f9c5` → `30975c87`（均 2026-09-02），上游宽度调整与下游 intrinsic 锁死分属不同 commit」
  - 「`NSTextAttachment` 构造期预渲染到 `self.image`」→ 补实现位置 `RichTextMarkdownParser.ImageTextAttachment` 与最终尺寸硬钳（宽 `min(max(w,1), safeWidth)`、高 `min(max(h,1), 10000)`）
- 无法核实 4 条：
  - 「运行时实测（iPhone 16 Pro，正确宽度应为 402pt）」与两次 `layoutSubviews` 日志（intrinsic 32.0 → 454.7）— 运行时观测，源码无留痕（保留原句）
  - 「同一根因在插图场景下表现为另一副面孔：图片撑爆整屏、且每次 layout 逐次变大」^[inferred] — 源码注释与之吻合（`SelectableTextEditor.swift:290-293`），但页面已标 inferred（保留原句）
  - 「任何 `UIViewRepresentable` 包裹的自适应高度 UIKit 视图都应显式锁死横向 intrinsic」^[inferred] — 推论；仓库另有 `InlineCodeEditorView.swift:244-246` 同样锁 `noIntrinsicMetric` 可作佐证，但不是普适证明（保留原句）
  - 「返工共 5 轮、前 4 轮都在改上游宽度」— `git log` 只见 3 个 commit；仓库另一处「5 轮 debug 结论」注释（`EntryEditorView.swift:530-531`）指的是 SwiftUI ScrollView 聚焦滚动 / offset 钳制，不是本 bug
