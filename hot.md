---
title: Hot Cache
updated: 2026-12-23T07:12:13Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=11 pages=4 cluster=mixed-local-sources ...
- [2026-12-23] REFRESH batch=12 pages=8 cluster=oh-my-openagent ...
- [2026-12-23] REFRESH batch=13 pages=6 cluster=bmad-method ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 13 刷新 stale 队列入链和 58 的 BMad 簇 6 页（delivery-loop 17 / named-agent 16 / named-agent-architecture 9 / customize-skill 6 / build-workflow 5 / preventing-agent-conflicts 5），全部对照上游 v7.3.0（2026-12-23 发布）docs 与 6 份 agent customize.toml。修掉的硬错误：命名 agent 5→6（补 Sofia bmad-agent-po）；4 阶段改名为 Clarify / Plan / Build and verify / Learn and adjust 且「活动不是序列」；canonical 实施工作流 bmad-build → bmad-agent-dev（Amelia），两个旧名降级为兼容别名；review 档 none|quick|thorough → none|low|medium(默认)|high；customize 的「两层 override + 4 层解析器（推测）」→ per-skill 5 层栈 + 中心配置 4 层（挂 workspace 时 7 层）；v6 phase 文件夹与 v6.10 lane 都不存在了，v7.3 按模块分 core-tools(11 skill) / method / toolsmith / founder / creative；bmad-document-project 与 bmad-checkpoint-preview 已退役。新增：ticket 是每层 spec（Program/Initiative/Epic/Story + epic inception + 构建永远停在 built）；规模与赌注表（build session ≈500 行）；result file 契约（frontmatter + ## Verification & AC Proof 表格 + ## Review）；ORCHESTRATE（depth-1 worker + 隔离 worktree + merger subagent + DAG frontier）；auto 模式（分支护栏、复现 gate、Ruling:、5 键 JSON）；Winston 只定「两个 builder 会做反」的决策 + agent-readiness 评估 + reviewer 按 baseline_revision 读规则。6 页 lifecycle → reviewed、base_confidence → 0.85；trust-record 6 页；lint 干净只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
