---
title: "配置加载顺序法则 × tmux .local 覆写层"
category: synthesis
tags:
  - tmux
  - shell
  - debugging
  - gpakosz
  - synthesis
sources:
  - "[[concepts/config-load-order-and-override]]"
  - "[[concepts/tmux-local-override-pattern]]"
  - "[[concepts/tmux-config-importance-override]]"
  - "[[concepts/tmux-hook-semantics]]"
  - "[[entities/gpakosz-tmux]]"
created: 2026-11-11T08:53:14Z
updated: 2026-11-11T08:53:14Z
summary: "「谁赢」不是一条规则而是四层语义：文件执行序、bind 键槽、hooks 数组、异步插件；#!important 只作用于文件层，跨层必失效，所谓矛盾源于把四层当成一层。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.78
provenance:
  extracted: 0.6
  inferred: 0.35
  ambiguous: 0.05
relationships:
  - target: "[[concepts/config-load-order-and-override]]"
    type: derived_from
  - target: "[[concepts/tmux-local-override-pattern]]"
    type: derived_from
  - target: "[[concepts/tmux-config-importance-override]]"
    type: derived_from
  - target: "[[concepts/tmux-hook-semantics]]"
    type: related_to
  - target: "[[entities/gpakosz-tmux]]"
    type: related_to
---

# 配置加载顺序法则 × tmux .local 覆写层

## The Connection

[[concepts/config-load-order-and-override]] 的结论是「决定谁生效的是执行顺序，不是优先级标记」，[[concepts/tmux-local-override-pattern]] 的结论是「主 conf 不可改，所有定制走 `.local`」，[[concepts/tmux-config-importance-override]] 又给出一个反向补丁 `#!important`，看起来像是在说「标记可以赢顺序」。三条结论同时成立，只是它们讨论的不是同一层的东西 ^[inferred]。

把它们放进同一个 gpakosz 启动流程里，才会看到「覆盖」其实发生在四个互不相同的层：

| 层 | 被覆盖的对象 | 覆盖语义 | 关键证据 |
|---|---|---|---|
| L1 文件执行序 | 标量 option（`set -g ...`） | 最后 source 的赢 | 主 conf L160 source `.local` → L161 `_apply_configuration` |
| L2 bind 键槽 | 某个 prefix 键的绑定 | 后 `bind` 覆盖同键的前 `bind` | 主 conf 在 `.local` 之后仍有自己的 `bind c ...` |
| L3 数组 option | hooks / 多值 option | 不带 key 的 `set-hook` **清空整个数组** | [[concepts/tmux-hook-semantics]] |
| L4 异步插件 | `run -b` 加载的 TPM 插件 | 没有顺序，也没有「就绪」信号 | 主 conf L1820 后台加载插件 |

`#!important` 只解决 L1/L2 之间的那一小段：它是一个「提前 source 的 pass」（主 conf 先执行 `.local`，再把带标记的行插到主 conf 自己的对应命令之前），不是「最高优先级标记」。一旦对手是 L4 的插件——插件典型写法是 `unbind-key m` 再 `bind-key m ...`——标记完全不起作用 ^[extracted]。

## Where They Co-occur

五类上下文把这几页拉到一起：

- **gpakosz 的启动链**：`[[entities/gpakosz-tmux]]` 与 `.local` 页、`#!important` 页、加载顺序页互为上下游，是同一个机制的三次描述。
- **状态栏集成**：主题在 `.local` **之后**重算 `status-right` / `window-status-format`，插件在之前打的补丁被整体覆盖（[[concepts/config-load-order-and-override]] 实例 B）。
- **hook 通知**：`client-attached` 钩子用命名 key 才能与别人的钩子共存（[[concepts/tmux-hook-semantics]]、[[skills/tmux-gpakos-config]]）。
- **重画门控**：改 option 只是标脏，真正可见要等 `status-interval` 或 `refresh-client -S`（[[concepts/tmux-statusline-rendering]]）。
- **终端缝隙**：`prefix + J` 与 `client-attached` 的接线实例（[[concepts/iterm2-tmux-bottom-gap]]）。

## Cross-cutting Insight

**「谁最后写谁赢」只在 L1/L2 成立；L3 的「后写」不是覆盖单值，而是删除他人的全部条目；L4 则根本没有先后。**

这解释了 wiki 里被标成 `contradicts` 的两组关系其实是**层错配**，不是事实冲突 ^[inferred]：

- `config-load-order-and-override` ↔ `tmux-config-importance-override`：前者描述 L1/L2 的通用法则，后者描述 L2 内的一次抢位。`#!important` 并没有推翻顺序法则，它只是让用户的行在**同一个文件流里**更早出现。
- `config-load-order-and-override` ↔ `tmux-hook-semantics`：hooks 属于 L3，覆盖模型不同——不带 key 的 `set-hook` 会让整个数组归零，所以「最后写入」在这里表现为「后写抹掉所有人」。

由此得到一条可操作的诊断顺序：**先问「这个值属于哪一层」，再问「它在哪一层被谁覆盖」**。跳过第一步，就会像「用 `#!important` 去压 TPM 插件」那样，在错误的层上使劲。

## Tensions and Trade-offs

- **可升级性 vs 可覆盖性**：`.local` 模式让上游 `git pull` 不冲突，代价是用户必须理解「自己写的行不一定是最后执行的」。所有「安全覆写」设计都把这个代价转嫁给用户。
- **显式顺序 vs 自愈**：加载顺序页给的最终建议是不要排序、要自愈（在真正需要生效的那一刻幂等补齐）。但自愈要求有一个「那一刻」的钩子；对纯配置项（如 `default-terminal`）没有这样的时机，只能回到顺序。
- **暴露机制 vs 隐藏机制**：`.local` 把定制点做成可发现的注释清单，却需要 `#!important` 这种 magic suffix 兜底。可见性和简单性在这里不可兼得。

## Strongest Objection

**「四层覆盖模型」可能是把三个已知 bug 强行理论化。** 更保守的读法：`#!important` 只是 gpakosz 的一个实现瑕疵，hooks 的数组语义是 tmux 的 API 设计，异步插件是 TPM 的加载方式——它们之间没有共同的理论骨架，只是恰好都让人踩坑。若如此，本页应降级为「tmux 配置的四个易错点清单」，而不是「覆盖语义模型」^[inferred]。

> test: 在不含 `#!important`、不含 TPM 的原生 tmux 上，只用 `set`（L1）、`bind`（L2）、`set-hook`（L3）三类写入执行覆盖实验。若三者的覆盖语义确实互不相同且可预测，模型成立；若 L1/L2 的行为完全一致、只有 hooks 例外，则本页应收窄为「hooks 是唯一的数组例外」。

## Open Questions

- L4 是否真的没有「就绪信号」？`tmux display-message -p '#{...}'` 能否探测插件已加载？
- 是否存在第五层：`if-shell` / `run-shell` 条件块内的命令，其执行时机与文件顺序脱钩？
- 能否把四层模型做成一个 tmux 侧的 `config-which` 诊断命令（给定键名，报告最终值与来源层）？

## Related

- [[concepts/config-load-order-and-override]] — L1/L2 的通用法则
- [[concepts/tmux-local-override-pattern]] — 覆写层的设计动机
- [[concepts/tmux-config-importance-override]] — `#!important` 的适用范围
- [[concepts/tmux-hook-semantics]] — L3 数组语义的反例
- [[concepts/tmux-statusline-rendering]] — 渲染层的重画门控
- [[entities/gpakosz-tmux]] — 以上机制的实现来源
- [[skills/tmux-gpakos-config]] — 落地配置
