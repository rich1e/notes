---
title: Hot Cache
updated: 2026-12-23T07:58:28Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=13 pages=6 cluster=bmad-method ...
- [2026-12-23] REFRESH batch=14 pages=7 cluster=ptp-book ...
- [2026-12-23] REFRESH batch=15 pages=3 cluster=openlore ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 15 刷新 stale 队列 OpenLore 簇 3 页（no-llm-hot-path 17 / static-analysis-knowledge-graph 13 / commit-gate-guardrails 8，入链和 38），对照上游 v3.11.2（HEAD 77eefd6，2026-12-22，engines.node ^22.22.0 || >=23.5.0）；本地 gitingest 快照是 v2.1.8（2026-08-03），跨了大版本。修掉的硬错误：preset substrate 13→15 tools、full 73→84 tools（README:70），schema 预算 ~22k tokens→21,000 字节；PageRank 从「~20 iterations 收敛」改为 PAGERANK_MAX_ITERATIONS=100 + CONVERGENCE_TOLERANCE=1e-6（damping 0.85 不变）；significance 打分表补全（Name 漏 api/route/endpoint=25、store/reducer/action=22、index=15，util/helper 要带 constant、test/spec 要带 mock；Path 漏 src/api+src/routes=20、src/components=18、lib/+packages/=15，且 src/models 要带 src/entities、src/services 要带 src/core；Structure 补三项 max 15/12/10 与 import 数量因子）；drift issue kind 从「5 类」改为 8 类且名字写错——orphaned 应为 orphaned-spec、adr_gap/adr_orphaned 应为连字符 adr-gap/adr-orphaned，另补 v3 新增的 memory-drifted / memory-orphaned（配 --memory-scope changed-files|repository），并补严重度（gap=ERROR、uncovered=WARNING、adr-gap=INFO，ADR 类固定 info 且排除 superseded/deprecated）；删掉「大仓 >5000 源文件 live embedding 自动降级 signature-only」——上游 signature-only symbols 指索引里只有签名没有函数体的符号，不是大仓降级；删掉 claude-mem 仍用 Chroma 的说法（已改 bun:sqlite + WAL + FTS5 + 本地 embedding）。补的大缺口：两个 pre-commit hook 方向相反互不替代（drift reactive vs decisions gate proactive，sentinel .git/OPENLORE_GATE_RAN，pending 在 .openlore/decisions/pending.json 且自动 gitignore）；watch 语义更正——默认只读上次 analyze 的 llm-context.json 不监听，--watch-auto 才增量，且增量重索引含 call-graph 边，但 watcher 不重算 pageRank/betweenness（O(graph)，留给下次全量 analyze）；--use-llm 只后处理 gap 类；--suggest-tests 扫 // openlore: {} 标签不跑测试；v3 新增 .olbundle + openlore import 的 CI bootstrap、openlore analyze --shard（不发布仓库级 freshness 指纹，状态记在 .openlore/analysis/workspace-shards.json）、verify_change（pre-commit action receipt，advisory、grader-not-author，--preset verify）、report_coverage_gaps（select_tests 的结构逆，只报「没有可达测试」）、briefing_since（tier surprising-change > hub-change > chokepoint-change > ordinary-change，全部来自既有 classifier，无加权分）；architecture-invariants 三规则精确语义（layers 键序 top→bottom 且下层依赖上层即违规，编译到 classifyLayerEdge；forbidden；allowedOnly 模块内依赖始终允许），上游原话 Opt-in and inert until a repo declares rules，orient 另挂 architectureViolations caution block。另记上游自身不一致：docs/ci-cd.md 示例写 node-version 20 但 engines 要求 22.22+，未抄进 vault。3 页 sources 第二条去掉尾部括号注释（原写法让框架判 missing），lifecycle=reviewed、base_confidence→0.85、trust-record 已记；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
