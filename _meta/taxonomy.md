# Tag Taxonomy — Controlled Vocabulary

Canonical tag list for this vault. Max 5 tags per page (excluding `visibility/` system tags). All tags lowercase and hyphenated.

## Rules

- **Max 5 tags per page** — choose the most relevant; drop peripheral ones
- **Lowercase and hyphenated** — `core-data` not `CoreData` or `core data`
- **Prefer broad over narrow** — `networking` not `tcp-ip-layer-4`
- **Canonical over alias** — always use the canonical form listed here
- **One canonical row per tag** — a tag is defined exactly once, in exactly one section. Duplicate rows make normalization depend on which one a script happens to read first.
- **No alias cycles** — if `A` lists `B` as an alias, `B` must never list `A`. Related-but-distinct concepts get their own canonical row instead (e.g. `memory` vs `arc`, `cli` vs `shell`).
- **Aliases point at synonyms, not narrower terms** — mapping a specific thing onto a broader tag (a vendor name onto a category like `llm`) destroys the distinction that made the tag worth having. Prefer a distinct canonical, or accept the loss explicitly in the cleanup table below.

## Cohesion Policy

Hub / umbrella tags are discovery facets, not cohesion-bearing topic clusters. Their pairwise cohesion may legitimately stay below `0.15`; do not add links solely to satisfy that metric. Cohesion checks apply to narrow domain tags and project/product anchor tags.

Hub tags: `github`, `open-source`, `programming`, `design-patterns`, `cli`, `debugging`, `workflow`, `ai-agents`, `performance`, `system-architecture`, `ios`, `mcp`, `security`, `llm`, `claude-code`, `swiftui`.

---

## Domain Tags

### iOS / Apple Platform

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `ios` | `iOS`, `iPhone` | iOS development, apps, platform |
| `swift` | — | Swift programming language |
| `swiftui` | — | SwiftUI framework |
| `swiftdata` | — | SwiftData persistence framework |
| `core-data` | `coredata` | Core Data persistence |
| `cloudkit` | — | CloudKit sync and storage |
| `xcode` | `ide`, `simulator`, `playground` | Xcode IDE and toolchain |
| `xcode-cloud` | — | Xcode Cloud CI/CD |
| `app-store` | `publishing`, `testflight` | App Store / TestFlight |
| `app-architecture` | `mvvm`, `mvc`, `viper`, `mvp` | Client/app architecture patterns (iOS/SwiftUI/frontend) |
| `networking` | `urlsession`, `alamofire`, `rest` | iOS networking |
| `concurrency` | `async-await`, `gcd`, `dispatchqueue`, `operation`, `multithreading` | Concurrency and threading — the actor model has its own tag |
| `persistence` | `sqlite`, `userdefaults` | Local storage and persistence |
| `animation` | — | UI animation |
| `navigation` | — | App navigation patterns |
| `state-management` | `state-machine`, `observed-object` | State management patterns |
| `media` | `audio`, `music`, `camera`, `photography`, `media-asset` | Media handling |
| `sideload` | `feather` | App sideloading tools |
| `weatherkit` | — | WeatherKit framework |

### Web / Frontend

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `react` | `react-hook`, `hooks` | React framework and ecosystem |
| `typescript` | — | TypeScript language |
| `javascript` | `event-loop`, `async`, `closures` | JavaScript language |
| `browser` | `chrome`, `webkit`, `WebKit`, `Chrome` | Browser internals and APIs |
| `chrome-extension` | `manifest-v3`, `content-script`, `service-worker`, `sidepanel` | Chrome extension development |
| `zustand` | — | Zustand state management |
| `antd` | — | Ant Design component library |
| `f2e` | `frontend` | Frontend development (general) |
| `vue` | `vue3` | Vue.js framework |
| `performance` | `http-cache`, `cookie`, `localstorage` | Web performance |
| `design-system` | `theming`, `ui-pattern`, `declarative-ui` | Design systems — distinct from `ux` |
| `webrtc` | `sip`, `jssip` | Real-time communication |
| `ux` | — | UX / interaction design — distinct from `design-system` |
| `design-patterns` | `architecture` | Software design patterns (GoF, etc.) |
| `nestjs` | — | NestJS framework |
| `pwa` | — | Progressive Web Apps |
| `markdown` | — | Markdown language/tooling |
| `templates` | — | Templating systems (Templater, go-template) |

### General Programming

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `programming` | `software` | General programming concepts |
| `rust` | — | Rust programming language |
| `system-architecture` | `distributed`, `backend-architecture` | System/backend/distributed architecture (services, queues, monorepo) |
| `model-architecture` | `network-architecture` | ML/neural-network model architecture (MoE, transformer blocks, etc.) |
| `codebase-structure` | `source-tree`, `project-layout` | Repository/source-tree organization |
| `git` | — | Git version control |
| `debugging` | `bugfix`, `Bugfix` | Debugging and bug fixes |
| `type-system` | — | Type system concepts |
| `memory` | `reference-counting` | Memory management — ARC has its own tag |
| `network-protocol` | — | Specific network protocols (PTP, NTP, etc.) — narrower than `networking` |
| `time-sync` | — | Time synchronization protocols and concepts |
| `security` | `permission`, `permissions`, `certificate`, `parental-control`, `rbac` | Security and privacy concepts |
| `ptp` | `precision-time-protocol` | Precision Time Protocol (IEEE 1588) — book-cluster anchor |
| `ieee-1588` | `1588` | IEEE 1588 standard — pairs with `ptp` |
| `distributed-systems` | — | Distributed systems concepts |
| `protocol-design` | — | Protocol design patterns and analysis |
| `api-design` | — | API design patterns |
| `auth` | — | Authentication / authorization |
| `oauth` | — | OAuth protocol |
| `settings` | — | Configuration / settings management |
| `extensibility` | — | Plugin systems, addon patterns |
| `actor` | — | Actor model (Swift, Akka) — one form of `concurrency` |
| `arc` | — | ARC (Automatic Reference Counting) — one form of `memory` |
| `linux` | — | Linux platform |
| `open-source` | — | Open-source projects and topics |
| `hardware` | — | Hardware concepts (GPU, network, devices) |
| `stanford` | — | Stanford University courses/research |
| `workflow` | — | Workflow design — distinct from `automation` and `workflow-automation` |
| `semiconductor` | — | Semiconductor industry / chip design |
| `geopolitics` | — | Geopolitical context (AI competition, etc.) |
| `workflow-automation` | `low-code`, `no-code` | Workflow automation platforms (n8n, Zapier, Make) — the platform category, distinct from `workflow` (design) and `automation` (general) |
| `serverless` | — | Serverless / edge-function architecture |
| `cloudflare` | — | Cloudflare platform (Pages/Workers/R2/KV/D1) |
| `image-hosting` | — | Self-hosted image hosting /图床 |
| `n8n` | — | n8n workflow-automation platform (entity cluster anchor) |

### Web3 / Naming

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `dns` | `nameserver`, `resolver` | DNS resolution, record types, authoritative servers — both the protocol and debugging it |
| `web3` | `blockchain`, `crypto` | On-chain identity, naming, and self-custodial data |
| `solana` | `sol` | Solana chain and its ecosystem (SNS, programs, wallets) |

### AI / LLM

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `llm` | `AI` | Large language models — the broad category; vendors carry their own tags (`chinese-ai`) |
| `claude-code` | `Claude` | Claude Code tool and features |
| `prompt-caching` | — | Prompt caching techniques |
| `token-optimization` | — | Token usage optimization |
| `automation` | — | Automation and workflows — distinct from `workflow` and `workflow-automation` |
| `prompt-engineering` | — | Prompt engineering techniques and patterns |
| `ai-tools` | — | AI-powered tools (Cursor, Copilot, Fabric, etc.) |
| `ai-integration` | — | Integrating AI into products / workflows |
| `alignment` | — | Model alignment (SFT, RLHF, DPO, RLVR) |
| `chinese-ai` | — | Chinese AI companies / models (Qwen, DeepSeek, Kimi, GLM) |
| `large-scale-model` | — | Large-scale (multi-hundred-billion+) model references |
| `interpretability` | — | Mechanistic interpretability, model understanding |
| `algorithm` | — | Algorithm-level LLM concepts (not generic algorithms) |
| `mcp` | — | Model Context Protocol servers and tools |
| `career` | — | Career-related pages (LLM career paths, hiring) |
| `course` | — | Educational course references |
| `ai-coding` | `ai-tooling` | AI-assisted coding workflows (DESIGN.md, Claude Code as coder, Stitch) |
| `ai-agents` | `ai-agent`, `agentic-workflow`, `agent-architecture` | AI agent orchestration / multi-agent systems |
| `deep-learning` | — | Neural-network fundamentals (transformer, scaling laws, MoE, instruction tuning) |
| `stitch` | `google-stitch`, `google-labs` | Google Stitch AI design tool cluster |

### DevOps / Tooling

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `macos` | `mac`, `macOS` | macOS system and tools |
| `cli` | `CLI`, `terminal` | Command-line tools — distinct from `shell` |
| `tools` | — | Development tools |
| `homebrew` | `Homebrew`, `Brew Update` | Homebrew package manager |
| `tmux` | — | tmux terminal multiplexer |
| `sublime` | — | Sublime Text editor |
| `dotfiles` | — | Dotfile management and configuration |
| `chezmoi` | — | chezmoi tool specifically |
| `stow` | — | GNU Stow tool |
| `github` | — | GitHub-specific pages |
| `zsh` | — | Zsh shell |
| `shell` | — | Shell scripting and configuration — distinct from `cli` |

### Retro Gaming / Hardware

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `game` | `gaming` | Games and gaming |
| `nintendo` | — | Nintendo platforms and games |
| `nds` | `NDS` | Nintendo DS family — DSi is a distinct console and has its own tag |
| `ique` | — | iQue Player (Chinese Nintendo) |
| `retro-gaming` | `emulator`, `neo-geo`, `neogeo`, `NEOGEO`, `MAME`, `download-play`, `pictochat` | Retro gaming and emulation |
| `fire-emblem` | `Fire-Emblem` | Fire Emblem game series |
| `flashcard` | `R4`, `DSTWO` | DS flashcard hardware |
| `handheld` | `virtual-pet` | Portable gaming hardware — the broader `hardware` tag stays separate |
| `dsi` | — | Nintendo DSi specifically — a distinct console within the NDS family |

### Business / Work

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `call-center` | `phonebar`, `sensorsdata` | Call center systems |
| `fintech` | — | Financial technology |
| `analytics` | — | Analytics and tracking |

### Personal / Life

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `travel` | `日本` | Travel notes |
| `book` | — | Books and reading |
| `personal` | `diary` | Personal notes |
| `photography` | — | Photography |
| `productivity` | — | Personal productivity, workflows, GTD, time management |

### Project / Product Clusters

项目 / 产品锚点。一个工具或框架在 vault 里长出 3 页以上的知识簇时给它一个 canonical 标签，让整个簇可被一次检索捞出来。**不加别名为「更窄的技术概念」** —— `fivr`、`undervolt` 与 `throttlestop` 是三个不同层次的东西，各自独立。

| Canonical | Aliases | Usage |
|-----------|---------|-------|
| `bmad-method` | — | BMAD method agent 框架簇 |
| `omo` | `oh-my-openagent` | oh-my-openagent agent 框架簇 |
| `figwright` | — | Figwright Figma MCP server 簇 |
| `openlore` | — | OpenLore 静态分析知识图谱簇 |
| `treehouse` | — | treehouse git worktree 池簇 |
| `open-codesign` | — | open-codesign 设计 agent 簇 |
| `darwin-skill` | — | Darwin Skill 优化器簇 |
| `cordis` | — | Cordis agent 框架簇 |
| `agent-teams` | — | Claude Code Agent Teams 功能簇 |
| `throttlestop` | — | ThrottleStop 调优簇（与 `fivr` / `undervolt` 并列，不互相归并） |
| `gpakosz` | — | gpakosz/.tmux 配置簇 |
| `dayfold` | — | DayFold iOS 项目簇 |
| `t3-code` | `t3code` | T3 Code 编码 agent 控制平面簇 |

---

## Type Tags

| Tag | Usage |
|-----|-------|
| `daily` | Daily journal entries |
| `clippings` | Saved web clippings |
| `excalidraw` | Excalidraw diagrams |
| `undone` | Incomplete notes |
| `glossary` | Glossary / reference entries |
| `report` | Reports and summaries |
| `reference` | Reference / lookup pages (broader than `glossary`) |
| `research` | Research synthesis pages |
| `concept` | Concept-level pages (alias for `concepts/`) |
| `entity` | Entity-level pages (alias for `entities/`) |
| `source` | Source-material pages (alias for `sources/`) |
| `synthesis` | Cross-cutting synthesis pages (alias for `synthesis/`) |
| `skill` | How-to pages (alias for `skills/`; `skills` normalizes to this) |
| `consolidation` | wiki-lint consolidation reports |
| `education` | Educational resources / courses |

---

## System / Vault Tags

| Tag | Usage |
|-----|-------|
| `links` | Link collections |
| `maintenance` | Vault maintenance records |
| `vault-health` | Vault health reports |
| `linking` | Cross-linking operations |

---

## Tags Needing Cleanup

These tags were found in the vault but need normalization:

| Found | → Use Instead | Notes |
|-------|--------------|-------|
| `iOS` | `ios` | Lowercase |
| `NDS` | `nds` | Lowercase |
| `DSTWO` | `flashcard` | Use category tag |
| `R4` | `flashcard` | Use category tag |
| `Fire-Emblem` | `fire-emblem` | Normalize |
| `NEOGEO` | `retro-gaming` | Too specific |
| `MAME` | `retro-gaming` | Too specific |
| `mac` | `macos` | Use canonical |
| `macOS` | `macos` | Use canonical |
| `CLI` | `cli` | Lowercase |
| `Chrome` | `browser` | Use category tag |
| `WebKit` | `browser` | Use category tag |
| `AI` | `llm` | Use canonical |
| `Claude` | `claude-code` | Use canonical |
| `Deepseek` | `chinese-ai` | Vendor tag — `llm` is too broad, `chinese-ai` already names DeepSeek |
| `Bugfix` | `debugging` | Use canonical |
| `Feather` | `sideload` | Use category tag |
| `Homebrew` | `homebrew` | Lowercase |
| `#vibe-coding` | — | Remove `#` prefix |
| `标签1`, `标签2` | — | Remove placeholder tags |
| `it` | — | Too generic, remove |
| `develop` | `programming` | Use canonical |
| `mobile` | `ios` | Use platform tag |
| `configuration` | — | Remove; use the relevant domain tag or `settings` |

---

## Migration Guide

When normalizing tags, apply these renames:

```
iOS → ios
NDS → nds
DSTWO → flashcard
R4 → flashcard
Fire-Emblem → fire-emblem
NEOGEO → retro-gaming
MAME → retro-gaming
mac → macos
macOS → macos
CLI → cli
Chrome → browser
WebKit → browser
AI → llm
Claude → claude-code
Deepseek → chinese-ai
Bugfix → debugging
Feather → sideload
Homebrew → homebrew
#vibe-coding → (remove # prefix, keep as vibe-coding or drop)
标签1 → (remove)
标签2 → (remove)
it → (remove)
develop → programming
mobile → ios
ide → xcode
simulator → xcode
playground → xcode
publishing → app-store
testflight → app-store
frontend → f2e
sqlite → persistence
hooks → react
ai-tooling → ai-coding
ai-agent → ai-agents
agentic-workflow → ai-agents
agent-architecture → ai-agents
google-stitch → stitch
google-labs → stitch
low-code → workflow-automation
no-code → workflow-automation
skills → skill
oh-my-openagent → omo
```

> **模板例外**：`buckets/templates/` 下的 `标签1`/`标签2`/`关键字1` 是博客模板的填充占位符（配合 Templater `{{title}}` 等），**不是知识页 tag，tag 治理时跳过**。同理 `_meta/`、`Clippings/`、`.obsidian/` 不纳入 tag 审计。
