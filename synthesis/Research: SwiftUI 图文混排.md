---
title: Research: SwiftUI 图文混排
category: synthesis
tags:
  - swiftui
  - uikit
  - nstextattachment
  - uitextview
  - research
sources:
  - "[[references/apple-developer-nstextattachment-docs]]"
  - "[[skills/uiviewrepresentable-uitextview-rich-text]]"
  - "[[concepts/swiftui-rich-text-rendering-comparison]]"
  - "[[projects/dayfold/skills/nstextattachment-bounds-overflow]]"
  - "[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]"
  - "[[projects/dayfold/skills/auto-expanding-texteditor-scroll]]"
  - "[[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]]"
  - "[[references/uikit-nstextattachment-vs-appkit]]"
  - "[[projects/dayfold/skills/dayone-photo-library-picker]]"
  - "[[projects/dayfold/skills/entry-editor-image-dirty-tracking]]"
  - "[[entities/markdownui]]"
  - "[[entities/textual]]"
created: 2026-09-03T03:30:00Z
updated: 2026-12-23T03:16:18Z
summary: SwiftUI 图文混排 3 轮检索 + 2026-12 本地源复核:唯一可编辑 + attachment 方案是 UIViewRepresentable + UITextView;dayfold 阶段 H 最终态(intrinsic 横向锁死、ScrollViewReader 移除、三条连带约束);attachment 宽度取 textContainer.size.width 还是 bounds.width 减 inset 在本地源内冲突未解决;MarkdownUI 已 maintenance mode、新开发转 Textual(iOS 18+)。
provenance:
  extracted: 0.55
  inferred: 0.35
  ambiguous: 0.10
base_confidence: 0.78
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
---

# Research: SwiftUI 图文混排

## Overview

SwiftUI 中实现"图文混排"(rich text with inline images)有 4 类主流方案:`TextEditor`(可编辑但无 attachment)、`Text(AttributedString)`(只读,inline 但 size 控制弱)、第三方只读渲染(MarkdownUI / Textual / Down / Markdownosaur)、`UIViewRepresentable` 包装 `UITextView` —— **只有最后一类同时支持可编辑 + attachment**。Apple 在 iOS 15 改变了 `NSTextAttachment` 的 layout 行为(直接设 `bounds` 变得不可靠,外部结论);`AttributedString(markdown:)` 是 iOS 15+ 但不支持图/代码块/表格;Textual 需 iOS 18+。

## Key Findings

### 1. 编辑器必须用 UIKit (2024-2026 共识)

- SwiftUI `TextEditor` 不支持 attachment(外部检索结论:截至 iOS 18 仍未支持;2026-12 未复核)
- SwiftUI `Text(AttributedString)` 支持 inline attachment,但**只读**,size 控制弱,无选区/拷贝能力
- 唯一可行:`UIViewRepresentable + UITextView`,Coordinator 处理 delegate(`UITextViewDelegate`)

> 关键架构细节见 [[skills/uiviewrepresentable-uitextview-rich-text]]

### 2. iOS 15+ NSTextAttachment 行为变更

- 直接设 `attachment.bounds` 在 iOS 15+ **变得不可靠**(Stack Overflow Q 69625941, Q 70368520, Apple Developer Forum Thread 691990 —— 2026-12 未重新抓取)
- Apple 推动使用 `containerSize` + `baselineOffset` 或 override `textAttachmentBounds(for:...)`;[[references/uikit-nstextattachment-vs-appkit]] 给出的 iOS 15+ 现代替代是 `NSTextAttachmentLayout` 三方法(`attachmentBounds` / `image` / `viewProvider`)
- 方法名在本地源里有 `attachmentBounds(for:...)` 与 `textAttachmentBounds(...)` 两种写法,未查 SDK 头文件

**dayfold 实际做了什么**(源:[[projects/dayfold/skills/nstextattachment-bounds-overflow]],commit `2843f9c`):把喂给 attachment 的 `containerWidth` 从 `bounds.width` 改为 `textContainer.size.width`,首次 layout 前为 0 时兜底 `bounds.width - insetH - padding`(`insetH = textContainerInset.left + .right`、`padding = lineFragmentPadding * 2`),再交给 `RichTextMarkdownParser.attributedString(containerWidth:)` 算 `displaySize`;判据是保证 `attachment.bounds.width ≤ textContainer.lineFragmentWidth`。

旧版页面把这条写成「`attachment.bounds.width = textContainer.size.width - padding*2`」,与源页不符:源页没有直接赋 `bounds.width`,且 `padding` 本身已是 `lineFragmentPadding * 2`,再乘 2 会重复扣减。已按源页改正。

**触发阈值(实测)**:原代码传 `bounds.width` = 393pt(含 `textContainerInset` 横向 32pt),textContainer 实际可用宽 ≈ 361pt → 393 > 361 触发回行放大,预渲染 393×294 的图被渲染成 393×710。

**「iOS 14- 上有效、iOS 15+ 需 override」本地源无据**:两页 dayfold 记录只写了 iOS 实测,没有任何版本分界实验。这条外部推断保留为待验证,不要当结论。

### 3. NSTextAttachment 内存陷阱

- `UIImage` 自动解码并缓存全 bitmap(4 字节/像素)
- **4032×3024 全 RGBA 解码 = 4032×3024×4 B ≈ 48.8 MB(46.5 MiB)**
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]] 的实测口径是:在 `image(forBounds:)` 里现绘 4032×3024 原图会产生约 **30MB** 中间位图,触发内存压力而**静默失败** —— 与 48.8MB 理论值未对齐,引用时注明出处
- **正确渲染路径是构造期预渲染到 `self.image`**:UIKit 优先用 `self.image`(带解码缓存),`image(forBounds:)` 仅在其为 nil 时 fallback

**降采样**:dayfold 实际走 Photos 的 `requestImage(for:targetSize:contentMode:options:)`,长边上限 **2048px**(见 [[projects/dayfold/skills/dayone-photo-library-picker]]);`CGImageSource` + `kCGImageSourceThumbnailMaxPixelSize` 与 iOS 15+ `preparingForDisplay()` 是外部常见建议,本地源未采用。

**竖图高度上限不能用容器宽度**:`if height > safeWidth { height = safeWidth }` 拿宽度当高度上限,实测把 1668×2500 的竖图压成 282×422 严重变形;应改为宽度的 1.6 倍等合理倍数。

### 4. read-only vs editable 的鸿沟

SwiftUI native 方案**全部是只读**:
- `MarkdownUI` (gonzalezreal) — SwiftUI native views,无 edit;**已宣布 maintenance mode**,新开发转向 Textual(见 [[entities/markdownui]]);iOS 15+ / macOS 12+,表格与多图段落需 iOS 16+;最新 release 2.4.1(2024-10-13),README 安装示例仍写 `from: "2.0.2"`
- `Textual` (gonzalezreal) — MarkdownUI 继任,SwiftUI text rendering engine,**iOS 18+ / macOS 15+**;支持 inline image / 自定义 emoji / GIF·APNG·WebP,但仍无 edit(见 [[entities/textual]])
- `Down` (cmark) — 127ms 渲染 War and Peace,但 UIKit 输出非 SwiftUI
- `Markdownosaur` (基于 Apple swift-markdown) — GFM 扩展支持,但仍 UIKit

Apple `AttributedString(markdown:)` (iOS 15+) 只覆盖粗体/斜体/链接,**不支持 inline image / 代码块 / 表格**。

**dayfold 的结论**(源:[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]):已确认**不引入第三方富文本库** —— `swift-markdown-ui` / `MarkdownView` 仅只读渲染;`RichTextKit` 底层同为 `NSTextAttachment` 且有 Backspace 删图已知 bug、作者考虑停止维护。

(Down / Markdownosaur 的性能与 hook 描述来自 2026-09 外部检索,2026-12 未复核。)

### 5. 决策矩阵

```
可编辑? → 是 → UIViewRepresentable + UITextView (唯一)
         └ 否 → SwiftUI native 优先
                ├  完整 Markdown + 代码高亮? → MarkdownUI(⚠️ maintenance mode)+ Splash;部署目标 iOS 18+ 可用 Textual
                ├  只需粗体/斜体/链接? → AttributedString(markdown:) (iOS 15+)
                ├  需要 inline 图? → 只读 UITextView + NSTextAttachment(iOS 18+ 可用 Textual)
                └  长文性能? → Down + 只读 UITextView
```

> 旧版决策矩阵把「简单 inline 图 + Dynamic Type」指向 `AttributedString (iOS 16+) + NSTextAttachment`,与本页 Finding 4「`AttributedString(markdown:)` 不支持 inline image」自相矛盾,且 iOS 15+/16+ 口径不一,已改。

### 6. dayfold 阶段 H 的最终态(本地源可核实)

阶段 H(图文混排改造)之后 dayfold 的实际状态,四页 dayfold skill 均有记录:

1. **图片改为内联 `NSTextAttachment`**,独立的 `imageFlow` 大图流已移除,文字可在图片前后自由穿插。
2. **`ScrollViewReader` + `.id("editorAnchor")` + `onChange(textHeight)` 整段移除**(commit `1f07c0e`)—— 图文混排下每插一张图都触发 `textHeight` 增大,`scrollTo(anchor: .bottom)` 会把 VStack 内所有元素(标题、历史图片、历史文本)一并推出屏幕顶部;caret 可见性改由 UITextView 自身 + `keyboardAdaptive()` 键盘上推保障。
3. **最小可视高度 320pt → 120pt**(320pt 在短正文下会留出大片空白)。
4. **override `intrinsicContentSize`,横向返回 `UIView.noIntrinsicMetric`** —— 非滚动 UITextView 会把被超宽 attachment 撑大的 `contentSize.width` 报成 `intrinsicContentSize.width`。实测 iPhone 16 Pro(正确宽度应为 402pt):第 1 次 layout `bounds=402.0 container=370.0 intrinsic=32.0`,第 2 次 `bounds=454.7 container=422.7 intrinsic=454.7`。
5. **三条连带约束**:① 不要回读 `textContainer.size.width` 算 attachment 宽度(与 bounds-overflow 页的修复冲突,见 Contradiction 3);② 宽度未就绪(`updateUIView` 早于 `layoutSubviews`,`bounds.width == 0`)时不要用 `UIScreen.main.bounds.width` 兜底,直接跳过等 `layoutSubviews` 带真实宽度回来;③ 竖图高度上限不能用容器宽度。
6. **返工 5 轮**:前 4 轮都在改「喂给 attachment 的宽度」(改高度上限、改 `image(forBounds:)` 现绘、改宽度来源),方向都在上游,全部无效;只有拦住 UITextView 向 SwiftUI 汇报宽度这一步才止住。

整条链的综述见 [[synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework]]:UITextView 同时向上汇报 `intrinsicContentSize`、向下接收 `lineFragmentWidth`,而 TextKit 遇溢出**只会撑大容器、不会裁剪**;UIKit 又缺 AppKit 的参数化 `imageBounds(for:ContentModeType:containerSize:imageSize:)`,所以链路上没有一环能在增长开始前设限。

## Core Concepts

- [[concepts/swiftui-rich-text-rendering-comparison]] — 全方案矩阵 + 决策树
- [[synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework]] — 五页同源的尺寸协商链综述
- [[references/uikit-nstextattachment-vs-appkit]] — iOS vs AppKit 的 imageBounds API 差异
- [[projects/dayfold/skills/nstextattachment-bounds-overflow]] — Pre-iOS 15 的 bounds 修复 + iOS 15+ gap
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]] — intrinsicContentSize 撑宽根因
- [[projects/dayfold/skills/auto-expanding-texteditor-scroll]] — isScrollEnabled=false + 外层 ScrollView 范式
- [[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]] — ScrollViewReader 反行为

## Entities & Tools

- [[references/apple-developer-nstextattachment-docs]] — NSTextAttachment 类 + iOS 15+ Layout 协议官方文档
- [[projects/dayfold/skills/dayone-photo-library-picker]] — Day One 风格选图 + ≤2048px 降采样
- [[projects/dayfold/skills/entry-editor-image-dirty-tracking]] — 编辑器图片脏标记与持久化
- [[references/ios-design-patterns]] — GoF 23种模式 + iOS 反模式
- [[references/cs193p-spring-2025]] — Stanford SwiftUI 核心课

## Contradictions & Open Questions

### Contradiction 1: iOS 15+ bounds 行为变更(外部检索,本地源无法裁决)

- **Round 1 中的一篇资料**说"`bounds` 设置在 iOS 15+ 被忽略,推荐 `containerSize`"
- **dayfold 实际 fix**(commit `2843f9c`)仍走 `attachmentBounds` 路径:把 `containerWidth` 换成 `textContainer.size.width`,并没有改用 `containerSize` 或 override
- **结论**:本地源没有任何 iOS 15+ 的实测记录,无法判断 dayfold 的修复在 iOS 15+ 上是否失效。原页「dayfold 当前 fix 可能失效」的推断建立在**误引的公式**上(见 Finding 2),公式已按源页改正,推断本身仍未验证。

### Contradiction 2: SwiftUI AttributedString 的 attachment 能力(已解释)

- **Round 1 文档**: "Text(AttributedString) supports inline NSTextAttachment, image renders inline at baseline"
- **Round 3 另一文档**: "SwiftUI TextEditor still doesn't support NSTextAttachment as of iOS 18"
- **解释**: 两者**不冲突** — `Text(AttributedString)` 是只读渲染,支持 attachment;`TextEditor` 是编辑器,不支持 attachment。这是 read-only vs editable 的另一体现。[[concepts/swiftui-rich-text-rendering-comparison]] 的矩阵已按此改正(旧表把 `Text(AttributedString)` 的「可编辑」写成 ✅)。

### Contradiction 3: attachment 宽度该取哪个值(本地源内部冲突,未解决)

- [[projects/dayfold/skills/nstextattachment-bounds-overflow]]:用 `textContainer.size.width`,为 0 时兜底 `bounds.width - insetH - padding`(commit `2843f9c`,验证通过)
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]:连带约束第 1 条写「**绝不回读 `textContainer.size.width`**」,理由是它会被上一张超宽图污染,回读会让宽度每次 layout 递增;要求只用 `bounds.width` 减**自己设定的** inset 与 `lineFragmentPadding`
- 两页同为 2026-09-02 的记录,[[synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework]] 也只说「阶段 H 修正了 inset 算术」,没有指明最终取哪个
- **结论**:未定论。要定论需要看 dayfold 当前源码,或重跑一次「连续插两张超宽图」的 layout 日志;在此之前引用任一条都要注明出处。

### Open Questions

1. **iOS 15+ dayfold fix 兼容性**: 现有 dayfold skill 在 iOS 15+ 上还能用吗?需要实测(本地源无版本分界记录)。
2. **AttributedString 的图片 size**: 能否通过 `AttributedString` 的 `.attachment` API 精确控制图片 size,还是只能渲染 baseline 尺寸?
3. **TextKit 2 (NSTextLayoutManager)**: 是否带来新的 inline image 能力?(Round 2 搜索无果,可能是 Apple 文档不全)
4. ~~**MarkdownUI 是否放弃维护**~~ — **已闭合**:[[entities/markdownui]] 2026-12-21 复核确认 README 顶部公告 **MarkdownUI is in maintenance mode**,新开发转向 Textual(公告讨论 #437)。本页 Related 段早已写「已确认」,Open Question 属残留。
5. **attachment 宽度冲突**(见 Contradiction 3):需要 dayfold 当前源码或一次复测才能定论。

(1–3 来自 2026-09 外部检索,本地源无法回答;本轮未重新检索。)

## Sources Consulted

### Web Sources

> 以下 15 条来自 2026-09 的三轮检索,**本轮(2026-12-23)未重新抓取**,只作为当时结论的出处;vault 内的本地源页已逐页核对。

1. [Apple Developer — NSTextAttachment](https://developer.apple.com/documentation/uikit/nstextattachment)
2. [Apple Developer — NSTextAttachmentLayout](https://developer.apple.com/documentation/uikit/nstextattachmentlayout)
3. [Apple Developer — NSTextAttachmentViewProvider](https://developer.apple.com/documentation/uikit/nstextattachmentviewprovider)
4. [Apple Developer Forum Thread 691990 — iOS15 NSTextAttachment](https://developer.apple.com/forums/thread/691990)
5. [Apple Developer Forum Thread 696744 — iOS 15 image attachment behavior](https://developer.apple.com/forums/thread/696744)
6. [Stack Overflow Q 69625941 — NSTextAttachment bounds iOS 15](https://stackoverflow.com/questions/69625941/setting-nstextattachment-bounds-doesnt-work-on-ios-15)
7. [Stack Overflow Q 70368520 — NSTextAttachment.bounds does not work on iOS 15](https://stackoverflow.com/questions/70368520/nstextattachment-bounds-does-not-work-on-ios-15)
8. [Stack Overflow Q 72677713 — Restrict size of NSTextAttachment image](https://stackoverflow.com/questions/72677713/restrict-size-of-nstextattachment-image)
9. [Volcengine — iOS 15 NSTextAttachment.bounds 无效](https://www.volcengine.com/article/192454)
10. [Cocoanetics — Asynchronous NSTextAttachments](https://www.cocoanetics.com/2016/09/asynchronous-nstextattachments-22/)
11. [NSScreencast — Text Attachments](https://nsscreencast.com/episodes/217-text-attachments)
12. [Pete Hare — Rendering NSTextAttachment inline in a UITextView](https://petehare.com/inline-nstextattachment-rendering-in-uitextview)
13. [Markiv MarkdownUI DeepWiki](https://deepwiki.com/markiv/MarkdownUI)
14. [GitHub — MarkdownToAttributedString](https://www.github.com/madebywindmill/MarkdownToAttributedString)
15. [SwiftUI AttributedString vs NSAttributedString](https://swiftwithmajid.com/2024/12/01/swiftui-attributedstring-vs-nsattributedstring/)

### Vault Sources (cross-references)

- [[projects/dayfold/skills/nstextattachment-bounds-overflow]]
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]
- [[projects/dayfold/skills/auto-expanding-texteditor-scroll]]
- [[projects/dayfold/skills/swiftui-editor-scrollview-vs-attachment]]
- [[projects/dayfold/skills/dayone-photo-library-picker]]
- [[projects/dayfold/skills/entry-editor-image-dirty-tracking]]
- [[references/uikit-nstextattachment-vs-appkit]]
- [[references/cs193p-spring-2025]]
- [[references/ios-design-patterns]]

## Related

- [[entities/rzcolorfulswift]] — rztime 的中国本土 iOS 富文本工具库(链式 attributedString + markdown 互转 + 自动折叠);UIKit era 成熟方案,与本 vault 的现代 markdown render 方案互补
- [[entities/markdownui]] — MarkdownUI 已宣布 maintenance mode (2024-2025 公告,讨论 #437),新开发在 Textual;原 Open Question #4 现已确认
- [[entities/swift-markdown]] — Apple 官方 Swift Markdown (cmark-gfm 集成),被 MarkdownView/RichText/DocC/X-Grok/Hugging Face Chat 采用
- [[references/textual-package]] — gonzalezreal/Textual 仓库参考(Swift 6.0,13188 LOC,iOS 18+)
- [[references/rzcolorfulswift-package]] — rztime/RZColorfulSwift 仓库参考(Swift 6.0,2723 LOC)
- [[references/markdownview-package]] — LiYanan2004/MarkdownView 仓库参考(Swift 6.2,11124 LOC,被 X/Grok + Hugging Face Chat 采用)
- [[references/nstextattachment-tap-detection]] — NSTextAttachment 点击检测参考(URL scheme 模式)
- [[references/uikit-nstextattachment-vs-appkit]] — UIKit NSTextAttachment 与 AppKit 差异(API gap)
