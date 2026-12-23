---
title: Hot Cache
updated: 2026-12-23T09:17:01Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=18 pages=3 cluster=gemini-notebook-mcp-cli ...
- [2026-12-23] REFRESH batch=19 pages=3 cluster=cloudflare-imgbed ...
- [2026-12-23] REFRESH batch=20 pages=3 cluster=figwright ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 20 刷新 figwright 簇 3 页（references/figwright-tool-taxonomy / concepts/provider-first-codegen / skills/figma-codegen-workflow，队列 indeg 各 5、入链和 15），对照上游 HEAD 390ad88（2026-12-21，@figwright/mcp 0.8.1）。硬错误：① 工具数 **112 → 147**（README「147 MCP tools」与 registry `DECLARED_TOOL_SPECS` 147 项一致）；旧页「Read ~30 / Write ~75 / Grounding ~7」→ 代码权威 `kind` 拆分 **read 25 / write 111 / local 11**（local = server 文件系统侧、无 plugin handler：use_file / save_screenshots / save_image_fills / export_pdf / export_video / analyze_project / scan_components / component_map / token_map / icon_map / design_diff）；② `design_context_guard` 不是 tool（是 `design-context-guard.ts` 导出的 `handleDesignContext`），`component_property` 不存在；③ registry 的 `strictArgs` 把每个 spec 包成 `z.strictObject` → 未声明参数被拒而不是静默丢弃（`additionalProperties: false` 进对外 schema），`WRITE_TOOL_NAMES` 由 `kind === 'write'` 派生、写工具带 server 生成的 `requestId` 供 plugin 去重。新增入页：多文件认领（`MORE THAN ONE FIGMA FILE IS OPEN` → `list_files` / `use_file({fileName|sessionId})` / `release: true`）、`get_component_api`（VARIANT 裸名、BOOLEAN/TEXT/INSTANCE_SWAP 带 `#id`）、`componentPropertyReferences`（characters / visible / mainComponent 接到 prop）、`projectTokens` 等值注解兜底、`ambiguousFrom`（同名不同声明文件）、SCSS `candidate.from` 必须按导入方重新解析 `@use`、`framework-builtin` + `builtin {scale, step}`（Tailwind / UnoCSS）、`colorProfile: DISPLAY_P3`、`design_diff` baseline 落 `.figwright/snapshots/`（`baseline-created` / `diff` / `no-changes` / `update: true`，Motion 摘要不足要重跑 `get_motion_context`）、map 文件 `docs/figma-component-map.md` / `docs/figma-token-map.md`（`source: 'map-file'` / `matchedBy: ['map-file']`、confidence 1、`staleOverrides`）、`profile.styling.classNaming`（ampersand / flat）、`analyze_project` 框架级联只到 next / nuxt / react / vue / svelte / solid-js / @angular/core（无 Astro / Remix / TanStack Start 专门检测）。3 页 draft → reviewed、base_confidence 0.50 / 0.55 / 0.55 → 0.90 / 0.85 / 0.88、trust-record 记 3 页；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
