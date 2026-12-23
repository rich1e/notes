---
title: SwiftUI 富文本 markdown 渲染方案对比
category: concepts
tags:
  - swiftui
  - markdown
  - nstextattachment
  - rich-text
  - cross-platform
sources:
  - "[[skills/uiviewrepresentable-uitextview-rich-text]]"
  - "[[references/apple-developer-nstextattachment-docs]]"
  - "[[references/uikit-nstextattachment-vs-appkit]]"
  - "[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]"
  - "[[projects/dayfold/skills/dayone-photo-library-picker]]"
  - "[[entities/markdownui]]"
  - "[[entities/textual]]"
created: 2026-09-03T03:30:00Z
updated: 2026-12-23T03:16:18Z
summary: read-only 与 editable 富文本方案分两套栈:SwiftUI native(MarkdownUI ⚠️ maintenance mode / Textual iOS 18+ / AttributedString)vs UIKit(UITextView + NSTextAttachment)。SwiftUI native 全部只读,唯一可编辑 + attachment 的仍是 UIViewRepresentable + UITextView;dayfold 已确认不引入第三方富文本库。
provenance:
  extracted: 0.65
  inferred: 0.30
  ambiguous: 0.05
base_confidence: 0.75
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
---

# SwiftUI 富文本 markdown 渲染方案对比

## Context

SwiftUI 富文本/图文混排选型有**两个轴**:read-only 显示 vs 可编辑,SwiftUI-native vs UIKit-bridged。下面是主流选项的对比。

## 矩阵对比

| 方案 | 渲染层 | 可编辑 | Attachment | 平台下限 | 维护状态 | 性能 | 体积 |
|---|---|---|---|---|---|---|---|
| SwiftUI `TextEditor` | SwiftUI Text | ✅ | ❌ | — | 系统 API | 快 | 0 依赖 |
| SwiftUI `Text(AttributedString)` | SwiftUI Text | ❌ 只读 | ⚠️ inline 但 size 控制弱、无选区/拷贝 | — | 系统 API | 快 | 0 依赖 |
| `AttributedString(markdown:)` | Foundation → SwiftUI | ❌ | ❌ 仅粗体/斜体/链接,无图/代码块/表格 | iOS 15+ | 系统 API | 快 | 0 依赖 |
| `MarkdownUI` (gonzalezreal) | SwiftUI 原生 views | ❌ | ⚠️ 需自定义 ImageProvider | iOS 15+ / macOS 12+(表格与多图段落需 iOS 16+) | ⚠️ **maintenance mode**,新开发转 Textual | 中 | + 依赖 |
| `Textual` (gonzalezreal) | SwiftUI Text 原生 pipeline | ❌ | ✅ inline image / 自定义 emoji / GIF·APNG·WebP | **iOS 18+ / macOS 15+** | ✅ active dev | 复用 SwiftUI.Text | + 依赖 |
| `Down` (cmark) → `NSAttributedString` | UIKit TextKit | ❌(可扩展) | ⚠️ hook 协议 | — | active | 快(War and Peace 127ms) | + 依赖 |
| `Markdownosaur` (基于 swift-markdown) | UIKit TextKit | ❌ | ⚠️ | — | active | 中(0.04s older devices) | + 依赖 |
| `UIViewRepresentable + UITextView` | UIKit TextKit | ✅ | ✅ 完整 | — | 自建 | 快(基础 TextKit) | 0 依赖 |

表内依据分三类,引用时注意:

- **本地源已核实(2026-12-21 复核)**:MarkdownUI / Textual 的平台下限与维护状态、MarkdownUI 的 ImageProvider 与「表格/多图段落需 iOS 16+」、Textual 的 inline image 与动画图支持、`AttributedString(markdown:)` 不支持图/代码块/表格。
- **本地源已核实(dayfold 侧)**:`UIViewRepresentable + UITextView` 是唯一可编辑 + attachment 的路径;`Text(AttributedString)` 只读(旧表把「可编辑」写成 ✅,与本页下文「SwiftUI native 全部只读」自相矛盾,已改 ❌)。
- **仅外部检索(2026-09,未复核)**:`Down` / `Markdownosaur` 两行的渲染层、性能与 hook 协议描述,以及所有「性能」列数字;平台下限列的 `—` 表示本地源未核实,不代表不支持。

## 决策树

```
需要编辑能力?
├─ 是 → UIViewRepresentable + UITextView ✅ 唯一方案
│         └─ 复杂表/代码块 → 自定义 NSTextAttachmentLayout (iOS 15+)
└─ 否 → SwiftUI native 优先
         ├─ 部署目标 iOS 18+? → Textual(active dev,支持 inline image / 动画图)
         ├─ 部署目标 iOS 15–17 的 Markdown? → MarkdownUI(⚠️ maintenance mode)
         │                  └─ 代码高亮 → MarkdownUI + Splash
         ├─ 只需粗体/斜体/链接? → AttributedString(markdown:) (iOS 15+)
         └─ 需要 inline 图 / 长文本性能优先? → 只读 UITextView + NSTextAttachment
```

> 旧版决策树把「简单 inline 图」指向 `AttributedString(markdown:) + NSTextAttachment (iOS 16+)`,与本页矩阵「`AttributedString(markdown:)` 无 attachment」自相矛盾,且 iOS 15+ / 16+ 版本口径不一,已按矩阵与 [[entities/markdownui]] 改正。

## Read-only 与 Editable 的鸿沟

**关键洞察**:SwiftUI native 方案全部是**只读渲染** — `TextEditor` 不支持 attachment,`MarkdownUI` 没有 edit 模式,`AttributedString(markdown:)` 只覆盖粗体/斜体/链接。

唯一同时支持 edit + attachment 的方案是 **UIViewRepresentable + UITextView**(dayfold 实践已核实;「2024-2026 业界共识」属外部检索结论,未复核)。

**dayfold 的实际结论**(源:[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]):已确认**不引入第三方富文本库** —— `swift-markdown-ui` / `MarkdownView` 仅只读渲染;`RichTextKit` 底层同为 `NSTextAttachment`,且有 Backspace 删图已知 bug、作者考虑停止维护。所以在「需要编辑」的语境下,选第三方库是个伪问题:编辑路径只有自建 UITextView 一条。

## NSTextAttachment 内存陷阱

参考 [[skills/uiviewrepresentable-uitextview-rich-text]] 的架构,但有个**易忽视的成本**:

**4032×3024 全 RGBA 解码 = 4032×3024×4 B ≈ 48.8 MB(46.5 MiB)**。NSTextAttachment 用 `UIImage` 内部存储,iOS 解码后缓存全 bitmap(4 字节/像素)。

**口径差异(未对齐)**:[[projects/dayfold/skills/uitextview-intrinsic-width-overflow]] 记的是「在 `image(forBounds:)` 里现绘 4032×3024 原图会产生约 **30MB** 中间位图,触发内存压力而**静默失败**」。48.8MB 是全 bitmap 的理论值,30MB 是该页的实测口径,两者未对齐,引用时注明出处。

**正确渲染路径**:构造期预渲染到 `self.image`(UIKit 优先用它,带解码缓存),`image(forBounds:)` 仅在 `self.image` 为 nil 时作为 fallback 调用。

**降采样**:dayfold 实际走 Photos 的 `requestImage(for:targetSize:contentMode:options:)`,长边上限 **2048px**(见 [[projects/dayfold/skills/dayone-photo-library-picker]]);`CGImageSource` + `kCGImageSourceThumbnailMaxPixelSize` 与 iOS 15+ `preparingForDisplay()` 是外部常见建议,本地源未采用。

**竖图高度上限不能用容器宽度**:原实现 `if height > safeWidth { height = safeWidth }` 拿宽度当高度上限,实测把 1668×2500 的竖图压成 282×422 严重变形;应改为宽度的 1.6 倍等合理倍数。

## Read-only 性能数字

- **Down** (`cmark`): War and Peace 在 127ms 渲染完毕
- **MarkdownUI**: 解析速度比 WebView 方案快 3-5×, 内存占用低 60-70%
- **Apple `AttributedString(markdown:)`**: 极快但只覆盖基础格式

> 以上三个数字来自 2026-09 外部检索,本地源未复核;2026-12-21 刷新的 [[entities/markdownui]] / [[entities/textual]] 只确认了平台下限与维护状态,未复测性能。

## 跨平台注意

- Apple `AttributedString` 与 `NSAttributedString` 不完全互通(SwiftUI 是值类型 + Sendable,UIKit 是引用类型)
- 转换:`AttributedString(NSAttributedString)` 和 `NSAttributedString(AttributedString)`
- 但 image attachment 在双向转换时会**丢失细节**(ImageRenderer vs UIImage)

- UIKit **没有** AppKit 的 `imageBounds(for:ContentModeType:containerSize:imageSize:)`(SDK 头文件可证),所以 iOS 上无法在增长发生前钳制 attachment 尺寸;iOS 15+ 只能走 `NSTextAttachmentLayout` 三方法(`attachmentBounds` / `image` / `viewProvider`)—— 见 [[references/uikit-nstextattachment-vs-appkit]]
- 「双向转换丢失 image attachment 细节」只有外部依据,本地源未核实

## Related

- [[synthesis/entities-markdownview × entities-textual]] — gonzalezreal 同一作者的两代渲染引擎（生产验证 vs 前沿 SwiftUI）
- [[references/fatbobman-swiftui-rich-text-layout]] — LiYanan 实战深度解析
- [[references/swift-markdown-package]] — Apple 官方底层 parser

- [[entities/rzcolorfulswift]] — rztime 的链式 API 工具库(iOS 11+,UIKit era);可在 UILabel/UITextView 一行设置 attributedText
- [[entities/markdownview]] — LiYanan 的 MarkdownView (iOS 16+),被 X/Grok + Hugging Face Chat 采用;MarkdownUI(iOS 15+) vs MarkdownView(iOS 16+) vs Textual(iOS 18+) 三方比较
- [[entities/textual]] — gonzalezreal 的 MarkdownUI 继任(2024+),SwiftUI text rendering engine, iOS 18+ / macOS 15+;MarkdownUI iOS 15+ Textual iOS 18+ 共存覆盖
- [[entities/markdownui]] — MarkdownUI (gonzalezreal) 仍可用但已 maintenance mode;新项目考虑 [Textual](https://github.com/gonzalezreal/textual) 继任
- [[entities/swift-markdown]] — Apple 官方 markdown parser (cmark-gfm backend),vault 内所有 SwiftUI markdown 渲染方案的解析后端
- [[skills/uiviewrepresentable-uitextview-rich-text]]
- [[references/apple-developer-nstextattachment-docs]]
- [[projects/dayfold/skills/auto-expanding-texteditor-scroll]]
- [[projects/dayfold/skills/entry-editor-image-dirty-tracking]]
- [[references/cs193p-spring-2025]]
- [[synthesis/Research: SwiftUI 图文混排]]
- [[references/uikit-nstextattachment-vs-appkit]] — UIKit 与 AppKit 的 attachment API 差异(SDK 头文件证据)
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]] — 不引入第三方库的结论 + 三条连带约束
- [[projects/dayfold/skills/dayone-photo-library-picker]] — ≤2048px 降采样实际实现
- [[synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework]] — 五页同源的尺寸协商链综述
