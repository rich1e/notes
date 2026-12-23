---
title: SwiftUI 富文本 layout 深度解析 — MarkdownView / MarkdownText / RichText 演进史
category: references
tags:
  - swiftui
  - text-selection
  - richtext
  - markdownview
  - fatbobman
sources:
  - https://fatbobman.com/zh/posts/a-deep-dive-into-swiftui-rich-text-layout/
  - https://github.com/LiYanan2004/MarkdownView
  - https://github.com/LiYanan2004/RichText
source_url: https://fatbobman.com/zh/posts/a-deep-dive-into-swiftui-rich-text-layout/
created: 2026-09-03T04:10:00Z
updated: 2026-12-23T10:00:35Z
summary: LiYanan (X/Grok + Hugging Face Chat 的 MarkdownView / RichText 作者) 撰文:SwiftUI 富文本混排 3 代方案演进史 — Layout 协议 + FlowLayout → MarkdownText 失败(TextRenderer vs textSelection 互斥) → 最终用 NSTextView + View overlay + Mirror View.id 状态保留。
provenance:
  extracted: 0.90
  inferred: 0.07
  ambiguous: 0.03
base_confidence: 0.86
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 抓到 fatbobman 原文全文并逐节核对；修正刊发日期、VStack id 提取结论、iOS 版本等硬错误，补上样式 API 设计 / PreferenceKey 崩溃 / MarkdownText 四条弊端 / 等价文本替换重写方法等整节遗漏，删掉 iOS 18 与 Apple Bug 等无源断言并移入源未覆盖小节"
tier: supporting
---

# SwiftUI 富文本 layout 深度解析 — MarkdownView / MarkdownText / RichText 演进史

## Source

- URL: <https://fatbobman.com/zh/posts/a-deep-dive-into-swiftui-rich-text-layout/>
- 标题：《SwiftUI 图文混排深度剖析：超越 AttributedString —— MarkdownView 与 RichText 的实现》
- 客座作者：LiYanan（fatbobman 邀请的嘉宾，MarkdownView / RichText / Aperture / SFSymbolKit 作者）
- **首次刊发 2025.12.03**；篇幅约 3816 字；标签 `SwiftUI` / `Frameworks` / `Guest Post`；语言中文（站内提供英文版入口）
- 目录 6 节：前言 / 文本 · 视图混排 / SVG、数学公式渲染 / 样式自定义 API 设计（PreferenceKey 导致的崩溃）/ 失败的尝试 – MarkdownText（TextRenderer 和 textSelection 相互排斥）/ 真正的混排 – RichText（嵌入任意视图 / Font -> Platform Font 字体转换 / View ID / 等价文本替换）
- 核实方式：2026-12-23 抓 HTML 后剥离标签得到 561 行纯文本，逐节对照

fatbobman 在编者按里写：MarkdownView「被 X/Grok 和 Hugging Face Chat 等重量级产品所采用」，RichText「填补了 SwiftUI 在精准图文混排领域的空白，显著改善了 iOS 端文本选择的交互体验」。

## 前言：起点与需求

- **时间追溯到 2022 年 7 月**，作者刚高考完，想做一个笔记应用，设想 markdown 与 PencilKit 混合
- 当时 `SwiftUI.Text` 已支持部分 markdown 标记：加粗、斜体、删除线、链接、等宽字符 / 内联代码块
- 需求清单：图片能够异步加载、表格、引用、独立的代码块、样式可自定义、**最好还能支持文本的选中方便复制粘贴**
- 在 GitHub 上找了几个方案都不满意；「好巧不巧，apple 当年刚好发了一个 package 叫 swift-markdown」，于是开始捣鼓 MarkdownView
- 关键差异：「MarkdownView 的关键差异在于让 Markdown 文本直接参与 SwiftUI 布局，而不是渲染成独立的 Web 视图。」

## 第 1 代：MarkdownView（2022-07 起）

### 文本 / 视图混排

- MarkdownView 借助 swift-markdown 解析 markdown 节点树 → 针对每一个节点递归生成对应的小 View → 整合成最终呈现的内容
- 暴力用 `VStack` 堆砌「根本就没法看」
- Layout Protocol 出现后写了一个 Flow Layout，可以一行行排列视图
- 拆块方案的两次失败：
  - **按字符拆开** —— 在西文场景下会相当糟糕
  - **用 Natural Language Framework 拆成一个个词** —— 能解决问题但性能相当糟糕
- 最终方案（在肘子的博客里了解到 `SwiftUI.Text` 可以拼接）：**给每一个 View 打上 tag；如果相邻的视图都是文本那就合并；如果不是就沿用 FlowLayout 去排列**

### 文本选择的具体边界

- 多个连续的 `Text` 支持连续的选中 ✅
- 段落用的是 `"\n"`，因此**也能跨段落选中**（但依然需要前后都是连续的文本）✅
- 图片因为是异步加载的，因此**不支持和文本一同选中** ❌
- 遇到块内容（引用块、代码块等）也**不支持和前后的 Text 一起选中** ❌

### SVG、数学公式渲染

- **SVG**：利用 WebKit 内嵌成网页实现（兼容性最佳，但开销稍大一些）；每一个 WebView 都会通过 js 查询 svg 的大小来确保页面正确布局
- **数学公式**：采用 `colinc86/LaTeXSwiftUI` 完成渲染
- ⚠️ 额外开销来源：LaTeX 并不是 CommonMark 中的标准 markdown 内容，swift-markdown 无法直接解析数学公式并给出对应的节点，因此**在进入 swift-markdown 解析之前需要额外解析数学公式的部分**
- 该功能**需要开发者通过 View Modifier 来显式声明意图来启用**

### 样式自定义 API 设计

初始化 `MarkdownView` 只需要一个参数（`_ content: String`），这是唯一必要的参数，其他可选参数都由 View Modifier 来完成修改。设计原则三条：

1. 先尝试对已有的 API 进行扩展，确保语义自然
2. 再尝试自己创建新的 API
3. 每一个 API 都应该有明确的作用域前缀来表达目标对象

具体落地：

- 字体 / 颜色 / 色调**直接扩展原生 API**：`.font(.largeTitle.width(.expand), for: .h1)`、`.foregroundStyle(.red, for: .h1)`、`.tint(.yellow, for: .blockQuote)`——保持与 SwiftUI API 相同的命名，同时在参数签名上按 markdown 语义扩展
- 块节点（表格、列表、引用、代码块等）提供 **Style Protocol + style view modifier**：`CodeBlockStyle` + `.codeBlockStyle(_:)`、`MarkdownTableStyle` + `.markdownTableStyle` 等
- 更深度定制需要额外 View Modifiers：`.markdownTableCellOverlay(_:)`、`.markdownTableRowBackgroundStyle(_:in:)`、`.markdownListIndent(_:)`
- 几乎所有 API 都带 `markdown` 前缀明确表达作用域（参考 SwiftUI Accessibility 的 API），好处是「输入 markdown 就能从代码补全看到可用 API」
- **作者自认的已知问题**：「目前版本的 MarkdownView 中的 API 并非完全按照该标准，这是已知问题，后续的版本会按照这个规范来继续完善 API」
- 值传递方向：**通过 EnvironmentKey 向内注入值、通过 PreferenceKey 向外导出值**
- SwiftUI 限制：自定义视图里无法使用 `@Environment` 等 Property Wrappers；如果需要，可以创建一个 View 再通过 `makeBody(configuration:)` 返回（涉及 SwiftUI & AttributeGraph 内部实现，参考 OpenSwiftUI）

### PreferenceKey 导致的崩溃（作者写文章时收到的 issue）

- **PreferenceKey 不要标注 `@MainActor`**——PreferenceKey 不保证在调用 `defaultValue` 时一定在 MainActor，这时候有概率触发崩溃
- 崩溃堆栈链路：`DynamicPreferenceCombiner.value.getter` → `_checkExpectedExecutor` → `_dispatch_assert_queue_fail`
- 触发原因：作者把 `TableCellStyleCollectionPreference` 标记了 `@MainActor`，因为使用的 Value 并不是 Sendable 的，Xcode 会报 `Static property 'defaultValue' is not concurrency-safe`
- 解决办法：利用「锁」手动让 Value 变成 `@unchecked Sendable`（作者提醒「这一步一定要小心，做好之后尽量用多个 AI 辅助检查一下是不是真的线程安全了」）
- 相关 issue：`https://github.com/LiYanan2004/MarkdownView/issues/102`、`https://github.com/LiYanan2004/MarkdownView/issues/127`

## 第 2 代：MarkdownText 失败案例（MarkdownView 2）

**思路**：在 MarkdownView 2 中把**所有内容都作为 `Text` 渲染**。

理论可行性：AttributedString 合理设置之后理论上可以支持表格、引用块；代码块也可以变成 `NSAttributedString`；图片这类异步加载内容可以先用占位符代替、后续再更新 Text Storage 来实现显示。

**随之而来的 4 条弊端**：

1. 无法自定义各种组件的 UI
2. 代码块不支持直接复制所有代码了
3. Block Directive 无法在 MarkdownText 中渲染
4. 要想嵌入自定义 UI 只能用 Canvas 尝试（Canvas 的 `GraphicsContext` 可以 resolve Text / Image / View，也许能找到把它们串在一起的方案）

### TextRenderer 和 textSelection 相互排斥

`TextRenderer` 看起来能满足需求：本质上 Text 还是 Text，能够自由组合；可以自定义文本渲染方式（自定义样式）。但是：

> 「一旦开启了 `.textSelection(.enabled)`，所有的 TextRenderer 都失效了」

作者回看 TextRenderer 文档（原文引用）：

> TextRenderer — *A value that can replace the default text view rendering behavior.*
> `SwiftUICore.View.textRenderer(_:)` — *Returns a new view such that any text views within it will use renderer to draw themselves.*

文档「完全没有提及和 textSelection 之间会存在冲突，所以这里我把它算作一个坑」。MarkdownText 以失败告终。

## 第 3 代：RichText

### 嵌入任意视图

- 前提：SwiftUI 目前仍然不支持附件嵌入，但 `NSTextView` / `UITextView` 可以，且这两者都直接支持文本选择
- 嵌入视图的本质两件事：**大小**（让 Text Layout Engine 知道这个视图的大小）、**位置**（排版完之后得到这个视图在整个 Text View 中的位置）；「至于是不是真的要把视图显示在这个 Text View 里其实并没有那么重要」
- 采用方案：**Platform Text View + View overlay**
  - Platform Text View（aka `NSTextView` / `UITextView`）：整体布局 + 显示文本
  - View overlay：拿到 Text Layout 后对应的位置信息后显示在对应的位置上
  - overlay 的坐标系和 Platform Text View 刚好保持一致，因此可以完美贴合
- 副产物：顺便支持了**跨元素的选中**，解决 MarkdownView 目前体验上最大的痛点
- 另一个发现：SwiftUI 的 `.textSelection(.enabled)` **在 iOS 上只能全部选中，只有在 macOS 上才支持区域选中**；有了 RichText，开发者只需将 `Text` 改为 `TextView` 就可以在 iOS / macOS 上都完美支持文本选择

### Font -> Platform Font 字体转换

底层文本视图用 `NSTextView` / `UITextView`，它们并不能正确识别 `SwiftUI.Font`。**从 OS 26 开始**有一套新 API 可以安全地把 `SwiftUI.Font` 转换到 `CTFont`：

```swift
@Environment(\.fontResolutionContext) var fontResolutionContext
@Environment(\.font) var font
let platformFont = (font ?? .body).resolve(in: fontResolutionContext).ctFont as PlatformFont // NSFont or UIFont
```

因为这套 API 需要 OS 26+，作者另外加了一套以 `NSFont` / `UIFont` 为参数的 API 支持老版本：

```swift
extension SwiftUI.View {
    /// Sets the default font for the text in this view.
    ///
    /// `SwiftUI.Font.Resolved` is only available on OS 26 and later. Starting with OS 26, `SwiftUI.Font` can be automatically resolved into `PlatformText`.
    ///
    /// However, if you are also targeting older system versions and want to offer a consistent experience, use this view modifier to explicitly specify a platform font.
    ///
    /// ```swift
    /// TextView("TextView")
    ///     .font(UIFont.systemFont(ofSize: 28)) // This would work consistently across OS versions
    /// ```
    @inlinable
    public nonisolated func font(_ font: PlatformFont?) -> some View {
        modifier(_PlatformFontModifier(font: font))
    }
}
```

API 设计思路：对 SwiftUI 内置的 `font` view modifier 做扩展，在代码补全中会被一同展示，帮助开发者发现这个 modifier。

作者的可用性观察：`Font.Context` 目前貌似只有在 `Font.resolve` 时会用到，需要 iOS 15+ / macOS 12+；但 `Font.Resolved` 却需要 OS 26+。「直觉上，这两个应该是一起做的才对……但是看了看 Xcode 16 里的 swiftinterface 又没有找到 `Font.Resolved` 的定义」。

### View ID（嵌入视图的状态保留）

- 问题：每次内容变化都会重新创建所有视图，因此视图会恢复到初始状态，本质上是一次全新的视图生命周期
- 每个传入的视图最终会被转换为 `InlineTextAttachment`，里面存了：**对应的 View** + **视图的大小、位置信息**；每次内容变化时所有 attachments 都会重新创建，这就是丢状态的原因
- 解决方向：把视图和一个 id 关联起来
- 走过的弯路：`ForEach` Subview API（老版本系统可用 `_VariadicView_MultiViewRoot` API）——但这些 API 都是在 body 求值的时候才能拿到对应的 id，即使知道 ID 已存在，通过 if-else 控制也会增加视图的整体复杂度
- 最直接的方式：能否直接通过 View 本身拿到 id。OpenSwiftUI 里有 `SwiftUI.View.id(_:)` 的具体实现：

```swift
extension View {
    @available(OpenSwiftUI_v1_0, *)
    @inlinable
    nonisolated public func id<ID>(_ id: ID) -> some View where ID: Hashable {
        return IDView(self, id: id)
    }
}

@available(OpenSwiftUI_v1_0, *)
@usableFromInline
@frozen
package struct IDView<Content, ID>: View where Content: View, ID: Hashable {
    @usableFromInline
    var content: Content

    @usableFromInline
    var id: ID

    /* ... */
}
```

`IDView` 里就有 `id` 属性，正是通过 view modifier 设置的 id；接下来就可以通过 Mirror 逐级寻找 `IDView` 节点然后找到 id：

```swift
private static func descend(
    mirror: Mirror
) -> AnyHashable? {
    let type = mirror.subjectType
    guard type != Never.self else { return nil }

    // Get the module name and the view type hierarchy.
    let typeName = String(reflecting: type)

    if typeName.starts(with: "SwiftUI.TupleView") {
        return nil
    }

    if typeName.starts(with: "SwiftUI.IDView"),
       let id = mirror.descendant("id") as? AnyHashable {
        return id
    }

    for child in mirror.children {
        guard let view = child.value as? (any SwiftUI.View) else { continue }
        if let found = explicit(view) {
            return found
        }
    }

    return nil
}
```

原文给出的三个 id 提取示例（**注意结论比「只有顶层 View 的 id 才能提取」更细**）：

```swift
/* id: hw */
VStack {
    Text("Hello World")
	      .id("hw")
}

/* id: nil, VStack wraps a TupleView. */
VStack {
    Text("Hello")
	      .id("hello")
	  Text("World")
	      .id("world")
}

/* id: hw */
Text("Hello World")
    .id("hw")
```

即：**VStack 里只包一个带 `.id()` 的子视图时 id 可以提取**；`VStack` 里有两个及以上子视图时会被包成 `TupleView`，`descend` 直接返回 `nil`。用这个 ID 就可以在新、旧的 attachment 列表中找到匹配的 View，直接继承之前的状态，从而避免意外刷新。

### 等价文本替换（复制行为）

View 已经可以被选中，但**一旦复制内容，View 对应的部分会直接消失**。因此需要在拷贝时做替换：

- 嵌入视图时使用 `InlineView` 将其和一个对应的文本关联起来
- 通过重写以下方法实现：
  - `attributedSubstring(forProposedRange:actualRange:)` —— `NSTextView`
  - `attributedText(in:)` —— `UITextView`
  - `copy(_:)` —— `UITextView`

## 结尾与后续方向

> 「最近，我也在准备 MarkdownView 3.0 的版本，将 RichText 和 MarkdownView 做一个整合，以提供更好的文本选择体验。」

About Author 段：LiYanan 是 MarkdownView、RichText、Aperture、SFSymbolKit 等多个开源库的作者，热衷探索新技术，专注提升 SwiftUI 开发体验、降低开发门槛，坚持「Dirty your hands is the best way to explore」；目前为大四在校学生，正在寻找工作机会。

站内相关推荐（同一 blog 的其他文章）：《用 TextRenderer 构建绚丽动感的文字效果》《AttributedString —— 不仅仅让文字更漂亮》《在 SwiftUI 中用 Text 实现图文混排》《在 SwiftUI 中实现视图居中的若干种方法》。

## 与 vault 既有研究的关系

| 维度 | vault 研究 [[synthesis/Research: SwiftUI 图文混排]] | LiYanan 的 RichText |
|---|---|---|
| **目标场景** | 图文混排(general) | Markdown 渲染 + 选中文本选择 |
| **底层** | UIViewRepresentable + UITextView (推荐) | NSTextView / UITextView + View overlay |
| **iOS 版本** | iOS 13+ | RichText 自身要求 iOS 16+ / macOS 13+（Font 自动转换需 OS 26+） |
| **Image 渲染** | NSTextAttachment | InlineTextAttachment + SwiftUI.View |
| **文本选择** | UIKit 默认 | 支持跨元素 + 区域选择 |
| **作者** | 业界共识 | LiYanan (X/Grok + Hugging Face Chat) |

**互相补充**：vault 既有研究提供「业界共识 + 多种方案」，本文提供「实战落地 + 4 个具体技术坑 + TextRenderer 失败案例」。

## Key Takeaways

- **Layout 协议 + 相邻 Text 合并** 是 SwiftUI 富文本可行的第一代方案
- **TextRenderer 与 `.textSelection(.enabled)` 互斥** — Apple 文档未提及（原文未给出版本号）
- **Platform Text View + SwiftUI overlay** 是真正能任意 View 混排的方案，需 Mirror 提取 View.id；`TupleView` 会让 id 提取失败
- **Font 转换 API 是 OS 26 才完善**（`Font.Resolved`），旧版本需自定义 `font(_ font: PlatformFont?)` modifier
- **PreferenceKey 不要标 `@MainActor`** —— 会让 `DynamicPreferenceCombiner` 在非 MainActor 取 `defaultValue` 时断言崩溃
- 业界 consensus + LiYanan 实战 = 两层互补的 SwiftUI 富文本知识

## 源未覆盖（勿当结论用）

以下断言在 2026-12-23 抓取的 fatbobman 原文全文中**找不到依据**：

- 「Published: 2025（原文未明示具体日期，但视频 demo 为 2025-11-29）」——原文明确标注 **首次刊发 2025.12.03**，全文没有视频 demo。
- 「iOS 18 的 TextRenderer vs textSelection 互斥」/「iOS 18 TextRenderer vs textSelection 矛盾 — 文档级验证的 Apple Bug」——原文只说「一旦开启 `.textSelection(.enabled)`，所有 TextRenderer 都失效」，**没有给 iOS 版本号**，也**没有称之为 Apple Bug**，只说「我把它算作一个坑」。
- 「只有顶层 View 的 id 才能提取」——原文示例显示 `VStack { Text(...).id("hw") }`（单个子视图）能提取出 `id: hw`；只有多子视图被包成 `TupleView` 时才返回 `nil`。
- 「第 1 代 MarkdownView（2022-07 起）被 X/Grok + Hugging Face Chat 采用」——采用方这句话出自 fatbobman 的**编者按**，不是 LiYanan 的正文；且原文没有把采用方与「第 1 代」绑定。
- 「Defuddle 提取 453 行 markdown」——本次剥离标签得到 561 行纯文本；行数取决于提取工具，不构成事实。
- 「代码示例可执行」——原文的 `descend(mirror:)` 片段里递归调用的是 `explicit(view)` 而非 `descend(mirror:)`，本身就不是可直接编译的完整代码。

## Related

- [[entities/markdownview]] — LiYanan 自己的 SwiftUI markdown 渲染(本仓库的 description 是 1.0 早期,现在 production 验证)
- [[entities/swift-markdown]] — 解析后端 (LiYanan 的 MarkdownView 1.0 核心依赖)
- [[synthesis/Research: SwiftUI 图文混排]] — vault 既有研究综述
- [[concepts/swiftui-rich-text-rendering-comparison]] — 全方案矩阵
- [[skills/uiviewrepresentable-uitextview-rich-text]] — UIViewRepresentable 模板
- [[references/uikit-nstextattachment-vs-appkit]] — UIKit vs AppKit API 差异
- [[misc/web-fatbobman-com-mixing-text-and-graphics-with-text-in-swiftui]] — Fatbobman 早期文章 (4 种方案)
