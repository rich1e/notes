---
title: figma-codegen 工作流
category: skill
tags: [figma, codegen, mcp, skill, ai-agents]
sources:
  - https://github.com/awdr74100/figwright
  - https://github.com/awdr74100/figwright/blob/main/skills/figma-codegen/SKILL.md
created: 2026-08-14T08:00:00Z
updated: 2026-12-23T09:13:34Z
summary: >-
  figma-codegen skill 的工作流：先认领文件（use_file），再 get_design_context → component_map →
  token_map → 导出资产（save_image_fills / icon_map / get_screenshot）→ emit code；配套 design_diff
  增量、map 文件记录已验证映射、responsive + render 验证、Motion 用 get_motion_context 单独 ground。
base_confidence: 0.88
lifecycle: reviewed
lifecycle_reason: "refreshed against upstream HEAD 390ad88 (@figwright/mcp 0.8.1, 2026-12-21)"
lifecycle_changed: "2026-12-23"
tier: supporting
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
---

# figma-codegen 工作流

Figwright 官方 `figma-codegen` skill 的工作流（Figma → code）。SKILL.md 自称是 **router**：深细节在 `references/`（`grounding.md` / `assets-and-icons.md` / `verify.md` / `responsive.md` / `stylesheets.md` / `motion.md`），轮到哪一步再加载哪一份。

## 触发条件

- 用户粘贴 Figma URL / 选中内容并请求代码（"code this"、"build this component"）
- 用户希望扩展已有组件去匹配 Figma frame
- skill 由模型按 description 自动加载；`npx skills add <repo>/figwright/skills` 可装两个 skill（`figma-codegen` 读方向、`figma-build` 写方向），但**必须连着 `@figwright/mcp` server 才有工具可驱**

## 前置：多个 Figma 文件打开时先认领

每个工具结果在适用时都会说明，**不需要事先检查**：打开两个以上文件且没认领时，结果会带 `MORE THAN ONE FIGMA FILE IS OPEN` 块并点名这些文件。之所以要紧，是因为调用默认跟随**你最后碰过的那个文件**——切个标签页，任务就可能读 A 文件、写 B 文件，然后报成功。

看到该块就先认领：`list_files` 列出所有连着的文件，`use_file({ fileName })` 为本次会话认领一个（两个同名文件时用 `use_file({ sessionId })`，`sessionId` 从 `list_files` 拿）；之后每次调用都到达那个文件，即使它的标签页在后台。`use_file({ release: true })` 放掉认领、回到跟随前台。认领只在本 server 进程内有效（或在一个进程服务多个会话时——官方点名 Antigravity——按会话有效，含其 subagent），**不影响别的 agent**，且在用户关掉再打开 plugin 面板后仍然有效（按名字重新找到文件）。用户没说用哪个文件就问，别按名字猜。

## 工作流（顺序严格）

```
0. use_file（多文件时）→ 认领本次会话要操作的文件
1. get_design_context(detail='full', dedupeComponents=true)
       ↓ 节点结构树 + token 名 + globalVars + componentProperties
2. component_map
       ↓ Figma 组件 → 本地代码组件(status: high/medium/low/unmapped + candidate.filePath)
3. token_map
       ↓ Figma variable → 本地 token(ref + matchedBy,含 theme-aware figmaModes)
4. export assets 接地(save_image_fills + icon_map + get_screenshot)
       ↓ 真正像素资产(logo/photo/icon)
5. emit code  ← 由模型根据 profile 自由发挥,但遵守复用规则
```

**相信 grounded 工具，胜过渲染出来的图**（trust them over the rendered image）。

## 步骤 1：get_design_context

详见 [[projects/figwright/concepts/design-context-grounding]]

- 工具默认就是 `detail: full` + `dedupeComponents: true`（代码生成视图）；`detail: compact` 才是廉价结构扫描
- **不要**给要构建的子树加 depth 限制（被切节点标 `truncated`）
- **不要**单独信任截图；context 才是 ground truth，Dev Mode annotations 也是 ground truth 的一部分
- 大页面超出一次调用：按 section `nodeId` 分段 `get_design_context`——**绝不整页 depth-cap，也绝不重试一个超预算的调用**
- 细节目录（effects、per-side borders + `strokeAlign`、per-corner radius、blend、masks、gradients、image-fit、patterns、Figma Draw repeat groups / brush strokes / text on a path、auto-layout/grid、aspect-ratio、scroll/sticky、stack 与 stroke-space）在 `references/grounding.md`

## 步骤 2：component_map 复用规则

| status | 动作 |
|---|---|
| `high` / `medium` | **直接复用** `candidate.filePath`（import 那个组件），不重新生成 |
| `low`（verify-me pick） | 先看 `candidate.ambiguousWith`（有上限的 `{ name, filePath }` 列表）：Figma 名字与两个以上代码组件几乎等分、join 无法确信挑选；**确认后**才复用，并把确认结果写进 map file 让下次运行确定。缺省表示挑选无歧义 |
| `unmapped`（无对应代码组件） | 用项目风格**新建**；若 `instanceCount > 1`，从**首个 instance 子树**构建；若首个子树返回 `deduped` / `truncated`，对 `instances[0].nodeId` 再 `get_design_context` 一次——不要凭眼睛重建重复组件 |
| （写组件**自身定义**） | 用 `get_component_api` 拿完整 property API（每个 VARIANT option + 每个 BOOLEAN/TEXT/INSTANCE_SWAP 的默认值），让 prop 空间是 grounded 的而不是从你恰好看到的实例推断 |

- 把每个条目的 `instances[].props`（解析后的 variant / boolean / text 值）接到复用的组件上——**一个实例一个元素，各带各的 props**
- `candidate.unmatchedProps`（Figma 有、组件没有的轴：前导 icon、`required` 标记、active 状态）→ 作为组件扩展 TODO 暴露，**绝不用临时 markup 假装**
- API 给出**属性名**，树给出**每个属性驱动哪一层**：`componentPropertyReferences`（`{ characters | visible | mainComponent: "PropName#1:2" }`）要把那层接到 prop，而不是接到它恰好渲染的内容

**严禁**：

- 发明 `component_map` 没报告的组件名
- 把 `ambiguousWith` 候选项当确认复用（会成 silent visual bug）
- 重复 unmapped 组件时「凭眼睛看」重建

## 步骤 3：token_map 复用规则

| matchedBy / status | 动作 |
|---|---|
| mapped（`matchedBy: ['name']`） | 直接用 `candidate.ref`（`bg-primary-500` / `var(--color-primary-500)`），**绝不**用 `get_design_context` 解析出的原始 hex/px；颜色上若值已漂移，用它但**标出 mismatch** |
| `candidate.ambiguousWith` | 多个项目 token 共享同一精确值、名字分不出 → 有上限的 verify-me pick：按语义选对的兄弟 token（或保留原值并标 gap），**别当确认复用** |
| `candidate.ambiguousFrom` | 竞争者是**另一个文件里的同名 token**（SCSS 每组件变量文件）→ ref 是对的、声明文件才是问题，写 `@use` 前先确认设计指的是哪个 |
| `matchedBy: ['value']`（name-blind 等值） | **hypothesis，不是 binding**；语义对则用 ref，语义错则保留 raw value 并标 gap；**绑定了 Figma variable 的映射永远 outranks raw-value match** |
| `framework-builtin`（Tailwind / UnoCSS 内置 scale 步） | 带 `builtin: { scale, step }` → 组合 utility（`p-4` / `gap-4`、`leading-7`、`font-bold`），**不**用 arbitrary `p-[16px]`。这**不是 gap** |
| `from`（SCSS 变量） | ref **不会自己解析**：写出的文件必须 import 声明文件，而 `from` 是**仓库相对**、Sass 按**导入方**解析 → 按你正在写的文件重新解析（`src/components/card.scss` 里 `from: src/styles/_tokens.scss` → `@use '../styles/tokens' as *`，绝不能原样贴仓库相对路径）。`as *` 保持 ref 原样；项目自己的 `@use` 若带命名空间则要给 ref 加前缀。**不发 import 就发 ref 是编译错误** |
| `unmapped` | 用原值 + 主动 surface gap（提议加进 token source），不要静默硬编码 |
| `figmaModes: { Light, Dark }`（文件主题轴见 `themedCollections`） | token 是**主题相关**的，`figmaValue` 只是默认 mode：mapped 时发 `candidate.ref` 并确认项目 token 自己也按主题切换（`.dark` / `[data-theme]` / `prefers-color-scheme` / `dark:`）；项目只定义一个值时，把另一个 mode 的值接进那套机制或 surface theme gap。unmapped 时默认 mode 是基线，其他 mode 走项目的 dark 机制 |
| `source: 'style'` | pre-variables 文件的共享 paint style（单色 solid 样式）也走同一套 join |

变量很少或没有的文档（多数真实文件）用 `get_design_context` 自己的 `projectTokens` 兜底：payload 里任何与项目 token 值完全相等的原始颜色都会被注解（`{ "#6266F0": { ref, name, matchedBy: ["value"] } }`），硬编码 hex 前先查。

## 步骤 4：assets

- **`save_image_fills`**：`IMAGE`-fill 节点的**原始资产**（不是被裁剪 / 重渲染的）
- **`icon_map`** first：复用策划的 `.svg`；unmapped 时看 `iconLibraries`（已装的 icon 组件库）而不是直接导出
- **`get_screenshot`**：仅看合成视觉
- 完整资产 / icon / svg / 颜色契约流程在 `references/assets-and-icons.md`

## 步骤 5：emit code

- **profile 来自 `component_map` / `token_map` 的响应**（不调用 `analyze_project` 自身）
- 复用组件 wire 各 instance props（variant / boolean / text / instance-swap 解析值）
- 颜色 / 间距 / 圆角 / 字体 一律用 token ref
- `unmapped` 部分用项目风格构建 + surface 提议（加进 token source）

## 增量编辑（非 one-shot）

设计会动。第二次不要整页重做：

- **生成之后**对 section / component 的 `nodeId` 调 `design_diff`：首次调用把 baseline（它的 `get_design_context`，full detail）存到 **`.figwright/snapshots/`**，返回 `status: 'baseline-created'`。那是工具写进项目的普通文件（`SnapshotFile` = 格式标签 + `nodeId` + `capturedAt` + 原始 context），**提交它让队友共享 baseline、还是 gitignore 它由你决定；工具从不碰 git，也从不改 Figma**
- **被要求重新同步时**（"设计改了，更新这个组件"）对同一 `nodeId` 再调 `design_diff`：返回 `status: 'diff'`——逐节点、逐属性的增量（`added` / `removed` / `changed`，解析成可读值而不是不透明 id：fill、padding、文本、token rebind，每条带可读 `path` 如 `Card / Header / Title`），或 `status: 'no-changes'`（设计自 baseline 起没动）。**只改那些节点对应的代码，不要重新生成整个屏幕**；每个变化值照常 ground（它是一个 `get_design_context` 切片），然后 `design_diff` 带 `update: true` 把新设计接受为 baseline
- 作用域用你编码时用的同一个 `nodeId` 单位
- **Motion 例外**：快照是完整去重的 `get_design_context`，只带 Motion 摘要（预设名、动画字段名、timeline 长度）——所以 keyframe 时间 / 值 / easing 的变化、预设的 config 或 props 变化可能返回 `no-changes`，被 dedupe 折叠掉的实例子层更是完全没有摘要。要同步动画就对 root 重跑 `get_motion_context` 并与代码实现对比

## 记录已验证映射（让下次复用而不是重猜）

join 每次都从零重算。**已确认**的映射（复用某组件且渲染正确、把一个 ambiguous 颜色解析成语义正确的 token）值得记下来，让下次把它当 ground truth。两个 append-only 文件，各自被自己的 join 当最高权威读回：

- **`docs/figma-component-map.md`** —— 行格式 `| FigmaName | code/path |`（或 `FigmaName -> path`）；`component_map` 之后返回 `source: 'map-file'`、confidence 1
- **`docs/figma-token-map.md`** —— 行格式 `| FigmaName | ref |`；`token_map` 返回 `matchedBy: ['map-file']`、confidence 1。`ref` 就是你要发的东西（utility `bg-primary-500`、`var(--color-primary-500)`，或裸 token 名）

规则：

- **记录行会覆盖未来每次的 fuzzy join —— 所以记证据，不记猜测。** 门禁是你自己的 verify 步骤：**渲染结果并与 Figma 节点对上之后**才记录你证明过的映射。错的行不会大声失败，它会在之后每次生成里静默错配，直到有人发现——**比不记更糟**。不确定就别记：下次重猜可恢复，自信地记错不可恢复
- **只记 join 拿不准的**：`low` / `medium` 且你确认过的组件匹配、你新建的 `unmapped` 组件（记下新文件）、回来是 `ambiguousWith` / `matchedBy: ['value']` / `unmapped` 而你按语义解析掉的 token。已经 `high` 的确定性匹配跳过——它们每次都能正确重算，加一行只是噪声
- **这两个文件是提交进项目的文档**：把一行当成你在断言正确的代码行，不是一张草稿纸。一个 Figma 名一行一个目标，保持可 review
- **保持文件健康**：`component_map` / `token_map` 报 `staleOverrides`（记录的目标不再解析——文件 / token 被改名或删除）时，join 已经降级到 fuzzy 结果；修掉那行或删掉它

## Responsive & verify

- **默认 responsive** —— root 是 `w-full`，**绝不**用画板的固定宽度；breakpoint 从文件里其他宽度的 frame ground 出来（`references/responsive.md`）
- **做完前视觉验证** —— 用项目自己的工具链渲染、在设计的 viewport 截图、与 Figma 节点 diff、在源头修（`references/verify.md`）

## Motion（动画）

对每个你实现的 root 调一次 `get_motion_context`：它清点子树里每个 Motion 源（含实例子层、隐藏层，从不 dedupe），并说明它读不到什么。**只有 `coverage.status: "complete"` 且 `nodes` 为空才表示没有动画**——`get_design_context` 里的 `motion` 摘要只是提示，dedupe 和预算都可能把它丢掉。用项目自己的动画机制实现它返回的东西，按 reference 里实测过的规则读它，两者都没说的（track 怎么组合、loop、trigger）当自己的假设并说明，然后对着源验证结果。**丢一帧动画和丢一个阴影是同一类保真度缺失。** 调用有界：`partial` coverage 会说明原因并列出 `pendingNodeIds`（下一步该调的子树根）；同一 timeline id 上的节点共享一个时钟；**loop、trigger、pivot 不在数据里——绝不要当成 Figma 给的填进去**。

## 关键失败模式

| 失败 | 表现 | 修复 |
|---|---|---|
| `dedupeComponents: false` | instance 重复展开，token 爆 | 永远 `true`（也是默认值） |
| `matchedBy: ['value']` 当作 binding | 用了语义错的 token | 保留 raw value + 标 gap |
| 重复 unmapped 组件「凭眼睛看」 | 多 instance 生成不一致 | 用 `instances[0]` 子树统一生成 |
| 忽略 `figmaModes` | 单一主题渲染，Dark mode 失效 | 配合项目 dark 机制 |
| `unmapped` 硬编码 | 设计 token 体系被绕过 | 主动提议加进 source |
| 漏掉 `componentPropertyReferences` | markup 对、props 全无，每个实例冻结成看过的那个 | 按 `characters` / `visible` / `mainComponent` 接线到 prop |
| 多文件不认领 | 读 A 文件、写 B 文件还报成功 | 看到 `MORE THAN ONE FIGMA FILE IS OPEN` 就先 `use_file` |
| 用 `&` 拼类名 | markup 里的类名在源码里搜不到 | `profile.styling.classNaming` 是 `ampersand` 才写 `&__title`，`flat` 或缺省就写全写平 |

## 集成链路

```
claude code / cursor / codex
       │ (MCP stdio)
       ▼
  @figwright/mcp ──── WebSocket ────→ Figma plugin
       │
       ▼
  figma-codegen skill 自动加载 ← 当 task description 匹配
       │
       ▼
  按上面 5 步生成代码到本地项目
```

## 相关

- [[projects/figwright/figwright]] 项目主页
- 反向方向 [[projects/figwright/skills/figma-build-workflow]]
- 工具速查 [[projects/figwright/references/figwright-tool-taxonomy]]
- 设计哲学 [[projects/figwright/concepts/provider-first-codegen]]
- `get_design_context` 抽象 [[projects/figwright/concepts/design-context-grounding]]
