---
title: iOS 网络编程
category: skills
tags: [ios, networking, swift]
sources:
  - "buckets/books/iOS 17 App Development for Beginners Get started with iOS app development using Swift 5.9, SwiftUI, and Xcode 15 (Arpit Kulsreshtha) (z-library.sk, 1lib.sk, z-lib.sk).epub"
created: 2026-07-01T00:00:00Z
updated: 2026-12-23T02:15:18Z
summary: iOS REST API 调用：HTTP 方法与消息结构、URLSession 三种 session 与四类 task、delegate、连接与服务器可达性检测（SCNetworkReachability）、Alamofire 及其生态、App Transport Security 配置。
base_confidence: 0.86
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
provenance:
  extracted: 0.88
  inferred: 0.12
  ambiguous: 0.00
relationships:
  - target: "[[concepts/swiftui-framework]]"
    type: related_to
  - target: "[[concepts/arc-memory-management]]"
    type: related_to

  - target: "[[references/ios-design-patterns]]"
    type: related_to
---

# iOS 网络编程

## REST 基础

REST（Representational State Transfer）是移动端与服务器通信的主流架构。

**HTTP 方法**：

| 方法 | 用途 | 是否有 Body |
|---|---|---|
| GET | 获取资源 | 否 |
| HEAD | 同 GET，但只取响应头、不取 body | 否 |
| POST | 创建资源 | 是 |
| PUT | 用请求负载替换目标资源的全部现有表示 | 是 |
| DELETE | 删除资源 | 否 |
| CONNECT | 建立到目标资源的隧道 | 否 |
| OPTIONS | 描述目标资源的通信选项 | 否 |
| TRACE | 沿到达目标资源的路径做回环测试 | 否 |

请求体只对会改变服务器状态的方法有意义；GET / HEAD / DELETE / OPTIONS 通常不带 body。

**常用内容类型**：JSON（最普遍，结构轻、人机都可读）、XML/XSLT、Binary（带附件时）、Plain text（无结构化数据时，很少用）。

**HTTP headers 四类**：

- **Request**：关于要获取的资源、或发起请求的客户端的附加信息
- **Response**：关于响应的附加信息，如位置、发出响应的服务器
- **Representation**：关于资源 body 的信息，如 MIME 类型、编码/压缩方式
- **Payload**：与表示无关的负载信息，如 Content-Length、传输编码

**编码**：多语言 App 用 UTF-8 编解码；URL 只能传 ASCII，非 ASCII 字符要转成 `%` + 两位十六进制，**URL 里不允许空格**。

## URLSession（原生）

### 基本 GET 请求

```swift
func fetchData(from urlString: String) async throws -> Data {
    guard let url = URL(string: urlString) else {
        throw URLError(.badURL)
    }
    let (data, response) = try await URLSession.shared.data(from: url)
    guard let http = response as? HTTPURLResponse,
          (200...299).contains(http.statusCode) else {
        throw URLError(.badServerResponse)
    }
    return data
}
```

### JSON 解码（Codable）

```swift
struct User: Codable {
    let id: Int
    let name: String
    let email: String
}

func fetchUser(id: Int) async throws -> User {
    let url = URL(string: "https://jsonplaceholder.typicode.com/users/\(id)")!
    let (data, _) = try await URLSession.shared.data(from: url)
    return try JSONDecoder().decode(User.self, from: data)
}
```

### POST 请求

```swift
func createPost(title: String, body: String) async throws -> Post {
    var request = URLRequest(url: URL(string: "https://api.example.com/posts")!)
    request.httpMethod = "POST"
    request.setValue("application/json", forHTTPHeaderField: "Content-Type")
    request.httpBody = try JSONEncoder().encode(["title": title, "body": body])

    let (data, _) = try await URLSession.shared.data(for: request)
    return try JSONDecoder().decode(Post.self, from: data)
}
```

### URLSession 配置

```swift
let config = URLSessionConfiguration.default
config.timeoutIntervalForRequest = 30
config.waitsForConnectivity = true   // 等待网络恢复
let session = URLSession(configuration: config)
```

### 三种 session

- **`shared`**：单例，不带 configuration 对象；最省事但最不灵活
- **`default`**：类似 shared 但可定制，可通过 delegate 渐进接收数据
- **`ephemeral`**：同 default，但不把缓存、cookie、凭据写入磁盘
- **`background`**：App 不在前台（甚至被挂起）时也能继续上传下载

### 四类 task

- **Data task**：收发内存中的 `Data`，适合短小的交互式请求
- **Upload task**：上传数据，App 未打开时也支持后台上传
- **Download task**：把数据下载成文件，支持后台下载
- **WebSocket task**：按 RFC 6455 的 WebSocket 协议经 TCP/TLS 收发消息

### URLSession delegate

一个 session 内的所有 task 共用一个 delegate，用来在特定事件发生时提供和收集信息：认证失败、服务器数据到达、数据可被缓存。实现 `URLSessionTaskDelegate` 的方法后，每个 task 都会回调 session 的 delegate；也可以给单个 task 装专属 delegate，在回调到达 session delegate 之前先拦截。

```swift
extension DownloadManager: URLSessionDownloadDelegate {
    func urlSession(_ session: URLSession, downloadTask: URLSessionDownloadTask,
                    didFinishDownloadingTo location: URL) { /* ... */ }

    func urlSession(_ session: URLSession, downloadTask: URLSessionDownloadTask,
                    didWriteData bytesWritten: Int64,
                    totalBytesWritten: Int64,
                    totalBytesExpectedToWrite: Int64) { /* 进度 */ }
}

extension DownloadManager: URLSessionTaskDelegate {
    func urlSession(_ session: URLSession, task: URLSessionTask,
                    didCompleteWithError error: Error?) { /* 收尾 */ }
}
```

`OperationQueue` 是 URLSession 的调度基础：它按优先级与就绪状态调用排队的 operation，**无论 operation 是同步还是异步都跑在非当前线程上**。

## 连接可达性检测

```swift
import SystemConfiguration

class Reachability {
    static func isConnectedToNetwork() -> Bool {
        var zeroAddress = sockaddr_in()
        zeroAddress.sin_len = UInt8(MemoryLayout<sockaddr_in>.size)
        zeroAddress.sin_family = sa_family_t(AF_INET)

        guard let reachability = withUnsafePointer(to: &zeroAddress, {
            $0.withMemoryRebound(to: sockaddr.self, capacity: 1) {
                SCNetworkReachabilityCreateWithAddress(nil, $0)
            }
        }) else { return false }

        var flags: SCNetworkReachabilityFlags = []
        SCNetworkReachabilityGetFlags(reachability, &flags)
        return flags.contains(.reachable) && !flags.contains(.connectionRequired)
    }
}
```

### 服务器可达性

网络通 ≠ 服务器活着。书 ch15 强调必须分开检查两层：

```swift
class func isServerConnectivityAvailable(webSiteToPing: String?,
                                         completionHandler: @escaping (Bool) -> Void) {
    // 1. 先确认设备有网
    guard isConnectedToNetwork() else {
        completionHandler(false)
        return
    }
    // 2. 再确认服务器能应答
    let webAddress = webSiteToPing ?? "https://www.example.com"
    guard let url = URL(string: webAddress) else {
        completionHandler(false)
        return
    }
    let task = URLSession.shared.dataTask(with: URLRequest(url: url)) { data, response, error in
        completionHandler(error == nil && response != nil)
    }
    task.resume()
}
```

## Alamofire（第三方库）

Alamofire 是 Swift HTTP 网络库，封装了 URLSession，语法简洁：

```swift
// 添加 SPM 依赖：https://github.com/Alamofire/Alamofire
import Alamofire

// GET 请求
AF.request("https://api.example.com/users")
    .validate(statusCode: 200..<300)
    .responseDecodable(of: [User].self) { response in
        switch response.result {
        case .success(let users):
            print("Fetched \(users.count) users")
        case .failure(let error):
            print("Error: \(error)")
        }
    }

// POST 请求
let parameters = ["username": "alice", "password": "secret"]
AF.request("https://api.example.com/login",
           method: .post,
           parameters: parameters,
           encoding: JSONEncoding.default)
    .responseDecodable(of: AuthResponse.self) { response in
        // handle response
    }
```

**Alamofire vs URLSession**：URLSession 无需外部依赖，适合简单场景；Alamofire 提供请求链式、自动重试、文件上传进度等高级功能。

Alamofire 自己**不实现 HTTP**，它封装的是 Foundation 的 URL Loading System（核心是 `URLSession` 与 `URLSessionTask` 子类）。

### HTTPHeaders 与参数编码

`HTTPHeaders` 是大小写不敏感、保留顺序的 header 名值对集合；默认 session 会自动带上 accept-encoding、accept-language、user-agent 等。

参数用遵从 `ParameterEncoder` 的类型编码后追加到 `URLRequest`，Alamofire 提供 `JSONParameterEncoder` 与 `URLEncodedFormParameterEncoder`：

```swift
let headers: HTTPHeaders = [
    "Authorization": "Bearer \(token)",
    "Accept": "application/json"
]

struct Login: Encodable {
    let email: String
    let password: String
}

AF.request("https://samplesiteurl.org/post",
           method: .post,
           parameters: Login(email: "test@test.test", password: "Password"),
           encoder: JSONParameterEncoder.default,
           headers: headers)
    .response { response in debugPrint(response) }
```

### validate() 语义

**无论响应内容如何，Alamofire 都把「请求完成」视为成功。** 只有在响应处理器之前加上 `validate()`，不满意的 status code 或 MIME type 才会变成错误：

```swift
AF.request("https://samplesiteurl.org/get")
    .validate(statusCode: 200..<300)
    .validate(contentType: ["application/json"])
    .responseData { response in
        switch response.result {
        case .success:            print("Validation Successful")
        case let .failure(error): print(error)
        }
    }
```

### Alamofire 生态

- **`AlamofireImage`**：图片响应序列化、`UIImage`/`UIImageView` 扩展、自定义滤镜、自动清理的内存缓存、按优先级下载
- **`AlamofireNetworkActivityIndicator`**：控制状态栏网络活动指示器，带可配置的起止延迟以减少闪烁

`AlamofireImage` 会**合并重复下载**（同一图片在首次下载完成前被多次请求只下一次），相同标识的滤镜也只跑一次；取消靠 `RequestReceipt` + `cancelRequestForRequestReceipt`。`ImageDownloader` 可调缓存容量、下载优先级（`.fifo`）、`maximumActiveDownloads`、超时等：

```swift
imageView.af.setImage(withURL: url, placeholderImage: UIImage(named: "placeholder.png"))

let imageDownloader = ImageDownloader(
    configuration: ImageDownloader.defaultURLSessionConfiguration(),
    downloadPrioritization: .fifo,
    maximumActiveDownloads: 4,
    imageCache: AutoPurgingImageCache()
)
```

`AlamofireNetworkActivityIndicator` 因为依赖非 App Extension 安全的 API 而被拆成独立库：

```swift
NetworkActivityIndicatorManager.shared.isEnabled = true
NetworkActivityIndicatorManager.shared.startDelay = 1.0       // 至少 1 秒网络活动才显示
NetworkActivityIndicatorManager.shared.completionDelay = 0.2   // 0.2 秒无活动才消失
```

## App Transport Security（ATS）

iOS 9+ 默认强制 HTTPS。如需访问 HTTP 端点，在 `Info.plist` 配置：

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <!-- 允许所有 HTTP（开发环境，上线前必须移除）-->
    <key>NSAllowsArbitraryLoads</key>
    <true/>
    
    <!-- 或仅允许特定域名 -->
    <key>NSExceptionDomains</key>
    <dict>
        <key>api.example.com</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```

⚠️ App Store 审核会检查 ATS 豁免，滥用会被拒绝。

ATS 要求 URL Loading System（通常是 `URLSession`）建立的所有 HTTP 连接都用 HTTPS，并在 TLS 默认的服务器信任评估之上追加安全检查；不满足最低安全要求的连接会被阻断。

## 认证头与 Token

```swift
var request = URLRequest(url: url)
request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Accept")
```

## 关联页面

- [[concepts/swift-concurrency]] — async/await 与 URLSession
- [[skills/ios-multithreading]] — 网络请求线程调度（GCD）
- [[concepts/swift-fundamentals]] — Codable 协议
- [[entities/ios17-app-development-book]] — 来源书籍
- [[concepts/arc-memory-management]] — ARC 与内存安全
- [[concepts/swiftui-framework]] — SwiftUI 框架

## 相关

- [[references/ios-design-patterns]] — iOS/Swift 设计模式速查：创建型（5种）、结构型（7种）、行为型（11种）GoF 23种模式 + iOS 常见反模式清单。
