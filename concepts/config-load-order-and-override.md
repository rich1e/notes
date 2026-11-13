---
title: "配置加载顺序法则 — 谁最后写谁赢，不是谁优先级高"
category: concepts
tags:
  - tmux
  - shell
  - debugging
sources:
  - "_raw/_archived/2026-10-21-config-layering-gotchas.md"
  - "_raw/_archived/2026-10-21-oh-my-tmux-status-line-integration.md"
  - "gpakosz/.tmux .tmux.conf (L160/161/1820/1877/1765/1778)"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "配置覆盖由执行顺序决定，不是由优先级标记决定。gpakosz 的 #!important 是提前 source 的 pass、TPM 插件是 run -b 后台加载、oh-my-tmux 主题重算在 .local 之后、starship 在 oh-my-zsh 之后 —— 四个实例，同一法则。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.85
provenance:
  extracted: 0.72
  inferred: 0.24
  ambiguous: 0.04
relationships:
  - target: "[[concepts/tmux-local-override-pattern]]"
    type: extends
  - target: "[[concepts/tmux-config-importance-override]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-21-config-layering-gotchas|2026-10-21-config-layering-gotchas]]"
  - "[[_raw/_archived/2026-10-21-oh-my-tmux-status-line-integration|2026-10-21-oh-my-tmux-status-line-integration]]"
---

# 配置加载顺序法则

> **决定谁生效的是执行顺序，不是优先级标记。** 这条法则在本机踩了四次，每次的表现都不一样，根因是同一个。

## 法则

诊断任何「配置为什么不生效」的问题，第一步不是读文档宣称的优先级，而是：

**列出所有可能写这个值的位置，按执行时间排序，取最后一个。**

不能只看文件名、不能只看机制名称、不能只看谁"看起来更权威"。

## 实例 A · gpakosz `#!important` 赢不了 TPM 插件

[[concepts/tmux-config-importance-override]] 说 `.local` 里加 `#!important` 能让用户的 `bind`/`set` 反压主 conf。**这在「用户 vs 主 conf」这一层成立，对 TPM 插件无效。**

实测 gpakosz 主 conf 的实际执行顺序：

| 序号 | 动作 | 行号 |
|---|---|---|
| 1 | 主 conf 主体 | — |
| 2 | `source $TMUX_CONF_LOCAL`(完整 `.local`) | 160 |
| 3 | `_apply_configuration` → `_apply_important`(只 source 带标记的行) | 161 → 1877 |
| 4 | `tmux run -b ... __apply_plugins` —— **后台异步加载插件** | 1820 |

`_apply_important` 另在 1765 / 1778 行被调用，但都在 `install_tpm` / `update_tpm` 分支里 —— **只在按 `prefix + I` / `u` 时跑**，正常 reload 不跑。

所以 **`#!important` 只是一个"提前 source 的 pass"，不是"最高优先级标记"**。它抢在主题重算之前，但抢不过第 4 步的插件。

插件典型写法：

```sh
tmux unbind-key m
tmux bind-key m run-shell -b ".../notify.sh"
```

**先 unbind 再 bind** —— 宿主同名绑定被静默摧毁，无任何提示。

## 实例 B · oh-my-tmux 主题重算在 `.local` 之后

给 oh-my-tmux 写状态栏插件时的同类陷阱：插件在加载时把内容注入 `status-right` / `window-status-format`，启动时正确；`prefix r` 重载后**注入消失**。

原因：`.tmux.conf` 很早就 `source` 了 `tmux.conf.local`，但**之后**才用 shell 变量重算主题，并重新 `set -g status-right` / `setw -g window-status-format` —— 插件在那之前打的补丁被整体覆盖。

**与实例 A 的区别只是被覆盖的对象**（bind vs status-format），机制完全相同。而且同样**没有可靠的"配置已就绪"信号**可等：`run-shell -b` 是异步的，固定延迟（`-d 0.5`）只缩小竞态窗口，主题块跑得慢时照样输。

## 实例 C · starship 整体覆盖 oh-my-zsh 主题的 PROMPT

```sh
.zshrc:84   source $ZSH/oh-my-zsh.sh          # 主题设置 PROMPT
.zshrc:115  source ~/zsh-extend.sh
 └─ zsh-extend.sh:594  eval "$(starship init zsh)"   # ★ 整体重写 PROMPT
```

装了 starship 时，**主题的 `PROMPT` 完全不生效**。此时分析 `robbyrussell.zsh-theme` 里的 prompt 定义是纯粹的浪费时间 —— 我在本机正是这么错的：基于主题的 `PROMPT` 设计了方案，而那个位置在 starship 之前，方案从头就无效。

正确诊断：**在交互 shell 里 `printf '%s' "$PROMPT"`**（非交互 shell 里该变量为空，会误判），看实际值，不要读主题文件。

## 为什么"优先级"直觉会出错

| 陷阱 | 以为 | 实际 |
|---|---|---|
| `#!important` | 最高优先级标记 | 一个早于插件的 pass |
| `--skip-worktree` | 锁定文件 | 只阻止 git 写，不阻止运行时覆盖 |
| 主题文件 | 决定提示符 | 被 starship 整体丢弃 |
| 文档的「推荐做法」 | 保证生效 | 只保证在该机制的语境里成立 |

## 正确模式 · 不要排序，要自愈

既然顺序不可靠且没有就绪信号，**在真正需要生效的那一刻重新确保它生效**：

```sh
deliver() {
  ensure_status_line    # 幂等：缺了补上，有了跳过
  ...
}
```

这是唯一不依赖时序的可靠时机：没有通知时补丁在不在都无所谓，有通知时它必须在，而我们正好在那一刻。

同理，绑定类冲突的正解不是抢顺序，而是**消除冲突源** —— 让插件不再绑（编辑插件文件 + `git update-index --skip-worktree`），或换一个它没占的键。

## 反模式

- ❌ 用固定 `sleep` 抢顺序（`run-shell -d 0.5`）—— 把竞态窗口缩小不等于消除
- ❌ 相信 `#!important` 这类"优先级后缀"是全局最高
- ❌ 读主题/模板文件推断最终值，而不读运行时实际值
- ❌ 在重载后肉眼确认"看着对了"—— 重载前后行为可能不同（实例 B 正是启动正确、重载后失效）

## 最强的反对意见

**"最后写入者赢"在 tmux hooks 上不成立** —— 那里是**数组语义**：不指定 array key 的 `set-hook` 会清空整个数组（见 [[concepts/tmux-hook-semantics]]），所以"后写"不是覆盖单个值，而是删除他人的全部条目。这条法则需要限定为**标量 option / 单个绑定**的语境 ^[ambiguous]。

可检验的查询：

> test: 给同一个 hook 用命名 key `[a]` 和 `[b]` 各设一条，再执行一次不带 key 的 `set-hook` —— 两条是否都被清空？若都被清空，则 hooks 属于"数组语义"，不能套用本条法则的覆盖模型。

## Related

- [[concepts/tmux-config-importance-override]] — 本页修正了它对 `#!important` 的适用范围（压不住插件）
- [[concepts/tmux-local-override-pattern]] — `.local` 覆写层设计
- [[entities/gpakosz-tmux]] — 加载顺序的具体来源
- [[concepts/tmux-hook-semantics]] — 反例：hooks 的数组语义
- [[skills/tpm-plugin-loading]] — TPM 如何加载插件（`*.tmux` 当可执行文件）
- [[skills/obsidian-wiki-memory-surface-gotchas]] — 同类：看起来是权威信号的其实不是
- [[synthesis/concepts-config-load-order-and-override × concepts-tmux-local-override-pattern|配置加载顺序 × tmux .local 覆写层]] — synthesis(四层覆盖语义：文件序 / bind 键槽 / hooks 数组 / 异步插件)

## Sources

- [[_raw/_archived/2026-10-21-config-layering-gotchas|config-layering-gotchas]]（本会话捕获）
- [[_raw/_archived/2026-10-21-oh-my-tmux-status-line-integration|oh-my-tmux-status-line-integration]]（另一 session 草稿）