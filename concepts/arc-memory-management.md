---
title: ARC 与内存安全
category: concepts
tags: [swift, memory, ios]
sources:
  - "buckets/books/iOS 17 App Development for Beginners Get started with iOS app development using Swift 5.9, SwiftUI, and Xcode 15 (Arpit Kulsreshtha) (z-library.sk, 1lib.sk, z-lib.sk).epub"
created: 2026-07-01T00:00:00Z
updated: 2026-12-23T02:15:18Z
summary: Swift ARC（自动引用计数）工作原理、强/弱/无主引用解决循环引用、内存冲突检测（独占访问规则）。
base_confidence: 0.88
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
provenance:
  extracted: 0.92
  inferred: 0.08
  ambiguous: 0.00
relationships:
  - target: "[[skills/ios-networking]]"
    type: related_to
  - target: "[[skills/ios-multithreading]]"
    type: related_to
  - target: "[[synthesis/arc-memory-management × swift-concurrency]]"
    type: related_to

  - target: "[[references/cs193p-spring-2025]]"
    type: related_to
  - target: "[[references/ios-design-patterns]]"
    type: related_to
  - target: "[[projects/dayfold/dayfold]]"
    type: related_to
---

# ARC 与内存安全

## ARC 工作原理

**Automatic Reference Counting（ARC）** 是 Swift 的内存管理机制。它不是垃圾回收（GC），而是在**编译期**插入 retain/release 调用。

- 每个 class 实例有一个引用计数（reference count）
- 创建强引用时计数 +1，引用释放时 -1
- 计数归零时，实例被销毁（调用 `deinit`）
- **仅适用于引用类型（class）**；struct/enum 是值类型，由栈管理

```swift
class Student {
    let name: String
    init(name: String) { self.name = name; print("\(name) initialized") }
    deinit { print("\(name) deinitialized") }
}

var ref1: Student? = Student(name: "Alice")  // count = 1
var ref2 = ref1                              // count = 2
ref1 = nil                                   // count = 1（未释放）
ref2 = nil                                   // count = 0 → deinit
```

## 循环引用（Strong Reference Cycle）

两个对象互相持有强引用，导致计数永远无法归零，产生**内存泄漏**。

```swift
class Student {
    var scholarship: Scholarship?
    deinit { print("Student deinitialized") }
}
class Scholarship {
    var awardedTo: Student?       // ⚠️ 双向强引用 = 循环
    deinit { print("Scholarship deinitialized") }
}
```

### 解法一：weak 引用

`weak` 引用不增加引用计数，当对象被释放时自动置为 `nil`。

- **适用**：被引用对象生命周期比持有者短（或相等）
- **必须声明为 `var Optional`**

```swift
class CreditCard {
    weak var customer: Customer?   // 弱引用，不阻止 Customer 释放
}
```

### 解法二：unowned 引用

`unowned` 引用也不增加引用计数，但假设对象**始终非 nil**（不安全解包）。

- **适用**：被引用对象生命周期与持有者相同或更长
- 访问已释放对象会触发运行时崩溃
- ARC **永远不会**把 `unowned` 引用置为 `nil`，所以它不能声明为可选类型

```swift
class Country {
    let capital: City!
}
class City {
    unowned let country: Country   // 城市不会比国家存活更久
}
```

### 解法二变体：unowned optional 引用

类类型的可选引用也可以标为 `unowned`。它与 `weak` 的用法相同，区别在于 ARC 不会替你置 `nil`——**由你保证它要么指向有效对象、要么被显式设为 `nil`**。

### 解法三：闭包中的 [weak self] / [unowned self]

闭包捕获 `self` 会产生循环引用，用捕获列表打破：

```swift
class ViewController {
    var completionHandler: (() -> Void)?

    func setup() {
        completionHandler = { [weak self] in     // 打破循环
            guard let self = self else { return }
            self.updateUI()
        }
    }
}
```

### 捕获列表（Capture List）语法

捕获列表写在闭包参数之前，用方括号括起、逗号分隔，每一项把 `weak`/`unowned` 与一个引用配对：

```swift
closure = { [weak self] in
    guard let strongRef = self else { return }
    // 用 strongRef 做事
}

// 也可以捕获普通变量，捕获的是当时的值
var value = 10
let incrementer = { [value] in
    value += 1
    print(value)
}
incrementer()   // 11
incrementer()   // 12
```

闭包是**引用类型**，所以「类实例 ↔ 闭包属性」和「两个类实例」是同一类循环引用问题，只是换成了一方是闭包。

## 内存冲突（Memory Safety）

Swift 在编译期和运行期检测**内存独占访问（exclusive access）**冲突。

### 冲突的判定条件

判断一次内存访问要看三个维度：**访问时长**、**内存位置**、**读还是写**。两次访问同时满足以下三条即为冲突：

1. 至少其中一次是**写访问**（或非原子访问）
2. 两者访问**同一内存地址**
3. 两者的**时间帧相交**

访问分两种时长：

- **瞬时访问（instantaneous）**：从开始到结束之间不可能插入其他代码；两次瞬时访问不可能同时发生
- **长期访问（long-term）**：其他代码可以在它开始之后、结束之前运行——这段时间叫 **overlap**；长期访问既会与瞬时访问相撞，也会与其他长期访问相撞

### 三种冲突模式

书 ch5 归纳为三类：**in-out 参数**、**方法内的 self**、**属性**。

### in-out 参数冲突

函数的 in-out 参数在整个调用期间都处于长期写访问状态（从所有非 in-out 实参求值完成后开始，贯穿整个函数调用）。因此即使作用域允许，也不能在调用期间访问原变量：

```swift
var total = 0
func increment(_ value: inout Int, by amount: Int) {
    value += amount
}
// ⚠️ 错误：同一变量作为 inout 传入同时读取
// increment(&total, by: total)  // 访问冲突
```

在 in-out 期间把同一变量交给另一个队列读取，会触发运行时致命错误：

```swift
func modifyArray(array: inout [Int]) {
    array[0] = 100
    DispatchQueue.global(qos: .background).async {
        print(array[0])   // fatal error: conflicting accesses to In-Out parameter 'array'
    }
}
```

### 方法内的 self 冲突

结构体的 `mutating` 方法在调用期间对 `self` 持有写访问。若方法又把 `self` 以 in-out 形式传给另一个函数（或把另一个 in-out 参数指向自身属性），就会冲突：

```swift
extension Student {
    mutating func shareHealth(with classmate: inout Student) {
        balance(&classmate.health, &health)
    }
}

jane.shareHealth(with: &john)   // ✅
jane.shareHealth(with: &jane)   // ❌ 对 self 的冲突访问
```

### 多线程属性访问冲突

结构体、元组、枚举都是值类型，改动任何一部分就等于改动整个值，所以读写任一属性都要访问整个值。两个写者同时碰同一块属性即冲突：

```swift
var person1 = Person(name: "Alice", age: 30)
DispatchQueue.global().async { person1.age = 35 }   // ⚠️ 另一线程正在改
print(person1.age)
```

书 ch5 给的解法是用 `DispatchGroup` 同步对属性的访问（ch14 展开讲）；现代写法用 `actor`，参见 [[concepts/swift-concurrency]]。

## 值类型 vs 引用类型

| 特性 | struct（值类型） | class（引用类型） |
|---|---|---|
| 内存位置 | 栈（通常）| 堆 |
| 赋值行为 | 复制 | 共享引用 |
| ARC 管理 | 不需要 | 需要 |
| 继承 | 不支持 | 支持 |
| `deinit` | 无 | 有 |

SwiftUI 推荐**值类型优先**：View、Model 用 struct；ViewModel/Service 用 class。

## 关联页面

- [[concepts/swift-fundamentals]] — Swift 语言基础
- [[concepts/swift-concurrency]] — Actor 解决多线程内存冲突
- [[projects/dayfold/concepts/core-data-cloudkit-fallback]] — CoreData 对象是引用类型
- [[entities/ios17-app-development-book]] — 来源书籍
- [[skills/ios-multithreading]] — iOS 多线程
- [[skills/ios-networking]] — iOS 网络编程

## 相关

- [[references/cs193p-spring-2025]] — Stanford CS193P Spring 2025 课程参考：Paul Hegarty 主讲，6周叙事式 App 开发 + 5次作业 + 3周自选项目，Sw
- [[references/ios-design-patterns]] — iOS/Swift 设计模式速查：创建型（5种）、结构型（7种）、行为型（11种）GoF 23种模式 + iOS 常见反模式清单。
- [[projects/dayfold/dayfold]] — >-
