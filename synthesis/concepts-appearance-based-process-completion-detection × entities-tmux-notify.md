---
title: "外观式进程完成检测 — 用渲染文本反推进程状态 × tmux-notify"
category: synthesis
tags: [tmux, shell, cli, automation, synthesis]
sources: ["[[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]]", "[[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji]]", "[[skills/claude-code-hook-notification-fields]]"]
summary: "外观检测的失败面不止检测层：tmux-notify 的投递层（notify-send/osascript 静默、wget/curl 全丢弃输出）与之串联，两层失败在用户侧收敛成同一个「没通知」；容器这一「唯一不可替代」场景恰好也是投递前提最脆弱的场景。"
provenance:
  extracted: 0.2
  inferred: 0.7
  ambiguous: 0.1
base_confidence: 0.58
lifecycle: draft
lifecycle_changed: 2026-12-18
created: 2026-12-18T02:06:47Z
updated: 2026-12-18T02:06:47Z
---

# 外观式进程完成检测 × tmux-notify

## The Connection

[[concepts/appearance-based-process-completion-detection]] 与 [[entities/tmux-notify]] 是「概念 + 参考实现」的一对：A 的 frontmatter 写着 `derived_from` B，B 写着 `implements` A，A 的失败模式整章都在解释 B 那三行 `capture-pane | tail -n2 | grep`。按这个读法，B 只是 A 的例证，合成页没有增量。

但两页各自握着一块对方完全没有的内容。A 只分析**检测层**：提示符后缀、`tail -n2` 窗口、滚动丢失、时钟分辨率。B 只罗列**投递层**：OS 通知 / Telegram / Pushover / 自定义命令，以及「需要 `notify-send` 或 `osascript`，两者都没有的系统上无通知」。A 的结论「宿主不在场时外观式是唯一方案」默认了一个前提 —— 只要检测命中，通知就会到；B 从未检验这个前提 ^[inferred]。把两页叠起来才看得到：完整系统是**两层串联**，不是一层。

## Where They Co-occur

三个页面同时链接这两页，各补上串联链上的一段：

- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]] —— 事件驱动路线（`Stop` / `PermissionRequest` → `printf '\a' > /dev/tty` → `bell-action any` 转发）。它同时是本 vault 里**唯一**记录 `bell-action` / `monitor-bell` / `allow-passthrough` 三项配置的页面。
- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji]] —— tmux 原生 `set-hook` 路线，并留下一条投递层故障：跨用户 dbus 下 `notify-send` 发到另一个总线，通知弹不出来。
- [[skills/claude-code-hook-notification-fields]] —— hook 路线的字段细节，其中一条正是投递层的静默失败：macOS 的 `osascript` 通知经 Script Editor 路由，未授权时**什么都不显示也不报错**。

`hot.md` 的 Active Threads 还挂着 t10（实测 tmux-notify 的假阴性/假阳性），至今未做 —— 本页的分层结论同样待它检验。

## Cross-cutting Insight

**tmux-notify 的失败面是两层串联的静默层，而两层的失败在用户座位上收敛成同一个观测值：没有通知。** ^[inferred]

- **检测层静默**：A 列举的假阴性（自定义提示符不以后缀结尾、多行提示符把后缀推出 `tail -n2`、输出把提示符顶出可见区）全部表现为「轮询继续跑，永远不 `break`」。
- **投递层静默**：源码里 `send_telegram_message` 与 `send_pushover_message` 都以 `&> /dev/null` 收尾；`notify()` 的 OS 分支直接调 `notify-send` / `osascript`，作者自己在注释里写下 `# notify-send does not always work due to changing dbus params` ^[extracted]。
- **用户侧不可区分的成因至少有五种**：命令还在跑、提示符后缀不匹配、提示符被顶出可见区、通知后端缺失（无 `notify-send` / `osascript`）、后端存在但无权（dbus 跨用户 / Script Editor 未授权）。观测值完全相同 ^[inferred]。

由此得到四条两页单独都看不到的推论：

1. **只有假阳性会自曝。** 假阳性会真的弹一条通知出来（用户能看见「它以为完成了」），而假阴性与投递失败都只产生「什么都没有」^[inferred]。这解释了这个工具的反馈天然偏向误报一侧 —— 能被看见的失败才有报告。
2. **唯一的诊断旋钮在需要它的时候必然缺席。** `@tnotify-verbose` 只改变通知**载荷**，而 `notify.sh` 在进入轮询循环**之前**就把 `complete_message` / `complete_title` 算好了 ^[extracted]。两个后果：所有静默失败模式下根本没有载荷可看；即便成功，长任务运行期间改了窗口/会话名，通知仍报 arm 时的旧值 ^[inferred]。
3. **「不可替代」与「不可送达」在容器那一类场景正面相撞。** A 把「容器里选不了 shell」列为外观式唯一不可替代的三类之一，而 B 的投递前提（`notify-send` + dbus session）在容器里恰好最脆弱。仓库自带的 `examples/docker/` 正是为此存在：镜像里要装 `libnotify-bin` + `dbus`，还得把宿主的 `/run/user/1000/bus` 挂进容器、设 `DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus`、用 `-u $(id -u):$(id -g)` 对齐 uid、并加 `--security-opt apparmor=unconfined` ^[extracted]。也就是说，「不需要在命令执行前插桩」换来的自由，被转移成了「必须在环境层重建宿主的通知总线」—— 介入没有消失，只是从检测层挪到了投递层 ^[inferred]。
4. **两条「竞争路线」在投递层共用同一个底座。** `notify()` 末尾会用 `tmux split-window -t ... "echo -e \"\a\" && exit"` 打一次 visual bell ^[extracted]，这是 tmux-notify 唯一不依赖 dbus / osascript / 网络的通道；而这个 bell 能不能到达外层终端，取决于 `bell-action` / `monitor-bell` —— 这两个选项在本 vault 里只出现在 Claude Code hook 那条「更优替代」路线上 ^[inferred]。想给外观式检测配一条不依赖会话总线的出口，等于要抄竞争路线的配置。

## Tensions and Trade-offs

- **免插桩 vs 可诊断性**：外观式的全部卖点是「事后也能挂」，代价是失败无声；能插桩的路线（hook）天然自带语义与可诊断性，但要求执行前在场。这不是精度权衡，是**可观测性权衡** ^[inferred]。
- **渠道冗余 vs 失败面宽度**：B 的四渠道表读起来像可靠性冗余，但 Telegram / Pushover 的发送都 `&> /dev/null` ^[extracted] —— 多一个渠道等于多一条可以静默失败的路径，而不是多一份保障 ^[inferred]。真正能留下可审计记录的只有 `@tnotify-custom-cmd`（可以写日志），可它只在 `break` 之后、pid 文件删除之后执行，所以**只能把假阳性变成可查事件，对假阴性在结构上无能为力** ^[inferred]。
- **容器里的送达 vs 安全面**：dbus socket 挂载 + `apparmor=unconfined` + uid 对齐，换来的是宿主通知总线对容器开放，与「容器隔离」的初衷相反 ^[inferred]。改走 Telegram / Pushover 可以绕开会话总线，但要求容器能出网，且同样静默。
- **可调 vs 漂移**：`@tnotify-prompt-suffixes` 是 A 的假阴性逃生口，但它把检测问题转成配置维护问题 —— 提示符主题（starship / oh-my-posh）一升级，后缀可能再次失配，而失配的表现同样是「没有通知」^[inferred]。

## Strongest Objection

**「两层收敛成一个观测值」可能过强：插件其实有可观测的中间态。** arm 时会写 `$PID_DIR/$PANE_ID.pid` 并 `tmux display-message "Monitoring pane..."`，重复 arm 回显 `"Pane already monitored..."`，`cancel.sh` 也会回显 —— 「是否已 arm」是显式状态（[[concepts/appearance-based-process-completion-detection]] 自己也指出这个工具里「显式状态」与「运行时推断」并存）。更进一步，OS 通道的 `notify-send` / `osascript` 调用**没有** `&> /dev/null`，若它们报错，错误可能留在 `run-shell -b` 的后台任务输出里，于是「检测从未命中」与「命中但投递失败」在 tmux 内部也许可区分 ^[ambiguous]。若如此，本页应从「不可区分」收窄为「在用户座位上不可区分，在 tmux 内部可区分」。

> test: 在装了 tmux-notify 的 tmux 里制造三种情形，逐一查 pid 文件与 `tmux show-messages`：(1) 用 starship 提示符的 pane 跑 `sleep 5` 后 `prefix + m`（检测层假阴性）；(2) 默认提示符，但把 `notify-send` 从 `PATH` 里拿掉（或容器内不挂 dbus socket）后跑 `sleep 5`（投递层失败）；(3) 默认提示符 + 正常通道（对照）。若 (1) 与 (2) 在 `show-messages` 里留下可区分的输出，本页应收窄为「用户侧不可区分」；若两者都只留下 arm 时的 `"Monitoring pane..."` 而无后续消息，则「单一失败观测值」成立。

## Open Questions

- `bell-action` 的默认值是什么？tmux-notify 的 bell 由 `split-window` 在**当前窗口**里产生，若默认只转发非当前窗口的 bell，则它自带的这条「无 dbus 通道」在默认配置下根本到不了外层终端 —— 只能实测，不能从源码推定 ^[ambiguous]。
- 容器场景下 `@tnotify-telegram-*` 是否比挂载 dbus socket 更省事？网络通道不依赖会话总线，但要求出网，且同样 `&> /dev/null` 静默 ^[inferred]。
- 假阴性能否从插件**外部**观测？例如 arm 的同时起一个独立 watcher 记录 pane 快照，与插件的命中记录对账 —— 但 A 指出外观路线的前提常常正是拿不到 PID，交叉验证未必可行。
- `hot.md` 的 t10（starship 假阴性 / `echo "price: $100"` 假阳性）实测后，本页的失败面排序可能需要重排：若假阴性极少发生，投递层就是主要故障源，结论要向投递层倾斜 ^[ambiguous]。

## Related

- [[concepts/appearance-based-process-completion-detection]] —— 检测层的机制与失败模式（本页的前半段）
- [[entities/tmux-notify]] —— 投递层的渠道、配置与限制（本页的后半段）
- [[misc/web-software-dc-com-blog-4-claude-code-tmux-how-i-g]] —— 事件驱动路线；`bell-action any` 三项配置在本 vault 的唯一出处
- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji]] —— tmux 原生 `set-hook` 路线与跨用户 dbus 故障
- [[skills/claude-code-hook-notification-fields]] —— `osascript` 未授权静默失败的出处
- [[concepts/claude-code-hooks-lifecycle]] —— 「事件即事实」那条路线的挂载点语义
- [[concepts/tmux-hook-semantics]] —— tmux hooks 的数组语义（配置层的坑）
- [[concepts/deterministic-agent-memory]] —— 显式状态优于运行时推断；本页是其反面案例
- [[skills/tmux]] —— tmux 选项与插件速查

## Sources

- 源码事实取自 [[entities/tmux-notify]] 记录的快照 `_raw/_archived/github-rickstaa-tmux-notify.txt`（`tnotify.tmux` / `scripts/notify.sh` / `scripts/helpers.sh` / `scripts/cancel.sh` / `examples/docker/`，commit `e2ca9d2`）
