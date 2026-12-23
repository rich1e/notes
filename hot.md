---
title: Hot Cache
updated: 2026-12-23T06:54:50Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=10 pages=4 cluster=ique-dsi ...
- [2026-12-23] REFRESH batch=11 pages=4 cluster=mixed-local-sources ...
- [2026-12-23] REFRESH batch=12 pages=8 cluster=oh-my-openagent ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 12 刷新 stale 队列里入链最高的簇：oh-my-openagent 8 页（indeg_sum 68），全部对照上游 dev（package 5.1.184 / release v5.1.183）docs 与源码。修掉的硬错误：edition 2→3（新增 OmO Native 独立 omo 命令 + senpi 引擎）；Ultimate agents 11→10（Librarian 已删）；hooks 54+→58 slots；内置 MCP 5→4；category 4→6 且 ultrabrain 已并入 deep（旧页 fallback 与主路由相同是抄错）；Highlights 标题写 17 行实际 20；Light 组件 8→11、plugin-scoped MCP 5→4（codegraph 移除）；/ulw-loop slash command 已删改 /goal；Team Mode lead 不再是 spec 成员、12 个 team_* 工具补全清单；Hephaestus provider 换成员且支持模型扩到 GPT-6 全系；Sisyphus 链首升到 claude-opus-5-6 与 kimi-k3.1-pro；遥测开关改为 omo telemetry off 加 6 个全局 env；49 美元/月价格上游已不列；「Anthropic blocked OpenCode」上游已无此句。补的大缺口：skill MCP 隔离键与 timeout 与 OAuth 2.1、Team Mode 存储布局与 .delivering TTL、plan-gate 三条件、ulw-execute 5 道 gate 与 ledger、model_profile 4 lane。3 条上游文档漂移记入 Open Questions（overview.md 仍写已退休的 capable profile、hyperplan SKILL.md 旧配置路径与过期模型表、hephaestus 错误文案漏 GPT-6）。lint 干净：broken_links 0 / orphan 0 / undated_claims 0，只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
