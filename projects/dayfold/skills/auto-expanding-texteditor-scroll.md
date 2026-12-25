---
title: 自适应撑高 UITextEditor 与外层 ScrollView 复合滚动
category: project
tags: [ios, swiftui, scrollview, texteditor, app-architecture]
relationships:
  - target: "[[projects/dayfold/skills/dayone-photo-library-picker]]"
    type: related_to
  - target: "[[projects/dayfold/concepts/architecture-overview]]"
    type: uses
  - target: "[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]"
    type: derived_from
sources: [projects/dayfold, docs/subsystems/EDITOR_CARET_TRACKING.md]
summary: >-
  长文本输入 + 内联图片附件共存于同一滚动容器：UITextView 关闭自身滚动按
  sizeThatFits 回报实高，外层 EditorScrollContainer（UIScrollView 桥）统一滚动，
  配合键盘两态工具栏与交互式收键盘。
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
base_confidence: 0.88
lifecycle: reviewed
lifecycle_changed: 2026-09-02
created: 2026-09-02T14:30:00Z
updated: 2026-12-25T03:26:14Z
---

# 自适应撑高 UITextEditor 与外层 ScrollView 复合滚动

## Context
日记编辑器需要同时容纳：多行标题、长正文（UITextView 封装，支持选区格式化）、标签 chip 行、以及内联在正文中的图片附件（`NSTextAttachment`，见 [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]）。若 UITextView 保持自身滚动（`isScrollEnabled = true`），图片流只能放在滚动容器之外，超过 1–2 张大图必然溢出屏幕且无法滚动查看；若简单把 UITextView 塞进外层 ScrollView，两套滚动手势互相冲突、光标容易被键盘遮挡。

## Architecture & Implementation

### 1. 关闭内层滚动，高度回报驱动外层布局
- `SelectableTextEditor`（UIViewRepresentable 封装的 UITextView）增加 `isScrollEnabled: Bool = true` 开关与 `onHeightChange: ((CGFloat) -> Void)?` 回调。
- 编辑场景传 `isScrollEnabled: false`，Coordinator 的 `reportHeight(_:)` 先 `guard !textView.isScrollEnabled`、再取真实 `bounds.width`（宽度未就绪直接 return），用 `sizeThatFits(CGSize(width: 实宽, height: .greatestFiniteMagnitude))` 算内容实高，取 `max(实测高, 120)` 异步回报。
- `reportHeight` 有三个触发点：attributedText 重建后、`textViewDidChange`（先 `textLayoutManager.ensureLayout` 强制 TextKit 2 布局再测）、`layoutSubviews` 消费 `pendingHeightReport` 延迟重测。
- View 层持有 `@State textHeight`，以外层 `.frame(height: max(120, textHeight))` 约束编辑器——120pt 是最小可视高度，内容增长时 UITextView 随外层 VStack 一起被撑高。

### 2. 外层滚动容器统一承载
- 结构：`EditorScrollContainer { VStack(alignment: .leading, spacing: 0) { 标题 TextField; SelectableTextEditor; 标签行 } }`。
- `EditorScrollContainer` 是 `UIViewControllerRepresentable`：内部 `EditorTextScrollView`（`UIScrollView` 子类）+ `UIHostingController` 桥，内容高度由 `hosting.sizingOptions = [.intrinsicContentSize]` 驱动 `scrollView.contentSize`；hosting 宽度锁到 `frameLayoutGuide`，内容横向不撑开。
- 不用 SwiftUI `ScrollView` 的原因：非滚动 UITextView + 键盘 + 超长内容场景下，SwiftUI 的自动行为（聚焦控件被自动滚入视口、contentSize 变化时 offset 钳制/重放）无法关闭且不可预测。
- 图片作为 `NSTextAttachment` 内联在正文里，随正文一起滚动，无独立滚动区。
- 收键盘靠 UIKit 侧 `scrollView.keyboardDismissMode = .interactive`；`contentInsetAdjustmentBehavior = .never`，键盘避让全权交给外层 SwiftUI `safeAreaInset`，容器不做双重避让。

### 3. 光标可见性保护
- 本编辑器 `isScrollEnabled = false`，UIKit 自带的 caret 跟踪失效，由 Coordinator 的 `checkCaretVisibility` 补齐：选区变化 / 键盘 frame 变化时检测光标是否沉入键盘遮挡区。
- 被遮挡时经 `onCaretObscured` 回调外层，外层调 `scrollBridge.scrollToBottom()` 露出光标（不加动画，打字跟随要即时）。
- 容器**不做**「textHeight 增大即滚到底」：图文混排下每插一张图都触发 textHeight 增大，滚到底会把标题与已插入的历史图片推出屏幕顶部。

### 4. 键盘联动
- `EntryEditorView` 用 `.onReceive(NotificationCenter.default.publisher(for: UIResponder.keyboardWillChangeFrameNotification))` 监听键盘 frame，只用 `(屏高 - frame.minY) > 100`（留 100pt 容差，模拟器 dismiss 末帧 minY 接近屏底但未归零）切 `isKeyboardVisible` 布尔，驱动工具栏两态切换。
- 工具栏用 `.safeAreaInset(edge: .bottom, spacing: 0)` 浮到键盘之上；键盘避让由 SwiftUI `safeAreaInset` 承担，UIKit 容器侧不再算底部 padding。

### 5. 逃生舱预案（方案 B）
若光标/键盘联动出现无法快速修复的回归，可整体回退为：外层结构不动，`imageFlow` 放进固定高度（≤ 屏高 45%）的内滚子区。该预案在阶段 G 未触发，但作为可整体 revert 的降级路径保留在设计记录中。

## Key Code Reference

```swift
// EntryEditorView.swift - 编辑区（简化示意）
EditorScrollContainer(content: EditorScrollContent(/* 标题 + 正文 + 标签行 */))
// 内部：
SelectableTextEditor(
    text: $viewModel.content,
    images: viewModel.imagesMap,
    mode: viewModel.mode,
    onSelectionChange: { range in selectedRange = range },
    onCaretObscured: { _ in scrollBridge.scrollToBottom() },
    isScrollEnabled: false,
    onHeightChange: { textHeight = $0 }
)
.frame(height: max(120, textHeight))
```

```swift
// SelectableTextEditor.swift - Coordinator.reportHeight（简化示意）
func reportHeight(_ textView: UITextView) {
    guard !textView.isScrollEnabled else { return }
    let width = textView.bounds.width
    guard width > 0 else { return }   // 宽度未就绪，交给 layoutSubviews 再触发
    let targetSize = CGSize(width: width, height: .greatestFiniteMagnitude)
    let height = max(textView.sizeThatFits(targetSize).height, 120)
    guard abs(height - cachedHeight) > 0.5 else { return }
    cachedHeight = height
    DispatchQueue.main.async { parent.onHeightChange?(height) }
}
```

## Related
- [[synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework|图文混排尺寸协商链 × SwiftUI 布局系统]] — synthesis(本页是该链的一环;五页同源于「TextKit 只会撑大不会裁剪」)
- [[synthesis/Research: SwiftUI 图文混排]] — synthesis
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]] — 内联 `NSTextAttachment` 图文混排与横向 intrinsic 锁死的来源
- [[projects/dayfold/skills/dayone-photo-library-picker]] — 配套的照片多选与内联图片来源
- [[projects/dayfold/skills/entry-editor-image-dirty-tracking]] — 编辑器图片脏标记保存机制
- [[projects/dayfold/concepts/architecture-overview]] — Dayfold 架构概览

## 复核记录（2026-12-25，对照 dayfold 仓库 HEAD cf93476e）
- 源：`dayfold/dayfold/Views/Entry/EntryEditorView.swift:529-535,1000-1006` · `dayfold/dayfold/Views/Entry/Components/EditorScrollContainer.swift:18-27,209-249` · `dayfold/dayfold/Views/Entry/Components/SelectableTextEditor.swift:754-777,858-867` · `dayfold/dayfold/Views/Entry/EntryEditorView.swift:136-145,577`
- 修正 9 条：
  - 「外层 `ScrollView { VStack }`」→「`EditorScrollContainer`（`UIScrollView` + `UIHostingController` 桥）」
  - 「`.scrollDismissesKeyboard(.interactively)`」→「`scrollView.keyboardDismissMode = .interactive` + `contentInsetAdjustmentBehavior = .never`」
  - 「自定义 `.keyboardAdaptive()` modifier，`max(0, 屏高 - frame.minY)` 算底部 padding + 0.25s easeOut」→「`.onReceive(keyboardWillChangeFrameNotification)`，只用 `(屏高 - frame.minY) > 100` 切 `isKeyboardVisible` 两态；无底部 padding 计算」
  - 「工具栏 `ZStack(alignment: .bottom)` + `.ignoresSafeArea(.keyboard, edges: .bottom)`」→「`.safeAreaInset(edge: .bottom, spacing: 0)`，键盘避让由 SwiftUI 承担」
  - 「§3 `ScrollViewReader` + `scrollTo("editorAnchor")`，仅当 textHeight 增大时滚」→「`checkCaretVisibility` → `onCaretObscured` → `scrollBridge.scrollToBottom()`；容器不做 textHeight 增大即滚到底」
  - 「`.frame(height: max(320, textHeight))`」→「`max(120, textHeight)`」
  - 「在 `textViewDidChange` 与 `updateUIView` 后测高」→「`reportHeight` 三触发点：重建后 / `textViewDidChange`（先 `ensureLayout`）/ `layoutSubviews` 消费 `pendingHeightReport`」
  - 「Context：纵向全宽大图流」→「内联 `NSTextAttachment` 图片附件，无独立大图流」
  - 顶部「阶段 H 已修正三处」warning（过程叙述）→ 移除，演进历史移入本节
- 无法核实 3 条：
  - 「逃生舱预案（方案 B）：`imageFlow` 放进固定高度 ≤ 屏高 45% 内滚子区，阶段 G 未触发」— 设计记录，仓库无对应代码（§5 原样保留）
  - 「最小高度 320 → 120 的动机：320pt 在短正文下留大片空白」— 现值 120 成立，动机无源码注释
  - 「Context：UITextView 保持自身滚动则图片流只能放容器外；塞进外层 ScrollView 则两套手势冲突、光标被键盘遮挡」— 动机描述，源码只留结论（Context 段原样保留）
