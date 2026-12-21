---
title: "CDP Cookie Extraction — 以 Chrome DevTools Protocol 作为认证桥梁"
category: concepts
tags:
  - cdp
  - authentication
  - mcp
  - google
  - browser-automation
summary: 当某个服务没有 OAuth 时,通过 Chrome DevTools Protocol 驱动一个受管理的浏览器,从已登录的会话中获取 cookie/CSRF/session。
sources:
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/AUTHENTICATION.md
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/CLAUDE.md
created: 2026-08-06
updated: 2026-12-21T09:22:36Z
tier: core
lifecycle: reviewed
lifecycle_changed: "2026-08-06"
base_confidence: 0.85
provenance:
  extracted: 0.75
  inferred: 0.20
  ambiguous: 0.05
relationships:
  - target: "[[entities/gemini-notebook-mcp-cli]]"
    type: uses
  - target: "[[concepts/multi-profile-google-auth]]"
    type: related_to
  - target: "[[concepts/auth-status-semantics]]"
    type: related_to
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: related_to
---

# CDP Cookie Extraction — 以 Chrome DevTools Protocol 作为认证桥梁

> 当一个服务不提供任何 OAuth 流程,却强制使用基于 cookie 的认证(Gemini Notebook / NotebookLM、许多内部管理工具等)时,可靠的编程路径是**驱动一个真实的浏览器实例,交互式登录一次,然后复用保存下来的浏览器 profile,在每次 token 轮换时重新提取新鲜的 cookie**。
>
> **v0.21.0 起 CDP 不再是唯一通道**:Chromium 系浏览器走 Chrome DevTools Protocol,**Firefox 走独立 profile + 直读 cookie store(不需要 CDP,也不需要 WebDriver)**。

## 这个模式

```
┌────────────────────────────────┐
│ CLI / MCP server (headless)    │
│                                │
│  needs cookies for service X   │
└────────────────┬───────────────┘
                 │ CDP websocket（Chromium 系）
                 │ 或直读 cookie DB（Firefox）
                 ↓
┌────────────────────────────────┐
│ Managed Chromium profile       │
│ (~/.notebooklm-mcp-cli/        │
│  chrome-profiles/<name>/)      │
│                                │
│ - already logged into service X│
│ - cookies persist across runs  │
│ - extensions disabled          │
└────────────────────────────────┘
```

这个 CLI **不会**接触你真实的浏览器会话——它会启动一个**专用**的 Chromium profile,这样你日常的浏览状态、扩展程序以及其他 Google 登录都不会受到影响。

## 支持的浏览器(v0.21.0)

Google Chrome、Arc(macOS)、Dia(macOS)、Brave、Microsoft Edge、Microsoft Edge Beta、Chromium、Firefox、Vivaldi、Opera。

Chromium 系在登录前必须**完全退出**;Windows 上独立 Chromium 会在 `C:\Program Files`、`C:\Program Files (x86)` 与 `%LOCALAPPDATA%\Chromium\Application\chrome.exe` 三处查找。

指定浏览器:

```bash
nlm config set auth.browser brave     # 持久化到 config.toml
export NLM_BROWSER=arc                 # 或用环境变量
```

合法值:`auto` / `chrome` / `arc` / `brave` / `edge` / `edge-beta` / `chromium` / `firefox` / `vivaldi` / `opera`。首选浏览器没装就回落到自动探测。

复用外部已管理的 CDP 浏览器(例如 OpenClaw 托管的实例):

```bash
nlm login --provider openclaw --cdp-url http://127.0.0.1:18800
```

内置登录成功后会自动关闭它自己拉起的浏览器;**外部托管的 CDP 浏览器保持打开**。

## 为什么用 CDP,而不是 Puppeteer/Playwright/Selenium?

| 维度 | CDP(原生) | Puppeteer | Playwright | Selenium |
|-----------|-----------|-----------|------------|----------|
| 通过 Network domain 访问 cookie + header | ✅ 原生 | ✅ 经由 CDP | ✅ 经由 CDP | ⚠️ 需要 DevTools shim |
| 持久化 profile 控制 | ✅ | ✅ | ✅ | ⚠️ |
| 多浏览器支持 | ⚠️ 仅限 Chromium 系 | ⚠️ | ✅ Firefox/Safari/WebKit | ✅ |
| 零额外依赖 | ✅ 只需 `websocket-client` | ❌ 体积大 | ❌ 体积更大 | ❌ 需要 Java |

`gemini-notebook-mcp-cli` 通过 `websocket-client`(所列依赖之一)使用原生 CDP。这是刻意为之的选择——CDP 路径只需要用到 Network 和 Page 这两个 domain,不必为浏览器自动化框架付体积与版本耦合的代价。认证子系统本身则已经长到远超"几百行"的规模(`utils/cdp.py` 2,302 行、`services/auth.py` 826 行、`services/auth_replay.py` 543 行、`utils/firefox.py` 274 行、`utils/auth_browser.py` 204 行)。

## 具体提取了什么(以 NotebookLM 为例)

一次 `nlm login` 调用后,CLI 会采集四项内容:

1. **Cookies** — `__Secure-1PSID`、`__Secure-3PSID`、`SID`、`HSID`、`SSID`、`APISID`、`SAPISID` 等
2. **CSRF token**(`SNlM0e`) — 嵌在首页 HTML 中,用正则解析出来
3. **Session ID**(`FdrFJe`) — 同样从首页解析得到
4. **账号邮箱** — 从账号选择器/profile 头像处读取

**登录成功的判据比"HTTP 200"严格得多**:Chromium/CDP 登录最多等 300 秒,并且必须同时拿到**已登录的 Google cookie** 与**应用的 CSRF token** 才算成功。停在 `notebook.google.com`、返回 HTTP 200、或只拿到匿名 `NID` cookie 都不算;超时不会保存匿名凭证,也不会覆盖已保存的登录。

### 落盘位置

```text
~/.notebooklm-mcp-cli/
├── profiles/<name>/
│   ├── metadata.json          # 邮箱、base host、build label、storage mode（非机密）
│   ├── cookies.json           # File mode（0600）
│   └── credentials.enc        # Protected mode（AES-256-GCM，密钥在 OS keystore）
├── auth.json                  # 默认 profile 的向后兼容镜像（仅 File mode）
├── chrome-profile/            # 单 profile 用户
└── chrome-profiles/<name>/    # 多 profile 用户
```

- **File mode**(默认):明文 JSON,`0600` 权限。
- **Protected mode**(`nlm auth storage set protected`):`credentials.enc` 用 AES-256-GCM 加密,密钥存 macOS Keychain / Windows Credential Manager / Linux SecretService。**无头 Linux、Docker、cron、SSH 会话下不可用**——需要已解锁的桌面 keystore。
- `NLM_AUTH_STORAGE=file|protected` 可临时强制模式;若与磁盘上的 profile 设置不一致,`set` / `resolve` 会拒绝执行。

CSRF 与 session ID 早已不需要手动传入——它们在需要时自动提取。`NOTEBOOKLM_CSRF_TOKEN` 与 `NOTEBOOKLM_SESSION_ID` 环境变量**已废弃**,留着会阻止自动刷新。

### 域名路由

Google 正在把 Gemini Notebook 从 `notebooklm.google.com` 改版到 `notebook.google.com`。`nlm login` 会把**你的账号实际接受的 host 记进该 profile 的 `metadata.json`**,之后所有 CLI/MCP 请求都走那个 host,无需配置。手动覆盖的解析顺序:

1. `NOTEBOOKLM_BASE_URL` 环境变量(Enterprise / Workspace 场景)
2. 账号上次登录所在的 host(自动探测)
3. 默认 `https://notebooklm.google.com`

## "远程调试"这个陷阱

Chrome 136+(以及同版本的其他 Chromium 系浏览器)出于安全考虑,限制了**默认 profile** 上的远程调试。CLI 会自动绕开这个限制,做法是:

1. 始终使用专用的 profile 目录启动(`chrome-profiles/<name>/`)
2. 在 Chromium 命令行中添加 `--remote-allow-origins=*`

用户不需要做任何操作——但如果你在借用这个模式做自己的实现,**不要**尝试挂接到用户已有的默认 profile;那样会连接失败。

无头认证在默认 DevTools 端口(9222/9223)被占用或冲突时,会自动回落到 OS 分配的临时端口。

## 刷新策略

Cookie 一般能存活数周(但其中一部分**每次请求都会轮换**),CSRF 与 session ID 在每次 MCP 客户端初始化时自动刷新。CLI 对此完全透明地处理:

| Token | 生命周期 | 刷新机制 |
|-------|----------|-------------------|
| Cookies | 数周(部分逐请求轮换) | 针对已保存的 profile 跑无头浏览器 → 重新提取 |
| CSRF(`SNlM0e`) | 数分钟 | 重新抓取首页 → 每次 MCP 启动时重新解析 |
| Session ID | 每个会话 | 重新抓取首页 → 每次 MCP 启动时重新解析 |
| Build label(`bl`) | 每次 Google 部署变化 | 登录/CSRF 刷新时重新提取 |

### 自动恢复预算与无人值守刷新

自动浏览器恢复**每个 profile、每个进程内**有配额:

| 环境变量 | 默认值 | 作用 |
|---|---|---|
| `NOTEBOOKLM_AUTH_RECOVERY_COOLDOWN_SECONDS` | 900 | 两次自动恢复之间的冷却 |
| `NOTEBOOKLM_AUTH_MAX_HEADLESS_FAILURES` | 3 | 无头恢复失败次数上限 |

任一设为 `0` 即关闭该限制。凭证 revision 变化(或 File mode 下 cookie 变化)会重置预算,成功会清空失败计数;并发请求共享同一次进行中的恢复并最多等 60 秒,而不是各消耗一次配额。显式的 CLI / MCP 刷新命令绕过这套预算。这些限制**不跨进程持久化**。

```bash
nlm auth refresh                 # 无头刷新默认 profile
nlm auth refresh --profile work  # 指定 profile
nlm auth refresh --http-only     # 强制走 HTTP（即使配了 NOTEBOOKLM_RPC_TRANSPORT=cdp）
```

`nlm auth refresh` 跑无头浏览器,不开窗口、不需要交互登录,失败时以非零码退出,方便挂 `launchd` / `cron`。它需要已保存的浏览器 profile;`NOTEBOOKLM_COOKIES` 环境变量存在时不适用(该变量会覆盖已保存凭证)。`--http-only` 无法续期依赖浏览器的 PSIDTS cookie,也无法救回彻底过期的登录。

部分 Google Workspace 账号在浏览器 profile 每次重启时会被服务端撤销会话(issue #330)。这类账号用 `NOTEBOOKLM_DISABLE_HEADLESS_REFRESH=1` 关掉自动自愈与基于浏览器的 `nlm auth refresh`。

如果完整重新认证失败(Google 登录彻底过期,或存在真正的设备绑定重放问题——cookie 在浏览器外无法生效),`nlm doctor auth-replay` 会区分出 `stale_cookies`(直接重新登录即可)和 `browser_bound_replay`(需要切换到 `NOTEBOOKLM_RPC_TRANSPORT=cdp` 走浏览器代理的请求方式)。

`nlm doctor auth-replay` 比的是**四条 lane**:

1. 已保存 cookie 走 httpx
2. 强制 cookie 轮换后再走 httpx
3. 从实时登录的浏览器重新提取新鲜 cookie,再走 httpx
4. 同一浏览器会话内的 in-page CDP `fetch`

第 3 条 lane 的存在是为了把两种"看起来一样"的失败模式分开:普通过期(`stale_cookies`,`nlm login` 即可)与真正的设备绑定重放(`browser_bound_replay`,即使新鲜 cookie 在浏览器外也失败)。

## 实验性的 CDP-RPC 应急通道

当仅靠 cookie 无法完成认证时(浏览器绑定重放问题),该包提供了 `NOTEBOOKLM_RPC_TRANSPORT=cdp`——这会让 Gemini Notebook 的 `fetch` POST 请求*在*已保存的浏览器会话*内部*通过 CDP 发起 `fetch`。浏览器提供其实时的 cookie。默认关闭;只有在 `nlm doctor auth-replay` 返回 `browser_bound_replay` 之后才建议开启。

```bash
NOTEBOOKLM_RPC_TRANSPORT=cdp nlm notebook list
```

对于 MCP 客户端,把这个环境变量加到 server 配置里:

```json
{
  "mcpServers": {
    "gemini-notebook-mcp": {
      "command": "notebooklm-mcp",
      "env": { "NOTEBOOKLM_RPC_TRANSPORT": "cdp" }
    }
  }
}
```

上传、下载和产物文件传输仍走正常的 HTTP 路径——只有 `batchexecute` RPC 和笔记本聊天会被隧道到浏览器中。

CDP transport 找不到 profile 专属的浏览器会话时先跑 `nlm login`。**不要把它当成通用的认证刷新捷径**——只在 `auth-replay` 判定为 `browser_bound_replay` 时才开。

## 为什么这个模式可以泛化

同样的方案适用于任何满足以下条件的内部 Google 产品(或任何其他仅支持浏览器认证的服务):

1. 你能够在用户机器上驱动 Chromium
2. 用户愿意交互式登录一次
3. 后端 API 接受 cookie 认证

[[entities/gemini-notebook-mcp-cli]] 是这个模式的教科书式范例。同样的模式还出现在 [[entities/claude-mem]] 中(使用 Playwright 做会话捕获)以及 OpenClaw 的浏览器管理器中。**当 OAuth 不可用时,这就是事实上的标准认证模式。**

## 相关概念

- [[concepts/multi-profile-google-auth]] — 如何在 N 个受管理的浏览器 profile 中隔离 N 个 Google 账号
- [[concepts/auth-status-semantics]] — 用于呈现认证问题的 5 状态健康词汇表
- [[concepts/mcp-server-protocol-quirks]] — 更广义的 MCP 认证生态(API key、OAuth 代理、cookie)
- [[references/gemini-notebook-mcp-cli-known-issues]] — 出问题时该怎么办
