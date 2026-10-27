---
title: >-
  tmux display-menu 的条目参数是 tmux 命令，不是 shell 命令
category: skills
tags:
  - tmux
  - shell
  - debugging
sources:
  - "_raw/_archived/2026-10-22-tmux-display-menu-command-semantics.md"
created: 2026-10-27T00:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  display-menu 每个条目由 tmux 自己的命令解析器执行，传外部程序路径会报 Unknown command，调 shell 脚本必须用 run-shell -b 包起来；另附 switch-client -t 的目标是 session 而非 window。
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-27"
base_confidence: 0.85
provenance:
  extracted: 0.85
  inferred: 0.15
relationships:
  - target: "[[concepts/tmux-hook-semantics]]"
    type: related_to
  - target: "[[concepts/tmux-user-option-pitfalls]]"
    type: related_to
  - target: "[[skills/tmux]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-22-tmux-display-menu-command-semantics|2026-10-22-tmux-display-menu-command-semantics]]"
---

# tmux display-menu 的条目参数是 tmux 命令，不是 shell 命令

> 做 tmux 插件的弹出菜单时踩到的两条参数语义陷阱。两者都属于「参数写对了、运行时才知道不对」。
> 环境：tmux 3.8，macOS。

## 1 · display-menu 的条目是 tmux 命令，不是 shell 命令

**症状：** 菜单项想调用自己的 CLI，生成

```
display-menu -T '待处理' ' 完成: main:w1' 1 /abs/path/tmux-whistle clear -t @3
```

点下去 tmux 报：

```
Unknown command: /abs/path/tmux-whistle
```

**根因：** `display-menu` 的每条目是 `label key command` 三元组，其中 **command 由 tmux 自己的命令解析器执行** —— 与 `bind-key` 的命令行是同一套解析器。它**不经过 shell**：不会去 PATH 查找、不会展开 shell 语法、更不会执行外部程序。tmux 把 `/abs/path/tmux-whistle` 当成一个 **tmux 命令名**去命令表里查，查不到就报 Unknown command。

这一点与 `display-message` 不同（后者传的是**消息文本**，不解析），也容易被 `bind-key` 的经验误导 —— `bind-key` 里写外部命令同样要 `run-shell`，只是很少有人把裸路径直接塞进去。

**做法：** 用 `run-shell -b '...'` 包起来，把外部程序调用降级成 tmux 自己的命令：

```
switch-client -t main ; select-window -t @3 ; run-shell -b '/abs/path/tmux-whistle clear -t @3'
```

两个细节：

- 必须用 `-b`（background）。`run-shell` 不带 `-b` 会**阻塞 tmux 命令队列**（man page: *"run-shell and display-panes stop execution of subsequent commands on the queue until something happens"*），菜单会卡住。
- 命令行本身就是 tmux 命令序列，`;` 分隔多条是合法的；只有 `run-shell` 里面的 shell 引号需要小心。

**已验证：** 集成测试把生成的整条命令行写进临时文件，再 `tmux source-file` 执行 —— `source-file` 用的是**同一个命令解析器**，所以能原样复现 `Unknown command`。把代码改回旧的裸路径写法，测试立刻红。

## 2 · switch-client -t 的目标是 session，不是 window

**症状：** 菜单里想让用户跳到某个**具体窗口**，写 `switch-client -t @5`（window id）→ 跳不过去。

**根因：** `switch-client -t` 接受的是 session 目标。window id 传进去不会被解析成 session，命令无效或落回当前 session。`select-window -t` 才接受 window id。

**做法：** 拆成两步，先切 session 再选窗口：

```
switch-client -t <session_name> ; select-window -t <window_id>
```

**已验证：** 集成测试在两个 session 上验证 `jump other:api` 确实落到目标 session 的目标窗口，并清掉该窗口的待处理状态。

## 共同点

两条同源 —— `display-menu` / `switch-client` 都走 tmux 命令解析器，因此参数语义要按 **tmux 命令**的规则理解，不能按 shell 的习惯推断。

## 可复用的测试手法

`source-file` 与 `display-menu` 共用命令解析器，所以可以把生成的命令行写进临时文件再 `tmux source-file` 执行，从而在集成测试里复现「点菜单」的效果，且失败信息与线上一致。这比直接跑菜单 UI 更容易断言。^[inferred]

## Related

- [[concepts/tmux-hook-semantics]] — 同类的 tmux 命令语义陷阱（`set-hook` 清空数组、`run-shell` 阻塞队列）
- [[concepts/tmux-user-option-pitfalls]] — 同一项目的 tmux 侧静默陷阱
- [[skills/tmux]] — tmux 速查

## Sources

- [[_raw/_archived/2026-10-22-tmux-display-menu-command-semantics|tmux-display-menu-command-semantics]]（tmux-whistle session，2026-10-22）
