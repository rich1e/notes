---
title: Hot Cache
updated: 2026-10-22T07:59:23Z
pages: 554
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-10-22] INGEST source=vault:.okignore 再排除 Chronicle/ 与 Dashboard/ pages_created=0 pages_updated=0 ...
- [2026-10-22] INGEST source=vault:.okignore 再排除 Clippings/ pages_created=0 pages_updated=0 ...
- [2026-10-22] INGEST source=vault:.okignore 加 _meta 与四个根文件,trust-record 解锁 pages_created=0 pages_updated=0 ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

trust-record 之前在混合 vault 上完全无法运行 —— iter_trust_pages 返回全部页,_trust_metadata 在无 frontmatter 的页上抛 ValueError,而 TRUST_RESERVED_STEMS 只排除了 index/log/hot/_insights,漏掉 wiki-setup 自己装的 AGENTS.md/CLAUDE.md/GEMINI.md/README.md。用 .okignore 显式排除后解锁:信任页 554,已审 7、待审 547。lint 的 fail 现在只由 broken_links 驱动,而其中 24 条是代码块里的 bash 双括号与 TypeScript 元组被 wikilink 正则误判 —— 本 vault 结构上无法达到 pass。

## Flagged Contradictions

- [[concepts/config-load-order-and-override]] contradicts [[concepts/tmux-config-importance-override]]
- [[concepts/tmux-hook-semantics]] contradicts [[concepts/config-load-order-and-override]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
