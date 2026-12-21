---
title: Figwright 项目
category: project
tags: [figma, mcp, codegen, design-tools, figwright]
sources:
  - https://github.com/awdr74100/figwright
  - https://www.npmjs.com/package/@figwright/mcp
created: 2026-08-14T08:00:00Z
updated: 2026-12-21T09:19:17Z
base_confidence: 0.72
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream README + npm @figwright/mcp 0.8.1 on 2026-12-21"
tier: core
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
summary: 双向 Figma MCP server(awdr74100, MIT, pnpm monorepo + 3 packages + 2 skills):147 个工具 + provider-first codegen + 本地 WebSocket(msgpack) 中继 + leader/follower 选举 + 一 agent 一文件(use_file 认领)+ 免 Dev Mode 付费座位
---

# Figwright 项目

**Figwright** = `Where Playwright drives the browser, Figwright drives Figma.`

双向 Figma MCP server —— 让 AI agent(Claude Code/Cursor/Codex/任何 MCP client)直接读写 Figma 画布,而非只读。

## 项目元信息

- **仓库**:`https://github.com/awdr74100/figwright`
- **作者**:Roya(@awdr74100) —— 实体页 [[entities/awdr74100-roya]]
- **License**:MIT
- **发布的包**:`@figwright/mcp`(MCP server, npx 启动),**npm latest = 0.8.1(2026-11-24)**
- **包管理**:pnpm@**12.30.1**(root `packageManager`,Corepack 锁定;旧版页写 11.21.0)
- **运行时**:见下方「engines 矛盾已解决」
- **root workspace devDeps**(2026-12-21):`typescript ^6.0.3` / `vitest ^5.1.2` / `oxlint ^1.98.0` / `oxfmt ^0.83.0` / `knip ^6.57.0` / `changelogen ^0.6.2`
- **`@figwright/mcp` 运行时依赖**:`ws ^8.23.0` / `zod ^4.6.7` / `fdir ^6.5.0` / `ignore ^7.0.16` / `oxc-parser ^0.160.0` / **`@msgpack/msgpack ^3.1.3`** / `@modelcontextprotocol/server ^2.4.0`

### engines 矛盾已解决(2026-12-21)

旧版页把「README 20.19+/22.12+ vs `package.json` >=24.0.0」列为 Open Question。**现在两个数字都变了,而且各自都是对的**:

| 位置 | 实际值 | 约束谁 |
|---|---|---|
| **npm 发布的 `@figwright/mcp` 0.8.1** `engines.node` | **`^20.19.0 \|\| >=22.12.0`** | **终端用户**(你 `npx` 跑的那个) |
| README Setup 段 | `Node.js 20.19+ or 22.12+`,并明确 **Node 18/21 和 22.0–22.11 不支持** | 终端用户 |
| **root workspace** `package.json` `engines.node` | **`^24.11.0 \|\| >=26.0.0`** | **贡献者 / monorepo 构建工具链** |

结论:**README 是给用户看的,root engines 是给贡献者看的**,不是矛盾。README 还补了一句关键区分:server 通过 `npx` 作为独立进程运行,**它的 Node 版本与你项目构建用的 Node 无关**。

## 三仓架构(pnpm workspace)

```
figwright/
├── packages/
│   ├── mcp/        ← @figwright/mcp(Node MCP server,本地 stdio 启动)
│   │   ├── src/election/        ← leader/follower 选举
│   │   ├── src/relay/           ← WebSocket relay(msgpack 二进制帧)
│   │   ├── src/tokens/          ← 设计 token 索引与扫描
│   │   ├── src/join/            ← Figma→code 映射(component/token/icon)
│   │   ├── src/scan/            ← 代码仓库扫描
│   │   ├── src/tools/           ← 147 个 MCP tool 实现
│   │   └── src/prompts/         ← prompt templates
│   ├── plugin/     ← Figma 端插件(Vue 3 iframe + sandbox)
│   │   ├── src/handlers/        ← Figma Plugin API 调用 handlers
│   │   ├── src/relay/           ← WebSocket client
│   │   ├── protocol/            ← 协议桥
│   │   └── ui/                  ← Vue 3 面板 UI
│   └── shared/     ← 跨仓协议(codec/envelope/heartbeat/rpc/protocol/...)
├── skills/
│   ├── figma-codegen/SKILL.md   ← Figma → code(读方向)
│   └── figma-build/SKILL.md     ← code/spec → Figma(写方向)
└── scripts/
    ├── release.mjs              ← 自定义 changelogen release 脚本
    └── sync-skills.mjs          ← 同步 skills/ ↔ .claude/skills/ 的 postinstall
```

## 核心设计哲学

1. **Provider-first codegen** —— 不发固定模板;先 `analyze_project` 探测代码库真实栈(框架 + 样式系统 + 现有组件/token/icon),再让模型生成与现有 codebase 风格一致的代码
2. **Local-only relay** —— MCP client ↔ `@figwright/mcp`(stdio)↔ WebSocket(`127.0.0.1:3055`,**msgpack 二进制**)↔ Figma plugin(sandbox);**所有流量 loopback**,无云依赖,设计不外发
3. **Leader/follower 选举** —— 每个 MCP client 起自己的 server 进程,进程之间选一个 **leader 持有全部 plugin 连接**,其余 follower 通过 HTTP `/rpc` 转发;leader 退出 follower 自动接管;follower 空闲后会**请更老的 leader 让位**;另有 `/abdicate` 端点用于**交接给更新的 build**
4. **147 tool 三分类**(旧版页写 112) —— Read + Write + Grounding,详见下方「工具面」
5. **心跳 + 幂等 + session resume** —— "busy ≠ dead" heartbeat;**掉线的 plugin 有 30 秒重连窗口,期间发给它的调用会等待而不是失败**;plugin sandbox **重放被重试的写操作而不是重复应用**;长读每 ~40 ms 让出一次以保持 Figma 响应
6. **一 agent 一文件**(2026-12-21 新增) —— plugin 在**你打开它的每个文件**里都跑一份,所以多个 agent 可以各自在不同文件里同时工作

## 工具面(147 个,官方三分类)

| 组 | 覆盖 |
|---|---|
| **Read** | 选择 / 文档与节点检视 / 样式 / 变量 / 组件 / 字体 / 原型 reactions 与 flows / Motion 动画状态 / 截图 / **原始 image-fill 资源** / **PDF 导出** / **动画帧视频导出(MP4 / GIF / WebM)**;外加 `list_files` / `use_file` 用于跨多个打开的 Figma 文件工作 |
| **Write** | frame / 文本 / 形状(线、多边形、星形、布尔运算、flatten)/ **FigJam connectors** / auto-layout / 对齐与分布 / effects / 图片(新图层或写入已有图层的 fill)/ 样式(**含文档链接**)/ 变量(**含 description、scopes、发布、导入 team library 的变量与样式、把 frame 切到 Dark 之类的 mode**)/ 组件(**含 boolean / text / instance-swap 属性的编写,以及 description + documentation link**)/ **Dev Mode annotations 及其分类与测量** / 页面 / 原型 reactions 与 flows / **Motion 动画(keyframe、animation-style 预设、timeline)** / **3D 变换(把图层在深度方向转动,以及 frame 赋予子元素的透视)** / **Figma Draw(从任意 SVG path 数据逐点绘制与编辑矢量路径、outlined strokes、repeat groups、text on a path、brush / dynamic / variable-width strokes、pattern fills)**;外加一个 `batch` 工具一次施加多处编辑 |
| **Grounding** | `get_design_context`(忠实、去重的设计上下文)、`component_map` / `token_map` / `icon_map`(把 Figma 数据接到你的代码库,让 codegen 复用你已有的东西)、`design_diff`(对照保存的 baseline 报告设计里变了什么,只更新受影响的代码) |

> 官方提示:**你的 MCP client 在连接时会列出全部工具,那才是权威且最新的目录**。

## 一 agent 一文件(`list_files` / `use_file`)

**默认行为**:调用跟随**你最后碰过的那个文件**。单 agent 时这是对的;**两个 agent 时就是错的** —— 那个文件不在前台的 agent 会静默拿到别人文件的节点。

**保护机制**:只要打开了多个文件、而某个 agent 还没认领文件,**它拿到的每个结果都会说明这一点**,让它先认领再动手。

- `list_files` —— 列出当前开着 plugin 的所有文件
- `use_file({ fileName: "Marketing Site" })` —— 为该 agent 认领一个文件
- `use_file({ release: true })` —— 释放,回到跟随前台文件

**认领的作用域是那个 agent 自己的 server 进程**:不影响别的 agent;**关掉再打开 plugin 面板后仍然有效**;文件标签页在后台时调用照样到达。

**进程就是单位**:一个 MCP client 一个 server,所以要多个 agent 就得是**多个 client**(两个编辑器,或两个终端)。**同一个 client 内部的一切 —— 包括 subagent —— 共享一个 server,因此共享一个认领**。例外:某个 client 通过一个 server 跑多个会话且每次调用都点名会话(官方点名 **Antigravity**),那里每个会话(含其 subagent)保留自己的认领。

**同名文件**(`x` 和第二个 `x`)时 `use_file` 拒绝用名字,要求给 `list_files` 打印的 `sessionId`,不猜。

## 编辑器能力差异

| 编辑器 | 能力 |
|---|---|
| **Figma Design** | 全部 |
| **Dev Mode**(Inspect 面板) | **只读 + 导出**。Figma 让 plugin 在那里只读,所以截图 / PDF 导出 / 一切检视工具可用,**所有写操作都失败**(节点、页面、变量、样式一律)。适合 codegen 方向;要建东西用 Design mode。面板自己的窗口控件(resize、Run in background)也没有 —— 那个 frame 归 Figma 管 |
| **FigJam** | frame / section / 形状 / 文本可用,connector 能连,sticky / 带文字的形状 / 表格单元 / connector 上的文字可读可改写(`set_text`);**组件、变量、样式、Motion 在该编辑器里不存在**,对应工具不适用 |

`get_metadata` 报告编辑器(`editorType` / `mode`);因编辑器而失败的工具会在 error 里说明,让 agent **重新规划而不是重试**。

## 安全模型(旧 Open Question 已解决)

Loopback 本身不是边界(你访问的网页仍能打到本地端口),所以 relay 对**每个请求**用两个网页伪造不了的头把关:

- **`Host`** —— 必须命名 loopback(**这条挡住 DNS rebinding**)
- **`Origin`** —— 只放行 plugin 的 sandboxed handshake,拒绝其他所有浏览器

leader 的 HTTP 端点**额外**要求一个**不带 CORS preflight 就发不出去**的 media type。

端点:`/ws`(plugins)/ `/ping`(health)/ `/rpc`(followers)/ `/abdicate`(交接给更新的 build)。

**官方明确的风险边界**:Figwright **不能替代你审查 agent 做了什么**。它的写工具会改你的 Figma 文件,导出工具会往 agent 选的路径写文件;agent 面对恶意设计或 prompt injection 时两者都可能被滥用。**你的 MCP client 的工具批准控制才是真正的边界。**

## 与 vault 已有知识的连接

- **vs Google Stitch** [[entities/google-stitch]]:Stitch 是 AI 生成设计(design 产出);Figwright 是 design ↔ code 双向;两者可串联("用 Stitch 出设计 → 用 Figwright 落代码"或反向)
- **vs 设计系统 MD 类** [[concepts/design-system-as-ai-context]]:DESIGN.md 是给 agent 的硬约束输入文本;Figwright 是给 agent 的活体 Figma API 桥
- **vs Figma 官方 Dev Mode MCP**:官方只读 + 付费;Figwright 双向 + 零成本
- **vs 截图转代码工具**:Figwright 走结构化 MCP 工具 + 设计 token 解析,不是 OCR/视觉猜测 —— 拿到的是节点树与 token 真值,不是像素近似
- **MCP 多客户端范式** 与 vault [[concepts/mcp-multi-tool-installer]] 同源 —— "检测而非创建 + 进程运行拒写" 的 `nlm setup add` 模式可对标 `npx skills add`

## vault 内部页面索引

- 项目子页:
  - [[projects/figwright/concepts/provider-first-codegen]] —— 探测+复用哲学
  - [[projects/figwright/concepts/mcp-local-relay-architecture]] —— stdio + WebSocket + leader/follower
  - [[projects/figwright/concepts/loopback-security-host-origin-headers]] —— DNS rebinding + CORS 三件套
  - [[projects/figwright/concepts/design-context-grounding]] —— `get_design_context` 抽象
  - [[projects/figwright/skills/figma-codegen-workflow]] —— figma-codegen 5 步工作流
  - [[projects/figwright/skills/figma-build-workflow]] —— figma-build 反向工作流
  - [[projects/figwright/references/figwright-tool-taxonomy]] —— 112 tool 三分类
  - [[projects/figwright/references/figwright-shared-protocol]] —— shared package 7 文件职责

## 快速上手(来自 README)

```json
// .mcp.json
{
  "mcpServers": {
    "figwright": {
      "command": "npx",
      "args": ["-y", "@figwright/mcp@latest"]
    }
  }
}
```

```
1. 在 Figma desktop: Menu → Plugins → Development → Import plugin from manifest
2. 选从 GitHub latest release 下载的 figwright-plugin.zip 解压后的 manifest.json
3. 在 Figma 打开 plugin(Plugins → Development → Figwright),自动连本地 server
4. 用 agent 跑 ping 确认链接
5. (可选)npx skills add awdr74100/figwright/skills 装 2 个 skill
```

### 更新(每次 release server + plugin 一起发,必须两边都更)

1. **重启 server** —— 用 `@latest` 配置时每次启动都会拉最新版,不用装;但**已开的会话继续用旧 server,新工具不会出现**,得在 Claude Code 里 `/mcp` → 选 **figwright** → **Reconnect**(或重启 Claude Code)。每个用 Figwright 的 client 都要做一遍
2. **换 plugin** —— 从 latest release 下 zip 解压,把 `manifest.json` 和 `dist` 拷进你当初导入 plugin 的那个目录覆盖旧文件。Figma 直接从那个目录跑开发态 plugin,**不用重新导入**。关掉 plugin 再打开
3. **更新 skills** —— `npx skills update`

**版本是否同步**:plugin 的 **Debug** 标签页并排列出 server 与 plugin 版本。**plugin 太旧时**,面板头部会说明,**每个工具结果也会告诉 agent 该结果未经核实**(因为旧 handler 会静默忽略新参数,写操作可能报告成功却只做了一部分)。版本落后但没改参数的 plugin 不会报警 —— 所以**警告一旦出现就值得处理**。

### 常见故障(官方 FAQ)

| 症状 | 原因 | 修法 |
|---|---|---|
| `command not found` | MCP client **直接 spawn `command`,不走你的交互式 shell**,继承不到 shell 设的 `PATH`。用 **fnm / nvm / asdf / volta / mise** 管 Node 时最致命 | 用 `which npx` 的**绝对路径**当 `command`;或用 per-server `env.PATH` 把版本管理器的 bin 目录传进去 |
| `-32000` / `Connection closed` / 一直连不上 | `npx … @latest` **每次启动都从 registry 重新解析**,在直接 spawn 的环境里这一步会失败或卡住(空/不同的 npm config、企业代理或私有 registry 没配、无网络),进程在 MCP 握手前就死了 | **装成项目依赖并去掉 `@latest`**:`pnpm add -D @figwright/mcp`(或 `npm i -D`),config 里 args 写 `["-y", "@figwright/mcp"]`;或**全局装并直接指 binary**:`npm i -g @figwright/mcp` 后 `command` 写 `which figwright-mcp` 的绝对路径 |
| plugin 一直停在 "Waiting" | server 由 MCP client 拉起,client 关了 server 就没了 | 确认 client 在跑且配了 Figwright(试 `ping`);plugin 开在**同一台机器的同一个 Figma app**;没有防火墙/安全工具挡 loopback |

## Open Questions

- ~~**engines 矛盾**~~ —— **已解决**,见上方「engines 矛盾已解决」
- **provider-first 落地完整性**:`analyze_project` 工具是否覆盖所有现代栈(Vue 3 / Svelte 5 / Astro / Remix / TanStack Start)或仍有边缘场景
- **`design_diff` baseline 存储**:JSON 文件?SQLite?是否进 git 仓?跨 commit 怎么比?(README 只说「对照保存的 baseline」,未说存哪)
- **leader 选举算法**:`packages/mcp/src/election/election.ts` 的具体判据(基于 lease?heartbeat?)。README 只给了行为:leader 持有全部 plugin 连接、follower 走 HTTP `/rpc`、leader 退出 follower 自动接管、follower 空闲后请更老的 leader 让位、`/abdicate` 交接给更新的 build
- **plugin 的 Vue 3 iframe 在 Figma sandbox 限制下能用的库** —— Figma plugin runtime 不是完整浏览器,Vue 3 / Composition API / Pinia 哪些能跑(README 只确认 UI 是 Vue 3 iframe,sandbox 里执行 Plugin API 调用)
- ~~**安全性**~~ —— **已解决**,见上方「安全模型」

## 已知需要同步更新的兄弟页(不在批 2 范围)

- `projects/figwright/references/figwright-tool-taxonomy.md` —— 标题仍是「Figwright **112** tool 分类」,应改 **147**
