---
title: Worktree durable lease — 进程无关的持久租约
category: concepts
tags:
  - worktree
  - lease
  - concurrency
  - ai-agents
  - treehouse
sources:
  - https://github.com/kunchenguid/treehouse
  - _raw/_archived/github-kunchenguid-treehouse.txt (gitingest export, kunchenguid/treehouse, 2026-08-03)
created: 2026-08-03T11:25:00Z
updated: 2026-12-23T02:52:24Z
summary: 把 worktree 占用与"进程是否在里头运行"解耦的持久租约:LeaseID(128-bit 随机)、LeaseHolder(标签)、LeasedAt 时间戳三件套,持锁原子写;带 ABA 防护的 conditional return(--if-lease-id),比对 + reset + 清 state 全在同一把 state 锁内。
tier: supporting
lifecycle: reviewed
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.82"
lifecycle_changed: 2026-08-03
base_confidence: 0.82
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0
relationships:
  - target: "[[entities/treehouse]]"
    type: derived_from
  - target: "[[concepts/git-worktree-pool-pattern]]"
    type: extends
  - target: "[[concepts/atomic-state-recovery]]"
    type: related_to
  - target: "[[concepts/safe-destroy-by-default]]"
    type: related_to
---

# Worktree durable lease

> treehouse v1.8.0(2026-06-22,commit `97d6708`)引入 durable worktree leases、v2.1.0(2026-07-20,commit `e914cca`)加 stable lease identities,把 worktree"占用"从"进程是否还活着"中独立出来,并支持 ABA 安全的条件归还。

## 为什么需要 durable lease

普通 `treehouse get` 模式:开 subshell,subshell 退出 = 自动 return。对自动化调用(持续运行的 agent runner、CI worker、长期 daemon 反向调用 AI)不友好 —— 想要一个 worktree **常驻**,没有进程住在里头也能维持占用,直接用 subshell 模式会有两类问题:

1. 进程被外部 kill / 崩溃,worktree 跟着释放,下次拿到就被 reset,丢失缓存与未提交状态。
2. 进程本就不该存在(无人值守、容器内多租户分配)。

durable lease(`get --lease`)解决:不 spawn subshell,只在 state 文件里持久化一条 lease,直到显式 `return` 才释放。

## 三件套字段

```go
type WorktreeEntry struct {
  Name           string    `json:"name"`
  Path           string    `json:"path"`
  CreatedAt      time.Time `json:"created_at"`
  Destroying     bool      `json:"destroying,omitempty"`      // destroy/prune 的短期互斥位
  OwnerPID       int32     `json:"owner_pid,omitempty"`        // subshell 模式的活进程凭证
  OwnerStartedAt int64     `json:"owner_started_at,omitempty"` // 与 OwnerPID 成对,防 PID 复用
  Leased         bool      `json:"leased,omitempty"`          // 简化的"被租走"位
  LeaseID        string    `json:"lease_id,omitempty"`         // 128-bit 随机身份(16-byte hex)
  LeaseHolder    string    `json:"lease_holder,omitempty"`     // 持有者标签(可选)
  LeasedAt       time.Time `json:"leased_at,omitempty,omitzero"`
}
```

- **`LeaseID`** 每次 acquire 重新生成(`newLeaseID()`:`crypto/rand` 读 16 字节 → `hex.EncodeToString` → 32 字符 hex),**包括用同一个 holder 重新 acquire 同一条路径**。它是"一次 acquire 的不可变身份",不是 worktree 的身份。
- **`LeaseHolder`** 默认从环境变量 `TREEHOUSE_LEASE_HOLDER` 读,可用 `--lease-holder` 覆盖。
- 旧版本 state 文件没这些字段也能读(`Leased` 缺字段解码为 `false`,`omitempty` 保证旧文件语义不变);这类旧 lease 的 `lease_id` 为空,只能走"旧式无条件 return"路径释放。
- lease 模式下 `markAcquired` 会显式把 `OwnerPID` / `OwnerStartedAt` 清零 —— **lease 不携带 owner reservation**,两者互不推导。

## acquire 流程(简化)

```go
func getLeaseRunE(repoRoot, poolDir string, cfg config.Config) error {
  holder := getLeaseHolder
  if holder == "" { holder = os.Getenv("TREEHOUSE_LEASE_HOLDER") }
  lease, err := pool.AcquireLeaseInfo(repoRoot, poolDir, cfg.MaxTrees, cfg.Hooks.PostCreate, holder)
  if err != nil { return err }
  fmt.Fprintf(os.Stderr, "🌳 Leased worktree at %s. Run 'treehouse return %s' to release it.\n",
    ui.PrettyPath(lease.Path), ui.PrettyPath(lease.Path))
  if getJSON { return json.NewEncoder(stdout).Encode(lease) }
  fmt.Fprintln(os.Stdout, lease.Path) // 唯一 stdout 输出
  return nil
}
```

要点:

- 路径(或 JSON)是 stdout **唯一**内容,所有 human 文本走 stderr —— 避免污染下游命令的 `$(...)` 捕获。
- `--json` **必须**配 `--lease`,否则报 `--json requires --lease`。
- acquire 全程持 `treehouse-state.lock`(`WithStateLock` 内读 state → `healState` → 挑条目 → `markAcquired` → `WriteState`);`post_create` hook 在**锁释放之后**才跑,且 lease 模式下 hook 的 stdout 被重定向到 stderr。
- `AcquireLeaseInfo` 与 subshell 版 `Acquire` 的唯一差别就是 `acquireOptions{lease: true}`:前者 `hookStdout = os.Stderr`,后者 `os.Stdout`。

## ABA 防护:条件归还

```sh
treehouse return --force \
  --if-lease-id "$lease_id" \
  --if-lease-holder "$lease_holder" \
  "$path"
```

逻辑分三步(`cmd/return_cmd.go`):

1. `pool.ValidateReleasePreconditions` —— 持锁读 state,比对 supplied 条件,**不产生任何副作用**。
2. `confirmWorktreeReturn` —— dirty 时提示 `Worktree has uncommitted changes. Clean and return?`(`--force` 跳过提示)。
3. `pool.ReleaseConditional` —— 在**同一把** `WithStateLock` 内:再比对一次 → 跑 `beforeReset` 回调(终止遗留进程 / detach)→ `git.ResetWorktree` → 清 `OwnerPID`/`OwnerStartedAt` + `clearLease` → `WriteState`。

比对细节(`validateReleasePreconditions`):

- 两个条件都没给 → 直接放行(旧式 path-only 行为)。
- 给了任一条件但目标 **不是 leased** → `lease precondition failed: worktree %s is not leased`。
- `lease_id` 不匹配 → `lease precondition failed: lease identity does not match worktree %s`。
- `lease_holder` 不匹配 → `lease precondition failed: lease holder does not match worktree %s`。
- 目标正在被 destroy/prune 预留(`Destroying`)→ `worktree %s is being destroyed`。
- 条件不满足 → **exit nonzero,且不做任何 reset / 终止进程 / state 清理**(第 1 步就返回)。
- 条件满足 → 比对、reset、清 state 都在同一把锁里,身份在一次归还中只成立一次,不可能误释放后续重新 acquire 的同路径。

`--if-lease-holder` 是可选(便于自动化复用 holder),`--if-lease-id` 是 ABA 保护 —— 即便同 holder 名被新 acquire 复用,id 变了就拒绝归还。两个条件用**指针**表示(`ReleasePreconditions.ExpectedLeaseID *string`),所以"没传"和"期望空串"是不同语义;但 `--if-lease-id` 传空串会被 CLI 直接拒掉(`--if-lease-id cannot be empty`),`--if-lease-holder ""` 则是合法的"要求 holder 为空"。

向后兼容:`return <path>` 不带条件保持"原版只比路径"行为,旧脚本不变。

### `return` 的路径解析

- worktree 路径:显式参数 → `$TREEHOUSE_DIR` → 当前目录。
- pool 目录:先试 `filepath.Dir(filepath.Dir(wtPath))`(`<pool>/<slot>/<worktree>` 上溯两层)并用 `pool.FindByPath` 校验;失败再用 `git.FindMainRepoRootFrom` + `config.ResolvePoolDir` 兜底;都找不到 → `worktree %s is not managed by treehouse`。
- 所以**带显式路径的 `return` 可以在仓库外跑**。
- `--force` 除了跳过 dirty 提示,还会跳过 `git.DetachWorktree`;dirty 提示被拒时打印 `🌳 Aborted.` 并 **exit 0**(`errReturnAborted` 被吞掉)。

## 与 Owner / DestroyReservation 的关系

- **Owner**(`OwnerPID` + `OwnerStartedAt`)是 subshell 模式的活进程凭证,subshell 退出 = 自然 return;`ownerAlive` 用 `process.StartedAt(pid)` 比对启动时间,防 PID 复用。
- **Destroy reservation**(`Destroying` 字段 + `reserveOwner`)是 `destroy` / `prune` 自身生命周期内的短期互斥,动作结束由 `clearReservation` / `restoreOriginalOwnerReservation` 清掉。
- **Leased** 字段是独立的"持久租约"位 —— **不能由前两者推断出来**,反之亦然。
- `healState` 做三件事:丢弃磁盘上已消失的 entry;对 `OwnerPID != 0` 且 owner 已死的条目清掉 `OwnerPID`/`OwnerStartedAt`/`Destroying`;**从不碰 lease 字段** —— 这是 VISION.md "A live process, a short lifecycle reservation, and a durable lease represent different facts and should not be inferred from one another" 的字面落实。
- 分类上 leased 是独立一类:`Acquire` 跳过、`prune` 跳过、`destroy` 归为 `DestroyLeased`(只在命名精确路径 + `--include-leased` 时可删,`--all` 永不删)、`status` 显示 `StatusLeased`。

## 用法

```sh
# 拿一个持久的 worktree 路径给脚本/agent 用
path=$(treehouse get --lease)

# 加 holder 标签
path=$(treehouse get --lease --lease-holder "worker-A")

# 拿 JSON 用于 retry 安全的脚本
treehouse get --lease --lease-holder automation-A --json
# {"path":"...","lease_id":"...","lease_holder":"automation-A","leased_at":"..."}
```

`treehouse status --json` 输出一个数组,每个元素是 `{name, path, status, lease_id, lease_holder, leased_at, processes[{pid,name}]}`;非 leased 条目的 lease 字段为空串、`leased_at` 为 `null`。状态取值 `available` / `dirty` / `in-use` / `leased` / `you're here`,判定优先级:**leased > owner reservation > 有进程 > dirty > available**。

注意 `status` 不是纯只读:`pool.List` 会 `healState` 后 `WriteState`,顺带把已死 owner 的 reservation 清掉。

## 状态机

```text
                  +-- subshell alive --> OwnerPID set
   idle ──get──►  |
                  +-- --lease -->   Leased=true, LeaseID=NEW_RAND
                  ...
                  +-- subshell exit --> return to idle, OwnerPID cleared
                  +--  return -->  ReleaseConditional: 比对 → reset → clearLease
                  +--destroy (not --all) + --include-leased ──> 被销毁
```

lease 的关键不变量:**没有任何进程运行的 worktree 仍可处于 leased;lease 与进程存在性无关**。

`pool.Release`(无条件版)就是 `ReleaseConditional(poolDir, path, ReleasePreconditions{}, nil)` —— 同一个加锁路径,只是不带条件、不带 `beforeReset` 回调。**`pool.Release` 自己不杀进程也不 detach**,那是调用方(`get` 的 `killLingeringProcesses` / `return` 的 `finalizeWorktreeReturn`)的事。

## 失败的反模式(从 README 与 VISION.md 推出)

- ❌ 用 PID 字段 + heartbeat 模拟 lease —— 心跳窗口竞态依然能丢锁。
- ❌ 用 git branch 占位做隔离 —— 多并发、状态检查、机器读出都难。
- ❌ lease 随进程退出自动失效 —— 失去"长期无人值守持有"语义。
- ❌ 不持锁读 lease 字段 —— 两个 `return` 可能同时通过判断。

## 相关

- 池架构基础:[[concepts/git-worktree-pool-pattern]]
- state 原子写 + corrupt 自愈:[[concepts/atomic-state-recovery]]
- 安全删除(含 leased 处理):[[concepts/safe-destroy-by-default]]
- 实现:[[entities/treehouse]]

## Related

- [[synthesis/concepts-agent-operating-system × concepts-worktree-durable-lease]]
