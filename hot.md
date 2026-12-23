---
title: Hot Cache
updated: 2026-12-23T09:28:15Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=19 pages=3 cluster=cloudflare-imgbed ...
- [2026-12-23] REFRESH batch=20 pages=3 cluster=figwright ...
- [2026-12-23] REFRESH batch=21 pages=2 cluster=smokeless-umaf ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 21 刷新 smokeless-umaf 簇 2 页（concepts/alienware-bios-undervolt-unlock / entities/smokeless-umaf，队列 indeg 7 + 6、入链和 13）。三源对照：notebooktalk 线程（M16R1/M18R1 Smokeless UMAF Bios Options，Naberius，2024-05-15）、techpowerup 线程 Wayback 2024-11-05 快照（仅第 1 页 of 3、贴 #1–#25；live 被 bot check 拦，第 2/3 页无快照）、Smokeless_UMAF 上游 README（repo id 514438596，2026-12-23 读取）。硬错误：① 旧页「BIOS 1.13.0+ 选项消失」——源只说 1.12.1 及更早可用、之后菜单项消失，无 1.13.0；② 旧页整套 U 盘流程（FAT32 / 关 Secure Boot / F12 / Intel Advanced Menu 路径 / 备份 BIOS dump / Backup 功能）与 MSR 0x150 RO 锁、Intel ME check、XTU 无法降压、撞 100°C 跌到 1 GHz 在两个源里零命中，全部删除并移入「源未覆盖」；③ entity 页「基于 AMD Project UMAF 由社区移植 Intel」无源——README 只说 Intel 支持程度较低、下载包名 UniversalAMDFormBrowser；④「Secure Boot 解锁属官方允许的 OEM 维护操作 / TPM」无源，已删。入页要点：unclewebb（TS 作者）——TS 报 Undervolt Protection enabled 时不能降压，必须开机前禁掉；自测用 +5 mV 过压点 Apply，保护开不开都立刻反映在 FIVR 表。notebooktalk 菜单表：CFG Lock / Overclocking Lock / UnderVolt Protection → Disabled，Per Core Ratio Override OCLV2 = 57/57/54/54/52/52/49/49，P-core Voltage Offset -50 一般安全，Ring 与 GT 无公认安全值，Legacy Game Compatibility Mode → Enabled。Windows 侧：Core 与 P Cache 最重要、E Cache 收益小、iGPU 与 iGPU Unslice 一起降、IccMax 230 A vs 240 A、降 CPU Core 的 IccMax 给其余加、kurosagi01 6 步（alienfx-tools + Afterburner + 40x 倍频锁）、OP -120 mV 稳定 / -150 mV 冻结需 reset undervoltage lock、160W 散热上限、Element 31 只在 RTX 4080 及以上、PTM 7950 约 15% 热余量。entity：Loader unregister 原生 FormBrowser 加载自定义 UI，菜单只在从 U 盘启动的那一次开机可访问；变砖风险与 dangerous settings（P0State Vid / Curve Optimizer）；Dell 用户原生 BIOS 不再加载 → 删 BootManager 里的 Misc Option；仓库 2509★ / 165 forks / 1 open issue / main / 无 license。2 页 draft → reviewed、base_confidence 0.60 / 0.50 → 0.75 / 0.72、trust-record 记 2 页；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
