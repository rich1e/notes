---
title: "gemini-notebook-mcp-cli — known issues & fragility"
category: references
tags:
  - mcp
  - notebooklm
  - troubleshooting
  - google
summary: >-
  gemini-notebook-mcp-cli 的脆弱点汇总：未文档化的 `bl` build label、cookie 轮换与无人值守刷新、~50/天免费额度限流、内部 API 漂移与 RPC 热补丁、CSRF 提取、Claude Desktop profile 与 skill 上传、受保护存储在远程/无头环境不可用、Chrome 136+ 锁定策略、认证死循环、浏览器绑定重放，以及 v0.21.x 的四条安全公告。
sources:
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/KNOWN_ISSUES.md
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/AUTHENTICATION.md
created: 2026-08-06
updated: 2026-12-23T08:40:11Z
tier: supporting
lifecycle: reviewed
lifecycle_reason: "refreshed against jacob-bd/gemini-notebook-mcp-cli upstream HEAD 6d3a702 (v0.21.2, 2026-12-21)"
lifecycle_changed: "2026-12-23"
base_confidence: 0.88
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
relationships:
  - target: "[[entities/gemini-notebook-mcp-cli]]"
    type: related_to
  - target: "[[concepts/cdp-cookie-extraction]]"
    type: related_to
  - target: "[[concepts/rpc-drift-hot-patch]]"
    type: related_to
  - target: "[[concepts/auth-status-semantics]]"
    type: related_to
  - target: "[[references/gemini-notebook-mcp-cli-tools]]"
    type: related_to
---

# gemini-notebook-mcp-cli — known issues & fragility

> 预计会遇到的故障清单，附当前的缓解方案与每类问题的诊断命令。这份清单是**承重结构**——该包设计上就依赖未文档化的内部 API，因此"脆弱"是常态，不是边缘情况。第 1–8 类对应上游 `docs/KNOWN_ISSUES.md` 的 8 节；第 9–11 类来自 `docs/AUTHENTICATION.md` 的 Troubleshooting / Compatibility 段；第 12 类来自 CHANGELOG 的安全公告。

## 1. Build Label（`bl`）参数

**是什么。** `batchexecute` RPC 要求携带的前端版本标识符，形如：

```
boq_labs-tailwind-frontend_20260219.16_p2
```

**当前状态（v0.3.11+）。** 已解决——在 `nlm login` 及 CSRF 刷新过程中会自动从页面提取，无需手动干预即可保持最新。

**手动覆盖**（很少需要）：

```bash
export NOTEBOOKLM_BL="boq_labs-tailwind-frontend_YYYYMMDD.XX_pN"
```

解析优先级：环境变量 > 自动提取 > 硬编码兜底值。

## 2. Cookie 过期

**是什么。** 从浏览器会话提取的 cookie 有生命周期限制。`docs/KNOWN_ISSUES.md` 说"通常 2-4 周"，`docs/AUTHENTICATION.md` 的 Token Expiration 段则说"一般稳定数周，但部分 cookie 每次请求都会轮换"。

**何时会失效**（`nlm login` 后约 2-4 周）：

- `ValueError: Cookies have expired. Please re-authenticate...`
- API 调用被重定向到 Google 登录页
- 此前正常工作的操作出现认证错误

**修复方案——四种手段，干预程度从低到高：**

```bash
# A. CLI 自动提取（推荐——自动处理浏览器启动 + 登录）
nlm login

# B. 无人值守刷新（headless，无窗口可点；失败时非零退出，适合 cron / launchd）
nlm auth refresh                 # 默认 profile
nlm auth refresh --profile work  # 具名 profile
nlm auth refresh --http-only     # 强制 HTTP 传输，拿到有效 API 响应才落盘

# C. Chrome DevTools MCP（agent 内直接操作，若已有该 MCP 则最快）
save_auth_tokens(cookies=<cookie_header>)

# D. 手动粘贴（兜底方案）
# Chrome DevTools → Network → 筛选 "batchexecute" → 点击一个请求 →
# Request Headers → 复制 `cookie:` 的值 → 存成文件后 nlm login --manual --file <path>
```

`--http-only` 无法续期依赖浏览器的 PSIDTS cookie，也救不回完全过期的登录。

**自动恢复是有预算的。** 每个 profile 在每个进程内的自动浏览器恢复受两个环境变量限制：`NOTEBOOKLM_AUTH_RECOVERY_COOLDOWN_SECONDS`（默认 900 秒）与 `NOTEBOOKLM_AUTH_MAX_HEADLESS_FAILURES`（默认 3 次失败）；任一设为 0 即关闭该项限制。凭据版本变化（或 file 模式下 cookie 变化）会重置预算，成功会清空失败计数。并发请求共享同一次恢复并最多等 60 秒，而不是各扣一次额度。显式的 CLI / MCP 刷新命令绕过这套预算。这些限制**不跨进程**持久化。

**关掉自愈。** 部分 Google Workspace 账号在保存的浏览器 profile 每次重新启动时会被服务端吊销会话（issue #330）。这类账号设 `NOTEBOOKLM_DISABLE_HEADLESS_REFRESH=1`，同时关掉自动自愈与浏览器版 `nlm auth refresh`；`nlm auth refresh --http-only` 仍可用。

## 3. 速率限制

**是什么。** Gemini Notebook 免费层由服务端强制限制用量。

**当前观察到的限制**（近似值，非官方文档）：

- 每天约 50 次查询
- Studio 内容生成可能有独立的限制

**症状：**

- API 返回速率限制错误
- 操作在会话中途开始失败

**缓解措施：**

- 拉长操作间隔
- **顺序**创建视频（简单的自动重试只覆盖临时性失败；遇到 Studio 速率限制错误后，等 1-2 分钟再重试）
- 避免高频轮询循环
- **按已知 ID 轮询某个 Studio 产物**，而不是反复列出整个 notebook
- 在 API 支持的地方批量查询（`cross_notebook_query`、`batch` action）

**查剩余额度。** `nlm usage`（MCP 侧 `usage_get`）直接报告剩余额度：Gemini Notebook 按 compute 同时计量**短滚动窗口 + 周窗口**两个窗口，各给已用百分比、剩余百分比与 UTC 重置时间。`--profile` / `profile=` 只为这次查询选凭据，不改默认账号。

PRO / Ultra 档位限额更高，但没有公开的配额数字。

## 4. API 不稳定（未文档化的内部 API）

**是什么。** 该 MCP 使用的是内部、未文档化的 API，Google 可以随时无通知地更改。

**可能出问题的地方：**

- RPC ID（例如列出 notebook 用的 `wXbhsf`）可能被重命名
- 请求/响应结构可能变化
- 可能出现新的必填参数
- 端点可能被弃用或迁移

**症状：**

- 解析错误（响应形状与预期不符）
- 此前正常的操作返回 `None`
- API 返回新的错误信息

**RPC ID 被轮换时现在是显式失败。** 客户端检测到方法 ID 漂移会抛 `RPCDriftError`，错误信息里直接给出建议的 `NOTEBOOKLM_RPC_OVERRIDES` JSON 映射（键是 `core/base.py` 里的 `RPC_*` 属性名）：

```bash
export NOTEBOOKLM_RPC_OVERRIDES='{"RPC_LIST_NOTEBOOKS": "<new_id>"}'
```

**改完必须重启 MCP server**——该环境变量只在 client 初始化时读一次，不是每次调用都读；CLI（`nlm`）下一次调用自动生效。

**出问题时该怎么做：**

1. 检查问题是否范围广泛（Google 可能刚部署了变更）
2. 用 `--debug` 运行（`notebooklm-mcp --debug` 或 `NOTEBOOKLM_MCP_DEBUG=1`），记录日志以发现新的 ID
3. 通过 `NOTEBOOKLM_RPC_OVERRIDES` 打热补丁（见 [[concepts/rpc-drift-hot-patch]]），然后重启 MCP server
4. 确认稳定后提交 PR，附上新的 ID

上游 `docs/KNOWN_ISSUES.md` 给改代码的人写的路径仍是：用 Chrome DevTools 抓当前请求/响应格式 → 改 `api_client.py` 里对应的 RPC 处理 → 提 PR。

## 5. CSRF token 与 session ID

**是什么。** 该 MCP 首次使用时会自动从 Gemini Notebook 首页提取 CSRF token（`SNlM0e`）和 session ID（`FdrFJe`）。

**何时会失效：**

- 首页结构发生变化（Google 部署了新前端）
- token 是按会话生成的，若页面不可访问则需要刷新

**症状：**

- `ValueError: Could not extract CSRF token from page`
- **旧版本**会把调试用 HTML 存到 `~/.notebooklm-mcp-cli/debug_page.html`；现版本不再保证写这个文件

**修复：**

1. 若自动提取失败，从 Chrome DevTools 的 Network 面板手动提取 CSRF 和 session
2. 通过 `save_auth_tokens(cookies=..., request_body=..., request_url=...)` 传入（`request_body` 含 CSRF、`request_url` 含 session ID，两者都是可选参数）
3. `NOTEBOOKLM_CSRF_TOKEN` 和 `NOTEBOOKLM_SESSION_ID` 已废弃且会自动提取；如果配置中还存在，请移除——过期的值会阻碍自动刷新

## 6. Claude Desktop profile 设置

**症状：**

- 设置完成后 MCP 未出现在 Claude Desktop 中
- 即便窗口已关闭，`nlm setup add claude-desktop --profile 3p` 仍提示 Claude 还在运行

**原因。** Claude Desktop 分别维护常规 profile 和 Relay AI/3P profile。Claude 或 Relay AI 在应用打开期间也可能重写自身配置。macOS 可能在窗口关闭后遗留一个 Crashpad 辅助进程——该进程并非活跃的 Claude Desktop 实例，当前版本的 `nlm` 会忽略它。

**修复：**

1. 完全退出选定的 Claude Desktop profile；若 Relay AI 启动器持有该 3P 实例，也要停止它
2. 运行 `nlm setup add claude-desktop --profile 3p`（或 `regular`）
3. 重新打开选定的 Claude Desktop profile，检查其 Developer 设置

CLI 从不会创建一个缺失的 profile。移除操作只会列出包含 `gemini-notebook-mcp` 或可识别的旧版条目的 profile，不会动到其他无关的 MCP 服务器。

## 7. Claude Desktop Chat / Cowork 不加载 skill

**症状：**

- `/nlm-skill` 在 Claude Desktop 的 **Code** 标签里可用，但 **Customize → Skills** 里找不到它，Chat 与 Cowork 也不用它

**原因。** **Code** 标签就是 Claude Code，它读 `~/.claude/skills/`，`nlm setup` 正是装到那里。**Chat**、**Cowork** 与 claude.ai 只加载**上传到你 Claude 账号**的 skill。（MCP 本身仍通过正常的 Claude Desktop 连接到达 Chat 与 Cowork。）

**修复：**

1. 运行 `nlm skill package`（或 `nlm setup` → **Add the skill to my tools/agents** → 选 **Claude Desktop / claude.ai / Gemini app**），产出 `~/Downloads/nlm-skill-v<version>.zip`
2. 在 Claude Desktop、claude.ai 或 Gemini app 打开 **Customize → Skills → Add**，选该文件并打开开关
3. 升级 `nlm` 后把这两步重做一遍——`nlm setup` 看不到你账号里已上传的 skill，因此无法提示副本已过期

## 8. 受保护存储（Protected Mode）与 keystore 环境

**症状：**

- `BackendUnavailableError: Cannot enable protected mode: OS credential store is unavailable or locked`
- macOS：桌面扩展运行时弹 Keychain 授权框
- Windows / macOS：SSH 或远程非交互会话直接拒绝
- Linux：无头服务器或 Docker 容器里 `D-Bus connection refused`、keystore 被锁
- 降级报错：旧版 `notebooklm-mcp-cli` 读不了 `credentials.enc`

**成因与修复：**

- **macOS "Always Allow" 与桌面扩展**：正常终端操作一般不弹框。但 Claude Desktop 扩展通过 `uvx` 启动 server（它的 `python3` 启动器只负责定位 `uvx`），跑在自己的环境里，可能用了与 `uv tool` 安装不同的 Python build。若不同，扩展首次读取另一个 Python 创建的 key 时 macOS 会弹一次 Keychain 授权——输入 Mac 登录密码并点 **Always Allow**。Python 升级（Homebrew / uv）后同样要再做一次。60 秒内没人应答就会失败并提示 "approve the Keychain popup and retry"，此时弹窗仍在：关掉它、重跑命令、批准新弹窗。
- **远程 / SSH 会话（macOS 与 Windows）**：远程/SSH 会话用不了 OS keystore（macOS Keychain、Windows Credential Manager）。在 SSH 里尝试迁移时 `nlm auth storage set protected` 会安全拒绝。改从桌面会话执行，或让该 profile 保持 file 模式。
- **无头 Linux / Docker**：Protected 模式需要可访问 secret service daemon（D-Bus）的交互式桌面会话。无头机器、服务器与 Docker 容器请保持 file 模式（`nlm auth storage set file`）。
- **降级到旧版本**：装旧版 `notebooklm-mcp-cli` 之前，先用 `nlm auth storage set file --profile <name>` 把每个 protected profile 转回 file 模式。

**`NLM_AUTH_STORAGE` 覆盖。** 该环境变量（`file` 或 `protected`）可临时强制存储模式用于测试。若它与磁盘上 profile 的设置不一致，已有 profile 的 login、MCP 凭据保存、以及 `set` 与 `resolve` 命令都会停住，直到 unset。要新建 protected profile，在通过 MCP 保存凭据之前先跑 `nlm login --storage protected`。

## 9. Chrome 136+ 远程调试锁定

**是什么。** Chrome 136+（以及同版本的其他 Chromium 系浏览器）出于安全考虑，限制了**默认 profile** 上的远程调试。

**缓解措施（自动）：**

1. CLI 使用专用的 profile 目录（`~/.notebooklm-mcp-cli/chrome-profiles/<name>/`）
2. 在 Chromium 命令行中追加 `--remote-allow-origins=*`

无需用户操作。如果你自己在改造 [[concepts/cdp-cookie-extraction]] 模式，**不要**尝试挂接到用户已有的默认 profile——连接会失败。

Firefox 走的是另一条路：profile 隔离在 NLM 存储目录下，直接读它的 cookie 数据库，不需要 CDP 或 WebDriver。

## 10. "认证死循环"陷阱

**症状：** 即便执行了 `nlm login` 或 `refresh_auth`，仍反复出现 `Authentication expired` 错误。

**原因：** MCP 配置中把 `NOTEBOOKLM_COOKIES` 设成了环境变量。它的优先级绝对高于其他所有认证来源——`auth.json`、profile cookie、`save_auth_tokens`、`nlm login`。当这些硬编码的 cookie 过期后，任何恢复操作都无法修复正在运行的 MCP 进程，因为过期的环境变量已经固化在其运行环境中。例外只有显式指定 profile 的路径：CLI 的 `--profile` 与 MCP 的 `usage_get(profile="work")` 会改用该保存账号。

**修复（任选一种）：**

1. 在 MCP 配置中把 cookie 值更新为新鲜值，然后重启 AI 工具
2. **彻底移除配置中的 `NOTEBOOKLM_COOKIES` 环境变量**，改用 `nlm login`（推荐——之后认证恢复会自动生效）

`NOTEBOOKLM_CSRF_TOKEN` 和 `NOTEBOOKLM_SESSION_ID` 已废弃且会自动提取；如果配置中还存在，请移除。过期的值会阻碍自动刷新。

## 11. 浏览器绑定重放（罕见）

**症状：** `nlm login` 执行成功，新 cookie 已落地到磁盘，但每次 API 调用仍然失败。

**原因：** Google 的风控引擎将这些 cookie 标记为设备绑定。这些 cookie 在浏览器里可用，但从另一个进程通过 httpx 重放时会失败。

**诊断：**

```bash
nlm doctor auth-replay
```

该命令会比较四条链路——通过 httpx 使用已保存的 cookie、强制轮换 cookie 后再走 httpx、从活跃浏览器重新提取的新鲜 cookie（同样走 httpx）、以及来自该浏览器会话的页内 CDP fetch。**新鲜 cookie 那条链路**是为了区分两种看起来一样的失败模式：普通过期 cookie（判定 `stale_cookies`——跑 `nlm login` 即可，不需要换传输方式）与真正的设备绑定重放（判定 `browser_bound_replay`——连新鲜 cookie 离开浏览器也失败）。

**修复：** 仅当判定为 `browser_bound_replay` 时，启用实验性的 CDP-RPC 传输方式：

```bash
NOTEBOOKLM_RPC_TRANSPORT=cdp nlm notebook list
NOTEBOOKLM_RPC_TRANSPORT=cdp nlm query notebook <notebook-id> "Question?"
```

对于 MCP 客户端，在服务器配置中设置同样的环境变量：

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

该方式会在已保存的浏览器 profile 内部通过 `fetch` 发出受支持的表单 POST 请求（覆盖常规 batchexecute RPC 与 notebook chat），由浏览器提供实时 cookie。默认关闭；不要把它当作通用认证刷新捷径。上传/下载/产物文件传输仍走正常的 HTTP 路径。若 CDP 传输找不到 profile 持有的浏览器会话，先跑 `nlm login`。

## 12. v0.21.x 安全公告（升级要求）

| 版本 | Advisory | CVSS | 要点 |
|---|---|---|---|
| 0.21.1 | GHSA-q56g-hvqw-f948 | 7.0 | 0.14.0–0.21.0 在 CLI/MCP 启动 credential helper 时可能执行不可信项目里的 Python 代码，可泄露保护已存 Google 登录的密钥；file 模式在"检查是否提供保护"时也会启动 helper。helper 现已在项目工作目录之外隔离运行 |
| 0.21.2 | GHSA-ffp8-f3rp-pf5j | 6.4 | pipeline 删除绕过与 Studio 确认门：pipeline 动作移除 `notebook_delete`（创建/检查/执行三处都拒绝，含磁盘上已有的 YAML）；`batch(action="studio")` 与含 Studio 步骤的 `pipeline(action="run")` 强制 `confirm=True`；batch/pipeline 屏蔽 guided-only 的 Studio 格式（`interactive_report`、`report_format="interactive"`、`audio_format="immersive"`）；`pipeline(action="create")` 覆盖已有 pipeline 需 `overwrite=True` |
| 0.21.2 | GHSA-8g5h-fm8g-w8jj | 5.4 | `notebook_share_public(is_public=True)` 与 `notebook_share_invite` 新增 `confirm=True`；未确认的调用只校验参数并返回 `confirmation_required` 预览，零 RPC 调用 |
| 0.21.2 | GHSA-q745-47p7-xv6p | 5.3 | MCP `source_add(source_type="file")` 新增 `confirm=True`；新增常驻敏感路径 denylist（`.ssh`、`.aws`、`.gnupg`、`.config`、`.notebooklm-mcp-cli`、`/etc`、`.env*` 等）；修复 `NOTEBOOKLM_ALLOWED_FILE_DIRS` 的空白裁剪与大小写不敏感包含；消除 double-resolve 的 TOCTOU 缺口 |

## 问题反馈

提交 bug 时请附上：

1. 具体失败的工具/操作
2. 错误信息（请隐去敏感信息——cookie、账号邮箱）
3. 该操作此前是否正常工作过
4. 当前日期（用于与 Google 可能的部署变更做时间关联）

如果自动提取失败且你跑的是仍会落调试 HTML 的旧版本，请附上 `~/.notebooklm-mcp-cli/debug_page.html`。

## 相关

- [[entities/gemini-notebook-mcp-cli]] — 该软件包
- [[concepts/cdp-cookie-extraction]] — 该认证模式的失败模式
- [[concepts/rpc-drift-hot-patch]] — 应对未文档化 API 的漂移
- [[concepts/auth-status-semantics]] — 区分"stale（过期）"与"unverified（未验证）"
- [[references/gemini-notebook-mcp-cli-tools]] — 55 个工具的参考手册
