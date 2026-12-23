---
title: iOS 设计模式速查
category: references
tags: [ios, app-architecture, swift]
sources:
  - "buckets/books/iOS 17 App Development for Beginners Get started with iOS app development using Swift 5.9, SwiftUI, and Xcode 15 (Arpit Kulsreshtha) (z-library.sk, 1lib.sk, z-lib.sk).epub"
created: 2026-07-01T00:00:00Z
updated: 2026-12-23T02:15:18Z
summary: iOS/Swift 设计模式速查：GoF 23 种模式（创建型 5 / 结构型 7 / 行为型 11）+ iOS 反模式清单。书 ch16 只覆盖其中 14 种（5/4/5）与 7 个反模式，其余为 GoF 补充。
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: core
provenance:
  extracted: 0.78
  inferred: 0.22
  ambiguous: 0.00
---

# iOS 设计模式速查

**来源口径**：书 ch16 只讲 **14 种**——创建型 5（Prototype / Factory / Abstract factory / Builder / Singleton）、结构型 4（Facade / Adapter / Bridge / Decorator）、行为型 5（Template / State / Observer / Mediator / Iterator）。本页补齐了 GoF 的其余 9 种（结构型 Composite / Proxy / Flyweight，行为型 Delegate / Strategy / Command / Chain of Responsibility / Memento / Visitor），标注为 `^[GoF 补充，书未覆盖]`。

## 创建型模式（Creational）— 如何创建对象

### Singleton（单例）

确保类只有一个实例，提供全局访问点：

```swift
class CoreDataStack {
    static let shared = CoreDataStack()
    private init() {}
}
// 使用：CoreDataStack.shared.context
```

iOS 中大量使用：`URLSession.shared`、`UserDefaults.standard`、`NotificationCenter.default`。

### Factory Method（工厂方法）

定义创建对象的接口，子类决定实例化哪个类：

```swift
protocol ViewControllerFactory {
    func makeDetailViewController(for item: Item) -> UIViewController
}
```

### Abstract Factory（抽象工厂）

创建一系列相关对象，无需指定具体类。常用于主题/样式切换。

### Builder（构建者）

分步构建复杂对象：

```swift
struct AlertBuilder {
    private var title: String = ""
    private var message: String = ""
    private var actions: [UIAlertAction] = []

    func title(_ t: String) -> AlertBuilder { var b = self; b.title = t; return b }
    func message(_ m: String) -> AlertBuilder { var b = self; b.message = m; return b }
    func action(_ a: UIAlertAction) -> AlertBuilder { var b = self; b.actions.append(a); return b }

    func build() -> UIAlertController {
        let alert = UIAlertController(title: title, message: message, preferredStyle: .alert)
        actions.forEach { alert.addAction($0) }
        return alert
    }
}
```

### Prototype（原型）

通过克隆现有对象创建新对象。Swift `Codable` 的 encode→decode 是一种原型式复制。

---

## 结构型模式（Structural）— 如何组合对象

书 ch16 结构型只有 4 种：Facade、Adapter、Bridge、Decorator。下面 Composite / Proxy / Flyweight 为 GoF 补充。

### Adapter（适配器）

将现有接口转换为客户端期望的接口：

```swift
// UIViewRepresentable 就是 Adapter：将 UIKit 视图适配为 SwiftUI View
struct MapViewRepresentable: UIViewRepresentable {
    func makeUIView(context: Context) -> MKMapView { MKMapView() }
    func updateUIView(_ mapView: MKMapView, context: Context) {}
}
```

### Decorator（装饰器）

动态为对象添加职责，SwiftUI 的修饰符链即装饰器模式：

```swift
Text("Hello")
    .bold()
    .foregroundColor(.blue)
    .padding()
```

### Facade（外观）

为子系统提供统一的简洁接口：

```swift
class MediaManager {
    private let camera = CameraController()
    private let storage = PhotoStorage()
    private let processor = ImageProcessor()

    func captureAndSave() {
        let image = camera.capture()
        let processed = processor.process(image)
        storage.save(processed)
    }
}
```

### Composite（组合）

将对象组合成树形结构，统一处理单个对象与组合：SwiftUI 的 `View` 体系就是 Composite。^[GoF 补充，书未覆盖]

### Proxy（代理）

为对象提供代理/占位符控制访问：^[GoF 补充，书未覆盖]

```swift
// Lazy 加载代理
class LazyImageLoader {
    private var image: UIImage?
    func loadIfNeeded() -> UIImage {
        if image == nil { image = fetchFromNetwork() }
        return image!
    }
}
```

### Bridge（桥接）

将抽象部分与实现部分分离，使二者可以独立变化。

### Flyweight（享元）

共享大量细粒度对象：`UITableViewCell` 的重用池（`dequeueReusableCell`）。^[GoF 补充，书未覆盖]

---

## 行为型模式（Behavioral）— 如何通信和协作

书 ch16 行为型只有 5 种：Template、State、Observer、Mediator、Iterator。下面 Delegate / Strategy / Command / Chain of Responsibility / Memento / Visitor 为 GoF 补充。

### Observer（观察者）

一对多依赖关系，状态变化通知所有观察者：

```swift
// NotificationCenter（传统方式）
NotificationCenter.default.addObserver(self, selector: #selector(handle),
    name: UIApplication.didBecomeActiveNotification, object: nil)

// Combine/SwiftUI（现代方式）
@Published var items: [Item] = []   // items 变化时自动通知订阅者
```

### Delegate（委托）

协议委托是 iOS 中最常见的通信模式：^[GoF 补充，书未覆盖]

```swift
protocol TableDataDelegate: AnyObject {
    func didSelectRow(at index: Int)
}

class TableView {
    weak var delegate: TableDataDelegate?
    func userTappedRow(at index: Int) {
        delegate?.didSelectRow(at: index)
    }
}
```

**弱引用 delegate** 防止循环引用。

### Strategy（策略）

定义算法族，封装可互换：^[GoF 补充，书未覆盖]

```swift
protocol SortStrategy {
    func sort(_ array: [Int]) -> [Int]
}

class BubbleSort: SortStrategy { func sort(_ a: [Int]) -> [Int] { /* ... */ } }
class QuickSort: SortStrategy  { func sort(_ a: [Int]) -> [Int] { /* ... */ } }

class Sorter {
    var strategy: SortStrategy = QuickSort()
    func sort(_ array: [Int]) -> [Int] { strategy.sort(array) }
}
```

### Command（命令）

将请求封装为对象，支持撤销/重做：^[GoF 补充，书未覆盖]

```swift
protocol Command { func execute(); func undo() }
class TextEditor {
    private var history: [Command] = []
    func execute(_ cmd: Command) { cmd.execute(); history.append(cmd) }
    func undoLast() { history.popLast()?.undo() }
}
```

### Template Method（模板方法）

在父类定义算法骨架，子类重写特定步骤：`viewDidLoad` / `viewWillAppear` 体系。

### Iterator（迭代器）

Swift `Sequence` 协议实现迭代器模式。

### Chain of Responsibility（责任链）

请求沿链传递直到被处理：UIKit 的 **Responder Chain** 即此模式。^[GoF 补充，书未覆盖]

### State（状态）

对象在内部状态改变时改变行为：

```swift
enum CallState { case idle, ringing, active, onHold }
// 参见 xk-ai-talk-desk-ui 的坐席状态机
```

### Mediator（中介者）

用中间对象封装一组对象的交互：`NotificationCenter` 充当中介者角色。

### Memento（备忘录）

保存/恢复对象状态：iOS `UndoManager`。^[GoF 补充，书未覆盖]

### Visitor（访问者）

在不修改类的情况下增加新操作：Swift `extension` 是一种类似机制。^[GoF 补充，书未覆盖]

---

## iOS 常见反模式

| 反模式 | 症状 | 解决思路 |
|---|---|---|
| Massive View Controller | VC 超过 500 行，包含网络/数据/UI 逻辑 | 提取 ViewModel、Service、Repository |
| Singleton 滥用 | 全局状态难追踪，单元测试困难 | 依赖注入替代 |
| Pyramid of Doom | 多层嵌套回调（Callback Hell） | async/await + Swift Concurrency |
| Retain Cycle | 内存泄漏，对象无法释放 | `[weak self]` 捕获列表 |
| Force Unwrap 泛滥 | `!` 遍布代码，运行时崩溃 | 可选绑定、guard let、`??` 默认值 |
| Magic Number | 代码中硬编码数字/字符串 | 命名常量、枚举、Config 文件 |
| God Object | 一个类知道太多/做太多 | 拆分职责，遵循单一职责原则 |

### 书 ch16 的反模式清单

ch16 列了 7 个反模式（正文写「mainly five」，实际列了 7 个；其中 Spaghetti 只列名、未展开）：

- **God Object**：知道太多、做太多的对象，常充当整个代码的中心枢纽，导致高耦合。对策：封装、关注点分离、单一职责原则
- **Singleton 反模式**：单例用不好会造成类间紧耦合、难以测试、扩展时成为瓶颈、牵一发动全身。对策：谨慎使用，先确认它真是合适解法
- **Blob**：缺乏模块化、灵活性与复用性的单体设计，一个巨大类/模块承载大量功能且职责边界模糊。对策：拆成职责清晰的小组件
- **Spaghetti**（书只列名，未展开）
- **Golden Hammer**：团队对单一方案或工具过度依赖，对所有问题都用它，即使并不合适。后果是技术债累积、方案过时。对策：保持开放，定期重新评估工具
- **Boat Anchor**：组织被过时或笨重的遗留系统/流程/技术拖住，效率下降、成本上升、敏捷性受限，还可能形成抗拒变化的文化。对策：定期评估并淘汰
- **Dead Code**：不再使用或不再相关的代码。占用空间与内存、拖慢性能、让代码库难读，还可能藏着可被利用的旧漏洞。对策：定期 review 清理，配合清晰文档避免重复或遗留

ch16 的判断口径：**过度使用任何模式都会让它变成反模式**（选择题答案指向 Singleton 与 Golden Hammer）。

---

## 关联页面

- [[concepts/ios-app-architecture]] — MVC/MVVM/VIPER/Redux 架构模式
- [[concepts/arc-memory-management]] — Retain Cycle 解决方案
- [[concepts/swift-concurrency]] — 取代 Callback Hell
- [[entities/ios17-app-development-book]] — 来源书籍

## 相关

- [[synthesis/battle-tested-patterns × ios-design-patterns]] — GoF 对象模式与代码级数据生命周期模式的互补
