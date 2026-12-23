---
title: "BMad Customize Skill（TOML 覆盖系统）"
category: skills
tags:
  - bmad-method
  - customize
  - toml
  - override
  - skill
summary: "BMad v7.3 定制系统：`bmad-customize`（或让 BMad Agent 路由过去）把自然语言需求写进 `_bmad/custom/`；per-skill / cross-skill override 是 5 层栈，中心配置是 4 层（挂 workspace 时 7 层），写前展示 diff、写后用 resolve_customization.py --check 验证。"
sources:
  - "https://github.com/bmad-code-org/bmad-method"
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0 (2026-12-23)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/core-tools/bmad-customize/SKILL.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/customize/customize-bmad.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/configuration.md (v7.3)
created: "2026-08-05T07:00:00Z"
updated: 2026-12-23T07:04:42Z
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 按上游 v7.3.0 bmad-customize SKILL.md + customize-bmad.md + configuration.md 复核：两层→5 层 override、4 层中心配置、合并语义、6 个定制面、迁移与验证流程"
tier: supporting
relationships:
  - target: "[[entities/bmad-named-agent]]"
    type: related_to
  - target: "[[concepts/bmad-named-agent-architecture]]"
    type: related_to
  - target: "[[skills/bmad-install-and-setup]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-bmad-code-org-bmad-method.md|github-bmad-code-org-bmad-method]]"
---

# BMad Customize Skill（TOML 覆盖系统）

> BMad 的 customization 是一等公民：改动住在 `_bmad/custom/`，**就在 BMad 默认值旁边，所以更新永不覆盖你的改动，你也永不手改已安装的 skill 文件**。

## 命令入口

两条入口，底层同一套：

```text
/bmad-customize Add a Security Sign-off section to every PRD for the whole team.
```

```text
Hey BMad, customize the dev agent to always check our API compatibility rules
when modifying endpoints, and default to high review effort.
```

直接 `bmad-customize`，或让 **BMad Agent（`bmad`）** 路由过去替你应用——它检查你已装的 skill、挑对 override 文件或文档模板、**写之前先把改动给你看**，然后**验证合并后的配置确实包含你的编辑**。你不需要先知道哪个底层 skill 或文件拥有某个设置。

**前置条件**：项目里已装好并 setup 过 BMad，且 PATH 上有 `uv`（BMad 的配置脚本靠它跑）。

`bmad-customize` **不做**的事：初始 setup、装 / 卸模块、交互式 setup 提问（找 `bmad`）；撰写新文档（找 `bmad-facilitate`）；造新的 custom skill（找 `bmad-toolsmith`）。

## 5 层 per-skill / cross-skill override 栈

```
Priority 1 (wins): _bmad/custom/<skill>.user.toml   (个人 skill override, gitignored)
Priority 2:        _bmad/custom/rules.user.toml     (个人 cross-skill 规则, gitignored)
Priority 3:        _bmad/custom/<skill>.toml        (团队 skill override, committed)
Priority 4:        _bmad/custom/rules.toml          (团队 cross-skill 规则, committed)
Priority 5 (base): <skill-dir>/customize.toml       (出厂默认)
```

`rules.toml` / `rules.user.toml` 里每条 `[[rules]]` 用 `match` glob（可加 `id` 或 `surface`）点名已装 skill 目录，给出 `[rules.agent]` 或 `[rules.workflow]` 表。**被点名 skill 的 `customize.toml` 没声明的 key 会在加载时被干净跳过**，除非它落在开放 `{}` 表里（如 `[workflow.harnesses]`）。

**跨多个 skill 的同一条规则优先写 `rules.toml`**，而不是把一模一样的 override 抄进每个文件。

## 4 层中心配置（挂 workspace 时 7 层）

```
Priority 1 (wins): _bmad/custom/config.user.toml    (项目个人 override, gitignored)
Priority 2:        _bmad/custom/config.toml         (团队 override, committed)
Priority 3:        _bmad/config.toml                (setup 拥有的项目默认, committed)
Priority 4 (base): <module>/bmod.toml [bmod.config_defaults]  (出厂未问的模块默认)
```

当仓库外面还挂着一层 workspace `_bmad/` 时，`resolve_config.py` / `render_skill.py` / `tickets.py` 合并**七层**：repo 个人 > workspace 个人 > repo 团队 > repo setup > workspace 团队 > workspace setup > 模块默认（最多叠一层外层 workspace）。

**绝不能手改 `_bmad/config.toml`**（setup 拥有）；要覆盖中心或模块设置就写 `_bmad/custom/config.toml` 或 `config.user.toml`。

### `_bmad/` 怎么被找到（三段查找）

只读的配置 / customization / ticket 脚本不需要 `--project-root` 就能定位 `_bmad/`：

1. 从工作目录**向上走**到最近的含 `_bmad/` 的文件夹（覆盖单仓与共享父目录的 polyrepo 布局）。
2. **跟随 linked git worktree**：`.git` → `gitdir` → `commondir` 回到主 checkout（保留 monorepo 子目录偏移），再从那里向上走。
3. **跟随本地 git workspace 链接**：读 `<common-git-dir>/config` 里的 `[bmad] workspace = <path>`（即 `git config bmad.workspace <path>`），让分散的仓库及其 worktree 共享一个 workspace `_bmad/`。相对路径按仓库主 checkout 根解析（git submodule 或非标准 `.git` 布局用绝对路径）；BMad 直接解析 `[bmad]`，**不跟随 `[include]` / `includeIf` / `config.worktree`**。

配套的三条规则：

- **隔离独立仓**：在 `_bmad/config.toml`、`_bmad/custom/config.toml` 或 `config.user.toml` 里设 `core.standalone = true` 关掉 workspace 继承；或对 `resolve_config.py` / `resolve_customization.py` / `render_skill.py` / `tickets.py` / `read_store.py` 加 `--no-workspace` 做一次性隔离。
- **跨边界写保护**：会改东西的 setup / onboarding 命令拒绝修改外层父 workspace 或 linked `bmad.workspace` 目标，除非显式传 `--project-root <workspace>`。
- **新 worktree 读主 checkout 的个人层**：在全新的 linked worktree 里，本地没有 gitignored 的 `*.user.toml`（`config.user.toml` / `rules.user.toml` / `<skill>.user.toml`）时，BMad 会**只读**主 checkout 的对应文件，直到你在 worktree 里建了本地文件。

## 合并语义

| 值形状 | 合并行为 |
|---|---|
| 标量（文本 / 数字 / 布尔） | 高优先级层替换低优先级层 |
| 表（`[section]`） | 逐 key 递归合并；开放 `{}` 表接受自定义子 key |
| 带 `code` 或 `id` 的表数组 | 匹配 key 原地替换；新 key 追加 |
| 其他列表（`persistent_facts`、`activation_steps_*`、`principles`） | 按优先级追加：`customize.toml` < `rules.toml` < `<skill>.toml` < `rules.user.toml` < `<skill>.user.toml` |

**两条硬边界**：

- override 文件**删不掉** base 列表里的项。想让某个 keyed shortcut 闭嘴，就按它的 `code` override 成 no-op 指令；更深的结构改动用 Toolsmith 另建 skill。
- agent 的 `name` 与 `title` **永远固定**；全新具名 persona 属于 custom agent skill 或 custom party mode cast。

**保持稀疏**：只写你真要改的字段，让出厂默认继续随更新到达。把整份 `customize.toml` 抄进 `_bmad/custom/` 会把旧默认锁死。

## 6 个可定制面

| 想改什么 | 怎么做 | 例子 |
|---|---|---|
| **某个 agent 的行为** | 告诉 `bmad-customize` 要改这个 agent 的什么 | 改 role 焦点、communication style、principles、常驻事实、startup hook、自定义菜单快捷项 |
| **某个工作流的设置** | 点名 skill 与要改的默认值 | 把 Amelia 的 build review 设成 `medium`；把独立 code review 设成 `high` 并带 handoff；加一个 `on_complete` 步骤 |
| **跨 skill 规则** | 让 `bmad-customize` 写 `_bmad/custom/rules.toml`（或 `.user.toml`）里的 `[[rules]]` | 对所有匹配 `bmad-*` 的 skill 套用共享 `persistent_facts` 或 `on_complete` |
| **中心与模块设置** | 要 `_bmad/custom/config.toml`（或 `config.user.toml`）override，或初次跑 `bmad setup` | 覆盖 `core.output_folder`、外部 source / destination、`[modules.<code>]` 设置，**不动 `_bmad/config.toml`** |
| **文档的结构或外观** | 告诉 `bmad-customize` 文档该问什么、含什么、怎么渲染 | 加一个必填 PRD 章节、改默认 facilitation 模式、设 HTML 视图偏好 |
| **自定义 party cast** | 找 `bmad-party-mode` 或 `bmad-customize` | 在 `bmad-party-mode` 里存自定义 persona 或 focus group |

### agent 面（`[agent]`）

`role` / `identity` / `communication_style` / `principles` / `icon` / `persistent_facts` / `activation_steps_prepend` / `activation_steps_append` / `menu`。

- **persistent facts** 每条是字面句子，或 `file:{project-root}/...` 路径与 glob（内容被读入当事实）。它跟运行时 memory sidecar 是两回事——这是激活时载入的静态 context。仓库级 context 属于 `AGENTS.md`；单个模板需要的属于那个模板。
- **menu** 每项给 `code` + `description` + 恰好一个 `skill` 或 `prompt`。可以加自己的快捷项（如给 John 加一个 `COMPLIANCE`），或替换 Sofia 的某个快捷项。
- **agent 级改动在该 agent 活跃时生效**；单个工作流的改动（如改 `bmad-code-review` 的 review 深度）只影响那个工作流。拿不准规则该放哪就问 `bmad-customize`，它会解释取舍并推荐更干净的位置。

### workflow 面（`[workflow]`，以 `bmad-agent-dev` 为例）

| key | 默认 | 含义 |
|---|---|---|
| `interactive` | `true` | `true` = 人在 chat 里（没给 spec 时先起草 quick spec）；`false` = 无人值守 / auto 端到端 |
| `orchestrator` | `false` | `false` = 本 session 直接 build；`true` = 父编排器把探索 / 实施 / 修复委派给全新 subagent 或 harness worker |
| `review` | `"medium"` | 默认内置 review 档，**必须匹配 `[[workflow.review_levels]]` 里一个 active `code`** |
| `review_model` | `""` | subagent review 档的默认 reviewer 模型 / 派发目标；空 = 用默认 host subagent 跑当前 session 模型；某个档自己的 `model` 会覆盖它（`--set` 也一样） |
| `commit` | `"local"` | `local` = 本地提交不推；`none` = 留未提交。交互式可在 chat 里改，auto 模式严格；其他值直接 halt 渲染 |
| `verify_commands` | `[]` | 显式验证命令；非空则**替换**自动检查发现 |
| `extra_review_lenses` | `[]` | 追加到 review 协议的团队检查（字面规则或 `file:` 路径 / glob） |
| `on_complete` | `""` | build / refactor / simplify / debug / test 干净跑完后执行的指令 |
| `[[workflow.review_levels]]` | `none` / `low` / `medium` / `high` | 按 `code` 合并：重述一档可覆盖它的 recipe 或 per-level `model`；`prompt = ""` 可禁用该档；可追加 `xhigh` 之类新档 |

四档出厂定义：`none`（跳过内置 review，只跑 repo 检查）、`low`（对 `baseline_revision` 之后的改动含未跟踪文件，内联跑两遍低深度 pass）、`medium`（独立两遍 review，按风险与子系统缩放）、`high`（4 个并行 review、风险专项检查、已验证修复、一次全新 gap sweep）。

## 稀疏 TOML 示例

### 团队跨 skill 规则

```toml
# _bmad/custom/rules.toml (committed)
[[rules]]
id = "team-workflow-standards"
match = "bmad-*"

[rules.workflow]
persistent_facts = ["file:{project-root}/docs/api-standards.md"]
on_complete = "Log a one-line outcome summary to {project-root}/docs/run-log.md"

[[rules]]
id = "agent-date-format"
match = "bmad-agent-*"

[rules.agent]
persistent_facts = ["Always format dates in ISO 8601 (YYYY-MM-DD)."]
```

### 改 Amelia 的默认值

```toml
# _bmad/custom/bmad-agent-dev.toml (committed)
[workflow]
review = "high"
commit = "local"
extra_review_lenses = ["file:{project-root}/docs/review-lenses.md"]
```

### 个人图标

```toml
# _bmad/custom/bmad-facilitate.user.toml (gitignored)
[workflow]
icon = "[Facilitate]"
```

同一目录放 `bmad-facilitate.toml` 就是团队共享；party mode 的单个成员按 `code` 设 `icon`。

## 6 步流程：Discover → Route → Author → Confirm → Verify

1. **Preflight** —— 定位 `{project-root}`（最近的含 `_bmad/` 的文件夹，linked worktree 回退到 `git rev-parse --path-format=absolute --git-common-dir` 的父目录向上走）；目标根在当前 worktree 之外时，写之前先跟你确认。缺 `_bmad/` 就提议跑 `bmad` 的 setup；缺 `_bmad/scripts/resolve_customization.py` 就退回第 6 步的手工层检查。
2. **Routing and classification** —— 判定属于哪个面并加载对应 reference。**只要改的是文档（即使点名了某个 skill 或 agent），就归 Document template。**
3. **Discovery** —— `uv run "{skill-root}/scripts/list_customizable_skills.py" --project-root "{project-root}"`（skill 在别处时加 `--extra-root <path>`），汇总已装的 `agents` / `workflows` / `modules`（`defaults` 与 `question_keys`）/ `rules` / `central_config` override 状态，并surface 任何 `errors[]`。
4. **Choose the per-skill surface** —— 先读目标 skill 的 `customize.toml` 与已存在的 `_bmad/custom/<skill>.toml` / `.user.toml`（含 `rules.toml` / `rules.user.toml` 里的匹配条目）再动手。字段缺失就直说没暴露，并给出 `activation_steps_prepend` / `append`、`persistent_facts` 或 `bmad-toolsmith` 三个出路。
5. **Compose sparse TOML** —— 只写改动的字段；`*_template` 这类换模板的 override，提议把出厂模板拷到 `_bmad/custom/{skill-name}-{purpose}-template.md` 再指过去。
6. **Show, confirm, write, verify** —— 展示完整 TOML 或 diff 并**等显式批准**才写；创建 `_bmad/custom/`（如缺）并写入；然后验证 schema 与生效输出：

   ```bash
   uv run "{project-root}/_bmad/scripts/resolve_customization.py" --skill "<install-path>" --project-root "{project-root}" --check
   uv run "{project-root}/_bmad/scripts/resolve_customization.py" --skill "<install-path>" --project-root "{project-root}" --key <agent-or-workflow>
   ```

   修掉任何 `errors[]` 或意外合并结果；resolver 不可用时手工检查 `<skill>/customize.toml`、`rules.toml` / `rules.user.toml` 的匹配条目、`<skill>.toml` / `<skill>.user.toml`（含 linked worktree 里缺失时的只读主 checkout `*.user.toml` 回退）。最后总结改了什么、文件在哪（团队文件要提交），并等你确认。

## 迁移：deprecated 或改名的 skill

- `bmad setup` 会**提议删除仍装着的退役 skill**，并为改名的 skill 迁移 customization 文件。
- 手工迁移时：读替代 skill 的 `customize.toml`，**只搬匹配的 key**（如 `activation_steps_*`、`persistent_facts`、`on_complete`、`review`）到 `_bmad/custom/<target-skill>.toml` 或 `.user.toml`，丢掉已退役的 key，确认 diff，再按第 6 步验证。
- v7.3 的两个活例子：`bmad-build` / `bmad-build-auto` 已 deprecated 为 `bmad-agent-dev`（Amelia）的兼容别名；`bmad-deep-recon` 的旧 override key 要搬——`workflow.research_template` → `workflow.report_template`、`codebase_file_budget` → `file_budget`、`codebase_history_budget` → `history_budget`，并删掉 `output_format` / `html_theme` / `audience` / `research_types`（报告一律 Markdown）。

## 改之前先测

让 `bmad-eval` 把你的生效设置与团队默认或一条待议改动做对比。纯检查就能解释 masking 与重复指令，不必跑模型；要行为对比就带上"必须变好的用例"和"必须不变的邻近用例"，看完配对结果再让 `bmad-customize` 落盘。schema 校验本身**证明不了**选中的分支会跑、或结果会更好。

## 与 vault 已有 skill / concept 的关系

| vault 已有 | BMad Customize 的同源 |
|---|---|
| [[skills/claude-code-settings]] | 多层 TOML override 栈 ≈ 多级 settings 作用域 |
| [[concepts/mcp-server-protocol-quirks]] | "team vs user" 两层切分与 `-s user` 同源；`knowledge_sources` / `artifact_destinations` 的 `mcp` / `cli` / `path` / `url` / `host` kind 同源 |
| [[concepts/claude-code-hooks-lifecycle]] | `activation_steps_prepend` / `append` 与 `on_complete` = hook 的人格化版本 |
| [[concepts/agent-operating-system]] | Customization = AOS 五层中 "Knowledge Base" + "ADR Memory" 的落地 |

## 与"party 自建"的区别

| Customize | Party 自建 |
|---|---|
| 改 shipped skill 的**默认行为** | 创建**新 cast** 的 personas |
| 改的是同一 skill | 改的是 cast 组成 |
| 通过 `bmad-customize`（或让 `bmad` 路由） | 通过让 `bmad-party-mode` 建 / 改一个 party |
| 影响所有用户（team 层）或仅个人（user 层） | 仅该 party |

## Related

- [[entities/bmad-method]] — 框架本体
- [[entities/bmad-named-agent]] — 定制目标
- [[concepts/bmad-named-agent-architecture]] — 三腿凳中的 Customization 腿
- [[skills/bmad-install-and-setup]] — 安装后立即定制
- [[entities/bmad-party-mode]] — 最常被定制的 skill
