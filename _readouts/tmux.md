---
title: "tmux：配置、钩子、状态栏与窗格（lecturer 讲义）"
topic: "tmux"
voice: lecturer
category: references
tags:
  - reference
  - tmux
summary: "从 gpakosz 配置讲起：四层配置覆盖、hooks 数组语义、状态栏渲染门控、窗格操作三层模型，以及这些机制共同的静默失败与诊断顺序。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.85
provenance:
  extracted: 0.75
  inferred: 0.2
  ambiguous: 0.05
sources:
  - "[[entities/gpakosz-tmux]]"
  - "[[concepts/config-load-order-and-override]]"
  - "[[concepts/tmux-local-override-pattern]]"
  - "[[concepts/tmux-config-importance-override]]"
  - "[[concepts/tmux-hook-semantics]]"
  - "[[concepts/tmux-statusline-rendering]]"
  - "[[concepts/tmux-user-option-pitfalls]]"
  - "[[concepts/tmux-prefix-double-binding]]"
  - "[[concepts/tmux-key-notation-btab]]"
  - "[[concepts/tmux-pane-layout-rearrangement]]"
  - "[[concepts/tmux-pane-maximize-stateful]]"
  - "[[concepts/tmux-pane-split-for-agents]]"
  - "[[concepts/tmux-installer-safety-pattern]]"
  - "[[concepts/iterm2-tmux-bottom-gap]]"
  - "[[concepts/appearance-based-process-completion-detection]]"
  - "[[entities/tmux-notify]]"
  - "[[synthesis/concepts-config-load-order-and-override × concepts-tmux-local-override-pattern]]"
created: 2026-11-11T10:11:56Z
updated: 2026-11-11T10:11:56Z
---

# tmux：配置、钩子、状态栏与窗格（lecturer 讲义）

> 讲义目标：讲清 tmux 的配置为什么"写进去不一定生效"、钩子为什么"会静默毁掉别人的"、状态栏为什么"改了不立刻显示"，以及窗格操作的三层模型。

## 1. Context

tmux 是终端多路复用器，把终端拆成 session / window / pane 三层 [[concepts/tmux-pane-layout-rearrangement]]。但它**不管理进程**——「进程什么时候结束」在这层抽象里根本不存在 [[concepts/appearance-based-process-completion-detection]]。这是理解后面所有边界的起点。

本讲义的知识主要来自一套真实配置：gpakosz/.tmux，2012 年起维护、8 个文件约 150 KB、Powerline 主题、双 prefix、可热重载的覆写层 [[entities/gpakosz-tmux]]（stale 2026-08-03）。它把「上游可升级 + 用户可定制」做成了强约束：主 conf 不可改，所有定制走 `.tmux.conf.local` [[concepts/tmux-local-override-pattern]]（stale 2026-08-03）。

问题在于：tmux 的配置不是「写进去就生效」。覆盖由执行顺序决定，不是优先级标记 [[concepts/config-load-order-and-override]]；hooks 是数组，后写可能清空别人 [[concepts/tmux-hook-semantics]]；状态栏改 option 只是标脏 [[concepts/tmux-statusline-rendering]]。下面按「配置 → 钩子 → 状态栏 → 窗格」四条线讲。

## 2. Core Concepts

### 2.1 窗格操作分三层

tmux 把 pane 重排拆成三个正交操作 [[concepts/tmux-pane-layout-rearrangement]]：

- **同 window 内调序**：`swap-pane`，只交换槽位，不改变 pane 的归属。
- **跨 window 搬移**：`join-pane` / `move-pane`，与 `break-pane` 互为逆操作。
- **独立与归位**：`break-pane` 把 pane 变成独立 window，`join-pane` 再并回去。

另有一个全局唯一的 **marked pane**：`PREFIX m` 标记后，凡是需要 `-s` 的命令都可以省略源，形成「标记 → 导航 → 操作」的跨 window 流程 [[concepts/tmux-pane-layout-rearrangement]]。脚本里应使用终身不变的 pane ID（`%N`），而不是会随 swap 变化的编号 [[concepts/tmux-pane-layout-rearrangement]]。

### 2.2 覆写层是一份契约，不是一个文件

主 conf 不可改；`.local` 通过 `tmux_conf_*` 变量暴露所有可调点；主 conf 用 `_is_true` / `_is_disabled` 探测变量是否存在，把「未设置」与「显式关闭」视为等价 [[concepts/tmux-local-override-pattern]]（stale 2026-08-03）。`#!important` 不是最高优先级标记，而是一个「提前 source 的 pass」：让用户那行在同一个文件流里更早出现 [[concepts/tmux-config-importance-override]]（stale 2026-08-03）。README 用 `B<Tab>` 这类似记号表示 `<prefix> + Tab`，其中 `B` 是 prefix 的占位符，不是字面的 `Ctrl+B` [[concepts/tmux-key-notation-btab]]（stale 2026-08-03）。

### 2.3 hooks 是数组，不是键值

man page 写明 hooks 存为 array option：**不带 key 的 `set-hook` 会清空整个数组**，只留你这一项 [[concepts/tmux-hook-semantics]]。三种写法的取舍如下 [[concepts/tmux-hook-semantics]]：

| 写法 | 顶别人 | 重载幂等 | 可单独摘除 |
|---|---|---|---|
| 无 key | 是 | 是 | — |
| `-a` | 否 | 否（越加越多） | 困难 |
| `[name]` | 否 | 是 | `-u 'name[key]'` |

还有三个容易漏掉的事实：session 级钩子确实会触发；`client-attached` 只在新客户端 attach 时触发，`switch-client` 不触发；`display-time` 在 oh-my-tmux 里只有 1 秒，消息很容易看不到 [[concepts/tmux-hook-semantics]]。

### 2.4 状态栏是渲染结果，不是即时视图

`window-status-format` 只渲染**当前 client 所在 session** 的窗口，所以跨 session 的窗口徽章根本不存在，需要在每个 session 都渲染的 `status-right` 里另加一条全局指示器 [[concepts/tmux-statusline-rendering]]。改 option 只是把状态栏标脏，真正重画要等 `status-interval`（默认 15 秒）；需要立刻显示时用 `refresh-client -S`，它只刷状态栏、不重画 pane [[concepts/tmux-statusline-rendering]]。

### 2.5 user option 有作用域链

`@name` 的查找沿 pane → window → session → global 回退，所以同名 option 会被上层影子遮蔽；`show` 不带 `-v` 会把 `名称 "值"` 整行读回来；`${v##*?}` 取末位字符会返回空；`$TMUX_SOCKET` 会跨 server 继承；`display -pF` 不解析样式；畸形 format 会静默渲染成空 [[concepts/tmux-user-option-pitfalls]]。这六条的共同外形是「代码看着正常、跑起来静默错」[[concepts/tmux-user-option-pitfalls]]。

## 3. How It Works

### 3.1 一次配置加载：四层覆盖

同一个 gpakosz 启动流程里，「覆盖」发生在四层，各有不同语义 [[synthesis/concepts-config-load-order-and-override × concepts-tmux-local-override-pattern]]：

| 层 | 被覆盖的对象 | 语义 | 证据 |
|---|---|---|---|
| L1 文件执行序 | 标量 option | 最后 source 的赢 | 主 conf 先 source `.local`，再 `_apply_configuration` [[concepts/config-load-order-and-override]] |
| L2 bind 键槽 | 某个 prefix 键 | 后 `bind` 覆盖同键 | `#!important` 让用户行提前插入 [[concepts/tmux-config-importance-override]]（stale 2026-08-03） |
| L3 数组 option | hooks | 不带 key 会清空整个数组 | [[concepts/tmux-hook-semantics]] |
| L4 异步插件 | `run -b` 加载的 TPM 插件 | 没有顺序，也没有就绪信号 | 插件典型写法是先 `unbind-key` 再 `bind-key` [[concepts/config-load-order-and-override]] |

关键结论：**`#!important` 只作用于 L2，压不住 L4 的插件** [[concepts/config-load-order-and-override]]。

### 3.2 一次状态栏更新

顺序是：改 option → 状态栏标脏 → 等 `status-interval` 或显式 `refresh-client -S` → 如果需要跨 session 可见，还要在 `status-right` 里放全局指示器 [[concepts/tmux-statusline-rendering]]。把状态栏当通知面板时，这三步缺一不可；只做第一步，用户会觉得「通知没出来」[[concepts/tmux-statusline-rendering]]。

### 3.3 一次窗格最大化

内置 `resize-pane -Z` 只在当前 window 内伪放大，放大后不能再 split；gpakosz 的 `<prefix> +` 把 pane 搬到一个名字里含 `maximized` 的新 window，用 `remain-on-exit` 占位，再用 `swap-pane` 把原 pane 换进去，第二次按同一键反向还原 [[concepts/tmux-pane-maximize-stateful]]（stale 2026-08-03）。它的状态标记不是变量，而是 **window 名字**——一种可枚举、无需额外存储的状态 [[concepts/tmux-pane-maximize-stateful]]（stale 2026-08-03）。

### 3.4 一次 pane 搬移

标记源 pane（`PREFIX m`）→ 导航到目标 window → `join-pane`；反向操作是 `break-pane` [[concepts/tmux-pane-layout-rearrangement]]。pane 移动后 tmux 会尽量维持当前布局，但 `swap-pane` 交换的是槽位，编号会互换而 `%ID` 不变 [[concepts/tmux-pane-layout-rearrangement]]。

### 3.5 一次「进程完成」通知

tmux 没有进程事件可订阅，想在命令结束时收到通知，有四条路：插桩包装、状态轮询、shell 集成、外观检测 [[concepts/appearance-based-process-completion-detection]]。前三条都要求在执行前介入；tmux-notify 选择第四条——抓 pane 渲染内容，匹配 shell 提示符后缀，零插桩但纯启发式 [[concepts/appearance-based-process-completion-detection]]。它经 OS / Telegram / Pushover / 自定义命令四种渠道通知 [[entities/tmux-notify]]。这条路的代价是一整套可预期的假阴性与假阳性 [[concepts/appearance-based-process-completion-detection]]。

### 3.6 一次给 agent 分房间

Claude Code Agent Teams 的 `split-panes` 模式给每个 teammate 一个 tmux pane；启动顺序必须是先 `tmux`、再 `claude`，并且不能在 VS Code / Cursor 的集成终端里用 [[concepts/tmux-pane-split-for-agents]]（stale 2026-08-05）。配置项是 `teammateMode` 字符串（`in-process` / `split-panes` / `auto` / `tmux` / `iterm2`），与 gpakosz 的双 prefix 和 `.local` 层兼容 [[concepts/tmux-pane-split-for-agents]]（stale 2026-08-05）。

## 4. Implications and Limits

### 4.1 诊断顺序：先分层，再问谁覆盖

遇到「配置不生效」，第一步不是读文档宣称的优先级，而是列出所有可能写这个值的位置、按执行时间排序、取最后一个 [[concepts/config-load-order-and-override]]。但这只适用于标量 option 与单个绑定；hooks 属于数组层，覆盖模型不同 [[concepts/config-load-order-and-override]]。

### 4.2 静默失败是常态

hooks 不带 key 会清空别人、`show` 不带 `-v` 会把整行写回、同名 option 跨作用域影子遮蔽、`display-time` 太短、`run-shell` 阻塞命令队列 [[concepts/tmux-hook-semantics]] [[concepts/tmux-user-option-pitfalls]]。这些都不会报错，只会让「看起来配好了」和「实际没生效」并存 ^[inferred]。

### 4.3 终端组合的边界不在 tmux

iTerm2 底部缝隙的成因是终端模拟器的网格取整：iTerm2 用 `floor()` 决定行数，零头留在网格底部，tmux 只拿到整数行，怎么调 `status-position` 都没用 [[concepts/iterm2-tmux-bottom-gap]]。诊断要用三层比对（pty winsize / 终端 app 网格 / tmux client 尺寸），三层一致就说明问题在渲染侧 [[concepts/iterm2-tmux-bottom-gap]]。

### 4.4 安装脚本也是攻击面

`install.sh` 会在用户家目录里备份、覆盖、克隆、建 symlink，任何一个失误都可能抹掉 `.tmux.conf`；gpakosz 用五道闸（拒绝 root、必须 bash、必须已装 tmux、tmux-in-tmux 拦截、`DRY_RUN` 演练）把「想当然地执行」挡在外面 [[concepts/tmux-installer-safety-pattern]]（stale 2026-08-03）。这对付的是 `curl | bash` 这类钓鱼路径 ^[inferred]。

### 4.5 不要排序，要自愈

既然顺序不可靠、且没有「配置已就绪」的信号，正解不是抢顺序，而是在**真正需要生效的那一刻**幂等地确保它生效；绑定类冲突的正解是消除冲突源，而不是继续抢顺序 [[concepts/config-load-order-and-override]]。这条与状态栏补丁的解法是同一个 [[concepts/tmux-statusline-rendering]]。

### 4.6 什么时候不要用

tmux 只支持 `prefix` / `prefix2` 两个 slot，再多就要外层包装 [[concepts/tmux-prefix-double-binding]]（stale 2026-08-03）；跨 session 的徽章不要只做 `window-status-format` [[concepts/tmux-statusline-rendering]]；外观检测适合「零插桩」优先的场景，不适合对准确性要求高的通知 [[concepts/appearance-based-process-completion-detection]]。

## 5. Recap

1. 窗格操作分三层：同 window 调序、跨 window 搬移、独立与归位；脚本用 `%ID` [[concepts/tmux-pane-layout-rearrangement]]。
2. 配置覆盖分四层：文件序、bind 键槽、hooks 数组、异步插件；`#!important` 只管第二层 [[concepts/config-load-order-and-override]]。
3. hooks 是数组，命名 key 才能共存且幂等 [[concepts/tmux-hook-semantics]]。
4. 状态栏是渲染结果：跨 session 用 `status-right`，立刻显示用 `refresh-client -S` [[concepts/tmux-statusline-rendering]]。
5. 静默失败是常态，诊断顺序永远是「先分层，再问谁覆盖」[[concepts/config-load-order-and-override]]。

## Coverage

**引用页面（17）**：[[entities/gpakosz-tmux]]、[[entities/tmux-notify]]、[[concepts/config-load-order-and-override]]、[[concepts/tmux-local-override-pattern]]、[[concepts/tmux-config-importance-override]]、[[concepts/tmux-hook-semantics]]、[[concepts/tmux-statusline-rendering]]、[[concepts/tmux-user-option-pitfalls]]、[[concepts/tmux-prefix-double-binding]]、[[concepts/tmux-pane-layout-rearrangement]]、[[concepts/tmux-pane-maximize-stateful]]、[[concepts/tmux-pane-split-for-agents]]、[[concepts/tmux-installer-safety-pattern]]、[[concepts/iterm2-tmux-bottom-gap]]、[[concepts/appearance-based-process-completion-detection]]、[[synthesis/concepts-config-load-order-and-override × concepts-tmux-local-override-pattern]]、[[concepts/tmux-key-notation-btab]]。

**时效提示**：标 `stale` 的页面最后更新于 2026-08-03 至 2026-10-21，已超过 90 天或接近边界；引用前建议复核。

**推断性陈述**：5 处（静默失败的共性、安装脚本的攻击面定位、「先分层再问谁覆盖」的诊断顺序、自愈与消除冲突源的统一、状态栏三步的耦合）。

**证据缺口**：
- 本 vault 的实测多为 tmux 3.8 / macOS；3.9+ 与 Linux 行为未验证。
- pane 布局算法（布局类型与移动后的维持规则）未展开。
- gpakosz 的 perl sed 实现细节在源页中标为 inferred，未逐行验证。
- 外观检测的假阳性/假阴性只有机制描述，没有实测数据。
