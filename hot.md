---
title: Hot Cache
updated: 2026-12-23T02:20:57Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-22] MAINTENANCE action=trust_ledger_record_batch1 pages_recorded=4 reviewed_at=2026-12-21T17:12:39+08:00 ...
- [2026-12-23] MAINTENANCE action=refresh_stale_core_batch4 pages_updated=10 pages_verified_against_source=10 ...
- [2026-12-23] MAINTENANCE action=refresh_stale_core_batch5 pages=9 source=epub_ios17_app_development_for_beginners ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

农历不是查表常量，而是天文时刻 + GB/T 33661 规则的产物：合朔定初一、冬至月为十一月、无中气置闰、大小月由朔间隔决定；干支年看立春、生肖看春节。LunarCore 用 Meeus 算法离线生成 804B 农历表 + 9.6KB 节气表，表外算法兜底，并暴露了 SPEC 与实现关于节气是否存表的漂移。此前结论仍成立：图像重建脚本强制+模型判断、原生外壳+Web 渲染器、专业化三轴、MCP 按工作切 profile、T3 Code 先改 Supervised。新增：codex 0.172+ 的自定义 provider 可用 [model_providers.<id>.auth] 命令在请求时取凭据（如 macOS Keychain），无需 env_key，托管 daemon 与 GUI 启动同样生效；env_key 本身是自由命名的变量，多 provider 应各用不同变量名或 auth。chezmoi 场景下，手改已部署目标会制造源/目标漂移，下一次 apply 会把真实凭据覆盖回源码里的占位值——密钥只应存 Keychain，源文件保持无密钥。 magpie 把「订阅」与「agent」解绑：网关可驱动真实的 claude 二进制并用 MCP 桥工具，因而订阅能作为 provider 供给所有 agent；路由的关键约束不是均衡而是会话粘性（缓存还值钱时不能换账号），smart 策略优先花掉最快 reset 的配额。网关中间件采用 fail-open，整形类钩子可以，安全拦截类不可依赖。 magpie 的速度来自环境约束而非模型能力：约束分四层（消除/防呆/不变量/软提示），每层都在用能力换确定性；错题本按「次数 ∧ 跨日期 ≥3」晋升为测试（三振晋升），本质是把 Agent 行为熵转移成环境规则熵；双环里慢环必须有独立目标与独立行动者，否则退化为快环副作用。只进不退的积累机制都缺回收环——这是约束库与记忆库共同的未解问题。 （readout）magpie Agent 工程的八条可取之处已梳理为 briefing：错题本格式、三振晋升、反假绿、完整性守卫最可搬，引用 10 页，存 _readouts/magpie-agent-engineering-lessons.md。 magpie 的 docs/ 按读者分两层而非按代码结构：根目录 6 份流程文档面向不同角色，subsystems/ 19 份加上 1 份索引按子系统切。真正枢纽是 provider-plugins.md（12 次被引）而不是最长的 gateway-routing.md（5,993 行/1.26MB）——出链多者是读者，入链多者才是契约。流程类文档的入口挂在 AGENTS.md 而非 docs 内部，所以「docs 内部零入链」不等于孤儿。 Dayfold 节日日历方案已摄入但尚未实现：离线 Swift 规则引擎 + JSON 节日数据，四类规则（固定日期 / 每月第 N 个星期几 / 复活节 / 相对偏移），首期七国、四阶段落地；农历节日需独立 LunarCalendarCalculator（Phase 4），五个开源数据源的许可证未核查。

本轮合成 5 页跨切页：cli-loaders × 回车符动画（素材库 API 表达不了渲染机制的三条隐含假设）、Agent 身份归因 × magpie（判定链可靠性 = 接入摩擦）、外观式完成检测 × tmux-notify（检测层与投递层串联的静默失败）、AOS × BMad Party Mode（单写者 checkpoint 无处存被否决方案）、magpie × 子系统文档四段式（四段式是静态依赖图的补集，第四段是三振晋升落点）。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
