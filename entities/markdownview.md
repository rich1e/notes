---
title: MarkdownView (LiYanan2004/MarkdownView)
category: entities
tags:
  - swiftui
  - markdown
  - commonmark
  - liyanan
  - entity
sources:
  - https://github.com/LiYanan2004/MarkdownView
  - https://github.com/LiYanan2004/RichText
  - https://swiftpackageindex.com/LiYanan2004/MarkdownView
source_url: https://github.com/LiYanan2004/MarkdownView
created: 2026-09-03T05:10:00Z
updated: 2026-12-23T10:00:35Z
summary: LiYanan 的 SwiftUI markdown 渲染库(2022-07 起),基于 Apple swift-markdown + CommonMark 完整支持,内置 SVG / LaTeX / streaming / 文本选择。被 X/Grok + Hugging Face Chat 采用。iOS 16+ / macOS 13+ / visionOS 1+。
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
base_confidence: 0.86
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 对照 GitHub API、README、Package.swift 与稀疏克隆源码刷新；修正首次发布时间、LOC、LaTeX 后端、Streaming API 签名等硬错误，补上 MarkdownView 3 破坏性变更与 traits 条件编译，删掉 MarkdownUI 对比表等无源断言并移入源未覆盖小节"
tier: supporting
---

# MarkdownView (LiYanan2004/MarkdownView)

## Source

- **GitHub**: <https://github.com/LiYanan2004/MarkdownView>
- **Swift Package Index**: <https://swiftpackageindex.com/LiYanan2004/MarkdownView>
- **作者**: LiYanan（同一作者 [RichText](https://github.com/LiYanan2004/RichText)）
- **文档**: SPI `main @ Swift Package Index` + GitHub Pages `liyanan2004.github.io/MarkdownView/main/documentation/markdownview/`

## 仓库元数据（GitHub API，2026-12-23 读取）

| 字段 | 值 |
|---|---|
| description | `Display markdown content with SwiftUI.` |
| homepage | `https://swiftpackageindex.com/LiYanan2004/MarkdownView` |
| license | MIT |
| 默认分支 | `main` |
| stars / forks | 856 / 83（2026-12-23） |
| open issues | 5（2026-12-23） |
| topics | `cmark`、`commonmark`、`markdown`、`swift`、`swiftui` |
| created_at | 2022-08-10T10:18:44Z |
| pushed_at | 2026-12-22T14:00:17Z |
| language | Swift |

## 版本时间线（`git ls-remote --tags` + tag commit 日期）

共 39 个 tag（`0.0.1` … `3.1.0`，含 `1.0.0-rc` / `1.0.0-rc2` / `2.0-rc` / `2.0.0-rc2`）。关键节点：

| tag | commit 日期 | commit message |
|---|---|---|
| `0.0.1` | 2022-08-11 | `Update renderer and support breaks` |
| `1.0.0` | 2023-02-04 | `Remove swift-docc-plugin dependency` |
| `2.0.0` | 2025-02-27 | `Update Package` |
| `3.0.0` | 2026-07-05 | `Update release note docc` |
| `3.1.0` | 2026-12-22 | `Merge pull request #179 from LiYanan2004/fix/178-heading-padding-overload` |

`main` HEAD = `6b459bcdeba67f26a07390c378f7a55ae0e3d6d4`（2026-12-22T18:57:14+08:00），与 `3.1.0` 同一 commit。

> 作者在 fatbobman 客座文章里说「时间追溯到 2022 年 7 月，刚高考完的我在家里闲的无聊」——那是**动手起点**；GitHub 仓库创建于 2022-08-10，首个 tag `0.0.1` 在 2022-08-11。

## Platforms

`Package.swift` `platforms` 数组（2026-12-23 核对）：

- macOS 13.0+
- iOS 16.0+
- tvOS 16.0+
- watchOS 9.0+
- visionOS 1.0+

README 同样列出这 5 个平台。⚠️ 比 MarkdownUI（iOS 15+）平台要求更高，比 Textual（iOS 18+）低。

## Highlighted Features（README 原文 6 条）

- Full CommonMark compliance
- Built-in SVG image support
- LaTeX math rendering
- Continuous text selection on iOS and macOS
- Extensible rendering with block directives
- Customizable block styling

README 首段：*Render Markdown in SwiftUI with native views, configurable styling, and extensible renderers. Powered by swift-markdown, fully compliant with the CommonMark standard.*

> ⚠️ **Streaming 不在 README 的 Highlighted Features 里**，它是 Usage 章节单独展开的一节。

## Dependencies（`Package.swift`，2026-12-23 核对）

```swift
// swift-tools-version: 6.2
dependencies: [
    .package(url: "https://github.com/swiftlang/swift-markdown.git", from: "0.8.0"),
    .package(url: "https://github.com/raspu/Highlightr.git", from: "2.3.0"),
    .package(url: "https://github.com/mgriebling/SwiftMath.git", from: "1.7.3"),
    .package(url: "https://github.com/LiYanan2004/RichText.git", from: "1.0.0"),
],
```

| 依赖 | 用途（README Dependencies 段） | 条件编译 |
|---|---|---|
| **swift-markdown**（Apple） | Markdown parsing and tree traversal | 无条件 |
| **Highlightr** | Syntax highlighting | `.when(platforms: [.iOS, .macOS])` |
| **SwiftMath** | LaTeX math rendering | `.when(platforms: [.iOS, .macOS], traits: ["LaTeX"])` |
| **RichText**（作者自己） | Text-based Markdown rendering | `.when(platforms: [.iOS, .macOS])` |

**Package traits**（Swift 6.2 新特性）：

```swift
traits: [
    "LaTeX",
    .default(enabledTraits: ["LaTeX"]),
],
```

并带 `swiftSettings: [.define("ENABLE_MATH_RENDERING", .when(platforms: [.iOS, .macOS], traits: ["LaTeX"]))]`。

→ **tvOS / watchOS / visionOS 上没有 Highlightr / SwiftMath / RichText**；数学渲染只在 iOS + macOS 且 `LaTeX` trait 开启时可用（默认开启）。

## Public API

### 5 个核心 View / Reader

```swift
public struct MarkdownView: View                    // 静态 markdown（或 MarkdownParseResult）
public struct MarkdownText: View                    // 行内 / 文本化 markdown（依赖 RichText）
public struct MarkdownReader<Content: View>: View   // 共享解析结果
public struct StreamingMarkdownReader<Content: View>: View  // 流式
public struct MarkdownTableOfContentReader<Content: View>: View  // TOC（原 MarkdownTableOfContent）
```

### Configuration / Style / Math（源码 grep 确认，2026-12-23）

```swift
public enum MarkdownComponent: Hashable, Sendable, CaseIterable          // Configuration/MarkdownComponent.swift
public enum MarkdownTintableComponent: Hashable, Sendable               // Configuration/MarkdownTintableComponent.swift
public struct MarkdownDocumentParsingOptions: OptionSet, Sendable, Hashable  // Parser/
public struct MarkdownMathContext: Sendable, Hashable                   // Math/MarkdownMathContext.swift
public struct CodeHighlighterTheme: Hashable, Sendable                  // Styles/Code Blocks/
public protocol MarkdownTableStyle                                      // Styles/Tables/Protocol/
public struct GithubMarkdownTableStyle: MarkdownTableStyle
public struct DefaultMarkdownTableStyle: MarkdownTableStyle
public struct GridMarkdownTableStyle: MarkdownTableStyle
public protocol MarkdownOrderedListMarkerProtocol: Hashable
public protocol MarkdownUnorderedListMarkerProtocol: Hashable
public protocol MarkdownImageRenderer: MarkdownElementRenderer           // Element Renderers/Images/
public protocol MarkdownLinkRenderer: MarkdownElementRenderer            // Element Renderers/Links/
public protocol MarkdownBlockDirectiveRenderer: MarkdownElementRenderer  // Element Renderers/BlockDirectives/
```

### Streaming API（README + 源码）

```swift
@State private var markdownSource = StreamingMarkdownSource()

StreamingMarkdownReader(markdownSource) { parseResult in
    // Use MarkdownView or MarkdownText based on your needs.
    MarkdownView(parseResult)
}
```

- `StreamingMarkdownSource` 在 `Sources/MarkdownView/Parser/Streaming/StreamingMarkdownSource.swift`，`public var text: String { get set }`、`public init(_ text: String = "")`、`public func finishStreaming()`
- README 要求：**每个 response 建一个 `StreamingMarkdownSource` 并在流生命周期内保持存活**；新 chunk 到达时更新 `markdownSource.text`，流结束时调 `finishStreaming()`
- README 列的三项能力：scheduled document processing / incremental parsing as new content arrives / background document parsing
- MarkdownView 3 release note 补充：reader 会 **coalesce rapid updates**，并用增量解析让 stable root blocks 在两次渲染之间复用

### Math

```swift
MarkdownView("Inline math: $E = mc^2$")
    .markdownMathRenderingEnabled()
```

- 签名 `nonisolated public func markdownMathRenderingEnabled(_ enabled: Bool = true) -> some View`（`Modifiers/MathRenderingModifier.swift`）
- README：inline math 与 display math 都支持；SwiftMath 渲染不了的公式会**显示为源码**
- 仅 iOS + macOS 且 `LaTeX` trait 开启时可用（默认开启）
- MarkdownView 3 识别的分隔符：`$...$`、`$$...$$`、`\(...\)`、`\[...\]` 以及受支持的 `\begin{...}` 环境；数学预处理会把 code block / inline code / link / image / block directive **保持为源码文本**，只抽取可渲染的数学

### MarkdownText 与字体

- `MarkdownText` **仅在 RichText framework 可用时可用，目前是 iOS 与 macOS**
- README NOTE：`MarkdownView` 始终尊重 `SwiftUI.Font`；`MarkdownText` **只在 OS 26 及以后尊重 `SwiftUI.Font`**，更早的系统因 API 限制回退到 platform body font。需要支持老系统时建议用 `CustomCTFontConvertible` 遵循类型（如 `UIFont` / `NSFont`）

### 外观定制（README）

```swift
MarkdownView("# H1 title")
    .font(.largeTitle.weight(.black), for: .h1)

MarkdownView("> Quote and `inline code`")
    .tint(.pink, for: .inlineCodeBlock)

MarkdownView(markdownText)
    .markdownTableStyle(.github)
    .markdownBlockQuoteStyle(.github)
    .markdownCodeBlockStyle(.default(lightTheme: "xcode", darkTheme: "dark"))

MarkdownView(markdownText)
    .markdownListIndent(18)
    .markdownUnorderedListMarker(.bullet)
```

另有 `markdownLinksUnderlined(_:)`（MarkdownView 3 新增）控制链接下划线。

### 扩展渲染（README）

```swift
struct CustomImageRenderer: MarkdownImageRenderer {
    func makeBody(configuration: Configuration) -> some View { ... }
}

MarkdownView(markdownText)
    .markdownElementRenderer(.image(CustomImageRenderer(), urlScheme: "my-image"))
    .markdownElementRenderer(.link(CustomLinkRenderer(), urlScheme: "app"))
    .markdownElementRenderer(.blockDirective(CustomBlockDirectiveRenderer(), name: "note"))
```

签名 `nonisolated public func markdownElementRenderer(_ registration: MarkdownElementRendererRegistration) -> some View`。README：**同一 block directive name 或 URL scheme 再次注册会替换同一 view hierarchy 内的前一次注册**。

### 共享解析结果 / TOC

```swift
MarkdownReader(markdownText) { parseResult in
    MarkdownView(parseResult)

    MarkdownTableOfContentReader(parseResult) { headings in
        ForEach(headings.indices, id: \.self) { index in
            Text(headings[index].plainText)
        }
    }
}
```

## MarkdownView 3 破坏性变更（`Documentation.docc/Articles/MarkdownView-3-Release-Note.md`）

从 MarkdownView 2 升级前必读：

- `MarkdownViewStyle` 与 `markdownViewStyle(_:)` **已移除**；需要组合就用 SwiftUI 的 `ViewModifier`
- `MarkdownContent` 从公开渲染 API **已移除**；直接把 markdown 字符串传给 `MarkdownView` / `MarkdownText`，多视图共享解析结果用 `MarkdownReader`
- `MarkdownView(_ url: URL)` 与 `MarkdownReader(_ url: URL, contents:)` **已移除**；先自己加载 URL 内容再传字符串
- `MarkdownReader` 现在把 `MarkdownParseResult` 传给 content builder
- `MarkdownView` 现在接受 `MarkdownParseResult`；把 `MarkdownView(markdownContent)` 换成 `MarkdownView(parseResult)`
- `MarkdownTableOfContent` **改名** `MarkdownTableOfContentReader`（保留 deprecated typealias 兼容旧调用）
- `MarkdownTableOfContentReader` 现在传 `[Markdown.Heading]`；需要稳定 id 就遍历 `headings.indices` 或自备 id
- `MarkdownTableStyleConfiguration.Table.fallback` 现在只提供 deprecated 空兼容视图；自定义 table style 要基于 `configuration.table` / `configuration.table.header` / `configuration.table.rows`，并移除 `fallback.showsRowSeparators(_:)` / `verticalSpacing(_:)` / `horizontalSpacing(_:)`
- `MarkdownFontGroup` 改用 `CustomCTFontConvertible` 值
- **数学渲染从 LaTeXSwiftUI 换成 SwiftMath**（`LaTeX` trait 仍控制 iOS / macOS 上的数学渲染支持）
- 最低平台改为 macOS 13 / iOS 16 / tvOS 16 / watchOS 9 / visionOS 1

## Architecture

### Source Layout（2026-12-23 稀疏克隆实测，非推测）

```
Sources/MarkdownView/
├── MarkdownView.swift                 — 静态 view
├── MarkdownText.swift                 — 文本化 view
├── MarkdownReader.swift               — 共享解析结果
├── StreamingMarkdownReader.swift      — 流式 view
├── MarkdownTableOfContentReader.swift — TOC
├── Configuration/                     — MarkdownComponent / MarkdownTintableComponent
├── Documentation.docc/                — 文档 + MarkdownView-3-Release-Note.md
├── Element Renderers/
│   ├── BlockDirectives/
│   ├── Images/
│   └── Links/
├── Extensions & Helpers/
│   ├── Markdown/  Support/  Swift/
│   └── SwiftUI/Layouts/
├── Math/                              — MarkdownMathContext + Preprocessing/
├── Modifiers/                         — Heading/  Table/  MathRenderingModifier  MarkdownElementRendererModifier
├── Parser/                            — MarkdownDocumentParsingOptions + Streaming/
├── Rendering/
│   ├── MarkdownText/{Rendering,Semantics,Views}/
│   ├── MarkdownView/MarkdownNodes/
│   └── Shared/{Block Directives,Block Quotes,Code Blocks,HTML,Images,Math,Tables,Text Animation}/
└── Styles/{Block Quotes,Code Blocks,Fonts,Headings,Lists,Tables}/
```

规模：`Sources/` 下 **170 个 `.swift` 文件、11,299 行**（2026-12-22 commit `6b459bc`，`find Sources -name '*.swift' -exec cat {} + | wc -l`）。

### Pipeline

```
Markdown String
    ↓ MarkdownParser (uses swift-markdown CommonMark)
Node Tree  →  MarkdownParseResult（可被多个 view 共享）
    ↓ Style Protocols / Element Renderers（自定义）
SwiftUI View Tree (Native views, not AttributedString)
```

`MarkdownText` 走另一条路：把内容交给 RichText 的 platform text view 渲染，从而拿到连续文本选择。

## Usage

### Static Markdown

```swift
let string = """
# MarkdownView

This is [MarkdownView](https://github.com/liyanan2004/MarkdownView).

MarkdownView renders Markdown with SwiftUI views.
"""

MarkdownView(string)
```

### SPM 接入（README 推荐写法）

```swift
.package(url: "https://github.com/LiYanan2004/MarkdownView.git", branch: "main")
```

⚠️ README 给的是 **`branch: "main"`**，不是版本号。

## RichText（作者的另一独立 lib，本页 sources 之一）

### 仓库元数据（GitHub API，2026-12-23 读取）

| 字段 | 值 |
|---|---|
| description | `A supplementary TextView for SwiftUI that provides better text selection experience, as well as enabling native view embedding using declarative syntax` |
| license | MIT |
| stars / forks | 229 / 16（2026-12-23） |
| open issues | 6（2026-12-23） |
| topics | `swiftui`、`textview` |
| created_at | 2025-10-04T08:08:40Z |
| pushed_at | 2026-06-29T09:15:15Z |
| tags | `0.1.0`、`1.0.0`（`1.0.0` = HEAD，2026-06-29 `Update docs`） |

### Requirements / Package

- README：Xcode 26.0+ / iOS 16.0+ / macOS 13.0+
- `Package.swift`：`swift-tools-version: 6.0`（**不是 6.2**），platforms 只有 `.macOS(.v13)` + `.iOS(.v16)`，**零外部依赖**，两个 target：`RichText` 与内部的 `Introspection`
- 规模：`Sources/` 下 **41 个 `.swift` 文件、3,341 行**
- 源码目录：`Introspection/SwiftUI/Text/Helpers`、`RichText/{Attributes & Attachments/Attributes, Documentation.docc, Helpers, Text Content & Fragments/Fragment Containers, Text View/{Layout Engine, Support, SwiftUI}}`

### 文本选择（`Documentation.docc/Articles/better-text-selection-experience.md`）

- SwiftUI `.textSelection(.enabled)`：macOS 上支持 full + partial 选择与完整 context menu；**iOS 上只有 full text selection + Copy**
- `RichText.TextView` 保留 macOS 体验并在 iOS 上改进：可选中**部分范围**，并在 edit menu 里触发更多动作（Translate、Lookup、Search）
- 便捷初始化器（不支持 view embedding）：`init(_:tableName:bundle:comment:)`、`init(verbatim:)`、`init(_:)-(String)`、`init(_:)-(AttributedString)`、`init(_:)-(LocalizedStringResource)`；要嵌视图必须用 `init(content:)`

### 内联视图与状态保留（README）

- `TextView { "Hello, "; packageName; "!" }` —— result builder 同时接受 plain string 与 `AttributedString`
- RichText 会尝试抽取 `SwiftUI.Text` 的内容并转成 `AttributedString`，失败则退回 plain string
- 其他 SwiftUI view 会被当作**单个 text element** 加入，意味着文本选择要么整块选中要么整块不选
- `Space()` 是独立的 fragment 类型（`public struct Space: InterFragment`）
- **Dynamic Views**：嵌入视图含自身状态时必须用 `.id(_:)` 显式绑定身份，否则 `textContent` 重算时状态被重置；README 明确「Currently, `.id(_:)` inside `View.Body` is not recognizable.」——必须把 `.id(_:)` 直接挂在嵌入视图上

### `InlineView`（等价文本替换的公开 API）

```swift
TextView {
    "Hello"
    InlineView("**World**") {
        GlobeGlyph()
            .id("globe-glyph")
    }
}
```

- `public struct InlineView<Content: View>: TextContentProviding`
- 属性：`replacement: AttributedString?`、`id: AnyHashable?`、`sizing: HostedAttachmentSizing`（默认 `.intrinsic`）、`content: Content`
- 两个初始化器：`init(id:replacement:sizing:content:)` 与 `init(replacement:sizing:content:)`；另有把 `String` 当 Markdown 解析成 `AttributedString` 的便捷 init
- `textContent` → `TextContent(.view(InlineHostingAttachment(content, id:replacement:sizing:)))`

### View ID 提取（内部 `Introspection` target）

`Sources/Introspection/SwiftUI/ViewIdentity.swift`：`package enum ViewIdentity` 的 `static package func explicit<Content: View>(_ root: Content) -> AnyHashable?` 先试 `descend(mirror: Mirror(reflecting: root))`，内部 `descend` 依次判 `type != Never.self`、`String(reflecting:).starts(with: "SwiftUI.TupleView") → nil`、`SwiftUI.IDView` + `mirror.descendant("id")`，再遍历 `mirror.children` 递归 `explicit(view)`。文件注释里直接贴了 SwiftUI `id(_:)` 的 `@_originallyDefinedIn(module: "SwiftUI", iOS 18.0)` 声明作为依据。

### 字体 fallback

`Sources/RichText/Text View/Support/PlatformFontViewModifier.swift` 提供 `public nonisolated func font(_ font: PlatformFont?) -> some View`；README Troubleshooting 明确 `SwiftUI.Font.Resolved` 只在 OS 26+ 可用，老系统请直接传 `PlatformFont`（`TextView("TextView").font(PlatformFont.systemFont(ofSize: 28))`）。

## Adoption & Use Cases

fatbobman 在 2025-12-03 客座文章的编者按里写：MarkdownView「凭借其出色的自定义能力，被 X/Grok 和 Hugging Face Chat 等重量级产品所采用」。该文正文未展开采用细节（详见 [[references/fatbobman-swiftui-rich-text-layout]]）。

适用:
- iOS 16+ / macOS 13+ SwiftUI app 渲染 markdown 文档
- 需要 streaming（聊天 / 实时 AI 输出）
- 需要 SVG / LaTeX 支持（iOS + macOS）
- 需要 iOS 连续文本选择（走 `MarkdownText` + RichText）

不适用:
- 仅 macOS 12 或 iOS 15（平台不支持）
- 需要 edit 功能（→ RichText）
- tvOS / watchOS / visionOS 上需要代码高亮、数学或连续文本选择（这些依赖被条件编译排除）

## 源未覆盖（勿当结论用）

以下断言在本页 3 个 source（MarkdownView repo / RichText repo / Swift Package Index）+ 2026-12-23 稀疏克隆的源码中**找不到依据**：

- 「首次发布 2022-07」——仓库创建 2022-08-10，首个 tag `0.0.1` 2022-08-11；2022-07 是作者自述的动手起点。
- 「Repo: 11,124 Swift LOC」——2026-12-22 commit 实测 `Sources/` 为 170 文件 / 11,299 行。
- 「LaTeX 数学公式（SwiftMath 集成）」作为「Highlighted Features」之一——README 的 6 条 features 里确实有 `LaTeX math rendering`，但 Streaming 不在其中；且 MarkdownView 3 之前用的是 LaTeXSwiftUI。
- 「✅ Streaming rendering（`StreamingMarkdownReader` for incremental parsing）」列在 Highlighted Features——README 的 Highlighted Features 6 条里没有 Streaming。
- 「Public API: `public struct StreamingMarkdownReader<Content: View>: View`」——实际签名是 `StreamingMarkdownReader(markdownSource) { parseResult in ... }`，输入是 `StreamingMarkdownSource` 而不是 markdown 字符串。
- 「Source Layout」里 `Parser/ — MarkdownDocumentParsingOptions, ParseResult` + `Internals (presumably)`——真实目录结构见上，另有 `Element Renderers/`、`Extensions & Helpers/`、`Modifiers/`、`Rendering/`、`Documentation.docc/`；`ParseResult` 的公开名是 `MarkdownParseResult`。
- 「Pipeline: Markdown String ↓ MarkdownParser ↓ Node Tree ↓ Style Protocols ↓ SwiftUI View Tree」——README 只说 powered by swift-markdown + fully CommonMark compliant；多视图共享解析结果的 `MarkdownParseResult` 这一层是 MarkdownView 3 的关键设计，原图漏掉了。
- 「License: 同 Swift Package 协议（参见 LICENSE）」——GitHub API 明确是 MIT。
- 「swift-tools-version: 6.2」用于 RichText——RichText 是 `6.0`。
- MarkdownUI 对比表（Author / Status / CommonMark / SVG / LaTeX / Streaming / Text selection / Production 8 行）——本页 source 里没有 MarkdownUI 的任何信息。
- 「RichText（not yet in vault, future）……从 MarkdownView 2.x 抽出」——RichText 仓库创建于 2025-10-04，MarkdownView 2.0.0 tag 在 2025-02-27，抽出的时间关系未在源里说明。
- 「`MarkdownView` 静态 markdown / `MarkdownText` 行内 markdown（类似 SwiftUI Text）」——README 说 `MarkdownText` 用于「text selection behavior 比 full view-based layout 更重要」的场景，不是「行内 markdown」。
- 「X/Grok + Hugging Face Chat 采用」——只出现在 fatbobman 编者按（不是本页 sources 之一）。

## Related

- [[synthesis/entities-markdownview × entities-textual]] — 同一作者 gonzalezreal 的代际演进对比（MarkdownView iOS 16+ / Textual iOS 18+））

- [[references/fatbobman-swiftui-rich-text-layout]] — LiYanan 实战深度解析
- [[entities/swift-markdown]] — Apple 解析后端
- [[entities/markdownui]] — 同类 read-only markdown 库(对比)
- [[entities/textual]] — iOS 18+ 的更前沿方案
- [[entities/previewmd]] — 另一路线：原生 macOS 外壳 + 内置 WebKit 离线渲染器
- [[synthesis/Research: SwiftUI 图文混排]] — vault 既有研究综述
- <https://github.com/LiYanan2004/RichText> — 同作者独立 lib

## Verification

2026-12-23 实际执行的核实：

- GitHub API `/repos/LiYanan2004/MarkdownView` 与 `/repos/LiYanan2004/RichText`：stars / forks / license / topics / created_at / pushed_at / default_branch
- `raw.githubusercontent.com` 拉 `Package.swift`（两个仓库）、`README.md`（两个仓库）
- `git ls-remote --tags` + `git fetch --depth 1 origin tag <t>` 取 5 个关键 tag 的 commit 日期
- `git clone --depth 1 --filter=blob:none --sparse` 两个仓库，`find Sources -name '*.swift' -exec cat {} + | wc -l` 得 11,299 / 3,341 行，`find Sources -type d` 得真实目录树
- `rg` 确认 `MarkdownComponent` / `MarkdownTintableComponent` / `MarkdownDocumentParsingOptions` / `MarkdownMathContext` / `CodeHighlighterTheme` / 3 个 table style / 2 个 list marker protocol / 3 个 element renderer protocol / `markdownMathRenderingEnabled` / `markdownElementRenderer` 的声明位置
- 读 `Sources/MarkdownView/Documentation.docc/Articles/MarkdownView-3-Release-Note.md` 与 `Sources/RichText/Documentation.docc/Articles/better-text-selection-experience.md`
- 读 `Sources/Introspection/SwiftUI/ViewIdentity.swift` 与 `Sources/RichText/Text Content & Fragments/Fragment Containers/InlineView.swift`
- 未核实：Swift Package Index 页面本身（本次只核对了 README 里的 SPI 徽章与文档链接）
