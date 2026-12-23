---
title: 原子化状态文件与 corrupt state 自愈
category: concepts
tags:
  - file-io
  - durability
  - crash-recovery
  - treehouse
  - state-management
sources:
  - https://github.com/kunchenguid/treehouse
  - _raw/_archived/github-kunchenguid-treehouse.txt (gitingest export, kunchenguid/treehouse, 2026-08-03)
created: 2026-08-03T11:30:00Z
updated: 2026-12-23T02:52:24Z
summary: 用 temp + fsync + 平台替换原语 + 父目录 fsync 保证状态文件 crash-safe;解析失败时不硬错,而是扫描池目录里仍在的 worktree 重建条目、全部默认 leased 等用户显式确认,扫描失败则 fail closed。
tier: supporting
lifecycle: reviewed
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.83"
lifecycle_changed: 2026-08-03
base_confidence: 0.83
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0
relationships:
  - target: "[[entities/treehouse]]"
    type: derived_from
  - target: "[[concepts/git-worktree-pool-pattern]]"
    type: extends
  - target: "[[concepts/worktree-durable-lease]]"
    type: related_to
---

# 原子化状态文件与 corrupt state 自愈

> treehouse v2.0.1(2026-07-14,commit `c76015d`,CHANGELOG: "make state persistence atomic and recoverable")引入:池的 state file 永远 crash-safe;一旦解析失败,**不**硬失败,**不**默默返回空 state —— 而是保守自愈。

## 写:crash-safe 序列

```text
  0.  replacementFileMode(target, 0644)   // 目标已存在 → 沿用它的权限位
  1.  createTempStateFile(dir, base, mode) // <base>.tmp-<8字节随机hex>,O_RDWR|O_CREATE|O_EXCL,撞名重试 ≤100 次
  2.  tmp.Write(data)
  3.  if targetExists { tmp.Chmod(mode) }
  4.  tmp.Sync()        // fsync 内容到磁盘
  5.  tmp.Close()
  6.  commitStateFile(tmp, target) // POSIX: os.Rename + syncDirectory(dir)
                                     // Windows: 目标存在 → ReplaceFileW(REPLACEFILE_WRITE_THROUGH)
                                     //          目标不存在 → MoveFileEx(MOVEFILE_REPLACE_EXISTING|MOVEFILE_WRITE_THROUGH)
```

源码:`internal/pool/state.go::atomicWriteFile`;调用方 `WriteState` = `json.MarshalIndent(s, "", "  ")` + `atomicWriteFile(path, data, 0644)`。

核心保证:

- `rename(2)` 在 POSIX 上是原子的 —— 中段崩溃要么看到完整旧文件,要么看到完整新文件,绝不看到空/半截。
- Windows 分两条路:**目标已存在用 `ReplaceFileW`**(带 `REPLACEFILE_WRITE_THROUGH`),目标不存在才用 `MoveFileEx(MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)`;两者都是 write-through,效果等价于 POSIX 的 rename + fsync。
- 父目录 fsync(`syncDirectory`)让 rename 在崩溃后也持久化(避免 page cache 没刷盘,重启后文件"消失")。
- 临时文件与目标**同目录**,所以替换不会跨文件系统。

写出还有 `defer` 兜底:`atomicWriteFile` 用命名返回值 `err`,`defer` 里 `if err != nil { os.Remove(tmpPath) }`,中途任意步骤失败都不留垃圾文件。

## 锁:读 / 写全程串行化

- 锁文件:`<poolDir>/treehouse-state.lock`。
- `WithStateLock(poolDir, fn)`:`os.MkdirAll(poolDir, 0755)` → `os.OpenFile(lock, O_CREATE|O_RDWR, 0644)` → `lockFile(f)` → `defer unlockFile(f)` → `fn()`。
- POSIX(`lock_unix.go`,`//go:build !windows`):`syscall.Flock(fd, LOCK_EX)` / `LOCK_UN`。
- Windows(`lock_windows.go`):`windows.LockFileEx(h, LOCKFILE_EXCLUSIVE_LOCK, 0, 1, 0, ol)` / `UnlockFileEx`。
- 所有读、写 state 的入口都 `WithStateLock` 包起来 —— 命令之间不会撕裂;`return` 的条件归还更是把"比对 + `beforeReset` + reset + 清 state"全放在同一把锁里。

## 读:corrupt ≠ 硬错

```go
func ReadState(poolDir string) (State, error) {
  data, err := os.ReadFile(stateFilePath(poolDir))
  if err != nil {
    if os.IsNotExist(err) {
      return State{}, nil  // 全新空池
    }
    return State{}, err    // 真的 IO 错误
  }
  var s State
  if err := json.Unmarshal(data, &s); err != nil {
    return recoverCorruptState(poolDir, err)  // ← 关键分支
  }
  return s, nil
}
```

**关键认知**:state 文件存在但 JSON 解析失败 = 几乎都是"上一次写中崩了留下截断"。如果硬报 `parse error`,每个命令都得跪,而且**用户**需要手工修。treehouse 选择:**乐观自愈**,并显式警告。

另一条 fail-closed 边界:如果恢复扫描本身失败(读不了 pool 目录 / slot 目录 / 某个 `.git`),`ReadState` **返回错误**,而不是给一份不完整的 state —— 宁可让命令失败,也不发一个"看起来正常"的残缺池。

### recoverCorruptState 的保守原则

```text
- 扫 poolDir 下的 slot 目录,再扫每个 slot 下的 worktree 目录(两层)
- 对每个含有 .git 的目录重建一个 WorktreeEntry:Name = slot 名,Path = worktree 路径,
  CreatedAt = LeasedAt = now,Leased = true,LeaseID 留空
- 不知道是 idle spare、in-use,还是持久 lease
- 默认:全部标记 leased
- LeaseHolder = recoveredLeaseHolder = "recovered: state file was corrupt or truncated; verify before reuse"
- 打印大声警告到 stderr:
  "treehouse: WARNING: state file %s is corrupt or truncated (%v); recovering from worktrees
   found on disk. They are marked leased until verified - see `treehouse status`, then
   `treehouse return` or `treehouse destroy --include-leased`."
- 返回 State{Worktrees: recovered}
```

为什么默认标记 **leased** 而不是 **idle**:

- idle → 立即被下次 `get` 拿走 → 可能覆盖一个无人值守租约的真占用者的状态。
- leased → `Acquire` 与 `prune` 跳过,`destroy` 必须显式 `--include-leased` 单路径才删 → **多一步人工兜底**,符合 VISION.md 的 "Under uncertainty, leave the worktree in place with an actionable explanation, and verify the safety facts again at deletion time"。

### 用户处置流程

```sh
$ treehouse status    # 看看哪些 entry 显示 leased,带 "held by recovered: ..." 占位
1     leased       ~/.treehouse/myproject-a1b2c3/1/myproject  (held by recovered: state file was corrupt or truncated; verify before reuse)

$ treehouse return <path>     # 确认是 idle 后,清掉这条假 lease
# 或
$ treehouse destroy <path> --include-leased --yes   # 不想要,显式销毁
```

`Acquire` 永远不会把 recovered entry 发出去,直到用户显式 return / destroy。

顺带一个容易踩的点:`pool.IsPoolDir(dir)` 只靠"这个目录里有没有 `treehouse-state.json`"判断它是不是托管池 —— 所以 `return` / `destroy` 能从一个 worktree 路径上溯两层找到 pool,不需要知道 treehouse 的内部布局。

## 与 lease 的关系

- **正常路径**:LeaseID + LeaseHolder 标明租用方 → `return <path>` 精确归还。
- **恢复路径**:recovered entry 是 `Leased = true` + `LeaseID = ""` + holder 为占位串。因此:
  - 无条件 `treehouse return <path>` 照常清掉它(不带条件就走旧式 path-only 行为)。
  - `--if-lease-id` **用不了**:传空串会被 CLI 直接拒(`--if-lease-id cannot be empty`),传非空必然 mismatch。
  - `--if-lease-holder "recovered: state file was corrupt or truncated; verify before reuse"` 反而能匹配(条件按指针区分"没传"与"期望某值")。
  - `status` / destroy 的 `Detail` 会显示 `held by recovered: ...`,让人看得出这不是真租约。
- **另一条自愈**:`healState` 与 `recoverCorruptState` 是两回事 —— 前者处理"state 能解析,但 entry 指向的目录没了 / owner 进程死了",只丢 entry、清 owner 类字段,**永不碰 lease**;后者处理"state 解析不了"。

## 这个模式可以复用到哪

任何"小型本地配置 state 文件 + 不能丢数据 + 偶尔会写中崩"的场景,都用得上:

以下属于类比推断(treehouse 源码里没有这些实现,只是同一套思路的迁移):

- 浏览器 cookie / session store 持久层。
- key/value 索引与本地缓存元数据。
- 多写者模型下用同样的 lock + rename,顺序很重要。

核心口诀:**不假设写成功、不假设读是真值、写前持锁、失败保守、让用户兜底**。

## 相关

- 池机制总览:[[concepts/git-worktree-pool-pattern]]
- Lease 字段与 ABA 安全:[[concepts/worktree-durable-lease]]
- 删除相关的安全默认:[[concepts/safe-destroy-by-default]]
- 实现:[[entities/treehouse]]
