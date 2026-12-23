---
title: Hot Cache
updated: 2026-12-23T03:53:58Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=8 pages=3 cluster=swiftui-rich-text ...
- [2026-12-23] REFRESH batch=9 pages=2 cluster=synthesis-local-sources ...
- [2026-12-23] REFRESH batch=10 pages=4 cluster=ique-dsi ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 10 刷了 iQue DSi 簇 4 页(菜单软件一览、商店与点数、亲子管理、主机设置),源是 buckets/books/DSiSoftware.pdf(《iQue DSi 操作篇 使用说明书》,神游科技,TWL-CHN(B),TWL-001(CHN);PDF 39 物理页每页含 2 页手册内容,手册页码 p.02–p.72)。修掉的硬错误:菜单页「超级力欢兄弟」→「NEW 超级马力欧兄弟」(原文是「插图左侧图标为…」);「剩余盒子数量与软件数量相同」→「只可添加与此图标数量相同的软件」;「按 [内]/[外] 键切换至照相机模式」把进入照相机模式与模式内内外照相机切换混为一谈;商店页「补充」→「补换」、软件限制漏了「退货」、亲子管理把「仅对使用进行限制,无法限制购买点数」写成「无法购买」;亲子管理页「秘密问题」应为「秘密问答」、「部分分用户制作」应为「部分用户制成」、设置流程漏「下一步→确定」、验证密码用途漏「临时」;主机设置页触摸屏校准漏了「左上」、「颜色不变即麦克风故障」是无源推断、亮度「4 档」源里没有、软件管理无法复制由 6 条压成 7 条、闹钟屏幕变暗发生在设置完成时而非响铃时。方法论收获:该手册的按键与图标大量是字形/图片,pdftotext 取不到,凡涉及键名(照相机模式按键、PictoChat 主机按键操作键盘、主机设置页面切换图标)一律标 ^[inferred]/^[ambiguous],不猜键名;方位类断言(用户名左上角、电池右上角)同样只能标图示推断。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
