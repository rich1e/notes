---
title: "Addy Osmani：Claude Code 十条用法（Shred The Halls 滑雪游戏案例）"
category: misc
tags: [claude-code, ai-agents, ai-coding, workflow]
sources:
  - "url:https://x.com/addyosmani/status/2132737146096353512"
source_url: "https://x.com/addyosmani/status/2132737146096353512"
created: "2026-12-25T07:34:21Z"
updated: "2026-12-25T07:34:21Z"
tier: supporting
summary: "Addy Osmani 用自己做的 3D 滑雪游戏 Shred The Halls 讲 Claude Code 的 10 条用法：整段提需求、让 app 可被 Claude 自验证、artifact 做口味决策、subagent 分三档、TLA+ 查状态机、云端长跑、本地会话当收件箱、放心 compact、让 Claude 造工具。"
affinity: {}
promotion_status: misc
stub: false
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.37
lifecycle: draft
lifecycle_changed: "2026-12-25"
relationships:
  - target: "[[entities/claude-code]]"
    type: related_to
  - target: "[[skills/agent-engineering-guardrails]]"
    type: related_to
  - target: "[[skills/claude-code-settings]]"
    type: related_to
---

# Addy Osmani：Claude Code 十条用法（Shred The Halls 滑雪游戏案例）

## Overview

Addy Osmani 在 X 上的长帖（帖子 ID `2132737146096353512`，2026-12-25 抓取）。他用 Claude Code 做了一个浏览器里的 3D 圣诞滑雪游戏 **Shred The Halls**（四个骑手、三种模式、约三公里雪道），再把过程总结成 10 条用法，覆盖 terminal / desktop / cloud 三种环境。核心主张：把任务放大到「你觉得 Claude 做不到」的规模，同时给 Claude 一条能自验证的路（能跑起来、能自己玩、能查状态机）；卡住时问「它缺了什么」，把缺的东西补进下一次提示。

## Key Points

1. **要野心：一次要整段构建。** 不写框架、不写物理引擎，只写「玩起来是什么感觉」的一段话，替代 50 轮来回；再要一段「录个 demo 视频」，逼 Claude 真的去用这个 app；做完还要一句「把它做得好 5–10 倍」；写不出第一段，就让 Claude 采访你、把答案整理成段落。
2. **让一个 Claude 指挥其他 Claude。** Claude Projects = 协调者 + 多个线程（默认各自跑在独立云机器上），协调者读各线程报告并保持可对话；项目指令里写清何时打断你（易撤销就自己决定并告知；改存档格式或合并要先问并给出它会选什么；动同一批文件的留在同一线程；边做边 commit/push，留一个你能试的构建）。终端里可以让单会话扮演 orchestrator：把每个任务派给各自 git worktree 的后台 subagent，再检查回收的结果。
3. **把 app 造成 Claude 能用的样子**（作者说只挑一条就挑这条）。Shred The Halls 有种子随机、可步进时钟、从对手复制来的自动驾驶，所以 Claude 能把任意骑手放到雪道任意位置、停在任意帧，也能不渲染地连跑 36 趟（约一小时游戏时间）在 10 秒内跑完，从而测完骑手 × 模式 × 三种玩法的全部组合。把「怎么启动 app」写成 `.claude/skills/` 里的 verify skill，Claude 提交前就会先跑；`/goal` 让第二个模型在每轮末尾检查目标是否达成——那个模型只看得到对话，所以要让 Claude 把证据打印出来，并且明确写出什么不许改。**不要让 Claude 碰测试**：能改判据的检查等于没有检查。
4. **口味决策交给 artifact。** 计划文档回答不了「镜头在 Clawd 身后 3.4 米还是 7 米」，骑上板五秒就知道。所以遇到口味问题就要一个 artifact（Claude 从终端或桌面发布到私有链接的活页面）：三个镜头、给所有「它猜的」项加滑块、再加一个「把我的选择复制成 prompt」的按钮。artifact 可以是长期型（随构建自动更新），也可以是一次性、用完就扔。**你仍然得自己玩**：Claude 能告诉你某个键能跑赢雪崩，但「太简单还是刚好」得你判断。
5. **让 subagent 互相吵。** 不需要组织架构图，单 agent 常常够用（本文的 playtest 全程没用 subagent）。要多 agent 时按「给多少上下文」分三档：侧任务给全量（`/subtask` 起一个知道全部对话的 subagent；`/fork` 把对话克隆成新会话）；评审给几乎为零（把 app 喂给一个没见过构建对话的 subagent，让它搞破坏；`/code-review` 对 diff 做这件事；最多三轮，三轮后还在找问题就退一步重想方案）；大扫除给切片（`use a workflow` 让 Claude 写脚本去跑这些 agent，并要求「只输出能复现的发现」，否则你会花一下午验证一堆看似合理的 bug 报告）。
6. **把 TLA+ 指向你的状态机。** 有些 bug 只在没人试过的顺序里出现；用 TLA+ 定义状态，让模型检查器穷举顺序。本例：冲线后有 3 秒庆祝才存分，此时暂停并点 Restart 会把分数删掉——Claude 写了 18 行模型、规则是「完成的 run 一定算数」，检查器 4 步打破它，又在浏览器里复现（赢了 496,682 分，个人最佳却是 0）。36 趟测试没抓到，因为自动驾驶不会不耐烦。TLA+ 用于顺序问题，Lean 用于「对所有输入都成立」的性质（如连击倍率永不超过 10、退款永不超过扣款）；两者测的都是**模型**，模型可能错，所以要写清规则并要求复现。不想上 TLA+ 就用 property test（fast-check / Hypothesis）：写一条你认为不会失败的断言，让库生成上千输入去推翻它。
7. **合上笔记本。** 预告片 17 个镜头、1400 帧逐帧绘制，没人需要盯着看；云端会话在你关电脑后继续跑，可从手机回复。前提是保护主干分支、设好 auto mode。**云端项目线程不会套用你仓库的 hooks 和权限规则**，所以必须把必需检查放进 CI，并尽量少给机密。本地会话可以再加 deny 规则，拦住「收不回来」的动作（例如丢弃未提交的改动）——Claude Code 会在 auto mode 之前先检查这些规则。
8. **把本地会话当收件箱。** `claude agents` 列出所有后台会话；直接输入任务就会开一个新 worktree 去做。桌面端 Claude 能读、也能给其他本地会话发消息（例如问「哪些会话需要我？ghost rider 和对手配速的改动会不会撞车？」），Option-click（Windows/Linux 用 Alt）分屏打开。配套做法：把 dev `.env` 写进 `.worktreeinclude`，让新 worktree 一创建就带上；给每个 worktree 分配独立端口和数据库，免得一个会话去验证另一个会话的雪崩；`worktree.baseRef` 设成 `"head"`，让新 worktree 基于你未推送的提交；在你信任的仓库里用 `/ship` 收尾（建 PR、自审、把 CI 失败和评论打到可合并）。**风险改动、以及会被别的代码照抄的模式，仍然要人读或用 Claude 的证据核一遍。**
9. **让它 compact。** 1M token 模型上默认约 400k token 触发；摘要会丢一些细节，但大多数时候够用。真正的判据是「一个新会话能不能从磁盘上的东西接着干」——作者意外验证过：那个会话有全部游戏文件、没有对话，几分钟内就能开滑，但恢复不了**理由**（存档键叫 `clawdmus`，没人记下为什么；把它改成跟标题一致，老玩家的解锁板就全丢了）。做法：长任务维护 `NOTES.md`（目标、决定了什么和为什么、什么没成、下一步），并在根 `CLAUDE.md` 里写「compact 之后去读它」和「不要改 `clawdmus` 存档键」——根 `CLAUDE.md` 每次 compact 后都会重新加载。旁支问题用 `/btw`，走偏了用 `/rewind` 而不是跟它吵，带保留项的压缩用 `/compact keep ...`；偏得太远就把这次构建扔掉，让 Claude 写下学到的东西，用更好的第一段重开。
10. **让 Claude 给你造工具。** 想要 Claude Code 多做一件事，就描述它并要一个 mod（终端和桌面都能用）。作者的两个例子：Blast Radius（危险命令执行前暂停、展示它将改动什么）、Token Weather（上下文窗口的天气预报）。同一件事重复做就自动化：同一个问题纠正过两次就做成 lint 规则；bug 漏过去了就问「哪个检查本该抓住它」，让 Claude 连那个检查一起补上；同一句 prompt 反复发就用 scheduled task（例：`/schedule` 每晚让每个骑手在每种模式下跑一遍，有人卡住或高分没存就开带复现和修复的 PR，否则停）。醒来看到你不会合并的 PR，就把「Claude 缺的东西」补进那条提示；新模型发布后用 `/doctor prompt-audit` 清掉设置里过期的指令。

- **今晚就试**：挑那个一直拖着的大任务，写一段式说明、要一段 demo 视频，然后去睡；早上想好第二条消息要发什么，并问 Claude「它本来还需要什么才能自己做到」。

## Concepts

- [[concepts/ai-agent-node-pattern]] — 编排 / 后台任务模式；本文的 orchestrator + worktree subagent、scheduled task 属于同一类
- [[concepts/agent-operating-system]] — 把会话、交接、工具当成一个系统来设计
- [[concepts/safe-destroy-by-default]] — 不可撤销动作的默认保护，对应本文的 deny 规则与保护主干
- [[concepts/jsonl-session-tree]] — 会话记录结构；对应「只有文件、没有对话也能续上，但续不上理由」
- 本轮未建页的概念：verification loop、artifact 决策页、TLA+ / Lean 形式化、property testing、compaction 笔记纪律

## Entities

- [[entities/claude-code]] — 本文主角工具
- [[entities/addy-osmani]] — 作者（本轮新建 stub）
- [[entities/claude-code-agent-teams-feature]] — 多 agent / 团队协作能力，对应本文的 subagent 三档分工

## Open Questions

- `/goal` 的检查模型只看对话、看不到仓库，证据全靠 Claude 自己打印——怎么防止它打印「看起来对」的证据？^[inferred]
- 云端线程不套 hooks 与权限规则，把关全压在 CI 上；CI 覆盖不到的风险（数据迁移、外部副作用）怎么办？^[inferred]
- 「要一段 demo 视频」在无 GPU 的云端会话里每帧 1–3 秒，流畅度类问题仍然测不出来——什么时候必须回到本地机器？

## Related

- [[skills/claude-code-settings]] — 权限作用域与 deny 规则
- [[skills/claude-code-token-optimization]] — 上下文与缓存，对应 compact 与 Token Weather
- [[skills/agent-engineering-guardrails]] — agent 工程护栏，对应「不让 Claude 碰测试」
- [[skills/codex-full-access-permissions]] — 另一侧的「完全放权」口径，可与本文的 auto mode + deny 规则对照

## Sources

- [Addy Osmani on X — Claude Code 十条用法（status 2132737146096353512）](https://x.com/addyosmani/status/2132737146096353512) — 2026-12-25 用 defuddle 抓取；无本地快照，链接为原帖
