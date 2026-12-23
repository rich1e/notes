---

title: Swift 并发
category: concepts
tags:
  - ios
  - swift
  - concurrency
relationships:
  - target: "[[projects/dayfold/dayfold]]"
    type: uses
  - target: "[[synthesis/arc-memory-management × swift-concurrency]]"
    type: related_to
sources:
  - "buckets/books/iOS 17 App Development for Beginners Get started with iOS app development using Swift 5.9, SwiftUI, and Xcode 15 (Arpit Kulsreshtha) (z-library.sk, 1lib.sk, z-lib.sk).epub"
created: 2026-07-01T00:00:00Z
updated: 2026-12-23T02:15:18Z
summary: Swift 5.5+ 结构化并发：async/await、异步序列、Task/TaskGroup/Task.detached、协作式取消、Actor 数据隔离、Sendable 跨并发域传递、MainActor UI 更新、与 GCD 的对比。
base_confidence: 0.88
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: core
provenance:
  extracted: 0.88
  inferred: 0.12
  ambiguous: 0.00
---

# Swift 并发

Swift 5.5（iOS 15+）引入**结构化并发**模型，取代回调地狱和手动 GCD 调度。

Swift 的并发架构建立在线程之上，但**你不直接接触线程**：异步函数可以释放当前线程让别的异步函数使用，恢复执行时 Swift **不保证**它跑在哪个线程上。

## async/await

`async` 标记异步函数，`await` 暂停当前函数等待异步结果（不阻塞线程）：

```swift
func fetchUser(id: Int) async throws -> User {
    let url = URL(string: "https://api.example.com/users/\(id)")!
    let (data, _) = try await URLSession.shared.data(from: url)
    return try JSONDecoder().decode(User.self, from: data)
}

// 调用方
Task {
    do {
        let user = try await fetchUser(id: 42)
        print(user.name)
    } catch {
        print("Error: \(error)")
    }
}
```

挂起点**永远是显式的**：只有调用另一个异步方法时执行流才会暂停，不存在隐式或抢占式挂起，所以每个潜在挂起点都标 `await`。

### 异步序列（Asynchronous Sequence）

集合元素不是一次性就绪时，可以逐个等待：

```swift
import Foundation

let handle = FileHandle.standardInput
for try await line in handle.bytes.lines {
    print(line)
}
```

## Task

`Task` 是并发工作的基本单元：

```swift
// 创建非结构化任务
let task = Task {
    return await expensiveComputation()
}
let result = await task.value   // 等待结果

// 取消任务
task.cancel()

// Task.sleep（非阻塞）
try await Task.sleep(nanoseconds: 1_000_000_000)  // 1秒
```

**Task 优先级**：`.high / .medium / .low / .background / .utility / .userInitiated`

### 结构化 vs 非结构化

任务形成层级：每个任务有唯一父任务，可以有子任务。`async let` 会替你创建子任务；`withTaskGroup` 让你自己建任务组。Swift 因此能自动传播取消，并在编译期发现一部分错误。

非结构化任务没有父任务，你对它的正确性负全责：

```swift
// 在当前 actor 上执行
let handle = Task { await add(newContact, to: "Office Group") }
let result = await handle.value

// detached task：不关联当前 actor
let detached = Task.detached(priority: .background) { await heavyWork() }
```

### 协作式取消

取消是**协作式**的：任务在执行的关键点上自己检查是否已被取消，然后按任务性质选择：

- 抛 `CancellationError`
- 返回 `nil` 或空集合
- 返回已完成的部分结果

```swift
try Task.checkCancellation()      // 已取消则抛 CancellationError
if Task.isCancelled { return }    // 或只读检查
task.cancel()                     // 手动向子任务传播取消
```

例如下载图库的任务被取消后，应当中止下载并关掉网络。

## TaskGroup（并发执行多个任务）

```swift
func fetchAllUsers(ids: [Int]) async throws -> [User] {
    try await withThrowingTaskGroup(of: User.self) { group in
        for id in ids {
            group.addTask { try await fetchUser(id: id) }
        }
        var users: [User] = []
        for try await user in group {
            users.append(user)
        }
        return users
    }
}
```

`withTaskGroup`（不抛错）/ `withThrowingTaskGroup`（可抛错）。

## async let（并发绑定）

同时启动多个异步操作，然后等待所有结果：

```swift
async let profile = fetchProfile(userId: 1)
async let posts   = fetchPosts(userId: 1)
async let friends = fetchFriends(userId: 1)

// 等待所有三个并发任务完成
let (p, po, f) = try await (profile, posts, friends)
```

**await 还是 async let？**

- 后续代码依赖该异步函数的输出 → 用 `await`，任务按顺序完成
- 不需要立刻用输出 → 用 `async let`，任务可以并发

两种写法都允许其他代码在暂停期间继续运行，也可以在同一段代码里混用。

## Actor（数据隔离）

`actor` 是引用类型，内置**互斥访问保护**，消除数据竞争：

```swift
actor BankAccount {
    private var balance: Double = 0

    func deposit(_ amount: Double) {
        balance += amount
    }

    func getBalance() -> Double {
        return balance
    }
}

let account = BankAccount()
await account.deposit(100)         // 跨 actor 调用必须 await
let bal = await account.getBalance()
```

actor 是**引用类型**，初始化语法与 struct/class 相同。actor 内部访问自己的属性**不需要** `await`；从外部访问属性或方法才需要。

actor 只允许同一时刻一个任务访问其可变状态——这样可以避免「不变量被短暂打破」的读脏数据：例如更新时先 append 了测量值、还没更新最大值，另一段代码若插进来读就会读到不一致的状态。actor 保证更新过程中没有挂起点时，外部代码无法插入。

## Sendable（跨并发域传递）

`Sendable` 标记一个类型可以安全地跨并发域传递（作为任务返回值，或作为 actor 方法的实参）。它没有编码约束，只有语义约束。类型可以是 `Sendable` 的三种情形：

1. 值类型，且可变状态由其他 sendable 数据构成（只含 sendable 属性的 struct、只含 sendable 关联值的 enum）
2. 没有可变状态，且不可变状态由其他 sendable 数据构成
3. 类型内部自行保护可变状态——例如标注 `@MainActor` 的类，或在固定线程/队列上串行化属性访问的类

```swift
struct TempMeasuring: Sendable {
    var measurement: Int
}
```

只含 sendable 属性、且未标 `public` 或 `@usableFromInline` 的 struct / enum 会**自动**成为 sendable。

### @MainActor

`@MainActor` 保证代码在主线程执行，常用于 UI 更新：

```swift
@MainActor
class ViewModel: ObservableObject {
    @Published var items: [Item] = []

    func loadData() async {
        let fetched = await fetchItems()
        items = fetched          // 自动在主线程更新
    }
}

// 从任意上下文切换到主线程
await MainActor.run {
    self.label.text = "Done"
}
```

书 ch9 的补充：`@MainActor` 用主队列执行任务，标注后该类型的所有方法都自动跑在 main actor 上，对 `ObservableObject` 这类会改动 UI 的类型尤其有用。

## 与 GCD 对比

| 特性 | GCD (DispatchQueue) | Swift Concurrency |
|---|---|---|
| 语法 | 回调嵌套 | async/await 线性 |
| 错误处理 | 复杂 | `throws` / `try await` |
| 取消 | 无原生支持 | `Task.cancel()` + `Task.checkCancellation()` |
| 数据安全 | 手动 (`DispatchBarrier`) | `actor` 内置保证 |
| 最低支持 | iOS 8+ | iOS 15+ |

GCD 仍有用武之地（如与 C 库集成、iOS 14 及以下兼容），参见 [[skills/ios-multithreading]]。

## 与 Combine 的关系

Swift Concurrency 可与 Combine 互操作：

```swift
// Publisher 转 async 序列
for await value in publisher.values {
    print(value)
}
```

## 关联页面

- [[concepts/swift-fundamentals]] — Swift 基础
- [[skills/ios-multithreading]] — GCD 多线程技巧
- [[skills/ios-networking]] — URLSession async/await 网络请求
- [[projects/dayfold/dayfold]] — dayfold 使用 async/await 加载数据
- [[entities/ios17-app-development-book]] — 来源书籍
- [[synthesis/swift-concurrency × swiftui-framework|Swift 并发 × SwiftUI]] — synthesis：状态包装器即并发边界
