---
title: Figwright 147 tool 分类
category: reference
tags: [figma, mcp, tool, figwright, reference]
sources:
  - https://github.com/awdr74100/figwright
  - https://github.com/awdr74100/figwright/blob/main/packages/mcp/src/tools/registry.ts
created: 2026-08-14T08:00:00Z
updated: 2026-12-23T09:13:34Z
summary: >-
  Figwright 暴露 147 个 MCP tool（registry 的 DECLARED_TOOL_SPECS 147 项，ListTools 顺序）；代码权威的
  kind 拆分是 read 25 / write 111 / local 11，README 的 Read / Write / Grounding 三分组是功能口径、
  与 kind 不 1:1。旧页「112 tool、Read ~30 / Write ~75 / Grounding ~7」已作废。
base_confidence: 0.9
lifecycle: reviewed
lifecycle_reason: "refreshed against upstream HEAD 390ad88 (@figwright/mcp 0.8.1, 2026-12-21)"
lifecycle_changed: "2026-12-23"
tier: supporting
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
---

# Figwright 147 tool 分类

Figwright 暴露 **147 个 MCP tool**（README「Figwright exposes **147 MCP tools** in three groups」）。

> Your MCP client lists every tool at connect time — that's always the authoritative, up-to-date catalog.

运行时权威目录是 `tools/list` 响应；代码侧权威是 `packages/mcp/src/tools/registry.ts` 的 `DECLARED_TOOL_SPECS`（147 项，注释写明「Every tool the MCP server registers, in ListTools order」）。本表按该数组逐项解析每个 spec 的 `name` 与 `kind` 得到，不再靠文件名推断。

## 三个权威口径

1. **`DECLARED_TOOL_SPECS` = 147**（`registry.ts`，ListTools 顺序）。
2. **`ALL_TOOL_SPECS = DECLARED_TOOL_SPECS.map(strictArgs)`** —— 每个 spec 的 `inputSchema` 被包成 `z.strictObject`，于是**未声明的参数会被拒绝而不是静默丢弃**（`additionalProperties: false` 会进到对外广告的 JSON Schema）。注释给了实测动机：`create_variable` 传一个它从来没有的 `value` 字段时，旧行为是校验通过、调用报 `ok: true`，而八个变量其实全是白的——「一个 agent 相信存在的参数，就是它对这次调用做了什么的信念；一个静默丢参数的写操作会为另一件事报成功」。
3. **`WRITE_TOOL_NAMES` 由 `kind === 'write'` 派生**（不手写清单）；写工具在 dispatch 处拿一个 server 生成的 `requestId`（跨重试稳定）供 plugin 去重副作用，读工具不需要。`kind: 'local'` 的 spec 必须声明 `serverOnlyArgs`（plugin 侧参数怎么记录）。registry 有一条测试断言这份清单与 plugin 的 handler map 保持同步，避免新工具只接一半。

## kind 拆分（代码权威）

| kind | 数量 | 含义 |
|---|---|---|
| `read` | 25 | 读画布 / 文档 / 节点 / 样式 / 变量 / 组件 / 字体 / 批注 / 原型 / Motion，含 `get_design_context`、`get_screenshot`、`list_files`、`ping` |
| `write` | 111 | 一切改 Figma 的调用（`WRITE_TOOL_NAMES` 的来源） |
| `local` | 11 | **server 本地文件系统侧、没有 plugin handler**：`use_file`、`save_screenshots`、`save_image_fills`、`export_pdf`、`export_video`、`analyze_project`、`scan_components`、`component_map`、`token_map`、`icon_map`、`design_diff` |

### read（25）

`get_annotations`、`get_component_api`、`get_design_context`、`get_document`、`get_fonts`、`get_local_components`、`get_metadata`、`get_motion_context`、`get_motion_styles`、`get_node`、`get_node_motion`、`get_nodes_info`、`get_pages`、`get_reactions`、`get_screenshot`、`get_selection`、`get_styles`、`get_variable_defs`、`get_vector`、`get_viewport`、`list_files`、`ping`、`scan_nodes_by_types`、`scan_text_nodes`、`search_nodes`

### local（11）

`analyze_project`、`component_map`、`design_diff`、`export_pdf`、`export_video`、`icon_map`、`save_image_fills`、`save_screenshots`、`scan_components`、`token_map`、`use_file`

### write（111）

`add_component_property`、`add_measurement`、`add_page`、`add_variable_mode`、`align_nodes`、`apply_animation_style`、`apply_manual_keyframe_track`、`apply_style_to_node`、`batch`、`batch_rename_nodes`、`bind_component_property`、`bind_variable_to_node`、`bind_variable_to_paint`、`boolean_nodes`、`clone_node`、`combine_as_variants`、`create_annotation_category`、`create_component`、`create_connector`、`create_effect_style`、`create_ellipse`、`create_frame`、`create_grid_style`、`create_instance`、`create_paint_style`、`create_rectangle`、`create_section`、`create_shape`、`create_text`、`create_text_path`、`create_text_style`、`create_variable`、`create_variable_collection`、`create_vector`、`delete_annotation_category`、`delete_component_property`、`delete_measurement`、`delete_nodes`、`delete_page`、`delete_style`、`delete_variable`、`delete_variable_collection`、`delete_variable_mode`、`detach_instance`、`edit_component_property`、`find_replace_text`、`flatten_nodes`、`flip_nodes`、`group_nodes`、`import_image`、`import_style`、`import_svg`、`import_variable`、`lock_nodes`、`move_nodes`、`navigate_to_page`、`outline_stroke`、`remove_animation_style`、`remove_manual_keyframe_track`、`remove_reactions`、`rename_node`、`rename_page`、`rename_variable`、`reorder_nodes`、`reparent_nodes`、`repeat_nodes`、`resize_nodes`、`rotate_nodes`、`set_annotations`、`set_arc`、`set_auto_layout`、`set_blend_mode`、`set_complex_stroke`、`set_component_documentation`、`set_constraints`、`set_corner_radius`、`set_effects`、`set_fills`、`set_image_fill`、`set_instance_properties`、`set_layout_grids`、`set_layout_props`、`set_mask`、`set_node_variable_mode`、`set_opacity`、`set_position`、`set_reactions`、`set_repeat`、`set_strokes`、`set_text`、`set_text_path`、`set_text_properties`、`set_text_range`、`set_timeline_duration`、`set_transform_3d`、`set_variable_code_syntax`、`set_variable_value`、`set_vector`、`set_visible`、`swap_component`、`ungroup_nodes`、`unlock_nodes`、`update_annotation_category`、`update_effect_style`、`update_flows`、`update_grid_style`、`update_measurement`、`update_paint_style`、`update_text_style`、`update_variable`、`update_variable_collection`

## README 的三分组（功能口径，与 kind 不 1:1）

- **Read** —— 选择 / 文档与节点检视 / 样式 / 变量 / 组件 / 字体 / 原型 reactions 与 flows / Motion 动画状态 / 截图 / 原始 image-fill 资产 / PDF 导出 / 动画帧视频导出（MP4 / GIF / WebM）；外加 `list_files` / `use_file` 跨多个打开的 Figma 文件工作。
- **Write** —— frame / 文本 / 形状（线、多边形、星形、布尔运算、flatten）/ FigJam connectors / auto-layout / 对齐与分布 / effects / 图片（新图层或写入已有图层的 fill）/ 样式（含文档链接）/ 变量（含 description、scopes、发布、导入 team library 的变量与样式、把 frame 切到 Dark 之类的 mode）/ 组件（含 boolean / text / instance-swap 属性与 description + documentation link）/ Dev Mode annotations 及其分类与测量 / 页面 / 原型 reactions 与 flows / Motion 动画（keyframe、animation-style 预设、timeline）/ 3D 变换 / Figma Draw（从任意 SVG path 数据逐点绘制与编辑矢量路径、outlined strokes、repeat groups、text on a path、brush / dynamic / variable-width strokes、pattern fills）；外加 `batch` 一次施加多处编辑。
- **Grounding** —— `get_design_context`（忠实、去重的设计上下文）、`component_map` / `token_map` / `icon_map`（把 Figma 数据接到你的代码库）、`design_diff`（对照保存的 baseline 报告变更）。

注意口径差：README 把 `save_image_fills` / `export_pdf` / `export_video` / `use_file` 归在 Read、把 `get_design_context` 归在 Grounding，而代码里它们分别是 `local` / `local` / `local` / `local` / `read`。**判断「这个调用会不会改 Figma」看 `kind`；判断「它属于工作流哪一步」看 README 三分组。**

## registry 数组里的分段注释（不是完整分类）

| 注释 | 数组里跟了多少项 |
|---|---|
| `// Reads` | 30（25 read + 5 local） |
| `// Server-local (filesystem; no plugin handler — like save_screenshots). analyze_project is an optional standalone probe; scan_components / component_map also run detection internally.` | 6 |
| `// Writes` | 18 |
| `// Figma Draw` | 6 |
| `// Vector geometry` | 81 |
| `// Motion (beta) — Figma Design only` | 6 |

`// Vector geometry` 之后跟的 81 项并不都是矢量工具（样式、变量、批注、测量、组件、页面、reactions、图片、形状都在这一段），所以这些注释只能当**分段标记**，不能当分类依据。`// Motion (beta) — Figma Design only` 标的是 6 项：`apply_animation_style`、`remove_animation_style`、`apply_manual_keyframe_track`、`remove_manual_keyframe_track`、`set_timeline_duration`、`batch`。

## 旧页（112 tool 版）已作废的断言

- 「112 MCP tool」→ **147**（README 与 registry 数组都是 147）。
- 「Read ~30 / Write ~75 / Grounding ~7」→ 权威拆分是 **read 25 / write 111 / local 11**；README 的 Grounding 组是 5 个工具（`get_design_context` + 三个 map + `design_diff`），`analyze_project` / `scan_components` 不在 README 的 Grounding 列表里。
- `design_context_guard` **不是 tool**：`packages/mcp/src/tools/design-context-guard.ts` 导出的是 `handleDesignContext`（`get_design_context` 的守卫包装），147 个注册名里没有它。
- `component_property` **不存在**：组件属性相关的注册名是 `add_component_property` / `edit_component_property` / `delete_component_property` / `bind_component_property`。
- 旧页漏掉的一批（现已补进上面的完整清单）：`use_file`、`get_component_api`、`get_motion_context`、`scan_components`、`align_nodes`、`boolean_nodes`、`flatten_nodes`、`flip_nodes`、`unlock_nodes`、`create_shape`、`create_vector`、`set_vector`、`outline_stroke`、`repeat_nodes`、`set_repeat`、`create_text_path`、`set_text_path`、`set_transform_3d`、`set_complex_stroke`、`set_image_fill`、`import_style`、`import_variable`、`update_variable`、`update_variable_collection`、`delete_variable_mode`、`set_node_variable_mode`、`remove_reactions`、`update_flows`、`set_annotations`、`create_annotation_category` / `update_annotation_category` / `delete_annotation_category`、`add_measurement` / `update_measurement` / `delete_measurement`、`set_component_documentation`、`create_connector`、`create_section`、`get_vector`。

## 完整清单权威来源

```
npx -y @figwright/mcp@latest
# 启动后,mcp client 的 tools/list 返回完整 catalog(动态)
```

## 相关

- [[projects/figwright/figwright]] 项目主页
- 设计哲学 [[projects/figwright/concepts/provider-first-codegen]]
- 工作流 [[projects/figwright/skills/figma-codegen-workflow]]
- 协议 [[projects/figwright/references/figwright-shared-protocol]]
