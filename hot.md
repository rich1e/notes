---
title: Hot Cache
updated: 2026-12-23T09:52:55Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=20 pages=3 cluster=figwright ...
- [2026-12-23] REFRESH batch=21 pages=2 cluster=smokeless-umaf ...
- [2026-12-23] REFRESH batch=22 pages=3 cluster=throttlestop-alienware ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 22 刷新 ThrottleStop / Alienware 簇 3 页（references/techpowerup-m16-r1-undervolt-thread 9/21、references/ultrabookreview-throttlestop-guide-2026 9/20、concepts/throttlestop-options 7/11，入链和 47）。源：UltrabookReview 指南原文（直连 403 → r.jina.ai 27,740 B，页面时间 2025-01-01）、maketecheasier（2023-07-26 / 更新 2023-08-16，200）、techpowerup 线程 Wayback 20241105224526 快照（第 1 页 of 3）。**Dell KB 页未刷新**：两源直连 403、r.jina.ai 403、Wayback CDX 空、archive.ph 超时 → 源不可核实，留在队列。硬错误：① FIVR 不是「4 个轨道」，指南写 FIVR control 有 6 个元素，只关心 CPU Core / CPU Cache / Intel GPU；② Speed Shift EPP 取值 **0–255**（0 = 偏好最高频率、255 = 偏好最低基频；插电 0–32、AC profile ≤64、电池 ≥128），旧页「0 最激进 / 128 最保守」错；③ TPL 旧页写成「最高性价比降温按钮」并给 PL1/PL2/Tau/PL4 数值 —— 指南原文说它主要用于在 BIOS 没开 Speed Shift 的机器（XPS 9550/9560）上启用 Speed Shift，有些用户声称能设 PL1/PL2 但**作者本人没能成功**；④ Turn On/Off 改为「实际已无实质作用」，maketecheasier 2023 仍写点 Turn On 属旧口径；⑤ 「mV Boost @ 800 MHz = +100 mV」三处零命中，移入源未覆盖；⑥ 「i9-13980HX 可达 -150 mV 稳定」与源相反（A&P211 在 -155 mV 不稳、保持 -105 mV）；⑦ 平台支持矩阵、MSR 0x150 RO、i5-14500HX 灰显、Surface、Ryzen Controller、Prime95 在指南里全部零命中。新增入页：9.7 与 9.7.3 beta（2025-04，Arrow Lake）、XTU → TS 迁移警告（先重置 XTU、卸载、重启，否则 TS 把 XTU 改过的寄存器当默认值）、重置 = 删 ThrottleStop.ini 后冷关机、MFC120u.dll → 2013 VC++ redist、Limit Reasons（TDP Throttle / PROCHOT [#]C，ThinkPad X1E Gen 2 设为 92°C）、底部 6 按钮 FIVR/TPL/BCLK/C#/DTS/CLR、Options 的 profile 与 DTS 告警（作者用 DTS 20 = 80°C）、failsafe profile 降最大倍频、maketecheasier 实测 90°C → 70–75°C、Windows 11 虚拟化 / WSL 2 导致 TS 失效、Unlock Adjustable Voltage 灰显 = 该机不支持 TS 降压 + FIVR 菜单 "Locked" 标记。3 页 base_confidence 0.75 / 0.82 / 0.80 → 0.78 / 0.85 / 0.85，trust-record 记 3 页；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
