---
title: "外观式进程完成检测 — 用渲染文本反推进程状态"
category: concepts
tags:
  - tmux
  - shell
  - automation
sources:
  - "repo:rickstaa/tmux-notify"
created: 2026-10-21T00:00:00Z
updated: 2026-12-18T02:12:02Z
summary: "tmux 不知道 pane 里进程何时结束,只能从可观测的渲染文本反推。tmux-notify 用「末两行是否匹配 shell 提示符后缀」实现,零插桩但纯启发式 —— 这个权衡有一整套可预期的失败模式。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.58
provenance:
  extracted: 0.42
  inferred: 0.5
  ambiguous: 0.08
relationships:
  - target: "[[entities/tmux-notify]]"
    type: derived_from
  - target: "[[concepts/deterministic-agent-memory]]"
    type: related_to
snapshots:
  - "_raw/_archived/github-rickstaa-tmux-notify.txt"   # gitingest 输出为 .txt,Obsidian 不解析非 .md,故用非链接面包屑
---

# 外观式进程完成检测

> tmux 管理 pane、window、session,**不管理进程**。所以「进程什么时候结束」这个问题,在这层抽象里根本不存在 —— 必须由更上层的机制合成出来。

## 问题:没有事件可订阅

想在命令跑完时收到通知,有四条路:

| 路线 | 机制 | 代价 |
|---|---|---|
| **插桩包装** | 跑命令时包一层,结束时发信号 | 需要在执行**前**介入 |
| **状态轮询** | 拿 PID,`wait` / `kill -0` | 需要知道 PID |
| **shell 集成** | zsh/bash 发 OSC 转义序列标记 prompt | 需要改 prompt 配置 |
| **外观检测** | 抓 pane 渲染内容,匹配提示符特征 | 纯启发式 |

前三条都要求你在命令启动前就介入。第四条不要 —— 这就是它的价值,也是它的全部风险 ^[inferred]。

## tmux-notify 的实现

[[entities/tmux-notify]] 走第四条:

```bash
output=$(tmux capture-pane -pt %"$PANE_ID")
if echo "$output" | tail -n2 | grep -e $prompt_suffixes &> /dev/null; then
```

三个细节各对应一个具体问题:

- **`capture-pane -p`** —— 拿的是**渲染后的可见内容**,不是 shell 的内部状态
- **`tail -n2`** —— 只看最后两行而非最后一行。裸提示符前面常有一行 echo,只看一行会漏 ^[inferred]
- **`grep -e '\($\|#\|%\)$'`** —— 匹配的是**行尾字符**,不是「命令已返回」这个事实

README 对此的评价是"A naive approach"。这个自我评价是准确的 ^[extracted]。

## 失败模式

按可预期程度排序:

### 假阴性 —— 永不通知

自定义提示符不以 `$` `#` `%` 结尾(zsh 的 `%` 前缀风格、oh-my-posh、starship 等)→ 正则永不命中,监控无限轮询。这就是 `@tnotify-prompt-suffixes` 这个配置项存在的全部理由 ^[inferred]。

同理,**多行提示符**(continuation prompt)会把真正的后缀推出 `tail -n2` 窗口。

### 假阳性 —— 过早通知

任何中途输出以 `$` / `#` / `%` 结尾的行 —— 一条 `echo "cost: $100"`、一个以 `$` 结尾的路径、一个 heredoc 片段 —— 都会触发。此时进程还在跑。

### 滚动丢失

`capture-pane -p` 捕获的是**当前可见区域**。命令输出把提示符顶出可见区时,`tail -n2` 拿到的就不是提示符了。这解释了为什么 `tail` 取的是 2 而不是更多 —— 窗口开太大反而更容易命中输出内容 ^[inferred] ^[ambiguous]。

### 时钟分辨率

默认 10 秒轮询 → 完成时刻与通知时刻之间最多差 10 秒,且**不可为零**。调短会增加内存(poll 频率 × pane 数)。

## 什么时候必须接受这个权衡

外观式检测的适用面比想象窄,但恰好覆盖了几个**插桩根本不可行**的场景:

- 进程在**你接管之前**就已经启动了
- 在容器里,你选不了 shell,改不了 prompt
- ssh 到远端但 tmux 在本地,容器内没有 tmux 上下文

这三条的共同点是:**你无法在命令执行前介入**。这时外观式不是「次优方案」,而是**唯一方案** ^[inferred]。

反过来,凡是能插桩的场景,优先插桩 —— 外观式的全部失败模式都是插桩换来的自由度的代价。

## 更一般的形态

这不是 tmux 特有的。任何「从可观测表象反推内部状态」的检测都有同一类失败:

- agent 编排里从**输出文本**判断子任务是否完成,而非读 exit code
- CI 里 grep 日志里的关键词判断成败,而非查 job status
- 从窗口标题/图标推断程序状态

共性是:**外观是可观测的,状态是权威的**。外观可以脱钩于状态(产生假阳性/假阴性),状态不能脱钩于自身。

这与 [[concepts/deterministic-agent-memory]] 的核心主张同源 —— **把可静态检查的东西写成文件/显式状态,而不是留给运行时推断**。外观式检测恰好是这个主张的反例:tnotify 的 PID 文件让「是否在监控」显式化了(防重入),但「是否完成」仍然靠推断。**同一个工具里两种策略并存** ^[inferred]。

## 最强的反对意见

**上面的失败模式大多是从正则和 `tail -n2` 推演出来的,不是观察到的。** 我读的是源码,没有实测假阳性/假阴性的发生率。README 没有 issue 汇总或已知问题清单,CHANGELOG 也未在抓取内容中详述。真实频率未知 ^[ambiguous]。

可检验的查询:

> test: 在一个用 starship/oh-my-zsh 的 pane 里跑 `sleep 300`,按 `prefix + m`,看 5 分钟后是否通知。再在另一个 pane 里跑 `while true; do echo "price: \$100"; sleep 2; done`,看是否**立刻**误报。两个实验分别对应假阴性(自定义提示符)与假阳性(输出以 `$` 结尾)。

## 开放问题

- **`tail -n2` 是最优窗口吗?** 更大窗口对「提示符被输出顶出可见区」更稳健,但假阳性概率同步上升 —— 这个权衡从未被量化 ^[inferred]
- **能否混合?** 先外观轮询做快筛,再用 PID 校验做确认 —— 但外观路线的前提正是「拿不到 PID」,所以这个混合在 tmux-notify 的适用场景里不成立
- ~~**tmux 的 `#{pane_dead}` / pane 关闭事件能不能替代?**~~ —— **已解答(2026-10-21)**:**不需要 tmux 事件,宿主工具自己就发事件。** Claude Code 的 `Stop` / `PermissionRequest` hook 可直接触发通知,见 [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]]。详见下文「什么时候必须接受这个权衡」

## 什么时候不该用这个权衡

本页讨论的全部前提是「宿主不知道外部命令的状态」。有两条路可以绕开这个前提,二者都属于「订阅事件」,但事件来源不同。

### 路线 A · 宿主工具的生命周期事件

当宿主是 Claude Code 这类自带结构化生命周期的工具时,它有 `Stop` / `PermissionRequest` 等事件,直接订阅即可,不需要任何推断:

| | 外观轮询(本页) | 宿主工具 hook |
|---|---|---|
| 触发源 | pane 渲染内容 | 工具的生命周期事件 |
| 延迟 | 最多一个轮询周期 | 近乎即时 |
| 误报/漏报 | 有(见上) | 无 —— 事件即事实 |
| 适用范围 | 任意 shell 命令 | 仅限有 hook 的工具 |

见 [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]]。

### 路线 B · tmux 自带的窗口活动事件

若宿主就是 tmux 本身,**连插件都不必装** —— tmux 内置 `monitor-activity` / `monitor-silence` 与 `set-hook`,可在窗口静默↔活动转换时触发外部命令(如 `notify-send`)。见 [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji]]。

**但它同样是外观式的 —— 只是推断发生在 tmux 内部而非插件里**,而且判定口径更宽松:

| | tmux `set-hook` | [[entities/tmux-notify]] |
|---|---|---|
| 判定依据 | **有无新输出** | **末两行是否匹配提示符后缀** |
| 进度条 / spinner | **永远活动态**,`alert-silence` 永不触发 | 正确忽略中间输出,能识别「跑完了」 |
| 误报 | 高(任何抖动都算活动) | 低 |

这是本页概念的一个反直觉结论:**tmux 的原生方案看起来更「正统」,但在精确度上反而弱于插件** —— 因为「有无新输出」比「最后一行是不是提示符」宽松得多 ^[inferred]。

### 分工而非替代

三条路线各有其位:宿主有 hook 就订阅 hook([[concepts/claude-code-hooks-lifecycle]]);纯 shell 命令且装了插件就用插件;否则 tmux 原生 `set-hook` 是零依赖的兜底。**外观式唯一不可替代的地方,是宿主不在场的那三类**(命令已在跑、容器内选不了 shell、ssh 但 tmux 在本地)—— 那里没有任何事件可订阅 ^[inferred]。

这也让本条概念有了边界:**它是一套降级方案,不是首选方案**。

## Related

- [[entities/tmux-notify]] — 本概念的参考实现
- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji]] — tmux 原生路线(判定更宽松但零依赖)
- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]] — 宿主工具事件路线
- [[concepts/deterministic-agent-memory]] — 显式状态优于运行时推断
- [[concepts/agent-operating-system]] — 文件作为可观测状态的载体
- [[skills/tmux]] — tmux 快捷键与插件速查
- [[skills/tmux-agent-teams-pane-workflow]] — 同一簇的 agent 场景用法
- [[skills/cli-loader-in-shell]] — 互补：loader 只显示「还在跑」，不负责检测结束
- [[concepts/terminal-carriage-return-animation]] — 同一条终端行的两种用途：覆盖动画 vs 结果反推
- [[synthesis/concepts-appearance-based-process-completion-detection × entities-tmux-notify]] — synthesis：检测层与投递层串联的静默失败
