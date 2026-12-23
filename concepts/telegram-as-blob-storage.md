---
title: 把 IM 平台当免费对象存储（Telegram as Blob Storage）
category: concepts
tags: [telegram, image-hosting, storage]
sources:
  - "https://github.com/cf-pages/Telegraph-Image"
  - "https://github.com/MarSeventh/CloudFlare-ImgBed"
created: 2026-07-31T06:29:00Z
updated: 2026-12-23T10:00:35Z
summary: >-
  用 Telegram Bot API 把即时通讯平台当免费对象存储的模式：上传即发消息、读取走 getFile。
  零成本但受制于 20MB 下载上限、每频道约 20 条/分钟速率与 Cloudflare 免费配额；切到 R2
  两条限制同时消失，且文件 id 自描述使双向切换安全。
provenance:
  extracted: 0.87
  inferred: 0.10
  ambiguous: 0.03
base_confidence: 0.83
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 Telegraph-Image 与 CloudFlare-ImgBed 2026-12-23 的 README（raw 抓取，与 /tmp/cf19 存档逐字节一致）核实重写；删掉无源断言（平台可随时改规则或封号、file_id 到临时 URL 的完整链路、政策风险对冲的推断），补入 20MB/速率/R2 三者关系、Cloudflare 与 KV 免费配额明细、Pages 而非 Worker 的部署陷阱与 R2 自描述 id"
tier: supporting
---

# 把 IM 平台当免费对象存储（Telegram as Blob Storage）

一种「白嫖」存储模式：把 **Telegram 等 IM 平台**当免费、近乎无限的对象存储——**上传 = 用 Bot API 往频道发一条消息**，**读取 = 走 Bot API 的 `getFile` 把文件取回**。

原型实现是 **Telegraph-Image**（Cloudflare Pages + Telegram Bot API，README 自述 *"Free Image Hosting solution, Flickr/imgur alternative"*）。[[entities/cloudflare-imgbed]] 把 **Telegram 渠道**（不是 Telegraph-Image 这个项目本身）列为它统一接入的多个存储渠道之一。

## 机制

### 1. 建 Bot 与频道（Telegraph-Image README「How to Obtain Telegram Bot_Token and Chat_ID」）

1. 在 Telegram 里给 [@BotFather](https://t.me/BotFather) 发 `/newbot`，按提示起名，得到 `BOT_TOKEN`
2. 新建一个 Channel，把刚建的 Bot **设为频道管理员**（否则无法发消息）
3. 用 [@VersaToolsBot](https://t.me/VersaToolsBot) 或 [@GetTheirIDBot](https://t.me/GetTheirIDBot) 拿到频道的 `CHAT_ID`（形如 `-1234567`）

### 2. 配置（Telegraph-Image 环境变量，2026-12-23）

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `TG_Bot_Token` | ✓ | 从 @BotFather 拿到的 Bot Token |
| `TG_Chat_ID` | ✓ | 频道 ID；**必须确保 Bot 是该频道或群组的管理员** |
| `STORAGE_PROVIDER` | | `telegram`（默认）或 `r2`（需绑定 `img_r2`） |
| `BASIC_USER` / `BASIC_PASS` | | 后台 `/admin` 登录；不设则后台无登录 |
| `UPLOAD_BASIC_USER` / `UPLOAD_BASIC_PASS` | | 保护公开上传端点；不设则上传公开 |
| `ENABLE_SHORT_URLS` / `SHORT_URL_LENGTH` | | 短链接；长度 4–16，默认 6（需 KV 绑定） |
| `MODERATION_PROVIDER` | | `cloudflare-ai`（推荐）/ `moderatecontent`（legacy）/ `none` |
| `MODERATION_AI_MODEL` | | 默认 `@cf/meta/llama-3.2-11b-vision-instruct`；未设时走内置的视觉模型回退链 |
| `ALLOWED_REFERERS` | | 防盗链白名单（逗号分隔）；未设=不限制 |
| `WhiteList_Mode` | | 白名单模式：只有加白的图才加载 |
| `SITE_NAME` / `SITE_TITLE` / `SITE_BACKGROUND` / `HIDE_ADMIN_ENTRY` | | 首页品牌定制（经 `GET /api/config` 下发） |
| `disable_telemetry` | | 关闭远程遥测 |

绑定（`Settings` → `Functions`）：

- **KV namespace `img_url`** —— 启用图片管理后台；短链接功能也依赖它
- **R2 bucket `img_r2`** —— 启用 `STORAGE_PROVIDER=r2`
- **Workers AI `AI`** —— 启用内置图片审核

> **改完环境变量或绑定后必须重新部署一次才生效。**

### 3. 上传

端点是 `POST /upload`，`multipart/form-data`，文件字段名 `file`：

```bash
curl -F "file=@/path/to/image.png" https://your.domain/upload
# → [{ "src": "/file/abc123def456.png" }]
```

开了 `UPLOAD_BASIC_USER` / `UPLOAD_BASIC_PASS` 就带 Basic Auth。端点兼容支持「自定义 Web 图床」的上传工具（如 PicGo）。

### 4. 存储与读取

README 的原话：*"Files are uploaded via the Telegram Bot API and stored on Telegram's servers."* 读取侧走 Bot API 的 **`getFile` 下载端点**——这也是 20MB 上限的来源（见下）。

索引侧：`file_id` 与访问路径（`/file/...`）的映射存在图床自己的元数据层。Telegraph-Image 用 Cloudflare KV（绑定 `img_url`）；ImgBed 侧则是「灵活挂载 KV、D1 与 SQLite 等多模态存储」，并强调「通过独立适配器实现**元数据与文件载荷的彻底解耦**」。

## 代价与风险

| 维度 | 限制（Telegraph-Image「Limitations and Free Quotas」，README 2026-12-23 版） |
| --- | --- |
| 单文件大小 | Bot API **上传**约 50MB/文件；但 **`getFile` 下载端点只支持到 20MB**，超过 20MB 的文件上传后取不回来 → **把 20MB 当作实际单文件上限**（README 2026-12-23 版表述） |
| 速率 | Telegram 对 bot 限速约 **每频道 20 条消息/分钟**（README 2026-12-23 版表述），直接卡住持续上传吞吐；批量上传超速会开始报 Telegram 错误 |
| 绕开方式 | **换 R2 存储两条限制同时消失**（*"Both limits disappear when using R2 storage instead"*） |
| Cloudflare Functions | 免费版 **100,000 次请求/天**（上传 + 图片加载合计；2026-12-23 README 记载的免费额度） |
| Cloudflare KV | 免费写 1,000 次/天（每张新图消耗一次）、免费读 100,000 次/天（无缓存时每次加载消耗）、免费删 1,000 次/天、免费 list 1,000 次/天（2026-12-23 README 记载的免费额度） |
| 超额行为 | 各配额独立计算；某项超额只暂停该项，不影响其他功能。付费 Workers 从 **$5/月**起（按量付费；2026-12-23 README 记载的起价），无上述配额限制 |
| 政策风险 | Telegraph API 接口已被官方关闭——README 顶部 IMPORTANT 提示必须改用 Telegram Channel 上传渠道 |

## 为什么仍被采用

- **零存储成本**：Telegraph-Image 的 Features 第 1 条就是 *"Unlimited image storage, you can upload an unlimited number of images"*；第 2 条是「不用买服务器，托管在 Cloudflare 网络上，不超免费配额就完全免费」。
- **多渠道兜底**：[[entities/cloudflare-imgbed]] 把 **Telegram / Discord / Cloudflare R2 / S3 兼容存储 / Hugging Face / WebDAV** 统一接入一个管理界面，架构上「依托**智能通道路由提供动态负载均衡与故障无缝兜底**」。即 Telegram 只是可路由的通道之一。
- **切换安全**：Telegraph-Image 的 R2 文件 id 是**自描述**的（`/file/r2-...`），所以「先前上传的 Telegram 文件在切换后仍能加载，反之亦然」——切换 `STORAGE_PROVIDER` 随时安全。

## 部署陷阱（Telegraph-Image FAQ）

- **`Missing entry-point to Worker script or to assets directory`** —— 把项目当 Worker 部署了。该仓库是 **Pages** 项目（file-based Functions），必须走 `Workers & Pages` → `Create` → **Pages** → `Connect to Git`，构建命令留空、构建输出目录填 `/`；CLI 用 `wrangler pages deploy .`，**不是** `wrangler deploy`。
- **图片突然加载不了 / 上传失败** —— 依次查：Telegram 速率限制（约 20 条/分钟/频道）、Cloudflare 免费配额、以及 `TG_Bot_Token` / `TG_Chat_ID` 是否设置且 Bot 仍是频道管理员。
- **改环境变量不生效** —— 去 `Deployments` 重新部署一次。

本地开发：`npm start`（`wrangler pages dev`，端口 8080，后台默认 `admin`/`123`）、`npm test`（mocha，即 CI 跑的）、`npm run start:r2`（把存储指向本地模拟 R2 桶，无需 Telegram 凭据就能跑通整条上传链路）。

## 源未覆盖（勿当结论用）

以下断言在本次核实的两个上游源（Telegraph-Image README、CloudFlare-ImgBed README_zh，均为 2026-12-23 版本）中找不到依据，已从正文移出：

- **「平台可随时改规则或封号」** —— 两个 README 都没有讨论封号风险；只有 Telegraph API 接口被关闭这一条已发生的事实。
- **「读取：拿 file_id 调 getFile → 得到 Telegram CDN 的临时 URL → 代理回给用户」的完整链路** —— README 只说明「文件通过 Bot API 上传并存在 Telegram 服务器上」以及「`getFile` 下载端点只支持 20MB」，**没有描述 file_id → 临时 URL → 代理的具体实现**。这是从 API 语义推断的。
- **「用可控存储对冲政策风险——这是『白嫖』升级为『工程可用』的关键」** —— ImgBed README 只说「智能通道路由提供动态负载均衡与故障无缝兜底」，未讨论政策风险对冲。
- **「内容审查责任仍在图床方，需自建 moderation」** —— Telegraph-Image 提供的是**可插拔图片审核**（Workers AI / legacy moderatecontent），README 未讨论合规责任归属。
- **「Telegraph API 关停」的时间点** —— README 只说「已被官方关闭」，未给日期。
- **Telegram 的 50MB 上传上限 / 20MB 下载上限是否随 Bot API 版本变化** —— README 写的是「about 50MB」「up to 20MB」，未标注对应的 Bot API 版本。

## 相关页面

- [[concepts/serverless-image-hosting]] — 上层图床范式
- [[entities/cloudflare-imgbed]] — 把此模式列为多后端之一
- telegraph-image-github — 该模式的原型实现
- [[synthesis/Research: CloudFlare ImgBed]] — 研究综合页
