---
title: "vault 标准结构 × obsidian-wiki 框架"
category: synthesis
tags:
  - obsidian-wiki
  - vault-health
  - debugging
  - maintenance
  - synthesis
sources:
  - "[[concepts/obsidian-wiki-vault-structure]]"
  - "[[entities/obsidian-wiki-framework]]"
  - "[[concepts/wiki-framework-self-reference]]"
  - "[[skills/obsidian-wiki-memory-surface-gotchas]]"
created: 2026-11-11T08:53:14Z
updated: 2026-11-11T08:53:14Z
summary: "自举 vault 的文档不是说明书，而是契约的另一份拷贝：结构页描述运行时，运行时又由同一批 markdown 驱动。两者漂移不会报错，只会以「反复出现的警告」和「看起来正常的页面」存在。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.85
provenance:
  extracted: 0.45
  inferred: 0.5
  ambiguous: 0.05
relationships:
  - target: "[[concepts/obsidian-wiki-vault-structure]]"
    type: derived_from
  - target: "[[entities/obsidian-wiki-framework]]"
    type: derived_from
  - target: "[[concepts/wiki-framework-self-reference]]"
    type: related_to
  - target: "[[skills/obsidian-wiki-memory-surface-gotchas]]"
    type: related_to
---

# vault 标准结构 × obsidian-wiki 框架

## The Connection

[[concepts/obsidian-wiki-vault-structure]] 描述的是**契约**：9 个类目各自的边界、必备 frontmatter、4 个系统文件（`index.md` / `log.md` / `hot.md` / `.manifest.json`）、内部目录（`_meta/` / `_insights.md` / `_raw/`）、以及 2026.11 起「这五个文件由 `obsidian-wiki memory` 加锁原子写入」的规则。

[[entities/obsidian-wiki-framework]] 描述的是**执行者**：40 个 markdown skill + Python CLI 包 + 多 agent bootstrap。[[concepts/wiki-framework-self-reference]] 则指出一个特殊拓扑——vault 已经在通过 `CLAUDE.md`、各 `SKILL.md`、`_meta/taxonomy.md` 镜像框架内容，所以 ingest 框架本源时只应保留索引页，不应重复蒸馏。

三者合起来揭示的，是一类普通文档没有的问题：**这个 vault 的「说明书」和「运行时」是同一份 markdown 的两个副本** ^[inferred]。

## Where They Co-occur

- **结构页与框架页**互为正文引用（彼此在 `relationships` 中标注 `related_to`），是同一系统的两种描述。
- **memory surface 的运维陷阱**全部发生在契约点上：`index.md` 的漂移判定、`hot.md` 的 Active Threads、`_meta/todos.md` 的排序（[[skills/obsidian-wiki-memory-surface-gotchas]]）。
- **`.okignore`** 是契约的扩张：为了把 `buckets/`、`Chronicle/`、`Clippings/` 等约 900 个个人页挡在框架扫描之外而引入，其中若干条还是给 `trust.py` / `log.md` 打的 workaround。
- **框架升级**：`memory sync` 的加锁原子写既是修复（杜绝并发覆盖），也是覆盖（迁移前 `hot.md` 里手写的 Active Threads 被静默清空）。

## Cross-cutting Insight

**自举系统的漂移不是「文档过期」，而是「两份真相源同时自称权威」。**

普通项目里，文档落后于代码只是不便；在这里，文档落后于运行时会直接改变 vault 的结构行为：

- `doctor` 报 `index drift`，但 `memory sync` 跑完是零 diff——因为判定用了两套互不兼容的标识（链接文本 vs 规范路径），对任何嵌套页都恒真。权威信号其实是 `changed`，不是 `added` / `removed` ^[extracted]。
- `memory hot` 的 Active Threads 永远取 ID 最小的 7 条 open todo，新线程被饿死——「当前在做什么」这一栏不代表当前，只代表最早 ^[extracted]。
- recap 超过 350 词会截塌 markdown 结构，且优先杀掉「最近活动」段 ^[extracted]。
- `.okignore` 里的若干条是框架自身的排除规则缺口（`TRUST_RESERVED_STEMS` 没排 `AGENTS.md` 等五个），只能由用户在 vault 侧补上 ^[extracted]。

这些都不是内容错误，而是**契约层与实现层的边界分歧**。它们的共同外形是：一个反复出现但无法收敛的警告（drift）、一个看起来合理但语义已变的栏目（Active Threads）、一个用户不得不维护的例外清单（`.okignore`）。

因此这类 vault 的维护重点不是「把页面写对」，而是**在边界处做一致性检查**：

| 检查点 | 问法 |
|---|---|
| `index.md` | 它是否真的是生成器会写出的那一份？（看 `changed`，不看 drift） |
| `hot.md` | 这一栏代表的是「最近」还是「最早」？ |
| `.okignore` | 新增个人目录后，是否同步排除？ |
| 框架页 | 文档描述的行为，能否用 `--help` / `doctor` / 实跑一次验证？ |

**一条可迁移的规则**：当文档描述的是运行时本身，验证要读运行时的输出，不要读文档——这与 [[concepts/config-load-order-and-override]] 里「不要读主题文件推断 PROMPT，要 `printf '%s' "$PROMPT"`」是同一条法则的不同战场。

## Tensions and Trade-offs

- **自描述 vs 双真相源**：把结构写进 markdown 让 agent 能自举（新会话读 `CLAUDE.md` 就知道怎么工作），代价是每次框架升级都可能产生一处静默漂移。
- **工具拥有记忆面 vs 用户可写**：`memory sync` 加锁原子写换来了并发安全，也意味着手写会丢。唯一的逃生口是 `hot.md` 的 `## Key Takeaways`——一个被显式划出的「用户区」。Active Threads 没有这个区。
- **完整 vs 可维护**：`.okignore` 越精确，越依赖人工同步；越宽松，噪声越多。当前选择是「精确 + 人工」。
- **修复 vs 可回滚**：`.okignore` 里的 workaround 能立刻消除报错，但它们是针对具体版本的补丁；框架升级后可能失效，也可能变成新的误报源。

## Strongest Objection

**这些「漂移」都可以归为框架 bug，修掉之后自举就没有特殊风险了。** 把若干实现缺陷上升为「自举系统的结构性风险」，有过度理论化的嫌疑——毕竟普通项目同样会遇到「文档说 X、工具做 Y」。若按这个读法，本页只是一份运维清单，而不是一条跨页结论 ^[inferred]。

> test: 统计 2026-09 以来 `_meta/todos.md` 与 `HANDOFF.md` 里的维护待办，按「框架自述与实际行为不一致」vs「普通内容问题」分类。若前者占比 <20%，本页应降级为「memory surface 的已知坑」；若 ≥40%，则「契约漂移是自举系统的常态」成立。

## Open Questions

- 能否在每次框架升级后自动跑一次「契约探测」：把结构页里声明的行为逐条转成可执行断言（`memory status`、`doctor`、目录存在性）？
- Active Threads 的「取最早 7 条」是设计选择还是实现缺陷？若是设计，是否该在 `hot.md` 的生成模板里注明？
- 能否给 `.okignore` 的每条 workaround 标注「针对哪个版本 / 何时可移除」？

## Related

- [[concepts/obsidian-wiki-vault-structure]] — 契约本体
- [[entities/obsidian-wiki-framework]] — 执行者
- [[concepts/wiki-framework-self-reference]] — 自我引用的 ingest 拓扑
- [[skills/obsidian-wiki-memory-surface-gotchas]] — 契约点上的已知坑
- [[concepts/config-load-order-and-override]] — 同一条「读运行时而非文档」的法则
