---
title: "tmux-notify"
category: entities
tags:
  - tmux
  - cli
  - shell
  - automation
sources:
  - "repo:rickstaa/tmux-notify"
created: 2026-10-21T00:00:00Z
updated: 2026-12-18T02:12:02Z
summary: "rickstaa/tmux-notify —— TPM 可装的 tmux 插件,poll pane 渲染内容尾部是否匹配 shell 提示符后缀来判断进程结束,并经 OS / Telegram / Pushover / 自定义命令四种渠道通知。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.6
provenance:
  extracted: 0.72
  inferred: 0.22
  ambiguous: 0.06
relationships:
  - target: "[[skills/tmux]]"
    type: related_to
  - target: "[[concepts/appearance-based-process-completion-detection]]"
    type: implements
  - target: "[[entities/gpakosz-tmux]]"
    type: related_to
snapshots:
  - "_raw/_archived/github-rickstaa-tmux-notify.txt"   # gitingest 输出为 .txt,Obsidian 不解析非 .md,故用非链接面包屑
---

# tmux-notify

> rickstaa 的 tmux 插件:进程跑完时通知你。MIT,经 TPM 分发,要求 tmux >= 1.9。

## 它解决的问题

tmux 不知道 pane 里跑的命令什么时候结束 —— 它管理的是 pane/window/session,**不是进程**。所以「进程完成通知」必须被合成出来。这个插件用最朴素的方式合成,README 自己的原话是:

> A naive approach. Checks if pane content ends with the bash prompt suffixes mentioned above every 10 seconds.

机制与失败模式见 [[concepts/appearance-based-process-completion-detection]]。

## 安装

```sh
set -g @plugin 'rickstaa/tmux-notify'
```

然后 `prefix + I`。

**用 gpakosz/.tmux 的注意**:该配置的主 conf 不可改,插件声明要写进 `.tmux.conf.local`([[concepts/tmux-local-override-pattern]])。同时按 [[skills/tmux-gpakos-config]] 的警告,**不要**再声明 `tmux-plugins/tpm` 本身,主 conf 已自带。

## 按键

插件在加载时先 `tmux unbind-key` 清掉 5 个键再重绑 —— **若你已有同键绑定会被静默覆盖**。

| 按键 | 行为 |
|---|---|
| `prefix + m` | 监控当前 pane,结束时通知 |
| `prefix + M` | 取消监控 |
| `prefix + M-m` | 同 `m`,但通知**同时**发 Telegram |
| `prefix + C-m` | 监控并**聚焦回该 pane**,通知 + Telegram |
| `prefix + C-M-m` | 聚焦 + 仅 Telegram |

`C-` 变体对应 `notify.sh true`(refocus),`M-m`/`C-M-m` 对应第二个参数 telegram。

## 检测机制

```bash
output=$(tmux capture-pane -pt %"$PANE_ID")
if echo "$output" | tail -n2 | grep -e $prompt_suffixes &> /dev/null; then
```

- 默认后缀 `$` `#` `%`,编译成 `\($\|#\|%\)$` 正则
- 默认轮询间隔 **10 秒**(`@tnotify-sleep-duration` 可调)
- **只取最后 2 行**(`tail -n2`)—— 裸提示符前面可能还有 echo 行
- 命中即 `break`,不重入

每个 pane 一个 PID 文件(`$PANE_ID.pid`)防止重复监控;目录优先 `$XDG_CACHE_HOME/tmux/tmux-notify/`,回退 `~/.tmux/notify/`。`run-shell -b` 让整个监控在后台跑,不阻塞 tmux。

## 通知渠道

| 渠道 | 依赖 | 配置 |
|---|---|---|
| 系统通知 | `notify-send`(Linux)/ `osascript`(macOS) | 默认,无需配置 |
| Telegram | `wget` | `@tnotify-telegram-bot-id` + `-channel-id`;`@tnotify-all` 可让全部走 TG |
| Pushover | `curl` | `@tnotify-pushover-token` + `-user` |
| 自定义命令 | — | `@tnotify-custom-cmd`,**用 `eval` 执行** |

> [!warning] 自定义命令用 `eval` 执行
> `@tnotify-custom-cmd` 的内容会走 `eval`。多命令建议包成脚本:`@tnotify-custom-cmd 'bash /path/to/script.sh'`。

另有窗口级 **visual bell**(tmux `bell-style`),可在终端层映射到 X11 urgency bit 交给窗口管理器。

## 全部配置项

一律用 `@tnotify-*` 写在 tmux 配置里,无独立配置文件:

| 选项 | 作用 |
|---|---|
| `@tnotify-verbose` | 通知里带 pane/window/session 信息 |
| `@tnotify-verbose-msg` / `-title` | 自定义文案,支持全部 tmux 变量(`#D` pane id、`#S` session 名、`#W` window 名等) |
| `@tnotify-sleep-duration` | 轮询间隔(README 明确提示:速度与内存是权衡) |
| `@tnotify-prompt-suffixes` | 追加自定义后缀(逗号分隔) |
| `@tnotify-telegram-*` / `@tnotify-pushover-*` / `@tnotify-custom-cmd` | 见上 |

## 适用场景(README 列的三条)

1. 进程已经在 pane 里跑起来了才想起要通知 —— 没法再包一层触发器
2. 在容器里干活 —— 选不了 shell,用不了 shell 层方案
3. ssh 过去但 tmux 在客户端 —— 服务端没有 tmux 上下文

三条共同点是:**没法在命令执行前插桩**。

## 限制

- **只在 Linux 上主动测过**,macOS 是「可用但未充分测试」
- `@tnotify-sleep-duration` 调短会显著增加内存占用(poll 频率)
- 需要 `notify-send` 或 `osascript`,两者都没有的系统上无通知

## Related
- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji|tmux set-hook 机制]] — tmux 原生的窗口活动/静默事件(零依赖,但判定比插件宽松)
- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g|Claude Code × tmux 通知 — hook + bell 转发]] — 事件驱动的替代路线(仅限有 hook 的工具);本插件的适用面是「宿主不在场」的降级场景

- [[concepts/appearance-based-process-completion-detection]] — 外观式完成检测的机制与失败模式(本页的核心机制)
- [[skills/tmux]] — 快捷键与插件管理速查
- [[entities/gpakosz-tmux]] — 本地用的 tmux 配置仓库
- [[skills/tmux-gpakos-config]] — gpakosz 下的插件配置(含 TPM 声明的注意事项)
- [[concepts/tmux-local-override-pattern]] — `.local` 覆写层,插件声明该写哪
- [[synthesis/concepts-appearance-based-process-completion-detection × entities-tmux-notify]] — synthesis：两层失败在用户侧收敛成同一个「没通知」

## Sources

- [rickstaa/tmux-notify](https://github.com/rickstaa/tmux-notify) —— README.md 与 `tnotify.tmux` / `scripts/notify.sh` 源码,commit `e2ca9d2`,2026-10-21 抓取
