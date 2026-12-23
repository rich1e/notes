---
title: Hot Cache
updated: 2026-12-23T03:30:47Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] MAINTENANCE action=refresh_stale_core_batch7 pages_updated=7 pages_verified_against_source=7 ...
- [2026-12-23] REFRESH batch=8 pages=3 cluster=swiftui-rich-text ...
- [2026-12-23] REFRESH batch=9 pages=2 cluster=synthesis-local-sources ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 9 刷了两页 vault 页作源的合成页(AOS × 确定性 agent 记忆、设计系统作为 AI 上下文 × Google Stitch),源全是 vault 内已 review 页。修掉的硬错误:AOS 已在 2026-12-18 重写成五层 memory 分工 + compact 同步点 + 事件驱动,不再是「进程 / 文件锁 / 系统调用」哲学框架;OpenLore 索引是 .openlore/ JSON(无锁),SQLite 属 claude-mem;「vault 唯一走完 哲学→实体→skill→合成 四层」不成立(claude-mem、treehouse 同样四层);Stitch 是 Google Labs 的 Web 工具,输出结构化 HTML/CSS + DESIGN.md,不是 Figma plugin 也不产出 Figma 原型;figwright 是独立的 Figma 双向 MCP server,与 Stitch 可串联而非复用协议;「MCP 鉴权 token 与 AI 生成 token 的双层经济」把凭证 token 与 LLM token 成本混为一谈。共现页按框架重算:AOS×DAM 13→25、设计系统×Stitch 10→14。Agent Teams 的「tmux pane 隔离域」也已过时(2 种显示模式 / 4 个 teammateMode 值,默认 in-process)。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
