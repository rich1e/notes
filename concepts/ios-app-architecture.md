---

title: iOS 架构模式
category: concepts
tags:
  - ios
  - swiftui
  - app-architecture
  - state-management
relationships:
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
  - target: "[[misc/web-github-com-gsdios-sdautolayout]]"
    type: related_to
sources:
  - "buckets/books/iOS 17 App Development for Beginners Get started with iOS app development using Swift 5.9, SwiftUI, and Xcode 15 (Arpit Kulsreshtha) (z-library.sk, 1lib.sk, z-lib.sk).epub"
created: 2026-07-01T00:00:00Z
updated: 2026-12-23T02:15:18Z
summary: iOS 主流架构模式对比：MVC（UIKit 默认）、MVP、MVVM（SwiftUI 推荐）、VIPER（大型项目）、MVI 与 Redux（单向数据流）、架构评估维度与三层分层，及反模式速查。
base_confidence: 0.86
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: core
provenance:
  extracted: 0.80
  inferred: 0.20
  ambiguous: 0.00
---

# iOS 架构模式

## MVC（Model-View-Controller）

UIKit 的**默认架构**，Apple 官方推荐用于 Storyboard 开发。

```
Model ←→ Controller ←→ View
```

- **Model**：数据与业务逻辑（struct/class）
- **View**：UIView、XIB、Storyboard
- **Controller**：UIViewController，协调 Model 与 View

**痛点**：Controller 过重（Massive View Controller），难以测试；View 与 Controller 紧耦合。

书 ch6 明确指出 iOS 17 的整体架构就建立在 MVC 之上；ch16 的选择题答案也把 MVC 列为「Apple 传统支持的架构」。

## MVP（Model-View-Presenter）

MVP 把 `UIViewController` 子类当作 **View**，而不是 Presenter——这是它与 MVC 的关键差别。

- **Presenter** 持有 UI 业务逻辑，接收来自 View 的全部调用
- Presenter 与 View 通过接口通信，View 可以在单元测试里被 mock 掉
- 代价：**可测试性极好，但开发速度慢**，因为数据与事件绑定要手写

## MVVM（Model-View-ViewModel）

SwiftUI 与 Combine 的**天然搭档**，[[projects/dayfold/dayfold|dayfold]] 采用此架构。

```
Model ← ViewModel → View（双向绑定）
```

- **Model**：纯数据（Core Data NSManagedObject、API 响应 struct）
- **ViewModel**：`ObservableObject`，持有 `@Published` 属性，处理业务逻辑
- **View**：SwiftUI View，通过 `@ObservedObject`/`@StateObject` 绑定 ViewModel

```swift
class PostViewModel: ObservableObject {
    @Published var posts: [Post] = []
    @Published var isLoading = false

    func fetchPosts() async {
        isLoading = true
        posts = await PostService.shared.fetchAll()
        isLoading = false
    }
}

struct PostListView: View {
    @StateObject var viewModel = PostViewModel()

    var body: some View {
        List(viewModel.posts) { post in PostRow(post: post) }
            .task { await viewModel.fetchPosts() }
    }
}
```

**优势**：可测试（ViewModel 不依赖 UI）；SwiftUI 双向绑定原生支持。  
**参见**：[[projects/dayfold/concepts/architecture-overview]]

## VIPER

适合**大型复杂项目**，职责划分极细：

| 层 | 职责 |
|---|---|
| **V**iew | 只负责展示，无逻辑 |
| **I**nteractor | 业务逻辑 |
| **P**resenter | View ↔ Interactor 的协调者 |
| **E**ntity | 数据模型 |
| **R**outer | 导航/路由 |

优势：各层可独立测试，职责单一。  
缺点：样板代码量大，小项目过度设计。

书 ch16 把 VIPER 称为 **Clean architecture**，并强调 Interactor 依赖的 Services / Managers 属于**外部依赖**，不算 VIPER 模块的一部分。

## MVI（Model-View-Intent）

源自 Android 的响应式模式，iOS 同样可用。职责分离成一条固定回路：

```
View（发送 intent）→ ViewModel（更新 Model，emit 新 state）→ View（渲染）
```

- **Model**：App 当前状态的 struct/class（如 `struct CounterModel { var count: Int }`）
- **View**：只渲染状态，不含业务逻辑
- **ViewModel**：处理 intent、更新 model；SwiftUI 下遵从 `ObservableObject` + `@Published`，UIKit 下用 `NSObject` + KVO

## Redux（单向数据流）

受 React/Flux 启发，适合状态复杂的 App：

```
Action → Reducer → Store(State) → View → Action（循环）
```

- **State**：单一不可变状态树
- **Action**：描述"发生了什么"的 enum
- **Reducer**：纯函数 `(State, Action) -> State`

```swift
enum AppAction {
    case incrementCounter
    case setUsername(String)
}

struct AppState {
    var counter = 0
    var username = ""
}

func reducer(state: AppState, action: AppAction) -> AppState {
    var newState = state
    switch action {
    case .incrementCounter:   newState.counter += 1
    case .setUsername(let n): newState.username = n
    }
    return newState
}
```

常用库：`TCA`（The Composable Architecture）、`ReSwift`。

书 ch16 用 **ReSwift** 演示：Store 放在 `AppDelegate` 随 App 启动创建，ViewController 遵从 `StoreSubscriber` 订阅 store，状态变化通过 `newState(state:)` 回调推给订阅者；订阅者只挑选自己关心的子状态（例如计时器视图只订阅 timer state），无关状态变化不会通知它。

## 架构评估维度与分层

评估一个架构看三个参数：**distribution（职责分布）**、**testability（可测试性）**、**ease of use（易用性）**。大型可扩展项目会把易用性排在最后。

移动客户端架构的三个基础层：

| 层 | 内容 |
|---|---|
| **Presentation layer** | 用户直接接触的 UI 组件与布局 |
| **Business layer** | 业务实体、流程与组件；承载日志、缓存、校验等技术性工作 |
| **Data layer** | 数据工具、service agent、数据访问组件；是业务层与表现层的基础 |

书 ch16 的结论：**MVVM 只在表现层内部做关注点分离**，而 Clean architecture 把代码拆成可测试、可复用、可理解的模块层，并且**与 TDD 天然契合**（项目可测试、层可替换）。

## iOS 17 系统分层（书 ch6）

ch6 讲的「架构」是操作系统分层，与上面的 App 架构模式是两个层面：

```
Apps → Cocoa Touch → Media → Core Services → Core OS → Hardware
```

- **Core OS**：kernel、驱动、固件，管理硬件资源
- **Core Services**：Core Foundation、Core Location 等基础系统服务
- **Media**：音频、视频、图形框架，硬件加速
- **Cocoa Touch**：UIKit、触摸输入、多任务、无障碍与本地化

ch6 点名的关键框架：Foundation、UIKit、Core Animation、Core Data、Core Graphics、Core ML、ARKit（`ARSession` / `ARConfiguration` / `ARAnchor` / `ARSCNView` / `ARSKView`）、Core Bluetooth、Core NFC、WidgetKit、WeatherKit、RoomPlan、ActivityKit、TipKit、WorkoutKit。

## 架构对比速查

| 维度 | MVC | MVVM | VIPER | Redux |
|---|---|---|---|---|
| 复杂度 | 低 | 中 | 高 | 高 |
| 可测试性 | 低 | 高 | 高 | 高 |
| SwiftUI 适配 | 差 | 原生 | 可用 | 可用 |
| 适用规模 | 小型 | 中型 | 大型 | 状态复杂 |
| 学习曲线 | 平缓 | 中等 | 陡峭 | 中等 |

（MVP 与 MVI 未列入原表：MVP 可测试性高于 MVC，但手写绑定让易用性低于 MVVM；MVI 与 Redux 同属单向数据流，评估维度接近。）

## 常见反模式

- **Massive View Controller**：把所有逻辑堆在 ViewController，违反单一职责
- **Service Locator 滥用**：隐式依赖，难以测试
- **Singleton 滥用**：全局状态难以追踪，循环引用风险
- **直接在 View 层调用网络**：跳过 ViewModel/Presenter，耦合 UI 与 IO

详细反模式速查参见 [[references/ios-design-patterns]]。

## 关联页面

- [[concepts/swiftui-framework]] — SwiftUI 状态管理
- [[concepts/swift-concurrency]] — async/await 与架构
- [[projects/dayfold/concepts/architecture-overview]] — dayfold 实际 MVVM 架构
- [[references/ios-design-patterns]] — 23 种设计模式分类
- [[entities/ios17-app-development-book]] — 来源书籍

## 相关
- [[misc/web-github-com-gsdios-sdautolayout|SDAutoLayout]] — UIKit 时代的链式 AutoLayout DSL,SwiftUI 声明式布局的前身

- [[ios-data-persistence]] — ios-data-persistence
- [[synthesis/programming-pattern-categories × ios-app-architecture]] — 架构层如何与代码级模式互补
