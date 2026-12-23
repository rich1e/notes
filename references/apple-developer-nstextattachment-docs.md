---
title: Apple Developer Documentation — NSTextAttachment / NSTextAttachmentLayout / NSTextAttachmentViewProvider
category: references
tags:
  - apple
  - swift
  - ios
  - uikit
  - nstextattachment
sources:
  - https://developer.apple.com/documentation/uikit/nstextattachment
  - https://developer.apple.com/documentation/uikit/nstextattachmentlayout
  - https://developer.apple.com/documentation/uikit/nstextattachmentviewprovider
source_url: https://developer.apple.com/documentation/uikit/nstextattachment
created: 2026-09-03T03:30:00Z
updated: 2026-12-23T10:00:35Z
summary: Apple 官方文档:NSTextAttachment 类 + iOS 15+ NSTextAttachmentLayout 协议 + view provider 容器。bounds/attachmentBounds/image 三件套。
provenance:
  extracted: 0.94
  inferred: 0.04
  ambiguous: 0.02
base_confidence: 0.88
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 对照 Apple 文档 JSON 端点逐 symbol 刷新；修正 contents/data、init(image:) 可用性、tracksTextAttachmentViewBounds 默认值等硬错误，删除 imageBounds 属性与 iOS 15 bounds 失效等无源断言并移入源未覆盖小节"
tier: supporting
---

# Apple NSTextAttachment 三件套文档

## 来源与核实方式

- `https://developer.apple.com/documentation/uikit/nstextattachment` — 类文档
- `https://developer.apple.com/documentation/uikit/nstextattachmentlayout` — iOS 15+ layout 协议
- `https://developer.apple.com/documentation/uikit/nstextattachmentviewprovider` — iOS 15+ view provider 容器
- 核实方式（2026-12-23 实测）：文档站是 JS 渲染，直接抓 HTML 拿不到正文；改用 JSON 端点 `https://developer.apple.com/tutorials/data/documentation/uikit/<symbol>.json`，共拉取 4 个类型页 + 20 个成员页。JSON 内 `legalNotices.copyright` 为 `Copyright &copy; 2026 Apple Inc.`，可作为文档版本时间锚点。

## 覆盖范围

### NSTextAttachment（类）

- 声明：`class NSTextAttachment`
- 可用性：iOS 7.0+ / iPadOS 7.0+ / Mac Catalyst 13.1+ / tvOS 9.0+ / visionOS 1.0+ / watchOS 2.0+
- 抽象：*The values for the attachment characteristics of attributed strings and related objects.*
- 继承 `NSObject`；遵循 `NSTextAttachmentContainer` + `NSTextAttachmentLayout`，另加 `CVarArg` / `Copyable` / `CustomDebugStringConvertible` / `CustomStringConvertible` / `Equatable` / `Escapable` / `Hashable` / `NSCoding` / `NSObjectProtocol` / `NSSecureCoding` / `UIAccessibilityContentSizeCategoryImageAdjusting`
- Overview 要点：
  - `NSAttributedString` 把 text attachment 对象当作 attachment 属性的值（Swift key `attachment` / Objective-C key `NSAttachmentAttributeName`）
  - attachment 对象内部要么是 `NSData` 要么是 `FileWrapper`，后者再持有被附加文件的内容
  - 本类的属性负责配置 attachment 在界面上的外观
  - macOS 上还会用一个遵循 `NSTextAttachmentCellProtocol` 的 cell 对象来绘制代表文本的图片并处理鼠标事件
  - macOS 12 / iOS 15 起，`NSTextAttachmentViewProvider` 与 `NSTextAttachmentLayout` 提供额外能力：可以用 `NSTextLocation` / `NSTextRange` 表达文档位置，并支持 view-based text attachment

成员（按 Apple 文档 topic 分组）：

| 分组 | 成员 |
|---|---|
| Initializing a text attachment | `init(fileWrapper:)`、`init(data:ofType:)`、`init(image:)` |
| Defining the attachment's contents | `bounds`、`contents`、`fileType`、`image`、`fileWrapper`、`allowsTextAttachmentView`、`usesTextAttachmentView`、`lineLayoutPadding` |
| Setting the attachment cell | `attachmentCell` |
| Constants | `character` |
| Convenience methods | `registerViewProviderClass(_:forFileType:)`、`textAttachmentViewProviderClass(forFileType:)` |
| Initializers | `init(coder:)` |

关键成员细节：

- `var bounds: CGRect { get set }`（iOS 7.0+）— *The layout bounds of the text attachment's graphical representation in the text coordinate system.*；bounds 矩形的 origin 位于文本 baseline 上当前 glyph 的位置；**默认值是 `CGRectZero`**。
- `var contents: Data? { get set }`（iOS 7.0+）— attachment 的内容；**修改它会连带 invalidate `image` 属性**。
- `var fileType: String? { get set }`（iOS 7.0+）— contents 的文件类型；修改同样 invalidate `image`。
- `var fileWrapper: FileWrapper? { get set }`（iOS 7.0+）— 在 iOS 上修改会 invalidate `image`、`contents`、`fileType` 三个属性。
- `var image: UIImage? { get set }`（iOS 7.0+）— 代表 attachment 内容的图片对象；要让 attachment 自动适配周围 font / color 属性，见 `init(image:)`。
- `init(data contentData: Data?, ofType uti: String?)`（iOS 7.0+）— **iOS 上 `NSTextAttachment` 的 designated initializer**；`contentData` 或 `uti` 任一为 `nil` 时，TextKit 视其为「没有文档内容的 attachment」，此时 `NSAttributedString` 的外部文件写入方法会改为保存 `image` 属性的值。
- `init(image: UIImage)`（**iOS 13.0+**，不是 7.0）— 用此方法创建的 attachment 会自动适配 attributed string 中周围的 font 与 color 属性。文档示例：`UIImage(systemName: "lock")` + `NSMutableAttributedString(attachment:)`，再 `addAttributes([.foregroundColor: UIColor.blue, .font: UIFont.preferredFont(forTextStyle: .headline)], range:)`。
- `var lineLayoutPadding: CGFloat { get set }`（iOS 15.0+ / watchOS 8.0+）— attachment bounds 前后的 layout padding；layout 与 rendering bounds 的 X origin 会按该值内缩，影响 attachment bounds 与 `NSLayoutManager` glyph metrics 方法 `location(forGlyphAt:)` / `attachmentSize(forGlyphAt:)` 的关系；**默认值 `0.0`**。
- `var allowsTextAttachmentView: Bool { get set }`（iOS 15.0+）— 为 `true` 时 attachment 会尝试使用 `viewProvider(for:location:textContainer:)` 返回的 text attachment view；**默认 `true`**。
- `var usesTextAttachmentView: Bool { get }`（iOS 15.0+）— 只读，指示 attachment 当前是否使用 text attachment view。
- `class var character: Int { get }`（iOS 7.0+）— 表示 attachment 的占位字符。
- `class func registerViewProviderClass(_ textAttachmentViewProviderClass: AnyClass, forFileType fileType: String)` / `class func textAttachmentViewProviderClass(forFileType fileType: String) -> AnyClass?`（iOS 15.0+）— 按 file type 注册 / 查询 view provider 类；查不到返回 `nil`。

### NSTextAttachmentContainer（协议，iOS 7.0+）

`NSTextAttachment` 遵循的旧协议，抽象为 *A set of methods that defines the interface to text attachment objects from a layout manager.*，两个方法：

- `func attachmentBounds(for textContainer: NSTextContainer?, proposedLineFragment lineFrag: CGRect, glyphPosition position: CGPoint, characterIndex charIndex: Int) -> CGRect` — 返回给 layout manager 的 attachment layout bounds；默认行为：attachment 的 `bounds` 不是 `CGRectZero` 就返回 `bounds`，否则返回 `image` 属性 `size` 构成的矩形。实现方可基于可用容器空间与 proposed line fragment 做更复杂的协商。
- `func image(forBounds imageBounds: CGRect, textContainer: NSTextContainer?, characterIndex charIndex: Int) -> UIImage?` — 返回 layout manager 在指定 bounds 矩形内渲染的图片；`NSTextAttachment` 的实现是 `image` 非 `nil` 时返回 `image`，为 `nil` 时基于 `contents` + `fileType` 生成图片。

> `imageBounds` 是 `image(forBounds:textContainer:characterIndex:)` 的**形参名**，不是 `NSTextAttachment` 的属性。

### NSTextAttachmentLayout（协议）

- 声明：`protocol NSTextAttachmentLayout : NSObjectProtocol`
- 可用性：iOS 15.0+ / iPadOS 15.0+ / Mac Catalyst 15.0+ / tvOS 15.0+ / visionOS 1.0+ / watchOS 8.0+
- 抽象：*A set of methods that defines the interface to attachment objects from a text layout manager.*
- Overview：这是配合 `NSTextAttachmentViewProvider` + `NSTextLayoutManager` 使用 attachment 对象的接口（macOS 12 / iOS 15 起）。
- 遵循者：`NSTextAttachment`。
- 三个方法（Apple 文档页面上**未标注** required / optional；Swift 声明均为非可选返回，且 `NSTextAttachment` 提供默认实现）：
  1. `func attachmentBounds(for attributes: [NSAttributedString.Key : Any], location: any NSTextLocation, textContainer: NSTextContainer?, proposedLineFragment: CGRect, position: CGPoint) -> CGRect`
     - 返回描述 attachment 边界的 `CGRect`，或 `CGRectZero`
     - 框架把 bounds origin 解释为匹配 `proposedLineFragment` 内的 `position`
     - 默认 `NSTextAttachment` 实现：`bounds` 不等价于 `CGRectZero` 时返回 `bounds`，否则由 `image.size` 推导
  2. `func image(for bounds: CGRect, attributes: [NSAttributedString.Key : Any] = [:], location: any NSTextLocation, textContainer: NSTextContainer?) -> UIImage?`
     - 默认实现：`image` 非 `nil` 时返回其内容；`image` 为 `nil` 时基于 `contents` + `fileType` 生成
  3. `func viewProvider(for parentView: UIView?, location: any NSTextLocation, textContainer: NSTextContainer?) -> NSTextAttachmentViewProvider?`
     - 默认实现：用 `NSTextAttachment.textAttachmentViewProviderClass(forFileType:)` 查类；非 `nil` 时实例化一个 view，再填充 `NSTextAttachmentViewProvider` 中已实现的属性

### NSTextAttachmentViewProvider（类）

- 声明：`class NSTextAttachmentViewProvider`，继承 `NSObject`
- 可用性：iOS 15.0+ / iPadOS 15.0+ / Mac Catalyst 15.0+ / tvOS 15.0+ / visionOS 1.0+
- 抽象：*A container object that associates a text attachment at a particular document location with a view object.*
- Overview：需要用 `NSTextLocation` / `NSTextRange` 表达文档位置、或要支持 view-based text attachment 时使用；view provider 控制 view 的摆放与布局，不要求 view 类本身感知 attachment 协调（配合 `NSTextLayoutManager`，macOS 12 / iOS 15 起）。

成员：

| 分组 | 成员 |
|---|---|
| Initializing a text attachment view | `init(textAttachment:parentView:textLayoutManager:location:)` |
| Defining the contents | `location`、`textAttachment`、`textLayoutManager`、`tracksTextAttachmentViewBounds`、`view` |
| Defining a custom view hierarchy | `loadView()` |
| Determining the Attachment's Bounds | `attachmentBounds(for:location:textContainer:proposedLineFragment:position:)` |

- `init(textAttachment: NSTextAttachment, parentView: UIView?, textLayoutManager: NSTextLayoutManager?, location: any NSTextLocation)` — 创建一个内容起始于给定 location 的 text attachment view。
- `var location: any NSTextLocation { get }` — 指示 attachment 起始位置；由初始化器指定。
- `weak var textAttachment: NSTextAttachment? { get }` — 该 view 的 attachment；由初始化器指定。
- `weak var textLayoutManager: NSTextLayoutManager? { get }` — 该 view 的 text layout manager；由初始化器指定。
- `var view: UIView? { get set }` — attachment 的 view。
- `var tracksTextAttachmentViewBounds: Bool { get set }` — **attachment bounds 策略开关**。为 `true` 时，框架改为调用 `textAttachment` 属性的 `attachmentBounds(for:location:textContainer:proposedLineFragment:position:)` 并检查 view provider 来确定 bounds，而**不再**使用本实例的 `bounds` 属性。**默认 `false`**。
- `func loadView()` — 供子类创建自定义 view 层级；**不要直接调用**，框架会在合适时机调用。
- `func attachmentBounds(for:location:textContainer:proposedLineFragment:position:) -> CGRect` — 返回指定 text location 上、含指定 text attributes 的 attachment layout bounds。

## 关键发现

- **`bounds` 的默认值是 `CGRectZero`**，不是「等于图片尺寸」；`attachmentBounds(...)` 的默认实现才会在 `bounds == .zero` 时回退到 `image.size`。
- **view-based attachment 由两个开关控制**：`allowsTextAttachmentView`（默认 `true`，是否*尝试*用 view）与 `usesTextAttachmentView`（只读，是否*实际*在用）；`viewProvider(for:location:textContainer:)` 的默认实现依赖 `textAttachmentViewProviderClass(forFileType:)` 这张注册表。
- **`tracksTextAttachmentViewBounds` 默认 `false`**：默认情况下框架仍用 `bounds` 属性；只有置 `true` 才改走 `attachmentBounds(...)` + view provider。
- **`lineLayoutPadding` 默认 `0.0`**，且只影响 bounds 的 X origin 内缩与 `NSLayoutManager` glyph metrics 的对应关系。
- **`init(image:)` 是 iOS 13.0+**，其余 `NSTextAttachment` 成员是 iOS 7.0+；`lineLayoutPadding` / `allowsTextAttachmentView` / `usesTextAttachmentView` / view provider 相关 API 是 iOS 15.0+。
- **`contents` / `fileType` / `fileWrapper` 三者互相 invalidate `image`**（`fileWrapper` 在 iOS 上还会 invalidate `contents` 与 `fileType`），所以「先设 contents 再设 image」的顺序有意义。
- **iOS 15 的核心变化是用 `NSTextLocation` 表达文档位置**：`NSTextAttachmentLayout` / `NSTextAttachmentViewProvider` 的 `attachmentBounds(...)` 比 iOS 7 的 `NSTextAttachmentContainer` 版本多出 `attributes` 与 `location` 两个参数。

## 对 vault 中相关页的影响

- `[[projects/dayfold/skills/nstextattachment-bounds-overflow]]` — 排查 bounds 不生效时，先确认走的是 `NSTextAttachmentContainer.attachmentBounds(for:proposedLineFragment:glyphPosition:characterIndex:)`（iOS 7 签名）还是 `NSTextAttachmentLayout.attachmentBounds(for:location:textContainer:proposedLineFragment:position:)`（iOS 15 签名）；两者默认实现都在 `bounds == .zero` 时回退到 `image.size`。
- `[[references/uikit-nstextattachment-vs-appkit]]` — UIKit 的 `NSTextAttachment` **没有** `attachmentCell`（`.../uikit/nstextattachment/attachmentcell.json` 返回 404），也没有 `NSTextAttachmentView`（同样 404）；这两个是 AppKit 侧概念，UIKit 侧对应物是 `NSTextAttachmentViewProvider`。

## 源未覆盖（勿当结论用）

以下断言在本页 4 个 Apple 文档 JSON 端点（2026-12-23 抓取）中**找不到依据**，不要再当结论引用：

- 「`imageBounds` 默认等于 `attachmentBounds`（无任何 offset）」——Apple 文档里 `imageBounds` 只是 `image(forBounds:textContainer:characterIndex:)` 的形参名，不存在 `imageBounds` 属性。
- 「iOS 15 行为变更：直接设置 `attachment.bounds` 在 iOS 15+ 变得不可靠；Apple 推动使用 `containerSize` + `baselineOffset` 或 override `textAttachmentBounds(...)`」——文档中既没有 `containerSize` / `baselineOffset`（那是 AppKit `NSTextAttachmentView` / cell 侧的概念），也没有 `textAttachmentBounds(...)` 这个方法名。
- 「`attachmentBounds(for:...)` 是动态计算方法，layout engine 优先调用后者」——文档只说明 `tracksTextAttachmentViewBounds == true` 时框架改用 `attachmentBounds(...)` 而非 `bounds` 属性，且该属性默认 `false`；没有「优先调用」的一般性表述。
- 「`NSTextAttachment` 提供三种 attachment 渲染入口（`image` / `fileType`+`data` / `imageForBounds:...`）」——文档里没有 `data` 属性，二进制内容属性叫 `contents`；构造器是 `init(data:ofType:)`，且 `uti` 必须显式传入，不存在「自动推断类型」。
- 「`imageForBounds:textContainer:characterIndex:` 未设置 image 时默认值是 `attachmentBounds`」——默认实现是 `image` 非 `nil` 时返回 `image`，为 `nil` 时基于 `contents` + `fileType` 生成图片，与 `attachmentBounds` 无关。
- 「`NSTextAttachmentLayout` 三个方法是 required」——Apple 文档页面未标注 required / optional，无法从文档本身判定。

## Related

- [[projects/dayfold/skills/nstextattachment-bounds-overflow]]
- [[projects/dayfold/skills/uitextview-intrinsic-width-overflow]]
- [[references/uikit-nstextattachment-vs-appkit]]
- [[synthesis/Research: SwiftUI 图文混排]]
