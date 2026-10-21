---
title: "配置分层陷阱 — gpakosz #!important 赢不了 TPM 插件，starship 覆盖主题 PROMPT"
category: skills
tags:
  - tmux
  - shell
  - cli
  - debugging
summary: "两条相反方向的覆盖陷阱:gpakosz 的 #!important 早于 TPM 插件加载,压不住插件 bind;而 starship 在 .zshrc 靠后位置 eval init,会整体覆盖 oh-my-zsh 主题的 PROMPT,使主题相关的分析全部失效。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "obsidian-wiki"
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-10-21
provenance:
  extracted: 0.8
  inferred: 0.2
sources:
  - "obsidian-wiki session (2026-10-21)"
---

# 配置分层陷阱

两条都源于同一件事:**你读的那个文件不是最后生效的那个**。方向相反,成因相同。

## 1 · `#!important` 赢不了 TPM 插件

**Behavior:** [[concepts/tmux-config-importance-override]] 说 `.local` 里加 `#!important` 能让用户的 `bind`/`set` 反压主 conf。这在「用户 vs 主 conf」这一层成立,但**对 TPM 插件无效** —— 插件照样把你 `.local` 的绑定清掉。

**Explanation:** 实测 gpakosz 主 conf 的加载顺序(`.tmux.conf`):

| 序号 | 动作 | 行号 |
|---|---|---|
| 1 | 主 conf 主体 | — |
| 2 | `source $TMUX_CONF_LOCAL`(完整 `.local`) | 160 |
| 3 | `_apply_configuration` → `_apply_important`(只 source 带标记的行) | 161 → 1877 |
| 4 | `tmux run -b ... __apply_plugins` —— **后台异步加载插件** | 1820 |

`_apply_important` 另在 1765 / 1778 行被调用,但都位于 `install_tpm` / `update_tpm` 分支里 —— **只在按 `prefix + I` / `u` 时跑**,正常 reload 不跑。

所以无论加不加 `#!important`,**插件永远最后落地、永远赢**。用户和主 conf 争的是第 1 层,插件在第 2 层直接重写。

更要命的是插件的写法通常长这样(tmux-notify 为例):

```sh
tmux unbind-key m
tmux bind-key m run-shell -b ".../notify.sh"
```

**先 unbind 再 bind** —— 宿主的同名绑定被静默摧毁,没有任何提示。

**Workaround:** 三条,按推荐度:

1. **让插件不再绑定** —— 编辑插件自己的 `*.tmux` 去掉 bind 段,再 `git update-index --skip-worktree <file>` 防 `prefix + u` 更新覆盖。之后按键全部由 `.local` 说了算,不受加载顺序影响。
2. **换个不冲突的键** —— 插件只 unbind 它自己那几个键,绑到它没占的键上即可,完全绕开顺序问题。
3. 延迟重绑(`run-shell -b 'sleep N; tmux bind-key ...'`)—— 能work但 N 是猜的,脆弱。

**Confirmed by:** 读 `.tmux.conf` 160/161/1820/1877/1765/1778 行确认顺序;`tmux list-keys -T prefix` 实测 `m` 被插件占据、宿主绑定失效;改为方案 1 后 `m` 恢复。

**Notes:** 判断「谁能赢」的通用方法 —— **找最后执行的那一层**,不是找最强的那个机制。`#!important` 看起来是「最高优先级」,实际只是一个提前 source 的 pass。

---

## 2 · starship 会整体覆盖 oh-my-zsh 主题的 PROMPT

**Behavior:** 装了 starship 且 `.zshrc` 里 `eval "$(starship init zsh)"` 时,**主题的 `PROMPT` 完全不生效**。分析主题文件里的 prompt 定义是浪费时间。

**Explanation:** 实测加载顺序:

```
.zshrc:84   source $ZSH/oh-my-zsh.sh          ← 主题设置 PROMPT（如 robbyrussell）
.zshrc:115  source ~/zsh-extend.sh
 └─ zsh-extend.sh:594  eval "$(starship init zsh)"   ← ★ 整体重写 PROMPT
```

`starship init zsh` 会接管整个提示符渲染,主题设的字符串被丢弃。此时实际提示符由 `~/.config/starship.toml` 的 `format` 与各 module 决定。

**这条我实际踩了**:先按 `ZSH_THEME="robbyrussell"` 分析了主题的 `PROMPT`(结尾是 `%c` 当前目录名),设计了在 `.zshrc` 里追加后缀的方案 —— 但那个位置在 starship 之前,追加会被完全覆盖,方案从头就是无效的。

**Workaround:** 改提示符结尾**不要动 `PROMPT` 字符串**,改 starship 的 `[character]` 模块:

```toml
[character]
symbol = "➜ %"
success_symbol = "[➜ %](bold green)"
error_symbol = "[➜ %](bold red)"
```

三个值都要设 —— 分别对应 无状态 / 成功 / 失败 三条渲染路径,漏一个就可能在某些情况下不生效。好处:starship 自己拥有提示符,原生配置不会被它自己的 init 覆盖,也没有 `.zshrc` 的位置依赖。

**Confirmed by:** 读 `~/.zshrc` 84/115 行与 `~/zsh-extend.sh` 592-594 行;`command -v starship` 确认已装(1.27.0);`chezmoi managed` 确认 `starship.toml` 未归 chezmoi 管。

**Notes:** 诊断提示符问题的第一步应该是 **`printf '%s' "$PROMPT"` 在交互 shell 里跑**(非交互 shell 里该变量为空,会误判),而不是去读主题文件。同理,任何「配置为什么不生效」的问题,先列出**所有可能写这个值的位置及其执行顺序**,再判断。

---

## 共同点

两条都是「**你以为的优先级 ≠ 实际执行顺序**」:

| 陷阱 | 以为 | 实际 |
|---|---|---|
| `#!important` | 最高优先级标记 | 只是一个早于插件的 pass |
| 主题 `PROMPT` | 决定提示符 | 被 starship 整体丢弃 |
| `--skip-worktree` 之类的「锁」 | 阻止更新 | 只阻止 git 写,不阻止运行时覆盖 |

通用检验方法:**把每个候选写入点按执行时间排序,取最后一个**。不能只读文档宣称的优先级,也不能只看文件名。

## Related

- [[concepts/tmux-config-importance-override]] — 该页只覆盖「用户 vs 主 conf」,未涉及插件这一层,本页是它的必要补充
- [[entities/gpakosz-tmux]] — 加载顺序的具体来源
- [[concepts/tmux-local-override-pattern]] — `.local` 覆写层
- [[skills/obsidian-wiki-memory-surface-gotchas]] — 同类:看起来是权威信号的其实不是(doctor drift)