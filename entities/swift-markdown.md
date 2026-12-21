---
title: Swift Markdown
category: entities
tags:
  - apple
  - swift
  - markdown
  - cmark
  - entity
sources:
  - https://github.com/swiftlang/swift-markdown
  - https://swiftlang.github.io/swift-markdown/documentation/markdown/
source_url: https://github.com/swiftlang/swift-markdown
created: 2026-09-03T04:30:00Z
updated: 2026-12-21T09:29:26Z
summary: Apple/Swift.org 官方开源 Markdown 解析库:Swift package,基于 GitHub cmark-gfm,提供不可变/persistent copy-on-write markup tree + visitor pattern。被 MarkdownView / RichText / DocC 等项目采用。最新 release 0.9.0(2026-09-21)。
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.92
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[references/fatbobman-swiftui-rich-text-layout]]"
    type: related_to
  - target: "[[synthesis/Research: SwiftUI 图文混排]]"
    type: related_to
---

# Swift Markdown

## Source

- GitHub: <https://github.com/swiftlang/swift-markdown>
- 文档: <https://swiftlang.github.io/swift-markdown/documentation/markdown/>
- Owner: Apple Inc. + Swift project authors
- License: Apache 2.0
- License Years: 2021-2023
- swift-tools-version: 6.2
- 最新 release: **0.9.0**(2026-09-21)——修 table 格式化越界崩溃、aside tag 含 en-dash 时的崩溃,并把依赖更新到 Swift 6.4
- swiftLanguageModes: `[.v5]`(manifest 显式锁 v5 语言模式)
- 总 Swift 代码: ~9000 行 (70 swift 文件)

## What It Is

Swift `Markdown` 是 **Apple 官方**的 Swift package,用于**解析、构建、编辑、分析** Markdown 文档。

- 解析器由 **GitHub-flavored Markdown's [cmark-gfm](https://github.com/github/cmark-gfm)** 驱动(因此严格遵循 spec)
- 提供 **immutable/persistent、thread-safe、copy-on-write** value type markup tree
- 设计哲学类似 [SwiftSyntax](https://github.com/swiftlang/swift-syntax)

## Core API

### Public Types (摘录)

```swift
// Base protocol
public protocol Markup {
    func accept<V: MarkupVisitor>(_ visitor: inout V) -> V.Result
    var _data: _MarkupData { get set }   // 实现细节,勿直接用
}
// children / childCount / child(at:) / range / root / parent / indexInParent
// 都是 protocol extension 提供的,不是 protocol requirement

// Document
public struct Document: Markup, BasicBlockContainer {
    public init(parsing string: String, source: URL? = nil, options: ParseOptions = [])
    public init(parsing file: URL, options: ParseOptions = []) throws
    public init(_ children: some Sequence<BlockMarkup>, inheritSourceRange: Bool = false)
}

// Collections
public struct MarkupChildren: Sequence { ... }
public typealias ChildIndexPath = [Int]
public struct TypedChildIndexPath: RandomAccessCollection, ExpressibleByArrayLiteral, Sendable { ... }
public struct ReversedMarkupChildren: Sequence { ... }

// Visitor
public protocol MarkupVisitor<Result> { associatedtype Result; ... }

// Directives
public struct DirectiveArgument: Equatable, Sendable
public struct BlockDirective: BlockContainer { ... }   // struct,不是 protocol
```

### ParseOptions(OptionSet,没有 `.default`)

```swift
public struct ParseOptions: OptionSet, Sendable {
    public static let parseBlockDirectives    // 1 << 0  启用 block directive 语法
    public static let parseSymbolLinks        // 1 << 1  双反引号 inline code 解析 symbol link
    public static let disableSmartOpts        // 1 << 2  关掉直引号→弯引号、---→em dash、--→en dash
    public static let parseMinimalDoxygen     // 1 << 3  需同时开 parseBlockDirectives
    public static let disableSourcePosOpts    // 1 << 4  不写 data-sourcepos 属性
}
```

默认值是**空集 `[]`**——block directive 必须显式 `options: .parseBlockDirectives` 才走 `BlockDirectiveParser`,否则走 `MarkupParser.parseString`。

### Basic Usage

```swift
import Markdown

let source = "This is a markup *document*."
let document = Document(parsing: source)
print(document.debugDescription())
// Document
// └─ Paragraph
//    ├─ Text "This is a markup "
//    ├─ Emphasis
//    │  └─ Text "document"
//    └─ Text "."
```

## Architecture

### 目录结构

```
Sources/Markdown/
├── Base/                       — 核心 protocol + Document
├── Block Nodes/                — Heading, Paragraph, List, CodeBlock
├── Inline Nodes/               — Text, Emphasis, Strong, Link, Code
├── Interpretive Nodes/          — Aside, AsideAutoTitle 等
├── Parser/                     — cmark-gfm 集成
├── Visitor/                    — MarkupVisitor protocol
├── Walker/                     — MarkupWalker + Walkers/{HTMLFormatter, MarkupFormatter, MarkupTreeDumper}
├── Rewriter/                   — MarkupRewriter(改写树)
├── Structural Restrictions/     — protocol 约束(协议层 DSL)
├── Infrastructure/             — SourceLocation, Replacement
└── Utility/                    — AtomicCounter, Character/Collection/String extensions
```

### 关键设计决策

1. **Copy-on-write value types**: `_MarkupData` 私有 struct 提供持久化数据,public `Markup` protocol 暴露接口。
2. **Protocol-Oriented Programming**: Structural Restrictions 大量使用 protocol 表达节点类型约束(`BasicBlockContainer`、`InlineContainer` 等),非 class hierarchy。
3. **Visitor Pattern**: 替代 tree walking,适合序列化、修改、重写场景。
4. **cmark-gfm 集成**: 解析器委托给 C 库(SwiftPM 包装),保持 spec 一致性。

`Walker/` 是 Visitor 的现成实现集合:`MarkupFormatter`(48KB,`format(options:)` 的实现)、`HTMLFormatter`、`MarkupTreeDumper`(`debugDescription()` 的实现)。自己写 visitor 之前先看这三个。

### 依赖

```swift
.package(url: "https://github.com/swiftlang/swift-cmark.git", branch: "gfm")
.package(url: "https://github.com/apple/swift-docc-plugin", from: "1.1.0")   // swift(>=5.6)
```

设 `SWIFTCI_USE_LOCAL_DEPS` 环境变量时改用本地 `../cmark`(Swift.org CI 用)。

## Adoption

- **MarkdownView** (LiYanan): 用 swift-markdown 解析 markdown,FlowLayout 拼装 — 见 [[references/fatbobman-swiftui-rich-text-layout]]
- **RichText** (LiYanan): 与 MarkdownView 同生态
- **DocC** (Apple 官方): 文档生成使用 swift-markdown 解析
- **X / Grok** (xAI): MarkdownView 被采用
- **Hugging Face Chat**: MarkdownView 被采用

## 与 vault 既有研究的关系

- [[synthesis/Research: SwiftUI 图文混排]] — 讨论 SwiftUI 富文本时引用 swift-markdown 是 MarkdownView 的解析后端
- [[references/fatbobman-swiftui-rich-text-layout]] — 详细描述 LiYanan 的 MarkdownView 1.0 如何使用 swift-markdown
- [[concepts/swiftui-rich-text-rendering-comparison]] — 与 MarkdownUI / Down 等 markdown 库对比时,Apple `AttributedString(markdown:)` 是最弱选项

## Use Cases for This Wiki

- 📌 **GitHub URL ingest 源** — Apple 官方库的权威参考资料
- 📌 **dayfold 应用** — dayfold 笔记 app 可选 swift-markdown 作为日记格式支持
- 📌 **所有 SwiftUI markdown 渲染方案的解析后端** — `AttributedString(markdown:)` (iOS 15+)、`Down`、`MarkdownUI`、`MarkdownView` 都依赖类似 parser

## Related

- [[concepts/asciidoc-markup]]
- [[references/fatbobman-swiftui-rich-text-layout]] — MarkdownView 实战
- [[synthesis/Research: SwiftUI 图文混排]] — vault 既有研究
- [[concepts/swiftui-rich-text-rendering-comparison]] — 全 markdown 渲染方案对比
- [[references/apple-developer-nstextattachment-docs]] — Apple 另一个核心文本 API
- https://swiftlang.github.io/swift-markdown/documentation/markdown/ — 官方文档

## Verification

- 2026-12-21 复核:codeload tarball HEAD → `Sources/` 70 个 `.swift` / 9006 LOC(全仓 137 个 `.swift` / 17614 LOC,含 Tests)
- `Document` / `Markup` / `MarkupChildren` / `ChildIndexPath` / `ParseOptions` / `BlockDirective` 逐文件核对 public 声明
- `Package.swift` 确认 swift-tools-version 6.2 + `swiftLanguageModes: [.v5]` + swift-cmark(gfm branch)
- Release 0.9.0(2026-09-21)来自 GitHub Releases API
- Repository: github.com/swiftlang/swift-markdown (Apple/Swift.org)
- License: Apache 2.0
