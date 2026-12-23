---
title: treehouse — AI agent 并行 worktree 池 CLI
category: entities
tags:
  - cli
  - git
  - worktree
  - ai-agents
  - treehouse
sources:
  - https://github.com/kunchenguid/treehouse
  - _raw/_archived/github-kunchenguid-treehouse.txt (gitingest export, kunchenguid/treehouse, commit 939cb59b, 2026-08-03)
created: 2026-08-03T11:15:00Z
updated: 2026-12-23T02:52:24Z
summary: Go 编写的 git worktree 池管理 CLI,为并行 AI 编码 agent 提供可重用、预热的隔离工作树,无守护进程,支持 durable lease、原子 state 自愈、safe-by-default destroy;v2.1.1,默认池 16,机器可读接口是 get --lease --json / status --json / enter --print-path / return --if-lease-id。
tier: supporting
lifecycle: reviewed
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.85"
lifecycle_changed: 2026-08-03
base_confidence: 0.85
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0
relationships:
  - target: "[[concepts/git-worktree-pool-pattern]]"
    type: related_to
  - target: "[[concepts/worktree-durable-lease]]"
    type: related_to
  - target: "[[concepts/safe-destroy-by-default]]"
    type: related_to
  - target: "[[concepts/atomic-state-recovery]]"
    type: related_to
  - target: "[[concepts/ai-agent-sandbox]]"
    type: related_to
  - target: "[[concepts/agent-operating-system]]"
    type: related_to
  - target: "[[synthesis/Research: treehouse]]"
    type: related_to

---

# treehouse — AI agent 并行 worktree 池 CLI

**treehouse** 是 [kunchenguid](https://github.com/kunchenguid) 开发的 Go CLI,用于管理 **git worktree 池**:让多个并行任务(包括 AI agent)各自获得一个已就绪、可重用、独立的 worktree,而不必为每个新任务重新 `git clone` 或等待依赖/构建缓存重建。

## 它解决的问题

> Are you starting a new worktree for every agent session, losing all your installed dependencies and build cache each time, and wondering why your agents are slow?

- 每个 agent session 全新 worktree → 每次重装 `node_modules` / 重建 SwiftPM 缓存。
- 多个 agent 共享一个 worktree → 文件编辑互相冲撞,无法并发。
- 手工管理 worktree 路径 → 心智负担 + 协作冲突。

treehouse 把 worktree 池化:**acquire → 用 → return**,worktree 自动 reset 到 default branch HEAD、保留依赖与构建缓存、下一个 agent 拿到即可立刻动手。

## 基本事实

| 项 | 值 |
|---|---|
| 版本 | v2.1.1(2026-07-31;CHANGELOG 2.1.1 对应 commit `da7eda2`,`.release-please-manifest.json` 记 `2.1.1`) |
| 语言 | Go 1.25.5(cobra 1.10.2 + BurntSushi/toml + gopsutil v4 + `golang.org/x/sys`) |
| 平台 | macOS / Linux / Windows(CI 矩阵跑 ubuntu / macOS / windows) |
| 许可证 | MIT(Copyright (c) 2026 kunchenguid) |
| 安装 | `curl -fsSL https://kunchenguid.github.io/treehouse/install.sh \| sh`、PowerShell `irm …/install.ps1 \| iex`、`nix run github:kunchenguid/treehouse`、`go install github.com/kunchenguid/treehouse@latest`、`git clone` + `make install` |
| 默认池大小 | `max_trees = 16`(`config.DefaultConfig()`) |
| 池目录 | `<poolRoot>/<repoName>-<shortHash>/<slot>/<repoName>`;`poolRoot` 默认 `$HOME/.treehouse`,配了 `root` 就是 `<root>/.treehouse`(总会再追加一层 `.treehouse`) |
| pool 名 | `repoName` + `-` + `sha256(hashInput)` 前 3 字节的 6 位 hex;`hashInput` = `git remote get-url origin`,取不到才回退仓库绝对路径 |
| slot 名 | 现有最大数字 + 1(`nextName`),不回收旧编号;worktree 目录名 = 仓库目录名 |
| 状态文件 | `<poolDir>/treehouse-state.json`,`WriteState` → `atomicWriteFile` 原子写入 |
| 锁定文件 | `<poolDir>/treehouse-state.lock`;POSIX `syscall.Flock(LOCK_EX/LOCK_UN)`,Windows `LockFileEx(LOCKFILE_EXCLUSIVE_LOCK)` |
| 核心命令 | `get`(含 `--lease`) / `enter` / `return` / `status` / `prune` / `destroy` / `init` / `update` |
| guest 命令 | `enter <name>`:按 `status` 里的编号进已有 worktree(即使 in-use),**不 acquire / 不 reset / 不 return**,退出打印 `🌳 Left worktree. Pool state unchanged.`;`--print-path` 只输出绝对路径 |
| 机器可读输出 | `get --lease --json`(`path`/`lease_id`/`lease_holder`/`leased_at`)、`status --json`(数组,含 `processes[{pid,name}]`)、`enter --print-path`、`get --lease` 裸路径;人类文案一律走 stderr |
| Git 实现 | shell out 到 `git`(`internal/git/git.go`;AGENTS.md:go-git 对 worktree 支持不完整) |

## 一次典型的"acquire → 用 → return"

```sh
$ cd myproject
$ treehouse                 # 等价于 treehouse get
🌳 Entered worktree at ~/.treehouse/myproject-a1b2c3/1/myproject. Type 'exit' to return.

# 在这个 worktree 里跑 agent / 跑测试 / 改代码 —— 全是隔离的
$ claude 'implement feature X'   # 或 opencode、shell 脚本…都行
$ exit                           # 退出 subshell
🌳 Terminated lingering processes: opencode (pid 12345)
🌳 Worktree returned to pool.
```

## 核心机制

- **Detached HEAD 工作树** —— `git worktree add --detach`,避免分支名与多个并行任务互相冲突。reset 目标由 `git.branchRef` 决定:local 与 `origin/<branch>` 都在时,local 是 remote 的祖先就用 remote,remote 是 local 的祖先就用 local,**分叉时用 remote**;只有一边存在就用那一边。
- **无守护进程** —— 所有操作都是内联 CLI 命令,池状态保存在磁盘上、由每个命令持锁写入。
- **In-use 检测** —— `process.FindProcessesInWorktree` 用 gopsutil 遍历**全部**进程,取每个进程的 cwd,双侧 `filepath.EvalSymlinks` 解析后判断是否落在 worktree 内(macOS 上 gopsutil 返回 `/private/var/...` 这类已规范化路径,所以必须解析);读不到 cwd 的进程直接跳过。另外配合短期 persisted owner reservation:`OwnerPID` + `OwnerStartedAt` 成对校验(`ownerAlive` 比对进程启动时间,防 PID 复用),只覆盖 `get`/`destroy`/`prune` 自身生命周期。
- **Dirty 判定** —— `git status --porcelain --untracked-files=all` 非空即 dirty,**忽略 `status.showUntrackedFiles` 配置**(仓库把 untracked 藏起来也照样算脏)。
- **Reset 三步** —— `git checkout --detach --force <ref>` → `git reset --hard <ref>` → `git clean -fd`。`clean` 不带 `-x`,所以 **gitignored 的依赖目录与构建缓存原样保留**,这正是"池化复用"能省 setup 时间的机制。
- **Durable lease(`get --lease`)** —— 不开 subshell,直接持久化地"租"一个 worktree,**无需任何进程在里头**;后续 `get` 不会发它,`prune` 也不会删它,直到 `treehouse return <path>` 显式释放。lease 模式会显式把 `OwnerPID`/`OwnerStartedAt` 清零(lease 不带 owner reservation)。
- **状态原子写** —— `temp file → fsync → 平台替换原语 → 父目录 fsync`,崩溃中段绝不会留下截断/空文件(详见 [[concepts/atomic-state-recovery]])。
- **State 自愈** —— 文件存在但解析失败时,扫描 `poolDir/<slot>/<worktree>/.git` 重建条目,全部标记 `leased`(`LeaseHolder = "recovered: state file was corrupt or truncated; verify before reuse"`),`Acquire`/`prune` 跳过这些条目,`destroy` 必须显式 `--include-leased` 单路径才能删除 —— 防止在不知道真实用途时误删。扫描本身失败则 fail closed(返回错误,不给不完整 state)。
- **healState(每次读 state 后)** —— 丢弃磁盘上已消失的 entry;对 `OwnerPID != 0` 且 owner 已死的条目清掉 `OwnerPID`/`OwnerStartedAt`/`Destroying`;**从不碰 lease 字段**。`status`/`destroy`/`prune` 都会 heal 后 `WriteState`,所以这些只读命令其实会写 state。
- **池满** —— 没有可用 worktree 且 `len(state.Worktrees) >= max_trees` 时报错:`all %d worktrees are in use or dirty (max_trees = %d). Run 'treehouse status' to see details, or increase max_trees in treehouse.toml`。
- **`.gitignore` 维护** —— `get` 会调 `config.EnsureGitignore(filepath.Dir(poolDir))`,把 pool root 以 `/<相对路径>` 追加进它所在 git 仓库的 `.gitignore`(不在任何 repo 内就 no-op,已存在则跳过;失败只 warning 不中断)。
- **安全清理** —— `prune` 默认 dry-run,只删 idle + clean + HEAD 已合入 default branch 的;`prune --prune-orphans --yes` 才能处理 backing repo 缺失的孤儿;`prune --all`/`--global` 跨池扫描但仍读用户级 config。skip 按稳定分类分组输出(`uncommitted changes` / `unmerged` / `orphaned (backing repository missing)` / `origin unreachable (cannot verify)` 优先,其余按字母序),原始 git 诊断留给 `--verbose`。
- **Safe-by-default destroy(v2.0.0 重大变更)** —— 完全删除了 `--force`(曾同时覆盖全部安全检查);改为三类独立 opt-in:`--include-unlanded`(脏/未合/不可验证)、`--include-in-use`(运行进程/owner reservation,先优雅终止)、`--include-leased`(单路径,绝不允许 `--all`)。`destroy <pool> --all` 没有跨池/全局作用域,`--all` 不带 pool 路径即报错(见 [[concepts/safe-destroy-by-default]])。
- **Safe-by-default destroy(v2.0.0 重大变更)** —— 完全删除了 `--force`(曾同时覆盖全部安全检查);改为三类独立 opt-in:`--include-unlanded`(脏/未合/不可验证)、`--include-in-use`(运行进程/owner reservation,先优雅终止)、`--include-leased`(单路径,绝不允许 `--all`)。`destroy <pool> --all` 没有跨池/全局作用域,`--all` 不带 pool 路径即报错(见 [[concepts/safe-destroy-by-default]])。

## Config 与 Hook

- **Repo 级** `treehouse.toml`(在仓库根):只放 repo-safe 设置(`max_trees`、可选 `root`)。`treehouse init` 生成默认文件。
- **用户级** `~/.config/treehouse/config.toml`:还允许 `[hooks]` —— `post_create`(worktree provision 或 reset 之后、交给用户之前跑,如 `./scripts/setup-venv.sh`)、`pre_destroy`(删除前跑,如清理缓存)。Repo 级 config **不读** hooks,以防仓库控制代码自动执行(VISION.md: "Repository configuration must not cause repository-controlled code to execute automatically")。
- **合并规则**(`config.Load`):repo config 存在时,`max_trees`/`root` 取 repo 的,hooks 强制清空后再用 user 的 hooks 覆盖;repo config 不存在时整套用 user 的。`config.LoadGlobal()` 只读 user 级(`destroy` 的 `pre_destroy` 永远走它,因为 destroy 可以按路径指向别的仓库的 pool;`prune --all` 也走它)。
- **执行语义**(`internal/hooks`):每条命令在 worktree 目录里顺序执行,Unix 走 `/bin/sh -c`,Windows 走 `%COMSPEC% /d /s /c`;某条失败只往 stderr 打 `🌳 hook command failed: %q (exit %d): %v` 并继续后面的命令,**不会让 `get`/`destroy`/`prune` 整体失败**。
- **与锁的关系**:`post_create` 在 `WithStateLock` **释放之后**才跑(`acquire` 返回后调 `hooks.Run`);`pre_destroy` 跑在两阶段 reservation 中间(预留已落盘、锁已释放)。`get --lease` 把 hook 的 stdout 重定向到 stderr,保证 stdout 只有路径或 JSON。

## 演进

| 版本 | 日期 | 关键变化 |
|---|---|---|
| 1.0.0 | 2026-03-14 | 初始发布 |
| 1.1.0 | 2026-03-15 | `status` 显示当前 worktree;acquire 用最新 default branch |
| 1.2.0 | 2026-03-17 | 池目录 `root` 可配置 |
| 1.2.1 | 2026-03-21 | 本地仓库的 pool hash 改用 remote URL |
| 1.3.0 | 2026-04-04 | Nix flake |
| 1.3.1 | 2026-04-16 | 安全清理 subshell 遗留进程 |
| 1.3.2 | 2026-05-02 | 复用前先 detach worktree |
| 1.4.0 | 2026-05-15 | **user lifecycle hooks**(`post_create` / `pre_destroy`) |
| 1.5.0 | 2026-06-19 | `prune`(安全陈旧 worktree 清理) |
| 1.6.0 | 2026-06-20 | `prune --all` 全局模式 |
| 1.7.0 | 2026-06-20 | 孤儿工作树分类 |
| 1.8.0 | 2026-06-22 | **durable worktree leases**(非进程型持久预留) |
| 2.0.0 | 2026-06-24 | **breaking**:`destroy --force` 删除,替换为三类 `--include-*` opt-in |
| 2.0.1 | 2026-07-14 | state 持久化原子化与可恢复化 |
| 2.1.0 | 2026-07-20 | stable lease identities(128-bit random `lease_id`、`--if-lease-id` 条件 return) |
| 2.1.1 | 2026-07-31 | CI 抑制 release-please PR 上的 `pull_request` 触发 |

## 设计态度(摘自 `VISION.md`)

- **职责单一** —— 拥有 worktree lifecycle,不做 agent 编排,不做开发工作流。
- **隔离 ≠ 安全沙箱** —— 隔离工作目录和生命周期归属,不隔离外部攻击面。
- **不确定时,不删** —— 操作前查 git / 进程 / lifecycle 状态,不可验证时保留并解释;删除前再验一次。
- **破坏性操作默认 dry-run**,每个风险类别各自独立 opt-in;拒绝 blanket force、跨池 wildcard、global delete-everything。
- **恢复先于复用** —— state 崩溃时把条目标 `leased` 而不是清空,等用户显式确认。
- **退出码要诚实** —— "Machine-facing commands should keep captured data separate from diagnostics and use exit status honestly":单目标 destroy 被 skip 时非零退出,批量 `--all` skip 退出 0,`return` 的 dirty 提示被拒则打印 `🌳 Aborted.` 后仍退出 0。
- **不要求任何特定工具** —— "No particular agent, model, shell, multiplexer, or hosted service should be required";只做可与 git / shell / agent / 终端工具组合的本地 CLI primitive。

## 替代 / 对比

- `git worktree` 原生命令 —— 适合 1–2 个并发,多了心智负担;无池、自动 reset、lease 机制。
- `git-worktree-mcp` 等 MCP server —— 把 worktree 暴露给 AI agent;和 treehouse 不冲突,但缺少池、原子 state、跨平台 CLI。
- 自建脚本 —— 容易踩状态原子写、flock、跨平台 syscall 这些坑。

## 引用

- 仓库: <https://github.com/kunchenguid/treehouse>
- 原始抓取: `_raw/_archived/github-kunchenguid-treehouse.txt`
- AGENTS.md(项目内 agent 指南)
- VISION.md(项目愿景)


## Related
- [[synthesis/Research: treehouse|Research: treehouse]] — 从 12 个版本迭代读出的演化主线

- [[synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default|worktree 池模式 × 破坏性操作的默认安全设计]] — synthesis(return 会 reset 回 default branch HEAD,却无 opt-in 护栏;--if-lease-id 只防并发不防数据丢失)
