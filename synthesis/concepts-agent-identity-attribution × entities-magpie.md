---
title: "Agent 身份归因（谁在发这个请求） × magpie"
category: synthesis
tags: [llm, ai-agents, ai-tools, settings, synthesis]
sources: ["[[concepts/llm-gateway-routing-modes]]", "[[concepts/mcp-server-protocol-quirks]]", "[[skills/magpie-usage]]"]
summary: "magpie 的零侵入接线与可信归因是同一根滑杆的两端：判定链越可靠的一级越要求改客户端配置；而检测归因错误的仪表（agent 侧记账）本身出自归因层。"
provenance:
  extracted: 0.2
  inferred: 0.7
  ambiguous: 0.1
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-18
created: 2026-12-18T02:05:19Z
updated: 2026-12-18T02:05:19Z
---

# Agent 身份归因 × magpie

## The Connection

- [[concepts/agent-identity-attribution]]：网关必须先判定「这条请求是谁发的」，判定链按 路径 → token → User-Agent → 兜底 退化；客户端会谎报身份（Codex 自称 Claude Code、npm 包名当 clientInfo、上游平台转发），所以归因错误**不报错、只记错账**。
- [[entities/magpie]]：把多家订阅聚成一个池，以 OpenAI / Anthropic / Gemini 兼容端点暴露给**每一个** agent；一条命令接线、MCP router 只写一条 `magpie` 条目、Library 把指令统一写进每个 agent；价值随「agent 数 × provider 数 × 账号数」超线性增长。

A 讲**怎么判**，B 讲**为什么必须判**（池化让 N 个 agent 共用一个本地端点）。并排看时，A 里那条「退化链」其实是一份代价清单——每一级的可靠性都是用 B 最想替用户省掉的东西换来的。

## Where They Co-occur

| 页面 | 它同时链接两页时说了什么 |
|---|---|
| [[concepts/llm-gateway-routing-modes]] | 归因是路由与计费的输入；路由侧的硬约束是会话粘性——缓存还值钱时对话不能换账号 |
| [[concepts/mcp-server-protocol-quirks]] | 同构命题：协议表面声明的东西不能当事实，事实要从副作用痕迹里读 |
| [[skills/magpie-usage]] | 常见坑「用量记到错的 agent 名下」，处理是给该 agent 单独的 key 或 `/agent/<id>/v1` 路径 |

三页各握一角：路由页握着**身份的下游后果**，MCP 页握着**判据本身不可信**，usage 页握着**已知的补救动作**。单独看每一角都成立，拼起来才看得出补救动作的方向与产品定位相反。

## Cross-cutting Insight

**洞见一：判定链的可靠性排序，就是接入摩擦的排序。** A 把四级链描述成「退化」：路径最可靠、token 次之、UA 最不可靠。换成摩擦视角重排，同一个顺序变成——路径级要为每个 agent 改写 base URL，token 级要为每个 agent 发一把独立 key，UA 级零配置但可伪造，而兜底级是「给它一条把 id 写进路径的地址」，也就是**退回最可靠也最贵的那一级**。于是 magpie 引以为傲的零侵入接线（一条命令、MCP 只写一条、读现成登录文件）与可信归因是同一根滑杆的两端：可信度只能靠往客户端里塞配置买回来^[inferred]。usage 页给的补救（单独 key 或 `/agent/<id>/v1`）正是把滑杆往摩擦那一端拨。

**洞见二：粘性要的身份粒度，归因链给不了。** 路由页的粘性是「对话留在答复过它的账号上」，这是**会话**粒度；归因链（路径 / token / UA）产出的是**主体**粒度——一个 agent 一个身份。错配有两个方向：一个封装器把多个会话塞进同一个 agent 身份（OpenBot 把 endpoint 封给 OpenCode 那类），记账与粘性会被同时抹平；同一个会话跨越两个 UA（上游平台转发），粘性会断，而记账只是换个名字^[inferred]。A 页里被当作「拆穿谎言」手段的厂商私有 turn 头（`x-codex-window-id` / `x-codex-turn-metadata`），恰好是唯一同时携带主体与会话两种结构信息的信号——所以「允许私有头插队」不只是防伪技巧，它是把两种身份粒度接起来的唯一桥梁^[inferred]。

**洞见三：检测归因错误的唯一仪表，是归因自己的产物。** A 说归因错误不报错只记错账；路由页说换号丢缓存同样不报错、只是把成本抬回去；usage 页说该盯的是 Usage 页的缓存命中率、每 agent 成本、上下文占用。三者合起来是一个闭环：**你只能用归因层产出的账，去发现归因层的错**^[inferred]。要打破它只能引入带外信号：`magpie quota` 看到的账号侧剩余额度是厂商侧事实，不经过 agent 归因；「账号侧消耗」与「agent 侧记账之和」长期对不上，就是归因在漏或在重^[inferred]。

## Tensions and Trade-offs

- **摩擦 vs 可信**：每提高一级归因可信度，就要恢复一份「每个 agent 单独配置」——正是 magpie 想替用户消掉的东西。默认档（UA）换来零摩擦与可伪造，是产品定位的必然结果，不是实现缺陷^[inferred]。
- **默认配置下 token 级可能根本不分身**：A 页写 token 级是「本地 token `magpie`，或每 agent 的 `magpie-<agent>`」——若默认装完所有 agent 共用同一把本地 token，token 级就退化成「任意 agent」，默认归因实际只剩 UA 与兜底^[inferred]。
- **私有头插队 vs 兼容端点路线**：优先信任厂商私有头，等于让身份层依赖各家的私有约定；这与 magpie 靠「OpenAI / Anthropic / Gemini 兼容端点」吃下生态的路线相反^[inferred]。
- **归因错位会落到路由**：按余额 / 用量选账号的策略（`smart` / `usage` / `pace`）读的是被归因污染过的消耗数据，因此归因错误不只是记账视图脏，还可能让 failover 在错误的账号上触发^[inferred]。
- **路径级到底可不可伪造**：A 页同时说「路径最可靠（是网关自己拼的）」和「兜底是给 agent 一条把 id 写进路径的地址」——前者暗示网关侧保证、客户端改不了，后者暗示地址要写进客户端配置、客户端可以改^[ambiguous]。这决定了「最可靠的一级」是否真的可靠，现有 vault 材料判不了。
- **粘性与换号策略谁优先**：`rotate` / `usage` 鼓励每轮换号，粘性却是硬约束；两者在什么条件下切换、归因错位是否会被粘性层当成「新会话」而放行换号，路由页没有说明^[ambiguous]。
- **辅助请求与主对话混在一个身份下**：路由页说 Codex 的 titles / descriptions / summaries / predictions 是独立于主对话的辅助请求、不应与主对话抢账号；但在归因层它们与主对话是同一个主体，于是「每 agent 成本」天然是两条经济属性不同的流的混合^[inferred]。

## Strongest Objection

**反对意见**：把归因可信度说成「被产品哲学锁死的结构性上限」是过度理论化。理由有三：(1) magpie 的真实资源在**账号侧**（订阅配额），归因错误只污染 agent 侧的分析视图，不改变厂商侧消耗，经济后果可能很小；(2) A 页列的三类撒谎姿势都已被别名表 + 私有头覆盖，说明这是可收敛的工程维护，不是不可解的矛盾；(3) 滑杆是可调的——用户随时可以给某个 agent 单独发 key，零摩擦是默认值而不是枷锁。换句话说，如果账号侧消耗与 agent 侧记账长期对得上、且没有归因错位触发错误 failover 的案例，本页洞见一就退化为「一个用户可以随手关掉的选项」，而不是结构性约束。

> test: 在 `docs/subsystems/gateway-routing.md` 与 `docs/subsystems/claude-subscription-bridge.md` 中检索 `agentOf`、`/agent/`、`magpie-` 前缀 token 的写入方——若每 agent 的独立 key / 路径都必须由 `magpie claude` / `magpie codex` 这类接线命令写进客户端配置（客户端零改动时只剩 UA 可用），洞见一成立；若存在一条不改客户端配置即可绑定可信身份的通道（例如网关按本机已登录账号或进程凭证反查），本页被推翻。

## Open Questions

- 兜底那一级（给 agent 一条带 id 的路径）实际命中率有多高？如果绝大多数 agent 都停在 UA 级，说明默认档的风险是常态而非例外。
- 别名表由谁维护、随生态漂移的速率是多少？magpie 曾一天发 170 多个版本，别名表跟不上的窗口有多长？
- 会话粒度身份现在靠什么实现？如果粘性键也来自 UA / token，归因错位会直接打穿粘性（洞见二加强）；如果来自厂商侧 run id，洞见二要弱化。
- `magpie quota` 的账号侧剩余与 Usage 的 agent 侧记账之间，是否有现成的对账视图？没有的话，洞见三的带外校验只能靠人工。

## Related

- [[concepts/agent-identity-attribution]] — 判定链与三类撒谎姿势
- [[entities/magpie]] — 池化网关宿主
- [[concepts/llm-gateway-routing-modes]] — 身份的下游：会话粘性与五种策略
- [[concepts/mcp-server-protocol-quirks]] — 同构命题：声明不可信，事实读痕迹
- [[skills/magpie-usage]] — 补救动作（单独 key / `/agent/<id>/v1`）
- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] — 同一实体的另一条张力（统一接线 vs 工具专业化）
