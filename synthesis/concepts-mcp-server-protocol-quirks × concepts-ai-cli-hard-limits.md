---
title: "MCP 作用域陷阱 × AI CLI 调用硬限制"
category: synthesis
tags:
  - mcp
  - llm
  - ai-tools
  - debugging
  - synthesis
sources:
  - "[[concepts/mcp-server-protocol-quirks]]"
  - "[[concepts/ai-cli-hard-limits]]"
  - "[[concepts/nlm-artifact-id-required-for-download]]"
  - "[[concepts/nlm-studio-create-source-scoping]]"
  - "[[concepts/auth-status-semantics]]"
created: 2026-11-11T08:53:14Z
updated: 2026-11-11T08:53:14Z
summary: "三个工具面共享同一失效结构：省略参数＝接受一个未写进文档的默认值，而「成功」信号只证明控制平面成功，不证明数据平面正确。防御是显式传参 + 校验产物身份。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.55
provenance:
  extracted: 0.55
  inferred: 0.4
  ambiguous: 0.05
relationships:
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: derived_from
  - target: "[[concepts/ai-cli-hard-limits]]"
    type: derived_from
  - target: "[[concepts/nlm-artifact-id-required-for-download]]"
    type: derived_from
  - target: "[[concepts/nlm-studio-create-source-scoping]]"
    type: related_to
  - target: "[[concepts/auth-status-semantics]]"
    type: related_to
---

# MCP 作用域陷阱 × AI CLI 调用硬限制

## The Connection

三页各自记录了一个「工具明明说成功，结果却不对」的案例，表面分属不同产品，结构完全同构：

| 案例 | 省略/误用的参数 | 未声明的默认值 | 成功信号 | 真实结果 |
|---|---|---|---|---|
| [[concepts/mcp-server-protocol-quirks]] | `claude mcp add` 的 `--global` | 默认写入项目级 `projects.<path>.mcpServers` | 命令退出 0，配置已写入 | 只在当前目录生效，别处「根本没有这个 server」 |
| [[concepts/ai-cli-hard-limits]] | `--yes` 的取值、`--output json` | flag 形态不统一（裸传 vs `=true`） | **HTTP 200** + 错误藏在 `error.message` | 脚本以为成功，实际未执行 |
| [[concepts/nlm-artifact-id-required-for-download]] | `artifact_id` | 「取最新」的排序逻辑不可靠 | `studio_create` 成功返回新 ID | 下载到 v1，与上次 byte-identical |
| [[concepts/nlm-studio-create-source-scoping]] | `source_ids` | 使用 notebook 内**全部**来源 | `pending_confirmation` → `confirm=True` 成功 | 产物混入了本应排除的来源 |

四行的共同点不是「工具有 bug」，而是：**可选参数不是可选的，它是一个没有写进文档的决策；而工具的「成功」只覆盖控制平面** ^[inferred]。

## Where They Co-occur

- **Claude Code 的 MCP 配置**：作用域页与 `auth-status-semantics`、`mcp-multi-tool-installer`、`claude-code-mcp-auth-patterns` 反复出现在同一条安装/排障路径上。
- **NotebookLM 的两个 gotcha**：`nlm-artifact-id` 与 `nlm-studio-scoping` 来自同一次调试会话，彼此交叉引用。
- **CLI 包装层**：`ai-cli-hard-limits` 把 mmx 的 flag 语义与「SDK 之上再包一层 CLI」的通用问题并列。

## Cross-cutting Insight

**「成功」是控制平面的属性，「正确」是数据平面的属性；两者之间没有默认的连接。**

- `claude mcp add` 成功 ⇔ 配置文件被写了；它不说明写到了哪一层。
- HTTP 200 ⇔ 请求被接收；它不说明模型/接口是否执行了你要的动作。
- `studio_create` 成功 ⇔ 有一个新 artifact 被创建；它不说明 `download_artifact` 会取到它。

所以正确的验证点不在调用返回处，而在**产物身份**处：

| 场景 | 该验什么 |
|---|---|
| MCP 注册 | `claude mcp list` 在**目标目录**里能否看到它（作用域），而不是命令是否返回 0 |
| CLI 调用 | 解析 `--output json` 的 `error.message`，并校验产物（文件存在、尺寸、hash） |
| 产物下载 | 比对 `artifact_id` 或内容 hash，而不是「下载成功」 |
| 内容生成 | 用 `source_ids` 划定硬边界；`custom_prompt` 只能引导，**不能排除**来源 |

这也是「显式传参」在这类场景里压倒「简洁」的原因：一次多余参数的代价是几行脚本，一次静默错误的代价是一轮返工 + 一个被污染的知识库。

## Tensions and Trade-offs

- **简洁 vs 可验证**：默认值让 90% 的调用更短，却让剩下 10% 的失败无法从返回值看出来。工具作者倾向默认值，agent 用户需要显式值。
- **严格校验 vs 调用次数**：每次下载都先 `studio_status(include_details=True)` 再取 ID，多一次往返；省掉它，就可能拿回上一次的文件。
- **文档 vs 实测**：[[concepts/ai-cli-hard-limits]] 的经验值是「agent 场景下 SKILL.md 约 30% 的内容要靠实测补全」。这意味着任何「按文档写」的自动化都天然带一个未验证的余量。

## Strongest Objection

**这可能只是四个互不相关的实现缺陷，抽象成「隐式默认值模式」有过拟合风险。** 反例方向很明确：一个设计良好的 CLI 会让默认值可查询（`--help` 显示 default）、让成功信号携带结果（返回创建的资源 ID 而不只是 200）。若绝大多数工具已经这样做，那么本页描述的只是少数落后工具的共性，而不是一个结构性规律 ^[inferred]。

> test: 另取 3 个未参与本页推导的 MCP server / CLI（例如一个数据库 CLI、一个图像 API CLI、一个文档转换器），在省略所有可选参数的情况下各执行一次，检查是否出现「返回成功但产物与预期不符」。若 0/3 复现，本页应降级为「个别工具的默认值缺陷清单」；若 ≥2/3 复现，模式成立。

## Open Questions

- MCP 协议本身能否要求 server 在省略可选参数时回显「本次使用的默认值」？
- `artifact_id` 的「取最新」在 NotebookLM 的 API 里到底是按什么排序？创建时间、还是列表插入顺序？
- 能否写一个通用的「调用后验」wrapper：从返回值里抽取资源 ID，再独立查询一次确认状态？

## Related

- [[concepts/mcp-server-protocol-quirks]] — MCP 注册的作用域语义
- [[concepts/ai-cli-hard-limits]] — CLI flag 与 HTTP 200 的陷阱
- [[concepts/nlm-artifact-id-required-for-download]] — 可选 ID 的静默错配
- [[concepts/nlm-studio-create-source-scoping]] — source_ids 与 prompt 的边界区别
- [[concepts/auth-status-semantics]] — 同一条思路：区分「确实坏了」与「无法判断」
