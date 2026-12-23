---
title: provider-first codegen
category: concept
tags: [codegen, ai-agents, mcp, figwright, provider-first]
sources:
  - https://github.com/awdr74100/figwright
  - https://github.com/awdr74100/figwright/blob/main/packages/mcp/src/tools/component-map.ts
  - https://github.com/awdr74100/figwright/blob/main/packages/mcp/src/tools/token-map.ts
created: 2026-08-14T08:00:00Z
updated: 2026-12-23T09:13:34Z
summary: >-
  provider-first codegen 哲学：不输出固定模板，先探测代码库真实栈（framework / styling / 组件 / token /
  icon），再把结构化设计上下文交给模型，让它生成与现有 codebase 风格一致的代码；三个 map 工具的
  status / matchedBy / ambiguousWith 契约决定「复用、verify-me 还是新建」。
base_confidence: 0.85
lifecycle: reviewed
lifecycle_reason: "refreshed against upstream HEAD 390ad88 (@figwright/mcp 0.8.1, 2026-12-21)"
lifecycle_changed: "2026-12-23"
tier: supporting
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
relationships:
  - target: "[[projects/figwright/skills/figma-build-workflow]]"
    type: related_to
---

# provider-first codegen

**Provider-first codegen** = Figwright 的核心设计哲学，与「固定模板编译器 pipeline」路线对立。

## 核心命题

> rather than a fixed compiler pipeline, the tools surface honest design context and let the model generate code that matches _your_ codebase.

不是「输出固定 React + Tailwind 模板」，而是：

1. **探测**（`analyze_project` 的 profile；`scan_components` / `component_map` / `token_map` 内部也会跑同一套检测）
2. **暴露结构化上下文**（`get_design_context` 给节点树 + token 名 + 样式去重表 + 组件属性）
3. **让模型生成**与现有 codebase 风格一致的代码

## 探测层：`analyze_project` 与 profile

- `analyze_project` 是**可选的独立探针**（`kind: 'local'`，跑在 server 文件系统上，`rootDir` 默认 server cwd）：`scan_components` / `component_map` / `token_map` 内部已经跑检测并返回同一份 profile，只有想单独看检测结果时才需要它（不碰 Figma、不扫文件）。
- **framework 级联是依赖名判断**，meta-framework 排在被包裹的库前面（Next 在 React 前、Nuxt 在 Vue 前）：`next` → `nuxt` → `react` → `vue` → `svelte` → `solid-js` → `@angular/core` → `unknown`，并返回命中的证据（`reason`）。
- **styling**：Tailwind v3（配置文件）与 v4（CSS-first `@import` / `@theme`、`@tailwindcss/vite` 或 `@tailwindcss/postcss`）都识别并报 `tailwindVersion`；UnoCSS（`uno.config.*` 或 `@unocss` 包）报 `styling.system: 'unocss'`；SCSS 走依赖；纯 CSS / 自定义属性需要扫 CSS body，「留给后续 pass」（grounding 本身已能服务这条路径）。
- **svg**：`svg.mode` 区分 `component`（svgr / vite-svg-loader 等，可渲染组件）与 `url`（bundler 默认，`<img src>` 或内联），并给 `importHint`。
- **classNaming**：读项目自己的预处理器样式（`.scss` / `.sass` / `.less` / `.styl` / `.pcss`，以及 SFC `<style lang="scss">`）判断它怎么拼 BEM 式复合类名——`ampersand`（`.card { &__title {} }`）或 `flat`（`.card__title {}`），另有 `classNamingTally`。**缺省表示项目没有这种习惯：类名写全、写平**，因为用 `&` 拼出来的名字只存在于编译之后，markup 里的类名在源码里搜不到；也不许用「把全名嵌套进去」来「拍平」（`.card { .card__title {} }` 编译成后代选择器 `.card .card__title`，多加一层特异性）。
- **探测边界（可核实的答案）**：没有 Astro / Remix / TanStack Start 的专门检测——它们会落到 `react`（依赖里有 react）或 `unknown`；Svelte 5 也不与 Svelte 区分。

## 三个 map 的契约

| 工具 | 返回 | 关键字段 |
|---|---|---|
| `component_map` | `mappings` / `unmapped` / `profile` / `scannedComponentCount` / `staleOverrides?` / `truncationNote?` | 每个 distinct 组件映射一次（带全部 instance id）；`candidate` + `confidence` + `status`（`high` / `medium` / `low` / `unmapped`）；`matchedProps`（组件已有的 Figma 轴）与 `unmatchedProps`（缺的轴 → 组件扩展 TODO）；`unmapped` = 没有任何 ≥ 0.5 候选的 Figma 组件名；入参 `confidence` 默认 **0.7**、`rootDir` 默认 server cwd |
| `token_map` | `mappings` / `unmapped` / `themedCollections` / `profile` / `tokenSource` / `projectTokenCount` / `staleOverrides?` / `note?` / `colorProfile?` | `status` + `candidate.ref` + `matchedBy`；`source: 'style'`（pre-variables 文件的共享 paint style）；`candidate.ambiguousWith`（同值 token，名字分不出 → 映射被压到 `high` 以下）；`candidate.ambiguousFrom`（**同名但声明文件不同**，典型是 SCSS 每组件变量文件——ref 是对的、该 `@use` 哪个文件才是问题）；`status: 'framework-builtin'` + `builtin: { scale, step }`；`figmaModes`（mode 名 → 值）+ 文件级 `themedCollections`；`colorProfile: 'DISPLAY_P3'`（值匹配等于不同色彩空间里的同数字，token 仍胜出但渲染会更饱和） |
| `icon_map` | `mappings` / `unmapped` / `iconLibraries` / `svgFileCount` / `truncationNote?` / `profile` | gitignore-aware 扫仓库 `.svg`，名字匹配 + 近似匹配（错的 icon 是静默 bug）；给 recolor 提示（`currentColor` → `text-{token}`，受 svg mode 约束）；`profile.svg.importHint` 给 loader 形式（svgr `?react` / vite-svg-loader `?component`）；`iconLibraries` 列出已装的 icon 组件库（unmapped icon 的另一条路，否则退回 `get_screenshot` 导出 SVG） |

**token 池怎么来的**：CSS（Tailwind v4 `@theme` 或 `:root` 自定义属性）；Tailwind v3 / UnoCSS 项目从 JS/TS 配置的 theme scales 读（这类 token 没有 `var()` 形式，引用 `candidate.ref` 即 utility base）；SCSS 项目从 `$variables` 读。SCSS 候选带 `candidate.from`（声明文件）——**`ref` 不会自己解析**，消费方文件必须 `@use` 那个文件，而 `from` 是**仓库相对路径**、Sass 按**导入方**解析 `@use`，所以要按你正在写的文件重新解析（`src/components/card.scss` 里 `from: src/styles/_tokens.scss` 要写成 `@use '../styles/tokens' as *`，绝不能原样贴仓库相对路径）；`as *` 保持 ref 原样，带命名空间的 `@use` 则要给 ref 加前缀。**不发 import 就发 ref 是编译错误，不是风格问题。** 运行时拼出来的 JS theme（从导入的 palette 展开、计算得出、或住在 preset 里）只能部分读取——`note` 会说明跳过了多少、theme 是否可达，而项目 CSS 无论如何都会被一起池化。`tokenSource` 可以覆盖检测到的样式配置。

**匹配口径**：名字匹配 + 精确颜色值匹配作为确认。`docs/figma-token-map.md` 的一行（`FigmaName | ref`）用 `matchedBy: ["map-file"]` 覆盖 fuzzy join；`docs/figma-component-map.md` 的一行（`FigmaName | code/path` 或 `FigmaName -> path`）让 `component_map` 返回 `source: 'map-file'`、confidence 1。两者都是**已验证映射的持久记录**，让下一次运行复用而不是重新猜。记录行失效（文件/token 被改名或删除）时进 `staleOverrides`，映射降级回 fuzzy 结果而不是产生幽灵 import。`truncationNote` 只在扫到文件上限时出现：结果只覆盖仓库的一部分，**「没匹配」要读成「不在读过的那部分里」**。

## `get_design_context` 作为 ground truth

- 默认 `detail: full` + `dedupeComponents: true`（代码生成视图）；`detail: minimal`（id/name/type）/ `compact`（+ 几何）/ `full`（+ 样式、布局、文本、解析成名字的设计系统 token，以及去重后的 `globalVars` 样式表）。
- `depth` 限子层（省略或 0 = 不限），被切断的节点标 `truncated`；`dedupeComponents` 折叠已展开主组件的重复实例（标 `deduped`），但被折叠的实例仍带 `textOverrides`（它实际渲染的文字）与 `propertyOverrides`（每实例视觉差异），所以每实例内容不丢。
- 组件集被 Figma 标错时，实例用 `componentSetError` 顶替 `componentProperties`（Figma 在那里读不到），其余部分照常。
- **超预算优雅降级**：小幅超支返回同一棵树、LAYOUT 完好只丢外观（每个 frame 仍带 flex/grid 模式、padding、gap、对齐，每个节点带 sizing/constraints，每段文本带 characters——够搭对容器，再按 section 重新 ground 颜色与字体）；更大则返回 `sectionPlan`——这被明说是**最好的结果而不是最差的**，因为每个 section 单独 ground 回来是全细节。**无论返回哪种形状，布局都从每个 frame 自己的 layout 对象来，绝不能用子节点 x/y 反推 margin 或绝对定位。**
- `projectTokens`：文档里变量很少或没有时（多数真实文件），payload 里任何与项目 token 值完全相等的原始颜色会被注解（`{ "#6266F0": { ref, name, matchedBy: ["value"] } }`）——硬编码 hex 之前先查它，语义合适就发 `ref`。`matchedBy: ["value"]` 是 name-blind 的等值证据，是**待验证的假设**；带 `candidates` 时要在同值 token 里按语义选，语义错的 token **比原始值更糟**（保留原值并标 gap），而**绑定了 Figma variable 的映射永远优先于等值匹配**。
- `componentPropertyReferences`：COMPONENT / INSTANCE 内的子层会带 `{ visible | characters | mainComponent: "PropName#1:2" }`，指明是哪个属性供给了它的文字、它的显隐、它换进来的组件。**要按属性接线，而不是按它恰好渲染成什么**：`characters: "Label#1:2"` 是 `{props.label}` 而不是设计稿里的字面字符串，`visible: "Show Badge#3:4"` 是条件渲染。漏掉它就会「markup 对、props 全无」，每个实例冻结成你看过的那一个的样子。

## 复用 vs 新建 的判定规则

```
candidate.status='high'/'medium' → 复用：import from candidate.filePath（不重新生成）
candidate.status='low'           → 验证后再决定（ambiguousWith 列出多个候选项）
candidate.status='unmapped'      → 新建：用项目风格构建；若 instanceCount>1，从首个 instance 子树构建
```

**严格禁止**：

- 发明 `component_map` 没报告的组件名
- 把 `ambiguousWith` 候选项当确认复用（必须先 verify；错复用是静默视觉 bug）
- 硬编码 hex/px 而忽略 `token_map` 的 `ref`
- 重复 unmapped 组件时「凭眼睛看」重建（必须 `get_design_context` on `instances[0].nodeId`）

写组件**自身定义**（prop 类型，不只是渲染它）时用 `get_component_api`：返回 `{ id, name, type, properties }`，`properties` 里每个属性有 `type`（`VARIANT` / `BOOLEAN` / `TEXT` / `INSTANCE_SWAP` / `SLOT`）、`defaultValue`、`variantOptions?`、`preferredValues?`、`description?`；属性名按 `set_instance_properties` 的口径原样返回（VARIANT 用裸名如 `Size`，BOOLEAN/TEXT/INSTANCE_SWAP 带 `#id` 后缀如 `Label#2:0`）。与 `get_local_components`（子树清单）不同，它针对单个组件、在大文件上也安全；`documentation: true` 还会返回组件自己的 description、`descriptionMarkdown` 与 `documentationLinks`。

## 与 vault 已有知识的对应

| vault 已有 | provider-first 对应 |
|---|---|
| [[concepts/design-md-token-interpolation]] `{path.to.token}` 引用 | `token_map.candidate.ref` 引用 |
| [[concepts/design-md-anti-patterns]] Do's and Don'ts 决策规则 | `token_map.matchedBy: ['name']` 漂移警告 + `verify-me pick` 提醒 |
| [[entities/google-stitch]] DESIGN.md 自动化产出 | `component_map`/`token_map` 探测回 profile |

## 设计哲学背后

- **诚实失败分桶**：`matchedBy: ['name']`（name 漂移）/ `matchedBy: ['value']`（值相等但名字不匹配）/ `ambiguousWith`（多个候选无法判断）/ `ambiguousFrom`（同名不同声明文件）/ `unmapped`（无对应）—— 不输出模糊对
- **theme-aware**：`figmaModes: { Light, Dark }` 处理文件的主题轴；无 native modes 的 plan-limited workaround（paired collections / name groups）同样处理；带 `variableModes`（如 `{ color: "Dark" }`）的节点按该 mode 绘制
- **framework built-in vs arbitrary**：`tailwind spacing/4` 用 `p-4` 而非 `p-[16px]`；`line-height/7` 用 `leading-7`；`framework-builtin` **不是 gap**

## 相关

- [[projects/figwright/figwright]] 项目主页
- [[projects/figwright/concepts/design-context-grounding]] `get_design_context` 抽象
- [[projects/figwright/skills/figma-codegen-workflow]] 完整工作流
- [[projects/figwright/skills/figma-build-workflow]] 构建侧工作流（本页讲生成策略，那页讲落地流程）
- 工具速查 [[projects/figwright/references/figwright-tool-taxonomy]]
- 同类概念 [[concepts/design-md-format-spec]] / [[concepts/design-md-anti-patterns]]
