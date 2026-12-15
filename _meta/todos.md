---
title: Todo Index
category: _meta
tags: [meta/todos]
sources: [conversation]
created: 2026-12-02
updated: 2026-12-02
generated_by: obsidian-wiki memory todo
---

# Todo Index

*Open threads carried between sessions. Written by `obsidian-wiki memory todo`;
safe to edit by hand — the table round-trips. An open item untouched for
30 days is reported stale rather than silently kept alive.*

| ID | Status | Thread | Origin | Created | Touched |
|---|---|---|---|---|---|
| t5 | open | Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature) | synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md | 2026-10-20 | 2026-10-20 |
| t6 | open | 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKit 通用行为,否则该叙事应收窄为 attachment + line-fragment 专属(来自 synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework) | synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md | 2026-10-20 | 2026-10-20 |
| t7 | open | 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默 reset → 真实数据丢失路径(来自 synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default) | synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md | 2026-10-20 | 2026-10-20 |
| t8 | open | 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测带还是跟着 VID/load-line 走(来自 synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting) | synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md | 2026-10-20 | 2026-10-20 |
| t9 | open | skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带)。照抄示例会重复声明 tpm。待修:删掉示例里的 tpm 行,只留 sensible + resurrect | skills/tmux-gpakos-config.md | 2026-10-21 | 2026-10-21 |
| t10 | open | 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知);(2) 跑 while true; do echo 'price: $100'; sleep 2; done,看是否立刻误报(输出以 $ 结尾 → 应误报)(来自 concepts/appearance-based-process-completion-detection) | concepts/appearance-based-process-completion-detection.md | 2026-10-21 | 2026-10-21 |
| t11 | open | tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 | tmux-whistle | 2026-10-21 | 2026-10-21 |
| t12 | open | tmux-whistle: 仓库还不是 git repo，要发布走 tpm 需 git init 并推 GitHub | tmux-whistle | 2026-10-21 | 2026-10-21 |
| t13 | open | 修 manifest 键漂移:12 条 _raw/X 键与 22 个已归档源补录,stats 三字段重算 | wiki-status 10-22 | 2026-10-22 | 2026-10-22 |
| t14 | open | 修 38 条 wiki 层断链,历史 consolidation-* 报告页按约定不改 | wiki-status 10-22 | 2026-10-22 | 2026-10-22 |
| t15 | open | 处理 31 个 stale core 页:剪藏直转未改写的需重写不是刷新 | wiki-status 10-22 | 2026-10-22 | 2026-10-22 |
| t16 | open | 验证 concepts/iterm2-tmux-bottom-gap 的 PAD=2 是否随显示缩放变化：接非 Retina 外接屏或改窗口缩放后重跑 iterm-fit.sh --calibrate，对比三个常量是否稳定 | concepts/iterm2-tmux-bottom-gap.md | 2026-10-23 | 2026-10-23 |
| t17 | open | 翻页动画中途反向时 SwiftUI 的插值接续曲线拼接策略是什么？影响『可中断性免费』的成立边界 | synthesis/concepts-swiftui-scrollposition-paging-pattern × concepts-animation-easing-functions.md | 2026-10-30 | 2026-10-30 |
| t18 | open | iOS 18+ onScrollGeometryChange 与 scrollPosition 双向绑定，哪条通道做连续视差开销更低？需 120Hz 实测 | synthesis/misc-web-youtube-com-watch-v-iolpclpxgsy × projects-dayfold-concepts-drawer-architecture.md | 2026-10-30 | 2026-10-30 |
| t19 | open | 每页独立渐变配色进入 Item 模型后，切页中间态色标插值是否需要 animatableData 辅助？ | synthesis/misc-web-youtube-com-watch-v-iolpclpxgsy × projects-dayfold-concepts-drawer-architecture.md | 2026-10-30 | 2026-10-30 |
| t21 | open | 在不含 TPM 的原生 tmux 上验证四层覆盖模型：set / bind / set-hook 的覆盖语义是否真的互不相同，还是只有 hooks 例外 | synthesis/concepts-config-load-order-and-override × concepts-tmux-local-override-pattern.md | 2026-11-11 | 2026-11-11 |
| t22 | open | 取 20 个真实 agent 提问并标注是否有唯一正确答案，量化确定性记忆层与叙述记忆层的覆盖边界（<30% 则两页结论应改写为分工而非范式） | synthesis/concepts-deterministic-agent-memory × concepts-claude-mem-memory-architecture.md | 2026-11-11 | 2026-11-11 |
| t23 | open | 在 3 个未参与推导的 MCP server / CLI 上省略可选参数各跑一次，检查「返回成功但产物不符」是否复现（0/3 → 该模式降级为个别工具缺陷） | synthesis/concepts-mcp-server-protocol-quirks × concepts-ai-cli-hard-limits.md | 2026-11-11 | 2026-11-11 |
| t24 | open | 用同一个模糊任务分别跑 Agent Teams 与 omo ultrawork，比较人工介入次数与完成度，检验「停止条件是新的可靠性瓶颈」 | synthesis/entities-claude-code-agent-teams-feature × entities-oh-my-openagent.md | 2026-11-11 | 2026-11-11 |
| t25 | open | 统计 _meta/todos.md 与 HANDOFF.md 的维护待办中「框架自述与行为不一致」的占比（<20% → 自举漂移结论降级为框架 bug 清单） | synthesis/concepts-obsidian-wiki-vault-structure × entities-obsidian-wiki-framework.md | 2026-11-11 | 2026-11-11 |
| t26 | open | 把 statusline 插件收进 tmux-whistle 仓库（hooks/opencode/statusline + install.sh 软链），换机可直接装 | skills/opencode-tui-statusline | 2026-11-17 | 2026-11-17 |
| t27 | open | 验证 t3 workflow 子命令在 v0.1.11 是否可用：docs/user/workflows.md 有描述，但本机 t3 --help 无 workflow、app.asar 也无 workflowsEnabled —— 判断是版本领先还是 Labs 开关 | synthesis/Research: T3 Code.md | 2026-11-23 | 2026-11-23 |
| t28 | open | Hook 捕获能否通过同步落盘 + 事件序号 + commit hash 接近可重放？代价多大？ | synthesis/concepts-claude-code-hooks-lifecycle × concepts-deterministic-agent-memory.md | 2026-12-02 | 2026-12-02 |
| t29 | open | 相同任务集上，3 个专业 agent 与 3 个通用 agent 的总 token、返工次数与最终质量对照，验证专业化 U 形成本模型 | synthesis/concepts-agent-team-cost-overhead × concepts-ai-tool-specialization.md | 2026-12-02 | 2026-12-02 |
| t30 | open | Agent Teams 在 /resume 后是否读取 shared MD / mailbox？残留 file lock 是否会阻塞下一次团队？ | synthesis/concepts-claude-code-agent-teams × concepts-deterministic-agent-memory.md | 2026-12-02 | 2026-12-02 |
| t31 | open | SwiftUI body 的 MainActor 保证在不同 SDK 版本是否一致？Observation 下跨 actor 的 @Observable 类型应如何标注隔离？ | synthesis/swift-concurrency × swiftui-framework.md | 2026-12-02 | 2026-12-02 |
| t1 | done | Agent Teams 簇深化:5 个 synthesis 页已覆盖 cost/display-modes/race-condition × feature 三角,下一步可考虑 concepts/claude-code-three-modes × entities/claude-code-agent-teams-feature(正交 vs 替代),或 9 个已知限制的集中页面(lint 候选) | hot.md 2026-08-31 WIKI_SYNTHESIZE | 2026-10-20 | 2026-10-20 |
| t2 | done | DESIGN.md 校准回路:format-spec × awesome-design-md 已建,邻近候选 concepts/design-md-format-spec × entities/google-stitch(co=6 同未覆盖)或 concepts/design-system-as-ai-context × entities/google-stitch(co=6)可继续延伸生态图 | hot.md 2026-08-31 WIKI_SYNTHESIZE | 2026-10-20 | 2026-10-20 |
| t3 | done | 确定性哲学的子系统全集:deterministic-agent-memory ↔ OpenLore + Agent Teams race 已覆盖;下一步候选 concepts/agent-operating-system × concepts/deterministic-agent-memory(co=9 顶级未覆盖对),以解释 AOS 作为哲学的全集框架 | hot.md 2026-08-31 WIKI_SYNTHESIZE | 2026-10-20 | 2026-10-20 |
| t4 | done | dayfold 图文混排编辑器 5 页集群(2026-09-03 ingest 完成):uitextview-intrinsic-width-overflow + nstextattachment-bounds-overflow + swiftui-editor-scrollview-vs-attachment + auto-expanding-texteditor-scroll + references/uikit-nstextattachment-vs-appkit,5 页 cross-link 全部到位。下一步候选 wiki-synthesize:与 concepts/swiftui-framework 或 references/ios-design-patterns 跨域合成,或与 concepts/textkit-layout 做 TextKit 内核深度链接 | hot.md 2026-09-03 ingest | 2026-10-20 | 2026-10-20 |
| t20 | done | wiki-ingest 页面体积约束的落点未定：改 pipx 包(_data/skills)会被 pipx upgrade/setup 覆盖；倾向新建本地 skill wiki-page-limit + AGENTS.md 常驻规则，但独立 skill 不会被 wiki-ingest 自动调用，需确认挂载方式 | concepts/obsidian-large-markdown-renderer-oom.md | 2026-11-05 | 2026-11-05 |
