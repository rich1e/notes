---
title: Hot Cache
updated: 2026-12-26T02:30:02Z
pages: 701
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-25] VERIFY pages_updated=20 mode=stale_core_queue notes=stale core 队列 20 页全部定案。dayfold 6 页对照仓库 HEAD cf93476e 重写（arc...
- [2026-12-25] WIKI_UPDATE pages_created=5 pages_updated=1 source_repo=session/2026-12-24-sns
- [2026-12-25] INGEST_URL url=https://x.com/addyosmani/status/2132737146096353512 page=misc/web-x-com-addyosmani-status-2132737146096353512.md affinity={} ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 23 一次性刷新 stale core 队列全部 32 个可核实页（4 路并行：主 agent 5 页 n8n / chezmoi / terminal-music、AI-DB 10 页、Swift-UI 9 页、games-misc 8 页），队列 56 → 24；Dell KB 403 页未动。

主 agent 5 页：① workflow-automation-platform 三处硬错误——n8n 集成数官方三处口径不一（repo description 400+ / 官网首页 500+ native / README 1500+），旧页「Zapier 7000+、Make 500+ 并发 +23%、n8n 200+ 并发 ~800ms」里的并发与延迟数字全部无源删除；n8n 官方明确按 OSI 定义不算开源，旧页与 C# Corner 对比文都写成 open-source；n8n 3.0（2026-10-27）起自托管必须 Docker、npm/npx 停用，queue mode 属 Business 档起，定价改用官网 EUR 口径（Starter €20 / 2.5K executions、Pro €50 / 10K、Business €667 / 40K 仅自托管、Enterprise 200+ 并发）。② ai-agent-node-pattern 推翻重写：n8n 只有 1 个 AI Agent 节点，agent type 自 1.82.0 deprecated、3.0 移除 v1 与 SQL / Conversational / OpenAI Functions / Plan and Execute / ReAct 五种模式，全部等同 Tools Agent；另有 project 内一等 Agent 制品（Preview，Cloud 全档 + 自托管 2.32.3+），带 channels / schedules / sub-agents / guardrails（3.7.0 起，6 种默认类型 + Block / Redact / Send to review）；Data Tables 默认 200 MiB 上限、project 隔离、Code 节点不可直读；LangChain Code、Zep、Motorhead、Insert/Load 分离节点在 3.0 移除。③ fair-code-license：旧页「禁止做竞品」是错的，SUL 1.0 三条限制实为「仅内部业务或非商业/个人使用」「仅免费非商业分发」「不得改许可声明」；咨询与支持收费限制 2022 年已解除；旧记的 404 路径 /reference/license/ 现 301 到 /n8n-community-license，blog/fair-code/ 仍 404 已从 sources 移除。④ chezmoi：属性前缀 17 → 18，版本 2.71.1 → 2.75.0（2026-12-09，默认后量子 age 加密），stars 20.8k → 22,665、commits 5,700+ → 6,076；推翻三条「官方缺文档」断言（comparison table、architecture、externals 指南都存在），v3 讨论帖 #2673 原文是 may or may not happen。⑤ terminal-music：代码与 2018-04-10 原文逐函数一致，修正只在 zsh 能解析的 `&;`（bash / sh 报 syntax error），补原文 7 步迭代路径与除零、文件名空格、多播放器三条限制。

三个 subagent 的 27 页删掉数十条无源断言，最重的三处：scaling-laws 整段 Chinchilla 结论与 Kaplan 2020 原文方向相反（算力应主要花在更大模型上，数据只需 ~C^0.27）；Claude Code Agent Teams 的「5 种显示模式」官方只有 auto / tmux / iterm2，「15+ 不推荐」是误读；Kimi K3「代码评测第一」实为 9 项里只领先 2 项。YouTube 页字幕 8 条路径全失败，正文断言逐条标注不可核实。32 页 trust-record @2026-12-23T10:33:49Z；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
