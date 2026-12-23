---
title: "DaniilL12321/customToolbar_iOS26 仓库参考"
category: references
tags:
  - swiftui
  - ios-26
  - safeareabar
  - glass-effect
  - tutorial
sources:
  - "https://github.com/DaniilL12321/customToolbar_iOS26"
source_url: "https://github.com/DaniilL12321/customToolbar_iOS26"
created: "2026-09-06T15:25:00Z"
updated: "2026-12-23T10:00:35Z"
summary: "Daniil Lobanov 的 iOS 26 自定义动画底部栏 demo 仓库；189 LOC ContentView.swift 演示 5 个 iOS 26 新 API（safeAreaBar / glassEffect / AnyLayout / Animatable modifier / symbolEffect）。"
affinity:
  ios: 1.0
  swiftui: 1.0
promotion_status: project
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 对照 GitHub API 与 raw 源码逐行核实；修正 LOC / 行号 / commit 日期 / 本地缓存路径等硬错误，删掉 5 个 iOS 26 新 API 与 safeAreaBar 用途等无源断言并移入源未覆盖小节"
tier: supporting
relationships:
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
---

# DaniilL12321/customToolbar_iOS26 仓库参考

> **作者**：Daniil Lobanov（`LICENSE` 版权行 `Copyright (c) 2025 Daniil Lobanov`）
> **仓库**：https://github.com/DaniilL12321/customToolbar_iOS26
> **协议**：MIT
> **规模**：极小（7 个文件 / 8 KB / 语言 Swift）
> **commit**：`81d5b36fad58e263ca1b78fbd06572833bfe172e`（`main` HEAD，commit message `add README.md`，2025-09-21T08:51:11Z）
> **本地缓存**：`_raw/_archived/github-DaniilL12321-customToolbar_iOS26.txt`（gitingest，2026-09-06 抓取）

## 仓库元数据（GitHub API，2026-12-23 读取）

| 字段 | 值 |
|---|---|
| description | `custom animated toolbar with new liquid glass design iOS 26` |
| topics | `ios26`、`liquidglass`、`swift`、`swiftui` |
| 默认分支 | `main` |
| stars / forks | 7 / 3（2026-12-23） |
| open issues | 0（2026-12-23） |
| created_at | 2025-09-21T08:37:54Z |
| pushed_at | 2025-09-21T08:51:16Z |
| archived | false |

全部 3 个 commit 都在 2025-09-21：`b5a3d35ef289`（`Initial commit`，08:37:54Z）→ `6021f9f53643`（`add all files app`，08:40:01Z）→ `81d5b36fad58`（`add README.md`，08:51:11Z）。`testApp/ContentView.swift` 文件头写的是 `Created by Daniil on 9/19/25`（本地创建日期，早于首次 commit）。

## 仓库定位

一个 **极简但密集**的 iOS 26 SwiftUI demo 仓库：

- **目的**：演示 iOS 26 的 `safeAreaBar` + Liquid Glass + 自定义动画组合
- **README 要求**（俄语原文）：`xcode 26.0+`、`iOS 26.0+`、SwiftUI、`iphone, ipad`；并注明「在更旧的系统上也能跑，但会是更旧 iOS 的设计」
- **场景**：`NavigationStack` + `List` 里的编辑器型 App 底部工具栏 + 搜索栏 + 主操作按钮三件套

## 仓库结构

```
customToolbar_iOS26/
├── README.md              # 俄语说明 + 演示视频链接
├── LICENSE                # MIT
└── testApp/
    ├── ContentView.swift  # 全部核心代码
    ├── testAppApp.swift   # @main App 入口
    └── Assets.xcassets/   # 标准 App icon + AccentColor
```

**核心代码全在 1 个文件**：`testApp/ContentView.swift` 共 **184 行**（2026-12-23 从 `raw.githubusercontent.com` 拉取，6349 字节 / 183 个换行符）。

## 5 处 API 用法（行号按 2026-12-23 的 `main` 版本）

### 1. `.safeAreaBar(edge: .bottom, spacing: 0)`（第 38 行）

```swift
.safeAreaBar(edge: .bottom, spacing: 0) {
    CustomBottomBar(path: $path, searchText: $searchText, isKeyboardActive:
        $isKeyboardActive) { isExpanded in
        ...
    } mainAction: {
        ...
    }
}
```

⚠️ **签名对不上**：Apple 文档（2026-12-23）里 `safeAreaBar` 只有 `safeAreaBar(edge:alignment:spacing:content:)`，签名是 `func safeAreaBar(edge: HorizontalEdge, alignment: VerticalAlignment = .center, spacing: CGFloat? = nil, @ContentBuilder content: () -> some View) -> some View`，`edge` 参数说明是「The horizontal edge of the view on which `content` is placed.」——即 `.leading` / `.trailing`。仓库写的是 `.bottom`（`VerticalEdge`），与文档签名不一致；本次未能在文档站找到 `VerticalEdge` 重载的 JSON 端点（`safeareabar(edge:spacing:content:)` 等变体均 404）。

文档给出的语义（`HorizontalEdge` 版本）：*Shows the specified content as a custom bar beside the modified view.* —— 通过**水平内缩**被修饰视图来给 `content` 腾位置，并同步调整 safe area 与 scroll edge effects；类似 `safeAreaInset(edge:alignment:spacing:content:)`，但额外会把受影响 scroll view 的 edge effect 延伸出去。可用性：iOS 26.0+ / iPadOS 26.0+ / Mac Catalyst 26.0+ / macOS 26.0+ / tvOS 26.0+ / visionOS 26.0+ / watchOS 26.0+。

**与 `.safeAreaInset` 区别**：见 [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] 姊妹概念。

### 2. `.glassEffect(.regular.interactive(), in: .capsule / .circle)`（第 122、133、170 行）

Liquid Glass API，仓库里用在三处：搜索栏容器（`.capsule`，第 122 行）、主操作按钮（`.circle`，第 133 行）、`ScaleModifier` 内部（`.capsule`，第 170 行）。

```swift
// 搜索栏
.glassEffect(.regular.interactive(), in: .capsule)
// 主操作按钮
.glassEffect(.regular.interactive(), in: .circle)
// ScaleModifier
.glassEffect(.regular.interactive(), in: .capsule)
```

Apple 文档（2026-12-23）签名：`func glassEffect(_ glass: Glass = .regular, in shape: some Shape = DefaultGlassEffectShape()) -> some View`，抽象为 *Applies the Liquid Glass effect to a view.*，可用性 iOS 26.0+ / iPadOS 26.0+ / Mac Catalyst 26.0+ / macOS 26.0+ / tvOS 26.0+ / watchOS 26.0+。`Glass` 是 `struct`，成员有类型属性 `clear` / `identity` / `regular` 与实例方法 `interactive(_:)` / `tint(_:)`；`interactive(_ isEnabled: Bool = true) -> Glass` 的抽象是 *Returns a copy of the structure configured to be interactive.*——所以 `.regular.interactive()` 等价于 `Glass.regular.interactive(true)`。

### 3. `AnyLayout(HStackLayout vs ZStackLayout)` + `ForEach(subviews:)`（第 90-96 行）

Layout protocol 的实战应用。折叠态和展开态用**不同布局策略**：

```swift
let layout = isExpanded ? AnyLayout(HStackLayout(spacing: 10)) :
AnyLayout(ZStackLayout())

layout {
    ForEach(subviews: leadingContent(isExpanded)) { subview in
        subview
            .frame(width: 50, height: 50)
    }
}
```

- 折叠（`!isExpanded`）：`ZStackLayout()` 把按钮堆叠在重叠位置（节省横向空间）
- 展开（`isExpanded`）：`HStackLayout(spacing: 10)` 水平排列按钮
- `ForEach(subviews:)` 直接遍历 `@ViewBuilder` 产生的不透明视图集合，是处理「动态子视图组」的关键

`AnyLayout` 是 `@frozen struct`，抽象 *A type-erased instance of the layout protocol.*，可用性 iOS 16.0+ / macOS 13.0+ / tvOS 16.0+ / watchOS 9.0+ / visionOS 1.0+——**不是 iOS 26 新 API**。

### 4. `ScaleModifier: ViewModifier, Animatable`（第 159-181 行）

自定义 modifier 实现**循环弹跳**动画——与 [[references/kavsoft-swiftui-custom-keyboard-toolbar]] 的 `ExpandableGlassMenu: View, Animatable` 是**同架构**：

```swift
struct ScaleModifier: ViewModifier, Animatable {
    var bounce: CGFloat
    var animatableData: CGFloat {
        get { bounce }
        set {bounce = newValue}
    }

    func body(content: Content) -> some View {
        content
            .compositingGroup()
            .blur(radius: loopProgress * 5)
            .glassEffect(.regular.interactive(), in: .capsule)
            .scaleEffect(1 + (loopProgress * 0.38), anchor: .center)
    }

    var loopProgress: CGFloat {
        let moddedBounce = bounce.truncatingRemainder(dividingBy: 1)
        let value = moddedBounce > 0.5 ? 1 - moddedBounce : moddedBounce
        return value * 2
    }
}
```

**关键技巧**：`bounce.truncatingRemainder(dividingBy: 1)` + `moddedBounce > 0.5 ? 1 - moddedBounce : moddedBounce` 形成**三角波** 0→1→0→1，让 `scaleEffect` 在 [1.0, 1.38] 之间循环，触发 SwiftUI 动画管线持续插值。`bounce` 由第 139-143 行的 `.onChange(of: isExpanded) { oldValue, newValue in withAnimation(.bouncy) { bounce += 1 } }` 驱动——**只有展开态切换时才触发一次**。

### 5. `.contentTransition(.symbolEffect)`（第 61 行）

SF Symbol 动画过渡——非激活态是 `square.and.pencil`（笔），激活态是 `xmark`（关闭）：

```swift
Image(systemName: isKeyboardActive ? "xmark" : "square.and.pencil")
    .font(.title2)
    .contentTransition(.symbolEffect)
    .frame(maxWidth: .infinity, maxHeight: .infinity)
    .contentShape(.circle)
    .onTapGesture {
        if isKeyboardActive {
            isKeyboardActive = false
        } else {
            print("write")
        }
    }
```

`ContentTransition.symbolEffect` 的抽象是 *A content transition that applies the default symbol effect transition to symbol images within the inserted or removed view hierarchy. Other views are unaffected by this transition.*，可用性 iOS 17.0+ / macOS 14.0+ / tvOS 17.0+ / watchOS 10.0+ / visionOS 1.0+——**不是 iOS 26 新 API**；`contentTransition(_:)` modifier 本身是 iOS 16.0+ / macOS 13.0+。

## 其他值得记的实现细节

- **`isExpanded = !path.isEmpty`**（第 146-148 行）——展开态由 `NavigationStack` 的 `NavigationPath` 深度驱动，不是独立 `@State`。
- **`BlurFade(_ status: Bool)`**（第 151-157 行）——`extension View` 上的自定义 modifier：`blur(radius: status ? 0 : 5)` + `opacity(status ? 1 : 0)`，仓库里用在 4 处（第 45、47、55、123 行）做淡入淡出。
- **搜索栏用 `GeometryReader` 缩成圆**（第 105-131 行）：`let scale = 50 / size.width`，展开时 `.scaleEffect(isExpanded ? scale : 1, anchor: .leading)` + `.offset(x: isExpanded ? -50 : 0)`，并 `.disabled(isExpanded)`；键盘激活时 `.padding(.leading, isKeyboardActive.wrappedValue ? -60 : 0)`。
- **两套动画曲线**（第 137-138 行）：键盘相关用 `.animation(.smooth(duration: 0.3, extraBounce: 0), value: isKeyboardActive.wrappedValue)`，展开相关用 `.animation(.bouncy, value: isExpanded)`。两者可用性都是 iOS 13.0+ / macOS 10.15+。
- **`.transition(.blurReplace)`**（第 102 行）——leading 按钮组在键盘激活时整体移除；`blurReplace` 可用性 iOS 17.0+ / macOS 14.0+。
- **`isKeyboardActive` 用 `@FocusState`**（第 15 行声明，第 78 行 `var isKeyboardActive: FocusState<Bool>.Binding` 传入 `CustomBottomBar`）——驱动键盘跟随的标准 SwiftUI 路径。
- **`@ViewBuilder var leadingContent: (_ isExpanded: Bool) -> LeadingContent`**（第 80 行）——泛型 ViewBuilder 接受参数化子视图，与 Kavsoft `ExpandableGlassMenu` 同思路。
- **`.zIndex(1000)`**（第 101 行）保证 leading 圆按钮压在搜索栏之上。
- **外层容器**：`NavigationStack(path:)` + `List`（50 行 `NavigationLink`）+ `.navigationTitle("title")` + `.navigationSubtitle("subtitle")` + `ToolbarItem(placement: .topBarLeading)` + `.safeAreaPadding(.bottom, 50)`。

## 关键依赖图

无外部依赖（无 Swift Package Manager 依赖），纯 SwiftUI + iOS 26 标准 API。

## Vault 价值

- **`safeAreaBar` + `glassEffect` 两个 iOS 26 API 集中在 184 行** —— 是 vault 现有 Kavsoft / hasanalidev / volcengine 集群的**补充**（各自 1-2 个 API）
- **MIT 协议** —— 可直接借鉴代码片段到 [[projects/dayfold/dayfold]] 项目
- **但 `safeAreaBar(edge: .bottom)` 与 Apple 文档签名不一致** —— 借鉴前必须先在自己的 Xcode 26 SDK 上验证能否编译

## Open Questions

1. `safeAreaBar` 是否存在 `VerticalEdge` 重载？2026-12-23 的 Apple 文档 JSON 只暴露 `edge: HorizontalEdge` 版本，仓库代码却用 `.bottom`。^[ambiguous]
2. `.glassEffect(_:in:)` 的 `shape` 参数除了 `.capsule` / `.circle` 还支持哪些（签名是 `some Shape`，理论上任意 `Shape` 都行）？^[ambiguous]
3. `ForEach(subviews:)` 与 `ForEach(0..<n)` 在 `@ViewBuilder` 上下文中的性能差异？^[ambiguous]

## 源未覆盖（勿当结论用）

以下断言在 2026-12-23 抓取的仓库源码 / README / LICENSE / GitHub API 元数据与 Apple 文档 JSON 中**找不到依据**：

- 「5 个 iOS 26 新 API」——只有 `safeAreaBar` 与 `glassEffect`（含 `Glass.regular` / `Glass.interactive(_:)`）是 iOS 26.0+；`AnyLayout` 是 iOS 16.0+、`contentTransition(.symbolEffect)` 是 iOS 17.0+、`ViewModifier, Animatable` 更早。
- 「`safeAreaBar` 专门用于『非滚动内容 + 底部固定栏 + 键盘跟随』」——Apple 文档对 `HorizontalEdge` 版本的描述是「beside the modified view」，通过水平内缩腾位置并延伸 scroll view 的 edge effect；「非滚动容器专用」「键盘跟随」不在文档里。
- 「`.glassEffect` 比 `.buttonStyle(.glass)` 更细粒度——可应用于任何 View（不只是 Button）」——仓库与 Apple 文档都没有出现 `.buttonStyle(.glass)`。
- 「`.regular.interactive()` 表示『用户可交互时变亮』——点击有视觉反馈」——文档只说 *configured to be interactive*，没有描述具体视觉效果。
- 「ContentView.swift 189 LOC」——实测 184 行。
- 「2025-09-19 commit」——3 个 commit 全部在 2025-09-21；9/19/25 只是文件头里的本地创建日期。
- 「本地缓存 `_raw/github-DaniilL12321-customToolbar_iOS26.txt`」——该路径不存在，实际在 `_raw/_archived/`。
- 「俄罗斯开发者」——只能确认 README 是俄语写的，作者国籍无源。
- 「`interactiveSpring` 在 demo 中未使用」——仓库确实没用 `interactiveSpring`，但这属于「未出现」而非「源不支持」，可以自行验证；本页保留在实现细节里而非此处。

## 相关页面

- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] — **核心概念提炼**：safeAreaBar 与 safeAreaInset 的对比、List vs ScrollView 选择
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] — 姊妹概念（滚动容器版本）
- [[references/kavsoft-swiftui-custom-keyboard-toolbar]] — 同架构 Animatable 组件（ExpandableGlassMenu）
- [[references/swiftui-ios26-toolbar-transitions-morphing]] — iOS 26 同代 API 主题：变形而非固定+跟随
- [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]] — ZStack 反模式对照
- [[concepts/swiftui-animatablemodifier-pattern]] — `ScaleModifier: ViewModifier, Animatable` 的协议抽象提炼（vault 总结）
- [[synthesis/Research: SwiftUI Custom Animation Toolbar in iOS 26]] — 3 轮研究综合 master synthesis
