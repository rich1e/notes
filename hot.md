---
title: Hot Cache
updated: 2026-12-23T05:40:33Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=9 pages=2 cluster=synthesis-local-sources ...
- [2026-12-23] REFRESH batch=10 pages=4 cluster=ique-dsi ...
- [2026-12-23] REFRESH batch=11 pages=4 cluster=mixed-local-sources ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 11 刷了 stale 队列里最后 4 页本地可复核页(入链全为 5):3 页合成页 + journal/nds-flashcard-memories,源全是 vault 内页与剪藏,无外部抓取。三页合成页的共现数用 /tmp/cooc_b11.py 重算后全部改正:agent-team-race-condition × deterministic-agent-memory 6→11(含本页)、bmad-delivery-loop × agent-operating-system「3 页」→7(含本页)、database-as-platform × no-llm-hot-path「3 页」→**只有本页 1 页**(两概念在 vault 里几乎无交集)。修掉的硬错误:RPCDriftError 属于 entities/gemini-notebook-mcp-cli / concepts/rpc-drift-hot-patch,不是 OpenLore;OpenLore 介质是 .openlore/ JSON 索引(可 .gitignore、可重建、无锁),不是「git history + 编译产物」;Agent Teams 文件锁的实现官方未公开(源页明说三条可能路径是推测),原页的「POSIX 文件锁 + 原子 rename」与「文件锁 < 1ms/claim」无源;AOS 五层被压成四层(把 Auto Memory 与 claude-mem 合成一行,还把 compact checkpoint 当第五层),compact 模板实为 7 段(Done/Todo/Decisions/Risks/Open Questions/Next Actions/Candidate Long-term Memories)而非「当前目标/已读文件/测试结果/决策理由/失败原因」;bmad-checkpoint-preview 在 v7 已改名 bmad-walkthrough;no-llm-hot-path 的参考实现是 OpenLore,SQLite 是 claude-mem 的后端(bun:sqlite+WAL+FTS5+本地 embedding,Chroma 已移除)。journal 页删掉 4 处无源说法(DS Two 自带缓存模拟 GBA 不卡、HK 内核最优秀/可刷 bl2ck/2017-18 停产/市面基本是假的、横向排序 r4hk > dsone > r4com > r4cn)并纠正 ChisFlash「带时钟」的误读(源里是「或许之后买一张时钟卡」)。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
