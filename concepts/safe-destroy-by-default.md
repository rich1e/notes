---
title: 破坏性操作的默认安全设计
category: concepts
tags:
  - cli-design
  - safety
  - destructive-ops
  - treehouse
sources:
  - https://github.com/kunchenguid/treehouse
  - _raw/_archived/github-kunchenguid-treehouse.txt (gitingest export, kunchenguid/treehouse, 2026-08-03)
created: 2026-08-03T11:35:00Z
updated: 2026-12-23T02:52:24Z
summary: 破坏性 CLI 默认 dry-run + 风险类别独立 opt-in(组合风险要凑齐全部 flag);拒绝 blanket --force、跨池 wildcard、global delete-everything;删除前在锁内重新分类再验一次,treehouse v2.0.0 移除 --force 是教科书式安全 API 演进。
tier: supporting
lifecycle: reviewed
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.85"
lifecycle_changed: 2026-08-03
base_confidence: 0.85
provenance:
  extracted: 0.93
  inferred: 0.07
  ambiguous: 0
relationships:
  - target: "[[entities/treehouse]]"
    type: derived_from
  - target: "[[concepts/git-worktree-pool-pattern]]"
    type: extends
  - target: "[[concepts/worktree-durable-lease]]"
    type: related_to
---

# 破坏性操作的默认安全设计

> treehouse v2.0.0(2026-06-24,commit `0190382`)拆掉"一刀切 `--force`",改为三类风险各自独立 opt-in,加 `--yes` 才真执行。

## 默认原则

```text
默认行为   : dry-run,只读,展示预览
接受默认  : 不需要任何 flag
真删      : 显式 --yes + 至少一个 --include-*
```

每个破坏性命令的预览都打印"风险揭示标签"——`[disposable]`、`[leased]`、`[in-use:<pid>]`、`[unmerged]`、`[dirty]`、`[unverified]`,必要时 `,` 分隔。**不要**让"全部已删"成为唯一退出文案——明确告知哪些实际删除、哪些被跳过。

## 命令的形状

### `prune`

- 默认 dry-run,只打 idle + clean + HEAD 已合入 default branch 的。
- `--all` / `--global`:跨用户级 root 下所有托管 pool 扫描,但**仍读用户级 config**,不读 repo 级(因为可以脱离 repo 跑)。
- `--prune-orphans`:把 backing repo 缺失的孤儿列入候选项(每个候选项标 `content could not be verified`)。
- `--yes`:真删。
- `--verbose` / `-v`:输出被跳过条目的原始 git 诊断(默认只给分类标签)。
- 校验基准由 `resolvePruneDefaultRef` 决定:先 `git fetch origin`,再用 `git.DefaultBranchMergeRef` —— 有 origin 时用 `git ls-remote --symref origin HEAD` 拿远端分支与 SHA,**本地 tracking ref 的 SHA 与远端不一致就 fail closed**(`%s is stale: expected %s, got %s`);无 origin 才用本地 `refs/heads/<branch>`。
- 当 origin 不可达时,prune **不会**把远程孤儿当可删候选(`origin unreachable (cannot verify)`),**即使带了 `--prune-orphans` 也照样跳过**;只有 backing repo 真的缺失的孤儿才由 `--prune-orphans` 收进候选。
- 稳定 skip 分类(按此优先序分组,其余按字母序):`uncommitted changes` / `unmerged` / `orphaned (backing repository missing)` / `origin unreachable (cannot verify)`;其他还有 `in use`、`cannot check processes`、`cannot verify worktree`、`cannot measure size`、`cleanup failed`、`remove failed`。
- 删除前再验一次:`finalPruneSafetyCheck` 重查 in-use + 重跑 idle 分析;孤儿走 `finalOrphanPruneSafetyCheck`,若 backing repo **又回来了**则以 `backing repository is available again` 跳过。
- `PruneAll` 在非 dry-run 时**先给所有 pool 做完 plan,再开始删**。
- prune 的 CLI 恒定 exit 0(skip 不算失败),信息靠分组输出与 `--verbose`。

### `destroy`(v2.0.0 重写)

- 默认 dry-run。
- `--yes`:真删。
- `--all`:**只能**配合显式 pool 路径(`destroy <pool> --all`),无池路径 = 错误(`--all requires a pool path; name the pool to clear, e.g. 'treehouse destroy . --all'`);**绝无**跨池全局 destroy。
- pool 路径可以是三种之一(`resolveDestroyPoolFromTarget`):pool 目录本身、pool 里的某个 worktree(上溯两层)、或仓库(`.` 也行,走 `config.ResolvePoolDir`);判定靠 `pool.IsPoolDir`(该目录里有 `treehouse-state.json`)。
- 风险分三类,各自独立 opt-in:

| Flag | 含义 |
|---|---|
| `--include-unlanded` | 脏 / 未合 / 不可验证的 worktree(**不可逆数据丢失**)|
| `--include-in-use` | 有运行进程 / owner reservation 的(进程先优雅终止)|
| `--include-leased` | **仅当指定精确 worktree 路径时**才生效;**不允许**与 `--all` 组合 |

`--include-leased` + `--all` → 命令直接拒绝(`--include-leased cannot be combined with --all; name the exact worktree path instead (leased worktrees are never removed in bulk)`),**永远不**让批量删租约成为可能。

组合风险要**凑齐全部** flag:`classifyForDestroy` 给每个目标打一组 class(`Classes`),`missingFlags` 逐项检查,缺哪个就跳过并在提示里列出全部(`re-run with --include-leased --include-unlanded to include`)。例如 `[leased,dirty]` 需要 `--include-leased` **和** `--include-unlanded`。

其他实现细节:

- `defaultRef` 解析失败(拿不到 merge 基准)时,目标被归为 `unverified` 而不是 `disposable` —— 无法证明"已合入"就按未落地处理。
- `--include-in-use` 的终止流程:先 `terminateWorktreeProcesses(path, 2s)`(SIGTERM 后等 2 秒再升级),**再重新扫一遍幸存进程**,还有幸存者就跳过并记 `worktree processes still running after termination`;扫描失败也跳过。
- 真正删除走 `removeManagedWorktree`:先 `git worktree remove --force`(CLI 层的 `--force` 被删了,但内部删除仍用 git 的 `--force`,因为风险已经在 opt-in 层显式授权过),再 `os.RemoveAll(容器目录)`;容器目录由 `removableWorktreeContainer` 算出(取 worktree 的父目录),遇到 `.` 或文件系统根会 `refusing unsafe cleanup path` 拒绝。孤儿跳过 git 注销,只删容器目录。
- 并发保护:目标已被另一个 destroy 预留(`Destroying` + owner 存活)时,跳过并记 `reserved by another destroy`。

### 为什么干掉 `--force`

旧 `--force` 一举覆盖所有保护(in-use、unmerged、dirty、leased)—— 这是危险的:

- 用户在 cron / 自动化里写成 `treehouse destroy --force` 等同于定时炸弹。
- 安全是默认权重,不应让"再加一个 flag"成为去激活所有防御的快捷方式。
- 替代:每个具体风险,显式 opt-in + `--yes`。**取错代价是显式 opt-in 的代价**,而不是模糊 `--force` 的代价。

迁移表(README 显式给出):

| 旧 | 新 |
|---|---|
| `destroy <path> --force` | `destroy <path> --yes`(脏/未合/不可验证 再加 `--include-unlanded`,有进程再加 `--include-in-use`,租约时再加 `--include-leased`)|
| `destroy --all --force` | `destroy <pool> --all --yes`(脏/未合/不可验证 加 `--include-unlanded`;有进程加 `--include-in-use`;**租约永不被 `--all` 删除**)|

## 退出码语义

- 单工作树 dry-run → 恒 0。
- 单工作树真删但被 skip → 非零退出(`destroySingleExit`),错误文案直接告诉你缺什么:`did not destroy 3 (dirty); re-run with --include-unlanded`;没有任何 flag 能授权的 skip(如 hook 期间被重新 acquire)则给 `did not destroy 3: re-acquired during pre-destroy hook`。
- 批量 `--all` skip → 零退出 → 正常;细节靠 summary 与 `re-run with … to include` 提示。
- 对照:`treehouse return` 的 dirty 提示被拒时打印 `🌳 Aborted.` 后**仍退出 0** —— "诚实退出码"在 destroy 上做到了,在 return 上没有。

## 跨命令一致的两阶段 reservation(`destroy` / `prune`)

```text
1. 锁内:healState + 重新 classify + 重新 allows 检查 + 把目标 entry 标 Destroying=true
   并 reserveOwner(记下原 OwnerPID/OwnerStartedAt)→ WriteState → 放锁
2. 锁外:跑 pre_destroy hook(每条命令在 worktree 目录里顺序执行)
3. 锁内:重读 state → sameDestroyReservation 仍成立?
   → restoreOriginalOwnerReservation + 重新 classify + 重新 allows 检查
   → in-use 则终止进程并复查幸存者 → removeManagedWorktree → 从 state 里摘掉 → WriteState
```

第 3 步保护一种 race:hook 跑得很慢,期间该 worktree 被另一个 `get` 重新 acquire —— destroy 会发现 reservation 已被覆盖,**不再删**。`sameDestroyReservation` 的判据是 `Path 相同 && Destroying && OwnerPID 相同 && OwnerStartedAt 相同`(PID + 启动时间配对,防 PID 复用)。这是用状态字段做时间戳级别互斥的精髓。

注意第 3 步不只是"检查 reservation":它**重新分类、重新检查 flag**,所以 hook 期间状态变脏/被占用也会变成 skip,而不是照删。删除失败同样恢复原 owner reservation 并记为 skip。

## 设计哲学(摘自 VISION.md)

> Treehouse should delete or reset user work only when the scope is clear and the required facts can be verified against current Git, process, and lifecycle state.
> Under uncertainty, leave the worktree in place with an actionable explanation, and verify the safety facts again at deletion time.
> Destructive commands should preview their effect by default, require explicit intent to act, and gate independent risks separately.
> Blanket force options, ambiguous targets, and global delete-everything paths should be resisted.

逐句要点:

- 删除前要 **现在** 验证 Git / 进程 / state,**不**信任陈旧信息。
- 不确定 → 留下 + 解释,而不是冒险。
- 默认 preview;独立 opt-in;拒绝 blanket force + wildcard target + global nuke。

## 这套模式可以用到任何破坏性 CLI 上

推广原则(可作为通用 checklist):

```markdown
[ ] 默认是 dry-run,执行需 --yes
[ ] 风险分桶而不是"全/无":每桶一个 --include-*
[ ] 组合风险要凑齐全部对应 flag,提示里列出还缺哪些
[ ] 拒绝 blanket --force;迁移文档写明每个旧 flag → 新 flag 对应
[ ] target 必须显式:不允许 "对一切生效" 的隐含作用域
[ ] 退出码表达"实际做了什么":命中跳过 ≠ 命中删除
[ ] 删除前再二次验证 fact(state/磁盘/进程),且在锁内重新分类
[ ] pre-delete hook(如有)在两阶段 reservation 内跑
[ ] 一致原则:同一类 operation 的所有命令(`prune` / `destroy`)对同一桶风险用同一个 --include-* 名字
```

## 相关
- [[synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default|worktree 池模式 × 破坏性操作的默认安全设计]] — synthesis(护栏按「意图可见度」分配,恰好漏掉了心智模型与破坏性不一致的 return)

- [[entities/treehouse]]
- 池机制:[[concepts/git-worktree-pool-pattern]]
- Lease 字段(含 `--include-leased` 边界):[[concepts/worktree-durable-lease]]
- State 安全:[[concepts/atomic-state-recovery]]
