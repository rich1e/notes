---
title: UIViewRepresentable 桥接 UITextView 富文本编辑器
category: skills
tags:
  - swiftui
  - uiviewrepresentable
  - uitextview
  - rich-text
  - coordinator
sources:
  - "[[references/apple-developer-nstextattachment-docs]]"
  - "[[projects/dayfold/skills/nstextattachment-bounds-overflow]]"
  - "[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]"
  - "[[projects/dayfold/skills/auto-expanding-texteditor-scroll]]"
  - "[[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]]"
created: 2026-09-03T03:30:00Z
updated: 2026-12-23T03:16:18Z
summary: SwiftUI 富文本(尤其 inline attachment)唯一可行方案:UIViewRepresentable 包装 UITextView,Coordinator 处理 delegate。Apple TextEditor 截至 iOS 18 仍不支持 attachment(外部检索结论,2026-12 未复核);dayfold 阶段 H 的最终态与三条连带约束见正文。
provenance:
  extracted: 0.55
  inferred: 0.40
  ambiguous: 0.05
base_confidence: 0.78
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
---

# UIViewRepresentable 桥接 UITextView 富文本编辑器

## Context

当 SwiftUI 需要 inline 图片(markdown 渲染、笔记富文本、富文本编辑),Apple 原生 `TextEditor` 和 `Text(AttributedString)` 都**不够**。业界共识是**用 UIViewRepresentable 包装 UITextView** — dayfold 的编辑器走这条路(实际类型名 `SelectableTextEditor`)。「系统 Notes / Mail 等 app 也如此」属外部推测,本地源无据,已删。

## Architecture

> 下方代码是**示意骨架**,不是 dayfold 源码原文:dayfold 的实际类型是 `SelectableTextEditor`(见 [[projects/dayfold/skills/auto-expanding-texteditor-scroll]]);`allowsEditingTextAttributes` 与 `updateUIView` 里的 `attributedText !=` 比较均为示意写法,未与源码逐行核对。

```swift
struct RichTextEditor: UIViewRepresentable {
    @Binding var text: NSAttributedString
    let isScrollEnabled: Bool
    let onHeightChange: (CGFloat) -> Void

    func makeCoordinator() -> Coordinator { Coordinator(self) }

    func makeUIView(context: Context) -> UITextView {
        let tv = UITextView()
        tv.delegate = context.coordinator
        tv.isScrollEnabled = isScrollEnabled
        tv.attributedText = text
        tv.allowsEditingTextAttributes = true
        return tv
    }

    func updateUIView(_ tv: UITextView, context: Context) {
        if tv.attributedText != text {
            tv.attributedText = text
        }
    }

    class Coordinator: NSObject, UITextViewDelegate {
        var parent: RichTextEditor
        init(_ parent: RichTextEditor) { self.parent = parent }

        func textViewDidChange(_ tv: UITextView) {
            parent.text = tv.attributedText
            // 计算实高传给 SwiftUI
            let size = tv.sizeThatFits(CGSize(width: tv.bounds.width,
                                              height: .greatestFiniteMagnitude))
            parent.onHeightChange(size.height)
        }
    }
}
```

## 决策点

### 1. `isScrollEnabled` 控制

- `true` — UITextView 自身滚动,适合长文输入
- `false` — UITextView 报告实高给 SwiftUI,外层 ScrollView 统一滚动

dayfold 选 `false` + 外层 ScrollView 的原因(源:[[projects/dayfold/skills/auto-expanding-texteditor-scroll]]):UITextView 若保持自身滚动,图片流只能放在滚动容器之外,超过 1–2 张大图必然溢出且无法滚动查看;直接塞进外层 ScrollView 则两套滚动手势互相冲突、光标易被键盘遮挡。高度回报用 `sizeThatFits(CGSize(width: 实宽, height: .greatestFiniteMagnitude))`,在 `textViewDidChange` 与 `updateUIView` 之后调用。

阶段 H 之后编辑器的最小可视高度从 320pt 降到 **120pt**(320pt 在短正文下会留出大片空白)。

### 2. Attachment 目标宽度(本地源内部有冲突)

**dayfold 的修复**(源:[[projects/dayfold/skills/nstextattachment-bounds-overflow]],commit `2843f9c`):把喂给 attachment 的 `containerWidth` 从 `bounds.width` 改为 `textContainer.size.width`;首次 layout 前它可能为 0,兜底用 `bounds.width - insetH - padding`(其中 `insetH = textContainerInset.left + .right`、`padding = lineFragmentPadding * 2`),再交给 `RichTextMarkdownParser.attributedString(containerWidth:)` 算 `displaySize`。判据是**保证 `attachment.bounds.width ≤ textContainer.lineFragmentWidth`**。

触发阈值(实测):原代码传 `bounds.width` = 393pt(含 `textContainerInset` 横向 32pt),而 textContainer 实际可用宽 ≈ 361pt → 393 > 361 触发回行放大:attachment 被拆到下一行 → 新行宽自动扩到 attachment 宽度 → textContainer 被撑大 → layoutManager 用撑大的宽度重算整页,预渲染 393×294 的图被渲染成 393×710。

**冲突(未解决,不要照抄任一条当定论)**:姊妹页 [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]] 的连带约束第 1 条明确写「**绝不回读 `textContainer.size.width` 来算 attachment 宽度**」——非滚动 UITextView 的 textContainer 会被超宽 attachment 反向撑宽,回读到的是已被上一张超宽图污染的值,拿去渲染下一张图会让宽度每次 layout 递增;它要求只用 `bounds.width` 减**自己设定的** inset 与 `lineFragmentPadding`。两页同为 2026-09-02 的记录,哪个是最终态**本地源无法判定**。

**iOS 15+ 警示**(源:[[references/apple-developer-nstextattachment-docs]],外部结论):直接设 `attachment.bounds` 在 iOS 15+ 变得不可靠;该页同时给了 `containerSize` + `baselineOffset` 与 override 两条路,而 [[references/uikit-nstextattachment-vs-appkit]] 给出的 iOS 15+ 现代替代是 `NSTextAttachmentLayout` 协议三方法(`attachmentBounds(for:location:textContainer:proposedLineFragment:position:)` / `image(for:attributes:location:textContainer:)` / `viewProvider(for:location:textContainer:)`)。方法名在本地源里有 `attachmentBounds(for:...)` 与 `textAttachmentBounds(...)` 两种写法,未在 SDK 头文件层面核对。

**iOS 上唯一可控杠杆是 `attachmentBounds`**:UIKit **没有** AppKit 的 `imageBounds(for:ContentModeType:containerSize:imageSize:)`(SDK 头文件可证),所以无法在增长发生前把尺寸掐住。

### 3. intrinsicContentSize(下游「尺寸汇报」环节)

参考 [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]:`isScrollEnabled=false` 的 UITextView 会把被超宽 attachment 撑大的 `contentSize.width` 报成 `intrinsicContentSize.width`,撑爆 SwiftUI 父层。**必须** override `intrinsicContentSize`,横向返回 `UIView.noIntrinsicMetric`,只让高度参与自适应。

实测(iPhone 16 Pro,正确宽度应为 402pt):

```
第1次 layoutSubviews: bounds=402.0  container=370.0  intrinsic=32.0   ← 图片未加载
第2次 layoutSubviews: bounds=454.7  container=422.7  intrinsic=454.7  ← 被撑宽 52.7pt
```

该 bug 前后返工 **5 轮**:前 4 轮都在改「喂给 attachment 的宽度」(改高度上限、改 `image(forBounds:)` 现绘、改宽度来源),方向都在上游,全部无效;只有拦住 UITextView 向 SwiftUI 汇报宽度这一步才真正止住。

#### 三条连带约束(同一源页,可直接执行)

1. **不要回读 `textContainer.size.width`** 算 attachment 宽度(与上面第 2 节的 dayfold 修复冲突,见该节「冲突」)。
2. **宽度未就绪时不要用 `UIScreen.main.bounds.width` 兜底。** `updateUIView` 早于 `layoutSubviews`,此时 `bounds.width == 0`;用假宽度会按错误尺寸预渲染图片,并把宽度缓存判据写成假值,真实宽度到位时反被判定为「无需重建」。正确做法是**直接跳过**,`layoutSubviews` 必然带真实宽度回来触发。
3. **竖图高度上限不能用容器宽度。** 原实现 `if height > safeWidth { height = safeWidth }` 拿宽度当高度上限,实测把 1668×2500 的竖图压成 282×422 严重变形;应改为宽度的 1.6 倍等合理倍数。

#### 渲染路径:构造期预渲染

`NSTextAttachment` 的正确渲染路径是**构造期预渲染到 `self.image`**:UIKit 优先用 `self.image`(带解码缓存),`image(forBounds:)` 仅在其为 nil 时作为 fallback 调用;在 fallback 里现绘 4032×3024 原图会产生约 **30MB** 中间位图,触发内存压力而**静默失败**。

### 4. ScrollViewReader 反行为(阶段 H 已移除)

参考 [[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]]:图文混排下每次插图都触发 `textHeight` 增大 → `onChange` 触发 `scrollTo("editorAnchor", anchor: .bottom)` → ScrollView 内 VStack 的**所有**元素(标题 TextField、历史图片、历史文本)被一并推出屏幕顶部。

dayfold 的修正是**整段移除** `ScrollViewReader` + `.id("editorAnchor")` + `onChange`(commit `1f07c0e`),caret 可见性改由 UITextView 自身(`isScrollEnabled=false` 时 `contentSize` 仍正确)+ `keyboardAdaptive()` 键盘上推共同保障。若后续发现 caret 被键盘挡住,需要补**基于 caret 位置**的滚动(不再基于 `textHeight`)。

纯文本场景可以保留 `scrollTo(anchor: .bottom)`,因为 VStack 顶部元素固定、不会因插入动作而上移。

## TextEditor vs UIViewRepresentable 对比

| 特性 | SwiftUI `TextEditor` | `UIViewRepresentable + UITextView` |
|---|---|---|
| Inline 图片 attachment | ❌ 不支持 | ✅ 完整支持 |
| 富文本格式(bold/color/font) | 受限 | ✅ 全控 |
| 图片 copy/paste | ❌ | ✅ |
| 自定义菜单 | ❌ | ✅ |
| 与 SwiftUI 集成 | ✅ 简单 | ⚠️ 需 bridge |
| Dynamic Type | ✅ 自动 | ⚠️ 手动 |

(数据来源:2024–2026 外部检索的多源共识,本地源未复核;「iOS 18 仍未给 TextEditor 加 attachment」是 2026-09 的检索结论,2026-12 未重新验证。表中「图片 copy/paste」「自定义菜单」「Dynamic Type」三行同样只有外部依据。)

## 本页未核实项(2026-12-23 复核)

- `TextEditor` 在 iOS 18 之后是否已支持 attachment — 未复核,不要当定论。
- 「系统 Notes / Mail 也用 UIViewRepresentable + UITextView」— 无本地源,已删。
- `allowsEditingTextAttributes` / `attributedText !=` 比较 / `sizeThatFits` 调用时机 — 示意写法,未与 dayfold 源码逐行核对。
- `attachmentBounds(for:...)` 与 `textAttachmentBounds(...)` 的准确签名 — 本地源两种写法并存,未查 SDK 头文件。
- 「iOS 14- 上有效」这一前提 — 本地源没有任何 iOS 版本分界的实测记录,已删。

## Related

- [[projects/dayfold/skills/auto-expanding-texteditor-scroll]]
- [[projects/dayfold/skills/nstextattachment-bounds-overflow]]
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]
- [[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]]
- [[references/apple-developer-nstextattachment-docs]]
- [[references/uikit-nstextattachment-vs-appkit]]
- [[synthesis/Research: SwiftUI 图文混排]]
- [[synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework]] — 五页同源的尺寸协商链综述(本 skill 是其中一环)
- [[projects/dayfold/skills/dayone-photo-library-picker]] — 图片进入编辑器前的 ≤2048px 降采样
