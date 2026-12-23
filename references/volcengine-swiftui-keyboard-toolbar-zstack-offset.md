---
title: "火山引擎：SwiftUI 键盘跟随工具栏实现咨询（ZStack offset 路径）"
category: references
tags:
  - swiftui
  - ios
  - keyboard
  - volcengine
  - tutorial
sources:
  - "https://www.volcengine.com/article/1502"
source_url: "https://www.volcengine.com/article/1502"
created: "2026-09-06T15:00:00Z"
updated: "2026-12-23T10:00:35Z"
summary: "火山引擎架构老林 SwiftUI 教程：用 ZStack + offset(y: -keyboardFrame.height) 实现键盘跟随工具栏的完整代码；vault 既有概念 [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] 已识别为反模式，本页保留以做对照。"
affinity:
  ios: 1.0
  swiftui: 1.0
promotion_status: project
provenance:
  extracted: 0.80
  inferred: 0.14
  ambiguous: 0.06
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 抓到 volcengine 原文并逐段核对；修正代码片段与 keyboardLayoutGuide 归属等硬错误，补上原文最终效果验证段，删掉无源断言并移入源未覆盖小节"
tier: supporting
---

# 火山引擎：SwiftUI 键盘跟随工具栏（ZStack offset 路径）

来源：[volcengine.com/article/1502](https://www.volcengine.com/article/1502)
原文标题：《SwiftUI实现底部工具栏随键盘弹出平滑变形动画的正确方案咨询》
作者：架构老林；`datePublished` = `2026-03-26`（2026-12-23 抓取页面 JSON-LD 确认）
本地副本：`Clippings/SwiftUI实现底部工具栏随键盘弹出平滑变形动画的正确方案咨询.md`

## ⚠️ 与 vault 既有认知的冲突

本教程推荐的实现路径**与 vault 已有认知冲突**（以下为 vault 侧分析，不是原文主张）：

- **本教程推荐**：`ZStack(alignment: .bottom) { TextEditor; NoteToolbar.offset(y: -keyboardFrame.height) }`
- **vault 推荐**：[[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] — 把工具栏放进 `safeAreaInset(edge: .bottom)`，**而非** ZStack 浮层

两个方案都能在视觉上让工具栏跟随键盘移动，但 ZStack 路径有 vault 既已记录的硬伤：

| 维度 | ZStack + offset（本教程） | safeAreaInset（vault 推荐）|
|------|---------------------------|---------------------------|
| ScrollView 内容避让 | ❌ 不自动，工具栏会覆盖在正文上 | ✅ 自动，ScrollView 可滚动区域收缩 |
| 工具栏选中态高度变化 | ❌ 不会让 ScrollView 重算避让，产生间隙/抖动 | ✅ 高度随内容自适应 |
| 代码复杂度 | 需监听键盘高度（`NotificationCenter` 或 `keyboardLayoutGuide`）| 无需键盘监听，键盘弹起 iOS 把高度纳入 safe area |
| 与旧系统兼容 | 需自监听 `keyboardWillChangeFrameNotification` | iOS 15+ 自动 |

> **保留本页而非删除**：作为「反模式」对照参考。新人学习 SwiftUI 键盘工具栏时，社区/博客上大量推荐 ZStack 路径，vault 应当保留对照来源，明确指出问题。

## 教程要点（原文提取）

### 核心架构选择

- **单个 Toolbar 视图动态调整布局**，而非两个视图 + `matchedGeometryEffect`
- 原文理由：你要的是「连续变形」而不是「视图替换」；`matchedGeometryEffect` 更适合元素在不同容器间跳转的场景，这里是同一工具栏的形态演变，单个视图内通过状态驱动布局变化更容易维护连贯的动画曲线，也能避免两个视图切换时的「割裂感」

### 与键盘同步动画

- 用 `@FocusState private var isEditing: Bool` 绑定 `TextEditor` 焦点状态（替代 `@State`）；原文明确反对用 `onTapGesture` 手动设置 `isEditing`（「用户点击 TextEditor 但已经处于编辑状态时，会触发不必要的状态切换」）
- 原文称「iOS 16+ 可以用原生的 `\.keyboardFrame` 环境变量获取键盘高度，不用再监听 UIKit 通知」

### 布局 API

- **原文推荐**：`safeAreaInset` 结合自定义 `HStack`（**与 vault 一致**）
  - `safeAreaInset` 能自动处理底部安全区，避免 Toolbar 被刘海/底部条截断
  - 自定义 `HStack` 可以灵活控制元素间距、显示数量、宽度变化
- **原文反对**：系统 `Toolbar` / `keyboardToolbar` API 灵活性太差，无法实现宽度、位置、元素数量的平滑过渡

### 避免布局跳跃的技巧

1. **统一状态驱动源**：所有可变属性（宽度、位置、元素显示/隐藏、圆角）都绑定到 `isEditing`，用同一个动画曲线触发
2. **弹性动画替代线性**：原文称苹果 Notes 用的是带阻尼的弹性动画，比 `.smooth` 更自然，如 `interpolatingSpring(stiffness: 300, damping: 30)`
3. **避免固定尺寸**：用 `frame(minWidth:, maxWidth:)` 替代固定 width，给 Toolbar 设置固定 `minHeight` 避免高度突变
4. **元素过渡动画**：新增工具栏元素用 `transition(.scale.combined(with: .opacity))` 实现渐入，而不是突然出现

## 完整代码示例（原文逐字）

```swift
struct NoteView: View {
    @FocusState private var isEditing: Bool
    @State private var text = "Hello world"
    @Environment(\.keyboardFrame) private var keyboardFrame

    var body: some View {
        ZStack(alignment: .bottom) {
            TextEditor(text: $text)
                .focused($isEditing)
                .padding()
                .background(.white)

            // 单个Toolbar视图，动态适配两种状态
            NoteToolbar(isEditing: $isEditing)
                .offset(y: isEditing ? -keyboardFrame.height : 0)
                .animation(
                    .interpolatingSpring(stiffness: 300, damping: 30),
                    value: isEditing
                )
        }
    }
}

// 统一的Toolbar视图，根据isEditing动态调整布局
struct NoteToolbar: View {
    @Binding var isEditing: Bool

    // 定义所有工具栏项，非编辑状态只显示前3个
    private let allItems: [ToolbarAction] = [.undo, .redo, .share, .format, .more]
    private var displayedItems: [ToolbarAction] {
        isEditing ? allItems : Array(allItems.prefix(3))
    }

    var body: some View {
        HStack(spacing: isEditing ? 24 : 16) {
            ForEach(displayedItems, id: \.rawValue) { item in
                Button(action: item.action) {
                    Image(systemName: item.icon)
                        .font(.title2)
                        .foregroundColor(.blue)
                        .scaleEffect(isEditing ? 1 : 0.9)
                }
                .transition(.scale.combined(with: .opacity))
            }
        }
        .padding(.vertical, 12)
        .padding(.horizontal, isEditing ? 16 : 32)
        .background(.thinMaterial)
        .cornerRadius(isEditing ? 0 : 20) // 非编辑时圆角，编辑时贴合键盘
        .frame(
            maxWidth: isEditing ? .infinity : .infinity,
            minHeight: 50
        )
        .padding(.bottom, isEditing ? 0 : 16) // 非编辑时离底部留间距
    }
}

// 工具栏动作枚举，统一管理图标和点击逻辑
enum ToolbarAction: String, CaseIterable {
    case undo, redo, share, format, more

    var icon: String {
        switch self {
        case .undo: return "arrow.uturn.backward"
        case .redo: return "arrow.uturn.forward"
        case .share: return "square.and.arrow.up"
        case .format: return "textformat"
        case .more: return "ellipsis.circle"
        }
    }

    func action() {
        // 这里实现对应动作的逻辑
        print("触发动作：\(rawValue)")
    }
}
```

原文两处「看起来像笔误但确实如此」的写法：

- `.frame(maxWidth: isEditing ? .infinity : .infinity, minHeight: 50)` —— 三元两侧完全相同，是 no-op
- `@Environment(\.keyboardFrame)` —— 见下方核实结果

## 原文的「最终效果验证」段

原文声称这个实现「完全复刻了 Notes app 的 Toolbar 变形体验」：

- 点击 `TextEditor` 时，Toolbar 从底部紧凑位置平滑上移到键盘顶部
- 宽度从窄条逐渐扩展到全屏宽度
- 额外的工具栏项（`format`、`more`）以缩放 + 淡入的方式出现
- 键盘收起时，Toolbar 平滑回到初始位置，多余项淡出
- 全程无布局跳跃，动画和键盘弹出/收起完全同步

并补充：若需要更精细的控制（如元素位置偏移），可以给单个按钮加条件式 `offset`，或用 `GeometryReader` 计算精确布局变化值。

## `\.keyboardFrame` 核实结果（2026-12-23）

| 端点 | 结果 |
|---|---|
| `.../documentation/swiftui/environmentvalues/keyboardframe.json` | **404** |
| `.../documentation/swiftui/geometryproxy/keyboardlayoutguide.json` | **404** |
| `.../documentation/uikit/uiview/keyboardlayoutguide.json` | 200 — `var keyboardLayoutGuide: UIKeyboardLayoutGuide { get }`，iOS 15.0+ / iPadOS 15.0+ / Mac Catalyst 15.0+ / visionOS 1.0+ |

结论：SwiftUI 公开 API 里**没有** `EnvironmentValues.keyboardFrame`（Apple 文档站 404），`GeometryProxy` 上也**没有** `keyboardLayoutGuide`。键盘高度的现实来源是 UIKit 的 `UIView.keyboardLayoutGuide`（iOS 15+，抽象 *A layout guide that tracks the keyboard's position in your app's layout.*）或 `NotificationCenter` 的 `keyboardWillChangeFrameNotification`。

## 与 Kavsoft 教程对比

| 维度 | 火山引擎（本页）| Kavsoft ([[references/kavsoft-swiftui-custom-keyboard-toolbar]]) |
|------|------------------|---------------------------------------------|
| 路径 | ZStack + offset | safeAreaInset |
| 触发 | `@FocusState` | `@FocusState` |
| 动画 | `interpolatingSpring(stiffness: 300, damping: 30)` | `interactiveSpring(response: 0.6, dampingFraction: 0.75)` |
| 组件 | 单视图内 `displayedItems.prefix(3)` 动态调整 | `ExpandableGlassMenu<Content, Label>: Animatable` 通用组件 |
| 工具栏形态 | 折叠/展开时元素数量变化（3→5）+ 圆角变化 + 间距变化 | 折叠=圆形触发器，展开=圆角矩形容器（形态完全不同）|
| 代码可复用性 | 低（与具体 `NoteView` 紧耦合）| 高（通用 View, Animatable 组件）|

## Open Questions

1. 原文的 `@Environment(\.keyboardFrame)` 到底是自定义 Environment Key、LLM 幻觉，还是某个未公开/已下线的 API？Apple 文档站 2026-12-23 查不到该符号。^[ambiguous]
2. ZStack 路径在 `TextEditor` 不可滚动时（如短文本）视觉效果可接受，但**仅当编辑器内容高度 ≤ 屏幕可视区时**。长文本编辑器一定失败。原文未明确这个边界条件。^[inferred]

## 源未覆盖（勿当结论用）

以下断言在 2026-12-23 抓取的 volcengine 原文（HTML + JSON-LD）与 Apple 文档 JSON 中**找不到依据**：

- 「iOS 17+：`GeometryReader { proxy in proxy.keyboardLayoutGuide }`」——`GeometryProxy` 上没有 `keyboardLayoutGuide`（文档 404）；该属性属于 `UIView`，且是 iOS 15.0+ 而非 17+。
- 「原文最近更新时间 2026.04.23」——页面底部 `最近更新时间：2026.04.23 12:03:52` 是站点页脚字段，文章本身的 `datePublished` 是 `2026-03-26`。
- 原文的「最终效果验证」段是作者自述，仓库/视频里没有可复现的验证材料；「完全复刻 Notes app」属于作者主张，不是可核实事实。

## 相关页面

- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] — **核心反模式对照**：明确反对本页 ZStack offset 路径
- [[references/kavsoft-swiftui-custom-keyboard-toolbar]] — 同主题 Kavsoft 教程（safeAreaInset + 自建 Animatable 组件路径）
- [[projects/dayfold/skills/entry-editor-image-dirty-tracking]] — dayfold 编辑器的图片脏标记 skill，与本主题（编辑器底部工具栏）相关
- [[projects/dayfold/dayfold]] — dayfold 项目主页
