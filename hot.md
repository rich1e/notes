---
title: Hot Cache
updated: 2026-12-23T07:46:42Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=12 pages=8 cluster=oh-my-openagent ...
- [2026-12-23] REFRESH batch=13 pages=6 cluster=bmad-method ...
- [2026-12-23] REFRESH batch=14 pages=7 cluster=ptp-book ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 14 刷新 stale 队列入链和 50 的 ptp-book 簇 7 页（ptp-bmca 9 / ptp-delay-measurement 9 / ptp-clock-types 8 / ptp-message-types 7 / ptp-port-state-machine 6 / ptp-tlv-extension 6 / white-rabbit 5），全部对照上游 HEAD 4bb6763（2026-12-13，基线 c29f577 之后 20 个 commit）。本地 gitingest 源已过期：2.1/2.5/2.8/2.9/2.12/2.17 被标成 [Binary file]，必须用上游 HEAD。修掉的硬错误：时钟类型从「四种角色 GM/BC/TC/OC」改为「三种类型 OC/BC/TC + 指挥家 GM」（2.1 已改名重写）；clockAccuracy 0x2C 从「>10ms 未知精度」改为「≤25ms 内部振荡器」，未知是 0xFE；clockClass 补 14/58/193，52 与 187 改为降级替代 A/B；BMCA 比较顺序补 stepsRemoved（仅 grandmasterIdentity 相同时）与防环门限 min(255, maxStepsRemoved)，补 foreignMasterList 合格门限（4 个 announceInterval 内 ≥2 条 sequenceId 不同的 Announce，父时钟豁免）与 M1/M2/M3/S1/P1/P2 决策码；12 交换机故障根因从「靠 clockIdentity 决胜」改为「无 priority1 层级 + GPS 楼顶雷雨致 clockClass 6↔7 抖动 + announceReceiptTimeout=2」三因素叠加；bmc.c 从「约 150 行」改为 175 行 4 函数（dscmp/dscmp2/portid_cmp/bmc_state_decision）；状态机从 port.c 改为 fsm.c 337 行（ptp_fsm 200 行），补 PS_GRAND_MASTER 非标准第 10 状态、DISABLED 与 PASSIVE 的报文权限、LISTENING/PASSIVE/UNCALIBRATED/SLAVE 超时直接升级 MASTER、MASTER/PASSIVE 退出必须经 UNCALIBRATED、qualificationTimeout 的 M1/M2 N=0 与 M3 N=stepsRemoved+1、剪枝发生在端口而非链路两端；延迟测量补 correctionField 完整式（one-step/two-step）、delayAsymmetry=(t_ms-t_sm)/2 且只污染 offset 不污染 meanPathDelay、Delay_Req 发送时机（平均 ≥0.9×2^logMinDelayReqInterval，取自最近 Delay_Resp）、P2P Option A/B 与两端各自测量、neighborRateRatio/cumulativeRateRatio 频率比前提；TLV 补 tlvType 分配表与传播属性、Announce 上 Propagate TLV 最迟 3 个 announceInterval、偶数长度理由（标准唯一硬性要求，非以太网帧对齐）、组织扩展 TLV 0x4000/0x8000、删掉上游不存在的 SECURITY_ASSOCIATION_UPDATE、L1_SYNC TLV 改为 L1 同步协商载体而非「携带相位校正信息」；White Rabbit 从 DMTD 10ps 改为 DDMTD（f_PLL=N/(N+1)×f_in，N=2^14，分辨率 8ns/16385≈0.488ps，时间戳精度 ±4ps，准确度亚纳秒），补 SyncE 频率同步、三层延迟测量与 1000BASE-BX10 单纤双向校准、高精度默认 Profile（profileNumber 3，强制 L1Sync/外部配置/时间戳校正/不对称校正，4.6ppm）、实测 L1 带宽 30Hz 与 3.3dB@16Hz。7 页 lifecycle=reviewed、base_confidence=0.85、trust-record 已记；lint 只剩 duplicate_stems 2。遗留：synthesis/concepts-ptp-clock-types × entities-white-rabbit 仍写「四种时钟角色」，skills/ptp-implementation 与 ptp-troubleshooting 及 2 个 ptp synthesis 页仍按旧口径，上游新增 en/ 英文版未摄入。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
