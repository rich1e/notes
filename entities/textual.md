---
title: Textual (gonzalezreal/textual)
category: entities
tags:
  - swiftui
  - text-rendering
  - markdown
  - gonzalezreal
  - entity
sources:
  - https://github.com/gonzalezreal/textual
  - https://github.com/gonzalezreal/swift-markdown-ui/discussions/437
source_url: https://github.com/gonzalezreal/textual
created: 2026-09-03T05:00:00Z
updated: 2026-12-21T09:29:26Z
summary: gonzalezreal MarkdownUI 继任者:SwiftUI text rendering engine 而非纯 Markdown lib。基于 SwiftUI Text 原生 pipeline + Foundation AttributedString parser,**iOS 18+ / macOS 15+**,平台门槛高于 MarkdownUI。两个新 View:InlineText(行内) + StructuredText(块)。
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
---

# Textual (gonzalezreal/textual)

## Source

- **GitHub**: <https://github.com/gonzalezreal/textual>
- 作者: Guille Gonzalez (@gonzalezreal) — 同 MarkdownUI 作者
- **设计哲学**: MarkdownUI 继任者(参见 <https://github.com/gonzalezreal/swift-markdown-ui/discussions/437>)
- **平台**: macOS 15+ / iOS 18+ / tvOS 18+ / watchOS 11+ / visionOS 2+
- swift-tools-version: 6.0
- License: 同 MarkdownUI(MIT)
- 最新 release: **0.5.0**(2026-06-15)——修 `NSTextInteractionView.mouseDownCanMoveWindow` 覆盖、`TextualNamespace` 标 `@frozen`(library evolution)、table 内 link 可交互,新增 lisp / scheme / clojure 语言定义
- 文档: Swift Package Index(`swiftpackageindex.com/gonzalezreal/textual/main/documentation/textual`)
- Demo: `Examples/TextualDemo`,用仓库根的 `Textual.xcworkspace` 打开可与库源码并排跑

## 关键定位转变

> **"Textual is the spiritual successor to MarkdownUI, reimagined from the ground up"**
>
> **"MarkdownUI focuses on Markdown rendering; Textual is designed as a SwiftUI text rendering engine that happens to support Markdown."**

设计哲学差异:

| 维度 | MarkdownUI | Textual |
|---|---|---|
| **目标** | Markdown 渲染 | SwiftUI text 渲染 |
| **平台** | iOS 15+ / macOS 12+ | **iOS 18+ / macOS 15+**(更高门槛) |
| **parser** | swift-cmark (C) | **Foundation `AttributedString` built-in**(Swift 原生) |
| **2 个 View** | 单 `Markdown` | `InlineText`(行内) + `StructuredText`(块) |
| **渲染 pipeline** | 自定义 | **复用 SwiftUI.Text 渲染 pipeline** |

## 核心 API

### `InlineText`(行内富文本)

```swift
InlineText(
  markdown: """
    This is a *lighthearted* but **perfectly serious** paragraph where `inline code` lives \
    happily alongside ~~a terrible idea~~ a better one, a [useful link](https://example.com), \
    and a bit of _extra emphasis_ just for style.
    """
)
```

是 SwiftUI `Text` 的 drop-in replacement,支持 attachment + 综合样式。

### `StructuredText`(块文档)

```swift
StructuredText(
  markdown: """
    # Heading 1
    ## Heading 2
    Paragraph with [link](url) and ![image](src).
    - list item
    """
)
```

### Inline Styling System

```swift
InlineText(markdown: "Use `git status` to check _uncommitted changes_")
    .font(.custom("Avenir Next", size: 18))
    .textual.inlineStyle(
        InlineStyle()
            .code(.monospaced, .fontScale(0.85), .backgroundColor(.purple), .foregroundColor(.white))
            .emphasis(.italic, .underlineStyle(.single))
    )
```

### `syntaxExtensions`(2026 新增)—— emoji 与数学公式都要显式开

```swift
let emoji: Set<Emoji> = [
  Emoji(shortcode: "rocket", url: URL(string: "https://example.com/rocket.png")!),
  Emoji(shortcode: "sparkles", url: URL(string: "https://example.com/sparkles.gif")!),
]

InlineText(
  markdown: "Shipped the new feature :rocket: and it's working :sparkles:",
  syntaxExtensions: [.emoji(emoji)]
)

StructuredText(
  markdown: "The area is $A = \\pi r^2$.",
  syntaxExtensions: [.math]
)
```

**关键**:数学公式**不是默认开**——`swiftui-math` 依赖在 `Package.swift` 里,但必须把 `.math` 放进 `syntaxExtensions` 才渲染。自定义 emoji 同理走 `.emoji(_:)`。

### `MarkupParser` 协议

Textual 内置的 Markdown parser 建在 Foundation `AttributedString` markdown parser 之上。你可以接入任何能产出带 [`PresentationIntent`](https://developer.apple.com/documentation/foundation/presentationintent) 属性的字符串的格式,只需 conform `MarkupParser`。

### 文本选择是 opt-in

```swift
StructuredText(markdown: content)
    .textual.textSelection(.enabled)
```

**不是默认开**。滚动区域(code block)自己管选择上下文:在滚动区里选文本会自动清掉文档级选择,反之亦然。

### 样式系统

**两个内置 style preset**:`.default` 与 `.gitHub`,用 `textual.structuredTextStyle(_:)` 一次套上整套(inline + block + list marker):

```swift
StructuredText(markdown: content)
    .textual.structuredTextStyle(.gitHub)
```

**单点覆盖**不用重建整套:

```swift
StructuredText(markdown: content)
  .textual.structuredTextStyle(.gitHub)
  .textual.headingStyle(CustomHeadingStyle())
  .textual.codeBlockStyle(CustomCodeBlockStyle())
```

**完全自定义**实现 `StructuredText.Style`,必须给出所有 block 类型 + list marker + inline style:

```swift
struct CompactStyle: StructuredText.Style {
  var inlineStyle: InlineStyle { InlineStyle().code(.monospaced, .fontScale(0.9)).strong(.fontWeight(.semibold)) }
  var headingStyle: some StructuredText.HeadingStyle { CompactHeadingStyle() }
  var paragraphStyle: some StructuredText.ParagraphStyle { CompactParagraphStyle() }
  var unorderedListMarker: StructuredText.UnorderedListMarker { .hierarchical(.disc, .circle, .square) }
  var orderedListMarker: StructuredText.OrderedListMarker { .decimal }
}
```

### `.textual` 命名空间 + `.fontScaled()`

Textual 的 view modifier 全挂在 `.textual` 下(避免与 SwiftUI 撞名,自动补全只显示 Textual 能力)。其中大量 modifier 接受 font-relative 度量:

```swift
.textual.padding(.fontScaled(1.0))
.textual.blockSpacing(.fontScaled(top: 0.8, bottom: 1.2))
```

`.fontScaled(0.5)` = 当前字号的一半;随字号、Dynamic Type、无障碍设置自动缩放。除 padding/spacing 外,frame、insets 等数值也可用。

## Key Features

来自 README:
- ✅ Specialized views: `InlineText` + `StructuredText`
- ✅ **Native text selection** with proper copy-paste —— **需 `.textual.textSelection(.enabled)` 显式开**,且受编译开关 `TEXTUAL_ENABLE_TEXT_SELECTION` 控制
- ✅ Markdown via Foundation `AttributedString` built-in parser
- ✅ **Custom markup parser** via `MarkupParser` protocol(可扩展)
- ✅ Inline attachments:images / custom emoji(emoji 走 `syntaxExtensions: [.emoji(...)]`)
- ✅ Math expressions:inline + block(用 SwiftUIMath,**需 `syntaxExtensions: [.math]`**)
- ✅ **Animated image** support: GIF / APNG / WebP
- ✅ Syntax highlighting with customizable themes
- ✅ Font-relative layout(随 Dynamic Type 缩放)
- ✅ Comprehensive styling: headings / code blocks / tables / links / lists,内置 `.default` + `.gitHub` 两套 preset

渲染流程:markup → attributed content → 异步解析 attachment → 通过 environment value 套样式 → 用 SwiftUI layout system 定位。

## Dependencies (Package.swift)

```swift
.package(url: "https://github.com/pointfreeco/swift-concurrency-extras", from: "1.3.1"),
.package(url: "https://github.com/pointfreeco/swift-snapshot-testing", from: "1.18.7"),
.package(url: "https://github.com/gonzalezreal/swiftui-math", from: "0.1.0"),
```

- **swiftui-math** (gonzalezreal 自己的另一 lib): 数学公式渲染
- **swift-concurrency-extras** (pointfreeco): async utilities
- **swift-snapshot-testing** (pointfreeco): 仅测试

### 编译开关(平台差异)

`Package.swift` 的 `swiftSettings` 用两个 define 控制能力,不是所有平台都有:

| 开关 | 启用平台 |
|---|---|
| `TEXTUAL_ENABLE_LINKS` | macOS / macCatalyst / iOS / watchOS / visionOS(**tvOS 无**) |
| `TEXTUAL_ENABLE_TEXT_SELECTION` | macOS / macCatalyst / iOS / visionOS(**tvOS、watchOS 无**) |

tvOS 上链接与文本选择都不可用;watchOS 上没有文本选择。

## 与 vault 既有研究的关系

### [[entities/markdownui]]

- Textual 是 MarkdownUI 的**精神继任者**(同一作者)
- **不是** 1:1 替换 — 平台门槛 iOS 18+ vs MarkdownUI iOS 15+
- 新项目 **iOS 18+** → 优先选 Textual
- 维护 iOS 15-17 项目 → 继续用 MarkdownUI
- 两者**不冲突,可并存**

### [[synthesis/Research: SwiftUI 图文混排]]

之前 Research 列:
- "TextRenderer 在 iOS 18+ 是方向"(WWDC 2024)
- "MarkdownUI gonzalezreal"为对比方案之一

Textual 直接验证了"iOS 18+ SwiftUI-native"路线 — 比 MarkdownUI 更向前一步,完全在 SwiftUI 渲染 pipeline 上做文章。

### [[concepts/swiftui-rich-text-rendering-comparison]]

更新 read-only markdown 渲染方案的"现状"行:
| 方案 | SwiftUI native | Edit | Performance | Status |
|---|---|---|---|---|
| **Textual** | ✅✅ | ❌ | 复用 SwiftUI.Text | ✅ **active dev** |
| MarkdownUI | ✅ | ❌ | 快 | ⚠️ maintenance |

## Use in Vault

- 文本渲染层(只读)— SwiftUI `Text` 的真正替代品
- 支持 inline image + 数学公式 + 语法高亮
- 编辑需求 → 仍需 [[skills/uiviewrepresentable-uitextview-rich-text]] 路径

## Related

- [[synthesis/entities-markdownview × entities-textual]] — 同一作者 gonzalezreal 的代际演进对比（MarkdownView iOS 16+ / Textual iOS 18+））

- [[entities/markdownui]] — 精神前身
- [[synthesis/Research: SwiftUI 图文混排]] — vault 既有研究综述
- [[concepts/swiftui-rich-text-rendering-comparison]] — 全方案对比
- [[references/swift-markdown-ui-package]] — MarkdownUI 仓库参考
- [[references/swift-markdown-package]] — Apple 官方解析后端
- [[entities/previewmd]] — 另一路线：原生 macOS 外壳 + 内置 WebKit 离线渲染器
- <https://github.com/gonzalezreal/textual> — GitHub 仓库

## Verification

- 2026-12-21 复核:codeload tarball HEAD → `Sources/` 192 个 `.swift` / **13,188 LOC**(与 2026-09-03 一致,无变化)
- swift-tools-version 6.0、平台矩阵、三个依赖版本、`TEXTUAL_ENABLE_*` 编译开关逐项核对 `Package.swift`
- `syntaxExtensions` / `.textual.textSelection(_:)` / `structuredTextStyle` / `StructuredText.Style` / `.fontScaled()` 逐项核对 README
- Release 0.5.0(2026-06-15)来自 GitHub Releases API
