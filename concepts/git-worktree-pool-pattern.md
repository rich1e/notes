---
title: git worktree 池模式 — 可重用、预热的并行工作树
category: concepts
tags:
  - git
  - worktree
  - ai-agents
  - pool-manager
  - treehouse
sources:
  - https://github.com/kunchenguid/treehouse
  - _raw/_archived/github-kunchenguid-treehouse.txt (gitingest export, kunchenguid/treehouse, 2026-08-03)
created: 2026-08-03T11:20:00Z
updated: 2026-12-23T02:52:24Z
summary: 把 git worktree 池化为可重用资源:acquire 拿到一个已就绪、保留依赖/缓存、互相不冲突的工作树,用完 return,reset 到 default branch HEAD 供下次 acquire;布局 <poolRoot>/<repo>-<hash6>/<slot>/<repo>,reset 只 clean 未 ignore 的文件。
tier: supporting
lifecycle: reviewed
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.85"
lifecycle_changed: 2026-08-03
base_confidence: 0.85
provenance:
  extracted: 0.92
  inferred: 0.08
  ambiguous: 0
relationships:
  - target: "[[entities/treehouse]]"
    type: derived_from
  - target: "[[concepts/ai-agent-sandbox]]"
    type: related_to
  - target: "[[concepts/agent-operating-system]]"
    type: related_to
  - target: "[[concepts/worktree-durable-lease]]"
    type: extends
  - target: "[[concepts/safe-destroy-by-default]]"
    type: related_to
  - target: "[[synthesis/Research: treehouse]]"
    type: related_to

---

# git worktree 池模式

> 为并行任务(包括 AI agent)提供 **"acquire → 用 → return"** 的可重用 git 工作树。

## 一句话定义

把 `git worktree add` 的产物当 **池元素** 管理:`acquire` 拿一个闲置的 worktree,使用完毕 `return` 让它 reset 后回到池中,下一个 acquire 立即复用——保留依赖目录、构建缓存、可信 `.gitignore`。

## 与"每个任务一个 worktree"的区别

| 维度 | 朴素 worktree | worktree 池 |
|---|---|---|
| 创建成本 | 每次 `git worktree add` + 重装依赖/缓存 | 一次性预热,后续 acquire ~即时 |
| 并发隔离 | ✅ | ✅(detached HEAD + lock + 状态文件) |
| 依赖/缓存 | 每次重建 | 跨任务保留 |
| 退出 / 归还 | 手工 `git worktree remove` | 自动 reset + return |
| Lease(进程外) | 只能靠分支名占位 | `get --lease` + lock + status 显示 |
| 崩溃恢复 | 看 git 自身状态 | 原子 state + 自愈(扫描 on-disk 子目录重建) |

参考实现:[[entities/treehouse]]。

## 关键设计选择

### 1. Detached HEAD

- 不用分支名,避免多个并行任务创建同名分支互相冲突。
- 新建用 `git worktree add --detach <path> <ref>`;复用与 reset 都指向 `git.branchRef(repoRoot, branch)` 选出的 ref。
- `branchRef` 的判定:local 与 `refs/remotes/origin/<branch>` 都在时,`local` 是 remote 的祖先 → 用 **remote**(含相等);`remote` 是 local 的祖先 → 用 **local**(local 严格领先);**分叉(互不为祖先)→ 用 remote**;只有一边存在就用那一边。
- readme 中明确:worktree 不是分支而是工作目录 + 独立 HEAD。

### 2. 无守护进程

- 所有生命周期动作都是内联 CLI(`get`/`return`/`status`/`prune`/`destroy`),不依赖后台进程。
- 池状态写在 `<poolDir>/treehouse-state.json`,由每个命令持 `treehouse-state.lock`(POSIX `flock` / Windows `LockFileEx`)原子写。
- 杀掉 shell 不影响池状态 —— reaper 模式天然适合无人值守/CI/agent。
- 注意"只读"命令并不只读:`status` / `destroy` / `prune` 都会 `healState` 后 `WriteState`。

### 3. Slot 命名

布局:`<poolRoot>/<repoName>-<shortHash>/<slot>/<repoName>`(README 示例:`~/.treehouse/myproject-a1b2c3/1/myproject`)。

- `poolRoot`:未配 `root` 时是 `$HOME/.treehouse`;配了 `root` 时是 `<root>/.treehouse` —— **`ResolvePoolRoot` 总会再追加一层 `.treehouse`**,相对 `root` 从仓库根解析(全局 prune 没有仓库上下文,相对 `root` 会直接报错)。
- `poolName` = `filepath.Base(repoRoot)` + `-` + `git.ShortHash(hashInput)`,而 `ShortHash` = `sha256(s)` 的**前 3 字节**(6 位 hex)。
- `hashInput` = `git remote get-url origin`;**取不到 remote 才回退仓库绝对路径**(v1.2.1 起本地仓库也优先用 remote URL,让同一仓库的不同 clone 落进同一个池名)。
- `slot` = `nextName(state)`:现有 entry 名里最大数字 + 1,**不回收旧编号**;worktree 目录名固定是仓库目录名。
- 池满(`len(state.Worktrees) >= max_trees`,默认 16)时 acquire 报错:`all %d worktrees are in use or dirty (max_trees = %d). Run 'treehouse status' to see details, or increase max_trees in treehouse.toml`。

### 3.1 Acquire 的挑选顺序与 Reset

`acquire` 在 `WithStateLock` 内:读 state → `healState` → 顺序遍历 entry,跳过条件依次是 `Destroying || Leased || ownerAlive(wt)` → `process.IsWorktreeInUse(wt.Path)` → `git.IsDirty(wt.Path)`;命中后 `git.ResetWorktree`,**reset 失败则继续看下一个**;都没有可用条目才新建。

- 有 `origin` 时 acquire 先 `git fetch origin`;**`return` 的 reset 不 fetch**(它只用 `git.GetDefaultBranch` + `branchRef` 的本地 ref)。
- `ResetWorktree` = `git checkout --detach --force <ref>` → `git reset --hard <ref>` → `git clean -fd`。`clean` 不带 `-x`,**gitignored 的 `node_modules` / `.venv` / 构建缓存原样保留** —— 池化能省 setup 时间就靠这一条。
- dirty 判定 = `git status --porcelain --untracked-files=all` 非空,**忽略仓库的 `status.showUntrackedFiles` 配置**。
- `get` 顺手调 `config.EnsureGitignore(poolRoot)`:如果 pool root 落在某个 git 仓库里,就把 `/<相对路径>` 追加进那个仓库的 `.gitignore`(幂等;不在仓库内则 no-op;失败只 warning)。

### 4. 进程 / 持有者 / Lease 三种"占用"分开

这是重要的设计抉择 —— **不能从一个推出另一个**:

| 状态字段 | 含义 | 来去 |
|---|---|---|
| `OwnerPID` + `OwnerStartedAt` | `get`(subshell 模式)期间,subshell 进程的 PID + 启动时间戳 | subshell 退出 = 自然归还 |
| Destroy 临时 reservation | `destroy` / `prune` 自身生命周期内避免 race | 动作结束即清 |
| `Leased` + `LeaseID` + `LeaseHolder` + `LeasedAt` | **durable lease**——进程无关的持久预留 | 显式 `treehouse return` 才清 |

进程死了不会自动取消 lease(vs. owner 字段)。Lease 独立存活,直到 `return` 释放。

### 5. State 文件原子写

`temp + fsync + 平台替换原语 + 父目录 fsync`(`internal/pool/state.go::atomicWriteFile`):

1. `replacementFileMode` 决定权限位:目标已存在就**沿用目标文件的权限**,不存在才用 `0644`。
2. 在**同一目录**创建 `<base>.tmp-<8 字节随机 hex>`(`O_RDWR|O_CREATE|O_EXCL`,撞名最多重试 100 次)。
3. `Write(data)`;目标已存在时 `Chmod(fileMode)`。
4. `Sync()`(fsync)+ `Close()`。
5. `commitStateFile` 平台替换:POSIX `os.Rename` + `syncDirectory(dir)`;Windows **目标已存在走 `ReplaceFileW`(带 `REPLACEFILE_WRITE_THROUGH`)**,目标不存在走 `MoveFileEx(MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)`。
6. 任一步失败,`defer` 删掉临时文件。

崩溃中段留下完整旧文件或新文件,绝无中间状态。

### 6. State 自愈(recoverCorruptState)

解析失败(空/截断)不硬失败 —— 扫描 `poolDir/<slot>/<worktree>/`,对每个含 `.git` 的目录重建条目(`Name` = slot 名,`CreatedAt`/`LeasedAt` = 当前时间,`LeaseID` 留空),**全部标记 leased**(`LeaseHolder = "recovered: state file was corrupt or truncated; verify before reuse"`):

- 原因:磁盘上单凭目录看不出是 idle spare、in-use,还是真正的 lease —— 不能冒险随便发出去。
- `Acquire` 与 `prune` 跳过这些条目,`status` 显示让用户看见,`destroy` 必须显式 `--include-leased` 单路径才能删。
- 用户用 `treehouse status` 排查,`treehouse return <path>` 或 `destroy <path> --include-leased --yes` 显式清场。
- 恢复扫描本身失败(读不了 pool 目录 / slot 目录 / `.git`)→ **fail closed**,`ReadState` 返回错误而不是给一份不完整的 state。
- 另一条更轻的自愈是 `healState`:丢弃磁盘上已消失的 entry,并清掉已死 owner 的 `OwnerPID`/`OwnerStartedAt`/`Destroying`,但**永不碰 lease 字段**。

## 失败的常见反模式

- ❌ 用分支名做隔离 —— N 个并行任务可能撞名。
- ❌ 用 PID 文件做长期 reservation —— 进程死/被 kill/重启都会让逻辑乱了。
- ❌ 让 daemon 持有锁 —— 守护进程崩了等于全局不可用。
- ❌ `prune` / `destroy` 默认"全部删除" —— 哪怕 dry-run 的输出用户也没看,误删一次便万劫不复。
- ❌ 只用 `git status` 判断 dirty —— 仓库把 untracked 藏起来时会把有未跟踪文件的工作树当成干净。
- ❌ reset 时用 `git clean -fdx` —— 会连 gitignored 的依赖/缓存一起删掉,池化复用立刻失去意义。

## 适用场景

- **AI 编码 agent**(Claude Code / Codex / opencode / Cursor CLI)并行跑多个会话时,每个会话需要独立隔离工作树。
- **CI 多任务并行** —— 同一仓库的多个 PR 构建。
- **本地多分支实验** —— 切换分支不丢依赖/缓存。
- **任何 "N 个并发任务共用一份依赖但互不串扰" 的场景**。

详见 [[concepts/ai-agent-sandbox]] 与 [[concepts/agent-operating-system]]。


## Related
- [[synthesis/Research: treehouse|Research: treehouse]] — 池模式的演进史与每条线背后的痛点

- [[synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default|worktree 池模式 × 破坏性操作的默认安全设计]] — synthesis(池有两个破坏性操作,契约只覆盖了 destroy/prune;缺口落在用户最不知道自己在删什么的 return 上)
