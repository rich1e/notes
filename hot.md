---
title: Hot Cache
updated: 2026-12-23T08:09:20Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=14 pages=7 cluster=ptp-book ...
- [2026-12-23] REFRESH batch=15 pages=3 cluster=openlore ...
- [2026-12-23] REFRESH batch=16 pages=3 cluster=deepseek-harness ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 16 刷新 stale 队列 deepseek-harness 簇 3 页（capability-seam 9 / durable-session-log 9 / turn-step-flow 5，入链和 23），对照上游 HEAD 9e7a095（2026-12-17，PR #10732）；仓库已变 pnpm monorepo，root @deepseek-ai/dsh-root v0.3.0-rc.4，engines.node ^24.22.3 || >=26.13.1，包名带 @deepseek-ai/dsh- scope。capability-seam：旧 12 行清单大面积失效——dsh-workflow / dsh-workflow-worker 整个 seam 消失；dsh-llm-openai、dsh-skill-local、dsh-skill-catalog、dsh-web、dsh-web-search、dsh-web-fetch、dsh-subagent-fork、dsh-subagent-delegate、dsh-credentials-env、dsh-terminal 全部不存在，web 改为 ctx.browserUse + experimental-browser-use-*；dsh-llm 不是「一个 concern 的例外」，上游范例是 dsh-user-approval（Service Definition 与实现同包）；docs/capability-seams.md 是 scripts/gen-doc-graphs.ts 生成物（942 行 mermaid，pnpm run gen-doc-graphs），不能手改；补 architecture.md 的 Where new behavior goes 20 行扩展点地图、Agent Teams task policy 与共享 task board。durable-session-log：assistant/chunk* 不是 durable 事件，流式走 process-local 的 live agent/assistant-stream（start / transient chunk / end），唯一远端消费者是 Web Session-follow adapter；durable 清单为 turn/*、step/*、system/message、user/message、assistant/message、assistant/attempt、tool/*；推翻旧版「SESSION_FORMAT_VERSION = 0 且不写迁移代码」——上游已有迁移链（v0 session.jsonl[.zstd]，v1+ 小写 session.vN.jsonl[.zstd]，已提交 generation 永不改名/替换/删除，stat/list header-only 取数字最大 canonical generation，read open 不发布后继、write open 先校验再独占发布，每个相邻迁移包只管一个 vN→vN+1，迁移只给已被更晚 turn/start seal 的有界已发布重启补缺失 turn/end），bump 只在现有 discriminator 无法防不安全解释时发生；补 dsh-session-projection 的 ctx.sessionProjections / getProjections() / AgentRegistry.turnBoundaryOf(session)，AgentLoop 拥有 modelSelection + inbox；fork API 改为 ctx.agents.create({ sessionId, source, inheritedEventCount, meta: { isSeeded: true } })，creation/resume/fork 统一走 ctx.agents 委派 loop factory 与 ctx.sessionData 的 loop-owned SessionData，Setup 顺序 SessionStore entry → session/created → agent/created；旧 Open Question「SQLite vs PostgreSQL」已答：实现 SessionPersistence（create/open/stat/list/export），默认 JSONL provider。turn-step-flow：loop 层级是 4 个单位（补 exchange：从第一个 step admit 人类输入的 turn 到下一个这样的 turn，notice 唤醒的 turn 留在前一 exchange，Chat next-message folding 只展开最新 exchange）；round 是「包含一个 turn」不是「多 turn」，删掉上游没有的「Ralph 一次 fresh agent attempt」；流程补 7 步（snapshot model selection + capture ToolStep、startsRequestSeries? 入参、system/message 提交与 compaction 后重建 system head、request/header 与 request/context 按需记录、freeze model history、agent/assistant-stream 三帧、assistant/attempt 兜底）；agent/request 已 deprecated，只能调 controls 不能改 provider/model/effort，prepareCall() 绑 adapter，取消任一阶段既不提交 system 候选也不提交已接受 users；补 goal / goal round / goal activation（armed/disarmed 进程内许可，故意不进 durable replay，resume/fork 需 /goal 或模型 tool 的人类授权 mutation，由 dsh-command-goal 贡献）；waterfall 必须 next()、agent/turn-stopping serial 无 next()、failed step 记缺失 tool result、AgentLoop 启动失败回滚并等串行 agent/created、shutdown 等完进行中工作、Subagent Activations 拥有 runtime tree membership；Cancel/Error recovery 路径更正为 docs/agent-lifecycle.md、docs/tool-execution-pipeline.md、docs/subsystems/core.md#the-agent-handle。3 页 sources 第二条去掉尾部括号注释，lifecycle=reviewed、base_confidence→0.85、trust-record 已记；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
