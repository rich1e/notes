---
title: "tmux set-hook 机制 — 用窗口活动/静默事件驱动桌面通知"
category: misc
tags:
  - tmux
  - linux
  - shell
  - automation
sources:
  - "https://zhangjoto.github.io/tmuxzhuo-mian-tong-zhi-ji-rssyuan-bei-qiang-de-jie-jue.html"
source_url: "https://zhangjoto.github.io/tmuxzhuo-mian-tong-zhi-ji-rssyuan-bei-qiang-de-jie-jue.html"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "tmux 自带 monitor-activity / monitor-silence 与 set-hook 机制,可在窗口由静默变活动或由活动变静默时触发 notify-send 等外部命令 —— 无需任何插件。但其「活动」判定基于输出变化而非进程状态。"
affinity: {}
promotion_status: misc
stub: false
provenance:
  extracted: 0.78
  inferred: 0.17
  ambiguous: 0.05
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: "2026-10-21"
---

# tmux set-hook 机制 — 用窗口活动/静默事件驱动桌面通知

> tmux 内置的窗口活动监控 + `set-hook` 事件绑定,是**不装任何插件**就能拿到桌面通知的路径。
> 作者自评「很少有人提到」,vault 里此前也确实完全没有覆盖。

## tmux 内置的窗口监控

tmux 能监控某个 window 的活动/静默状态:在窗口里跑长命令(`make` 之类)后要求 tmux 监控它,你切去别的窗口工作;该窗口输出状态改变时,状态栏显示提示或蜂鸣。

**关键语义(常被误解):tmux 的状态判定基于「有没有新输出」,不是进程状态。**

| 转换 | 触发条件 |
|---|---|
| 静默 → 活动 | 窗口放置一段时间后**产生了新输出** |
| 活动 → 静默 | 持续产生输出的窗口**一定时间内不再产生输出** |

## 为什么要桌面通知

tmux 的 window 和状态栏都是 **tmux 内部概念,不是窗口管理器概念**。在 rxvt 里用 tmux,提示只出现在 rxvt 里 —— 正在用浏览器的用户注意不到。蜂鸣声也不适合公共场合。结果是用户仍要时不时自行切回检查。

## set-hook 机制

语法:

```
set-hook [-g] [-t target-session] hook-name command
```

**支持的事件只有 8 种**:

| 事件 | 触发时机 |
|---|---|
| `alert-activity` | 窗口由静默变为活动 |
| `alert-silence` | 窗口由活动变为静默 |
| `alert-bell` | 收到 bell |
| `client-attached` | client 接入 |
| `client-detached` | client 断开 |
| `client-resized` | client 尺寸变化 |
| `pane-died` | pane 异常终止 |
| `pane-exited` | pane 正常退出 |

前两个正是通知所需的。

## 配置

```bash
# 绑定键
bind a send-prefix                     # prefix 改为 Ctrl-a
bind m setw monitor-activity           # 开始/停止监控当前窗口活动
bind q setw monitor-silence 10         # 监控静默:静默 10 秒时提示
bind Q setw monitor-silence 0          # 停止监控静默

# 桌面通知
set-hook -g alert-activity 'run "notify-send \"tmux session #{session_name}#{window_id} has new output\""'
set-hook -g alert-silence 'run "notify-send \"tmux session #{session_name}#{window_id} has silenced 10s\""'
```

后半段逐层拆解:

- `set-hook -g` —— 全局范围,非特定窗口
- `alert-activity` / `alert-silence` —— tmux 内部事件名
- `run` —— `run-shell` 的缩写,让 tmux 执行外部命令
- `#{session_name}` / `#{window_id}` —— tmux 内部变量,`#{var}` 语法会被填值
- **层层嵌套的引号是必需的** —— tmux 对配置文件的语法解析是「一个萝卜一个坑」,多一个词就报语法错误,必须用引号告诉 `set-hook` 和 `run` 「我们只有一个参数」

`monitor-activity` 无参数(任意新输出即触发);`monitor-silence` 需要秒数阈值。

## 验证

开 tmux 建多窗口,在其中一个跑:

```bash
for i in `seq 3`; do
    sleep 5
    echo 'new line'
done
```

按 `Ctrl-a m` 与 `Ctrl-a q` 后切走,5 秒内与 25 秒后会依次弹出两条桌面通知。`Ctrl-a m` / `Ctrl-a Q` 关闭。

## 遗留问题:跨用户 dbus

作者的代码放在另一个 OS 用户(如 `dev`)下,该用户执行 `notify-send` 会把通知发到**另一个 dbus 总线**,因此弹不出桌面通知。文中未给出解法 ^[ambiguous]。

实践含义:**桌面通知只能在登录会话的那个用户下发出** —— 自动化脚本、systemd unit、后台 agent 若以其他用户身份运行,这条路走不通,需要退回 [[entities/tmux-notify]] 那类走 OS 通知 API 的方案(但它同样受 dbus/session 约束 ^[inferred])。

## 与外观式检测的关系 —— 三条路线的第三种

这是本页与 vault 已有内容最重要的连接。三条通知路线:

| | tmux `set-hook` | [[entities/tmux-notify]] | Claude Code hook |
|---|---|---|---|
| 机制 | tmux 内置事件 | 轮询 pane 内容 | 宿主工具生命周期事件 |
| 判定依据 | **有无新输出** | **末两行是否匹配提示符后缀** | 事件本身 |
| 覆盖范围 | tmux 内任意窗口 | 任意 shell 命令 | 仅 Claude Code |
| 需装插件 | 否 | 是 | 否 |

**关键权衡:tmux 的「活动」判定比 tmux-notify 宽松得多。** 任何新输出都算活动 —— 一个进度条或 spinner 会让窗口**永远处于活动态**,`alert-silence` 永不触发。反过来,tmux-notify 只看最后两行的提示符,中间输出再多也不影响,所以它能正确识别「命令跑完了」而 tmux 只会说「刚才有动静」^[inferred]。

两者都是**外观式**,都只看可观测的输出变化,都不等于进程状态 —— 这正是 [[concepts/appearance-based-process-completion-detection]] 描述的核心问题。差别只在**在哪一层做外观推断**:tmux 在自己内部做,插件在渲染内容上做。

## Open Questions

- **`pane-died` / `pane-exited` 能否替代 `alert-silence`?** 前者只在 pane 消失时触发,与「命令跑完但 pane 还在」的场景不匹配 —— 这正是 [[concepts/appearance-based-process-completion-detection]] 里那条开放问题的同一症结
- **`monitor-silence` 的合理阈值是多少?** 与轮询周期同理,短则噪声多、长则通知迟;文中用 10 秒,未讨论取值
- **跨用户 dbus 的正解**(如 `dbus-launch`、`DISPLAY`/`DBUS_SESSION_BUS_ADDRESS` 转发、或改用不依赖 session bus 的通知后端)

## Related
- [[concepts/tmux-hook-semantics|tmux hooks 的数组语义]] — 本页讲 8 个事件类型,那里讲 array key 与排查方法

- [[concepts/appearance-based-process-completion-detection]] —— 三条路线共享的「外观 vs 状态」问题
- [[entities/tmux-notify]] —— 插件路线,判定更精确但需安装
- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]] —— 宿主工具事件路线
- [[skills/tmux]] —— 快捷键与配置速查
- [[concepts/tmux-local-override-pattern]] —— gpakosz 配置下的自定义落点

## Sources

- [tmux 桌面通知机制仍然是偏弱的解决方案](https://zhangjoto.github.io/tmuxzhuo-mian-tong-zhi-ji-rssyuan-bei-qiang-de-jie-jue.html) —— 2026-10-21 抓取(defuddle 抽取,5.9KB)