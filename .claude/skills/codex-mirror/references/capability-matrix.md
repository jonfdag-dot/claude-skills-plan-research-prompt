# Capability Matrix — full cross-reference, false equivalences, limits & advantages

The authoritative reference behind the quick map in `SKILL.md`. Read the row you need. Source research date 2026-07-21; instruction loading, invocation and concurrency rows rechecked 2026-10-02 against official docs and installed Claude 2.1.287 / Codex 0.160.0. Other version-sensitive rows still require inspection before use. Claude loaded-set details belong in [the editor reference](../../agents-markdown-editor/references/loaded-set.md); this matrix records their translation consequences.

## The 10 high-risk false equivalences (memorize these)

These are the wrong turns that produce a twin that *looks* paired but silently breaks:

1. `CLAUDE.md` and `AGENTS.md` have different discovery/override semantics (concatenate vs one-file-per-dir; append vs replace).
2. `.claude/settings.local.json` has **no exact Codex counterpart**.
3. `.claude/commands/` does **not** map to `.codex/commands/` — current Codex uses skills.
4. `.claude/skills/` maps to `.agents/skills/`, **not** `.codex/skills/` (`.system`-only).
5. Claude `.claude/rules/*.md` are **prompt** rules; Codex `.codex/rules/*.rules` are **shell** policy. They are not the same concept.
6. Claude hook handlers and Codex hooks are **not payload-compatible**.
7. Claude plugin packages can include components (custom agents, LSP, monitors) that current Codex plugin packaging does not expose as equivalents.
8. Internal cache/state folders must **never** be mirrored (exclude by type, not filename).
9. Legacy Codex `[profiles.<name>]` inline syntax is treated as obsolete in favor of separate profile files — but a working installed config is not rewritten on that basis alone.
10. Hard enforcement must live in hooks, sandbox, permissions, MCP authorization, and command rules — **not** in instruction Markdown.

## Full capability matrix

Legend: **1:1** native w/ minor path change · **Transform** native but schema/semantics differ · **Emulate** wrapper/convention · **Gap** no safe direct equivalent · **State** generated, do not mirror.

| Capability | Claude Code | Codex | Fidelity | Correct mirror action | Limitation / advantage |
|---|---|---|---|---|---|
| Global instruction file | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` | Transform | Claude canonical portable policy; reconcile Codex mirror and native differences | Codex checks `AGENTS.override.md` first; one global file |
| Project instruction file | `CLAUDE.md` / `.claude/CLAUDE.md`; conditional native `AGENTS.md` | `AGENTS.md` | Transform | Preserve local portable-policy ownership and inspect each loaded set | Claude AGENTS fallback and combined modes differ from Codex override/chain semantics; see the editor loaded-set reference |
| Local personal instructions | `CLAUDE.local.md` | `AGENTS.override.md` / profile | Emulate | Resolved shared + local into override | Override replaces same-dir AGENTS.md; no append |
| Nested instructions | On-demand when reading files below | Root→CWD chain, stops at launch CWD | Gap/Redesign | Root path sections, skills, or launch in subdir | Claude's on-demand nesting is stronger |
| Instruction precedence | Concatenates; closer text later | One file/dir; override replaces base | Transform | Test the resolved prompt, not filenames | Same words resolve differently |
| Instruction size | Loaded in full; concise advised | Capped by `project_doc_max_bytes` (32 KiB) | Transform | Split; validate truncation | Codex has an explicit byte cap |
| Path-scoped prompt rules | `.claude/rules/*.md` | none (`.rules` ≠ prompt) | Gap/Redesign | AGENTS path sections or skills | Codex `rules` means command policy |
| User settings | `~/.claude/settings.json` | `~/.codex/config.toml` | Transform | Field-by-field JSON→TOML | Schemas/precedence differ |
| Project settings | `.claude/settings.json` | `.codex/config.toml` | Transform | Trusted-project config | Ignored when repo untrusted |
| Project-local settings | `.claude/settings.local.json` | none | Gap/Emulate | CLI override / profile / gitignored config | Claude has a clearer local scope |
| Profiles | via settings/CLI | `~/.codex/<name>.config.toml` `--profile` | Codex adv. | Explicit overlays | Legacy inline `[profiles.*]` deprecated |
| Model defaults | JSON selectors | `model`, reasoning keys | Transform | Validate model names/reasoning values | Runtime/version dependent |
| Skills, project | `.claude/skills/<n>/` | `.agents/skills/<n>/` | 1:1 core / Transform meta | Share core; runtime metadata | `.codex/skills` is not canonical |
| Skills, user | `~/.claude/skills/` | `~/.agents/skills/` | 1:1 core | Symlink or compile | Keep user/repo scopes separate |
| Skill invocation | implicit / `/skill` | implicit / `$skill` / `/skills` | Transform | Document the delta | No arbitrary direct slash UX in Codex |
| Skill catalog scaling | runtime discovery | initial catalog defaults to 2% of context; 8,000-character fallback only when window unknown | Codex limit | Short discriminative descriptions; explicit `skills.max_context_tokens` capped at 10,000 tokens | Large libraries shortened/omitted initially; selected full skill bodies are separate |
| Skill metadata | frontmatter + component hooks | `agents/openai.yaml` | Transform / Codex adv. | Emit openai.yaml | Codex declares MCP deps, blocks implicit |
| Custom commands | `.claude/commands/*.md` → `/name` | deprecated prompts; use skills | Gap/Emulate | Explicit-only command skills | Invocation becomes `$name`/picker |
| Agents, user | `~/.claude/agents/*.md` | `~/.codex/agents/*.toml` | Transform | Compile YAML/MD→TOML | Fields not isomorphic |
| Agents, project | `.claude/agents/*.md` | `.codex/agents/*.toml` | Transform | Compile + validate inheritance | Codex agent = spawned-session layer |
| Built-in agents | Agent-tool behavior | `default`/`worker`/`explorer` + custom | Different | Map by job, not name | Custom name can override built-in |
| Agent tool restrictions | `tools`/permission fields | sandbox/approval/MCP/skill config | Transform | Use enforceable controls | Don't turn an allowlist into prose |
| Agent preloaded skills | frontmatter preload | Codex skill config/instructions | Transform | Resolve exact schema | Not all frontmatter ports |
| Agent memory | subagent `memory` | no guaranteed equivalent | Gap | Promote facts to skills/instructions | Do not claim parity |
| Agent-local hooks | hooks in frontmatter | config/plugin hook surfaces | Emulate/Gap | Agent-aware bridge or redesign | Lifecycle/scoping differ |
| Agent concurrency | task/subagent controls | `[agents] max_concurrent_threads_per_session/max_depth` | Transform | Inspect native limits; preserve configured policy | Concurrent spawned threads exclude the primary; unset capacity is runtime-selected and `max_threads` is a legacy alias |
| Hooks, registration | settings/skills/agents/plugins | hooks.json/config/plugins | Transform | Native registrations | All matching layers merge; command handlers start concurrently |
| Hook handler types | command/prompt/agent/HTTP/MCP-tool | command/MCP-tool supported; prompt/agent skipped | Transform/Gap | Verify payload, transport and failure semantics | Parsed metadata does not prove activation; see the dated hook playbook |
| Hook trust | settings/plugin trust | current-hash review/trust via `/hooks` | Codex adv./friction | Add trust-validation step after every hooks.json edit, including reordering | New or changed hooks are skipped until trusted; local `[hooks.state]` keys include the hook's position (`hooks.json:pre_tool_use:2:0`), so a moved entry needs review again |
| Hook failure | exit 2 or deny blocks; can't-start, timeout, other exit codes and invalid output continue unless a command/HTTP hook sets `onFailure: "block"` (2.1.295+) | exit 2 with stderr or deny output blocks; documented callback errors, timeouts and malformed responses do not block | Gap | A guard must deny on malformed input and missing dependencies itself | Default command timeout is 600 s (SessionEnd and Interrupt 1 s); matching handlers run concurrently |
| Hook payload | Claude event JSON/env | Codex event JSON | Gap w/o adapter | Version-tested bridge | Never assume field names |
| Hook coverage | broad lifecycle/tool matchers | lifecycle but not every tool path | Transform | Layer with sandbox/rules/MCP | Hooks alone ≠ full enforcement |
| Permissions | allow/ask/deny, modes, sandbox, hooks | profiles, sandbox, approval, rules, hooks | Transform | Rebuild from intent | Codex OS sandbox is a strength |
| Shell rules | Bash permission patterns | `rules/*.rules` `prefix_rule` | Partial | Safe literal prefixes only | Most restrictive match wins |
| File/network sandbox | Claude sandbox/permissions | OS-enforced sandbox/profiles | Codex adv. | Least-privilege profiles | Strong target-native capability |
| MCP project scope | `.mcp.json` | `[mcp_servers.*]` in trusted config | Transform | JSON→TOML, validate transport/auth | No root `.mcp.json` in Codex |
| MCP user/local scope | `~/.claude.json` | `~/.codex/config.toml` | Transform | Normalize servers/scopes | "local" scope differs |
| MCP tool approvals | permissions/hook matchers | config/approval/sandbox per-tool | Transform | Validate current schema | Never invent tool names |
| Plugins | `.claude-plugin/plugin.json` | `.codex-plugin/plugin.json` | Transform | Repackage supported components | Unavailable in Codex IDE ext |
| Plugin custom agents | supported component | not a current Codex component | Gap | Separate `.codex/agents` installer | No single-bundle parity |
| Plugin LSP/monitors | Claude components | no direct match | Gap | Claude-only or external service | Report explicitly |
| Plugin connectors/apps | MCP + integrations | connectors, MCP apps, browser | Codex adv. | Codex-specific metadata | Cross-surface ChatGPT/Codex |
| Scheduled task templates | not this primitive | Codex plugin component where supported | Codex adv. | Optional Codex delta | Availability varies |
| Plans | plan mode; `~/.claude/plans` | no canonical `.codex/plans` | Emulate | Central `~/llm-plan-links/<plan-folder>/` | Convention, not parity |
| Auto memory | per-repo + subagent memory | local memories / `/memories` | Transform concept | Never raw-sync; promote reviewed | Storage/update differ |
| Chronicle/screen context | none | optional Codex Chronicle | Codex adv. | Codex-only, opt-in | Privacy/availability |
| Scripts | user-owned arbitrary folders | user-owned arbitrary folders | 1:1 core | Neutral folder + adapters | Env vars/payloads differ |
| Binaries/helpers | `~/.claude/bin` | PATH / neutral bin | 1:1 convention | Move to neutral bin | Not a discovery surface |
| Cache | `cache/`, paste, plugin | Codex caches | State | Never mirror | Rebuild via runtime only |
| File history | edit snapshots | none required | State/Gap | Do not synthesize | Not capability config |
| Session transcripts | `projects/`, `sessions/` | history/session JSONL/logs | State | Never mirror | Sensitive, unstable schema |
| Background task state | `tasks/` | local/cloud task state | State | Never mirror | Operational, not config |
| IDE handshake | `.claude/ide` | Codex IDE ext state | State | Do not mirror | Separate clients |
| Browser bridge | Chrome native-host | Codex browser/computer-use | Redesign | Configure independently | Different architecture |
| Telemetry | telemetry folders/config | Codex logs/telemetry | State/Transform | Mirror policy, not data | Keep generated data separate |
| Authentication | runtime-managed creds | `auth.json` / keychain | State/Secret | Never copy | Re-authenticate independently |
| Config hot reload | many changes reload live | often needs new session/restart | Different | Validate after restart | Don't assume identical reload |
| CLI/IDE shared config | per-surface integrations | CLI+IDE share config layers | Codex adv. | Centralize supported settings | Plugins still IDE-unavailable |
| Record & Replay | none standard | demonstrate → draft a skill | Codex adv. | Use for Codex-native authoring | Generated skill still needs review |

## Codex limitations relative to Claude Code

1. No exact `settings.local.json` scope.
2. No arbitrary custom `/name` command; commands become `$name`/`/skills`.
3. No same-directory append for `AGENTS.override.md` (it replaces).
4. No equivalent to path-gated `.claude/rules/*.md` prompt rules.
5. No guaranteed translation for prompt/agent/HTTP/MCP-tool hook handlers.
6. No documented plugin packaging of custom agents.
7. No documented plugin equivalent for LSP/monitor components.
8. Plugins unavailable in the Codex IDE extension.
9. Large skill libraries hit an initial catalog budget.
10. Custom-agent TOML has no obvious 1:1 for subagent auto-memory.
11. Nested instruction discovery depends on launch CWD, not on-demand reads.
12. Project `.codex` layers are ignored until the project is trusted.
13. Hook definitions require explicit hash trust; regeneration can interrupt until reviewed.
14. Hook coverage should not be assumed for every specialized tool path.
15. Paths and schemas have changed rapidly; be version-aware.

## Codex capabilities beyond Claude Code's closest equivalents

1. OS-enforced permission profiles and sandbox boundaries.
2. Trusted-project gating for project-local executable config.
3. A command-prefix rules DSL with restrictive conflict resolution.
4. Separate reusable config profile files.
5. Custom agents as complete spawned-session overlays.
6. Skill UI metadata, implicit-invocation controls, MCP dependency declarations.
7. Record & Replay: demonstrations into skills.
8. Plugin connectors / MCP-backed apps spanning ChatGPT Work and Codex.
9. Browser-extension and scheduled-task-template plugin components where available.
10. Shared configuration layers across CLI and IDE.
11. Local memories plus optional Chronicle screen-context.
12. Stronger separation between user/project/profile/system/managed layers.
13. Built-in multi-agent concurrency/depth controls.
14. Plugin hook trust review and managed-hook policy.
15. Computer-use, cloud, worktree, SDK, app-server, and GitHub Action surfaces.

## The neutral-source alternative (documented, not the active model)

This skill uses **bidirectional native-to-native pairing** (SKILL.md). The alternative is a **neutral-source compiler** model — one `agent-source/` tree compiled into both runtime trees via a generator. It scales better for very large libraries but requires build tooling and takes the hand-curation out of each twin. Do not adopt it silently; if the library grows past what manual pairing can sustain, propose the switch to the user with its tradeoffs. Sketch:

```
agent-source/
├── manifest.yaml
├── instructions/{shared,claude,codex}.md
├── skills/<name>/{SKILL.md,scripts,references,assets,claude.yaml,openai.yaml}
├── agents/<name>/{instructions.md,neutral.yaml,claude.yaml,codex.toml}
├── hooks/{manifest.yaml,handlers,adapters/{claude.py,codex.py}}
├── policies/{intent.yaml,claude-permissions.json,codex-rules.rules}
├── mcp/{servers.yaml,claude.mcp.json,codex.toml}
└── generated/{claude,codex}/
```

Compiler invariants worth keeping even under manual pairing: source-first, deterministic, version-aware, loss-accounting, secret-safe (references not values), scope-preserving, precedence-tested, no enforcement laundering, generated-state excluded by type, sentinel-safe (preserve foreign managed blocks byte-for-byte), index-consistent (counts computed from disk), runtime-native paths only, reversible, minimal target, independent authentication.

## Official source register

**OpenAI Codex** (`https://developers.openai.com/codex/...`): `config-basic`, `config-advanced`, `config-reference`, `guides/agents-md`, `skills`, `subagents`, `hooks`, `rules`, `extend/mcp`, `plugins`, `build-plugins`, `memories`.

**Anthropic Claude Code** (`https://code.claude.com/docs/en/...`): `claude-directory`, `settings`, `memory`, `skills`, `sub-agents`, `hooks`, `hooks-guide`, `permissions`, `mcp`, `plugins`, `plugins-reference`.
