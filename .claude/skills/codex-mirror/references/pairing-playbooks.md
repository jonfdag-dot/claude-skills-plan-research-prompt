# Pairing Playbooks — per-artifact checklists

One section per artifact kind. Each is a checklist to run when you pair that artifact in either direction. Read only the section you need. Every playbook ends with **losses to report** — you must surface these in the parity report; a silent loss is the one unacceptable outcome.

Table of contents:
1. Skill
2. Command
3. Subagent
4. Hook
5. Instructions (CLAUDE.md ↔ AGENTS.md)
6. Settings
7. Permissions & rules
8. MCP server
9. Plugin
10. Plans
11. Memory

General rules for every playbook:
- Assign one fidelity class first; it decides whether you emit a file, a wrapper, or a note.
- Never infer executable commands, MCP launch commands, secret values, tool names, or destructive-policy exceptions. Read them from source; if absent, ask.
- Register on both sides (see SKILL.md "Dual registration"). The file alone is not the twin.
- Validate discovery from the repo root AND a representative subdirectory before declaring done.

---

## 1. Skill  —  `.claude/skills/<name>/` ↔ `.agents/skills/<name>/`

Fidelity: **NATIVE_1TO1** for the portable core, **NATIVE_TRANSFORM** for metadata.

Portable core that copies unchanged: `SKILL.md`, `scripts/`, `references/`, `assets/`.

### Claude → Codex
1. Copy the portable core to `~/.agents/skills/<name>/` (user) or `<repo>/.agents/skills/<name>/` (project). **Never `~/.codex/skills/`** — that path is `.system`-only and Codex will not read your skill from it.
2. Strip Claude-only frontmatter that Codex does not document (e.g. raw `mcp__server__tool` tool ids, `paths:` globs, pool/roster hints). Keep `name` and `description`.
3. Shorten `description` if needed and front-load discriminating keywords. The initial catalog defaults to 2% of context, with an 8,000-character fallback only when the context window is unknown. The separate explicit `skills.max_context_tokens` setting is capped at 10,000 tokens; neither value caps a selected full SKILL.md body. Descriptions may be shortened or skills omitted over the catalog budget.
4. If the skill needs invocation control or declares MCP dependencies, add `agents/openai.yaml`:
   ```yaml
   interface:
     display_name: "human readable name"
   policy:
     allow_implicit_invocation: true   # false = explicit-only (see Commands)
   ```
5. Register (Codex side): none beyond correct path + concise description + optional openai.yaml. Confirm it appears in the Codex skill catalog at next session start.

### Codex → Claude
1. Author `~/.claude/skills/<name>/SKILL.md` at **depth-1** (never under a category directory). Bring `scripts/`, `references/`, `assets/`.
2. Rewrite the description for Claude discovery: third person; first sentence = what it does; `Use when:` with concrete triggers/symptoms/error strings; `Not for: X → use Y`; keywords front-loaded; ≤1024 chars.
3. **Register the affected Claude inputs:** follow [native registration](../../skill-creator/references/ecosystem-nesting.md) for the folder, `skills/INDEX.md`, callers and `quick_validate.py`. Use [the canonical verification policy](../../skill-creator/references/verification-and-eval-admission.md); no automatic model evals, new eval rows, baselines or full-corpus campaign. Reuse valid source/twin evidence.
4. Reconcile invocation policy with native fields: Codex `policy.allow_implicit_invocation: false` maps to Claude `disable-model-invocation: true`; the reverse preserves the same intent. The bundled `quick_validate.py` reports `disable-model-invocation` as an unexpected key; report that one finding as a validator limit instead of dropping the key to get a pass. Index wording never changes native invocation permission. Review dependency/tool declarations separately; do not carry raw runtime identifiers into unrelated frontmatter or infer execution authorization from invocation policy.

**Losses to report:** invocation UX differs (Claude implicit or `/name`; Codex implicit, `$name`, or the `/skills` picker); Codex may shorten the description in a large catalog; Claude `paths:` surfacing has no Codex equivalent.

---

## 2. Command  —  `.claude/commands/<name>.md` ↔ `.agents/skills/commands/<name>/`

Fidelity: **EMULATE**. Codex's old custom-prompt mechanism is deprecated. Do **not** generate `~/.codex/prompts` or `.codex/commands`.

### Claude → Codex
1. Create an explicit-only skill at `.agents/skills/commands/<name>/SKILL.md` carrying the command's body as its instructions.
2. Add `.agents/skills/commands/<name>/agents/openai.yaml`:
   ```yaml
   policy:
     allow_implicit_invocation: false
   ```
   Explicit-only keeps it a command (invoked on request), not an auto-firing skill.
3. Invocation changes: Claude `/name arguments` → Codex `$name arguments` or `/skills` then pick.

### Codex → Claude
1. If the Codex artifact is an explicit-only command skill, author `~/.claude/commands/<name>.md` (its body becomes the `/name` command) OR a normal skill — choose by whether the user invokes it by name (command) or wants it to auto-trigger (skill).
2. Register per the skill playbook if you chose the skill form.

**Losses to report:** Codex has no arbitrary custom `/name` UX; direct slash invocation becomes `$name` or the picker. State this every time.

---

## 3. Subagent  —  `.claude/agents/<name>.md` ↔ `.codex/agents/<name>.toml`

Fidelity: **NATIVE_TRANSFORM**. Fields are not isomorphic. See the TOML schema in `codex-native-schemas.md` §3.

### Claude → Codex
1. Read the Claude agent's YAML frontmatter (model, tools, skills, memory, hooks) and Markdown body.
2. Emit `<name>.toml` with the required Codex fields: `name`, `description`, `developer_instructions` (the Markdown body becomes this). Add `model`, `[agents]` concurrency, and sandbox as applicable.
3. **Map intent to enforcement, not prose.** A Claude read-only `tools:` allowlist becomes a real Codex sandbox setting (`sandbox_mode`), not a sentence in the instructions. An unenforced prose "do not write files" is not a translation of a tool restriction.
4. Skills the Claude agent preloads: resolve to the Codex skill-config schema; not every Claude frontmatter field ports.
5. Concurrency: set and test `max_concurrent_threads_per_session` / `max_depth` in `[agents]` (verify against the installed CLI). Codex 0.162 removed partial-history forks; a child is either fresh or a full-history fork.
6. Map each frontmatter field by the table below and report every Claude-only field as a loss.

| Claude field | Codex target | Note |
|---|---|---|
| `model` | `model` | choose a current Codex model and validate its name against the installed CLI |
| `effort` | `model_reasoning_effort` | same level where both runtimes support it; a Claude Agent-call `effort` (2.1.292+) has no TOML equivalent |
| `skills` | skill config | Claude preloads only the first 32 distinct entries (2.1.295) |
| `autoCompactWindow` | none | Claude-only (2.1.296); loss note |
| `tools`, `disallowedTools` | `sandbox_mode` and approval settings | read-only intent becomes `sandbox_mode = "read-only"` |
| `maxTurns` | none | Claude-only; loss note |
| `omitClaudeMd` | none | Claude-only; loss note |
| `isolation` | none | Claude-only worktree isolation; loss note |
| `experimental.cacheTtl` | none | Claude-only; loss note |
| `permissionMode` | none | Claude-only and ignored under auto mode; loss note |

### Codex → Claude
1. Emit `~/.claude/agents/<name>.md` with YAML frontmatter (`name`, `description`, `model`, `tools`, optional `skills`) + Markdown body from `developer_instructions`.
2. If the Codex agent relied on sandbox/approval for enforcement, re-express as a Claude `tools` allowlist and/or a hook — do not drop the enforcement into prose.
3. If your setup enforces which Claude agents may be spawned, such as a hook or allowlist, have its owner admit the new agent; do not edit a guard to make a twin work.

**Losses to report:** Claude subagent **auto-memory** has no guaranteed Codex custom-agent field — promote durable facts to skills/instructions instead. Agent-local hooks differ in lifecycle/scoping. Built-in agent names differ (Codex `default`/`worker`/`explorer`); map by job, not by name. SubagentStart, SubagentStop and InstructionsLoaded hooks stay Claude-only until a Codex equivalent with a matcher is proven; if `~/.codex/hooks.json` registers a `subagent_stop` handler, check its payload before pairing one.

---

## 4. Hook  —  Claude settings/skill/agent/plugin hooks ↔ Codex `hooks.json` + `hooks/`

Fidelity: **NATIVE_TRANSFORM** for compatible command or MCP-tool hooks; **GAP / MANUAL_REDESIGN** where handler, payload or failure semantics differ.

1. List every source hook's event, matcher, handler **type**, timeout, and failure policy.
2. Confirm installed handler support. Current Codex supports `command` and `mcp_tool`; `prompt` and `agent` parse but are skipped. A native metadata variant does not prove execution or a safe Claude translation. Check transport, connection readiness and failure semantics before porting an MCP guard; missing-server/tool errors do not supply fail-closed enforcement.
3. Translate the native payload, preserving session, turn, cwd, transcript and tool-use metadata. Matcher aliases do not change the payload: unified `exec_command` matches `Bash`; `apply_patch` matches `apply_patch`, `Edit` or `Write`, but receives patch text in `tool_input.command`.
4. Register natively in one representation per layer. Matching global and project hooks merge and matching command handlers start concurrently; a project guard cannot prevent a global advisory from starting. Give each shared advisory one registration owner.
5. Review non-managed hook definitions through native `/hooks`. New or changed definitions are skipped until their current hash is trusted. Files on disk, adapter unit tests and `hooks/list` discovery do not establish trust or tool-path execution; never edit stored trust hashes or use a bypass flag as parity verification.
6. Fail closed inside security adapters for malformed paths, unsupported inputs and missing/failed owning guards. Verify the native runtime's error handling too: a failed hook is not automatically evidence that the tool was blocked. Claude blocks on guard failure only with `"onFailure": "block"` on a command or HTTP hook; Codex blocks only on exit 2 with stderr or a deny decision.
7. Verify applicable lifecycle and tool paths with deterministic checks. Keep sandbox, command rules and MCP authorization independent of hook coverage; report any native execution check not exercised.

Handler support, alias fields, merge behavior and trust were rechecked on 2026-10-03 against [Codex hooks](https://learn.chatgpt.com/docs/hooks). That check does not certify your adapter; test it against the installed versions.

### Patch and project adapter contract

Resolve the event's absolute `cwd`, then discover the actual repository and common Git directory. A nested launch directory and a Git worktree must select the owning project's guard scripts, not one fixed project root. Resolve every patch path from cwd, canonicalize it and check path traversal and protected targets. Decode `Add File`, `Update File`, `Delete File` and both source/destination of `Move to`; validate all targets before forwarding per-file Claude-shaped inputs to write guards. Missing `file_path` in a raw Codex patch must never become an implicit allow.

Run product guards from their owning project, preserve `CLAUDE_PROJECT_DIR` and native event metadata, and aggregate advisory context. Register a shared advisory once globally; project registrations supply their own blocklists and hints. Read current scripts rather than preserving stale inline copies of their rules.

### Adapter pitfalls observed 2026-10-03

Observed with Codex CLI `0.160.0` and Claude Code `2.1.287`. A bridge that omits common metadata and forwards native patch text without decoding file paths lets a protected patch pass while the equivalent Claude file input is denied. A bridge that carries its own copy of a blocklist goes stale, and an adapter that selects one project statically runs the wrong guards elsewhere. Use one reusable adapter with project-owned guards.

Running sessions cache hook registrations: deleting an old bridge script blocks later tools in those sessions, including the attempt to restore it. Keep replaced scripts until every session using the old registrations closes or reloads, then retire them at the session boundary. A retained compatibility file does not mean the fresh registration still uses it.

A hook should not start background work or external side effects as part of a port; auto-review can reject that as unauthorized. Emit a reminder instead and run the owning command as a separate authorized action.

Clean hook discovery and an active, trusted entry in `/hooks` establish native trust state, not actual tool dispatch or desktop-app firing. Claude Stop scripts may expect a different transcript representation; treat transcript-dependent behavior and fresh tool execution as unproven until separately exercised.

**Losses to report:** skipped or incompatible handlers, unsupported events, trust review, uncovered tool paths, duplicate registrations, transcript assumptions and every unexercised native activation check.

---

## 5. Instructions  —  `CLAUDE.md` ↔ `AGENTS.md`

Fidelity: **NATIVE_TRANSFORM**. `AGENTS.md` is uppercase and plural; `agent.md` is not standard.

`CLAUDE.md` is canonical for portable behavioral policy by default; if a project already treats `AGENTS.md` as its source, confirm the owner before reversing it. Reconcile shared policy into `AGENTS.md`, preserving Codex-specific runtime guidance. Change portable rules in Claude first; keep native configuration, model routing, sandbox, hooks, command rules, and MCP wiring in their owning runtime. Native discovery does not determine policy ownership.

Semantic differences you must respect:
1. Claude **concatenates** discovered `CLAUDE.md` + `CLAUDE.local.md`; a local file supplements.
2. Codex selects **one** instruction file per directory; `AGENTS.override.md` **replaces** `AGENTS.md` in the same directory (it does not append).
3. Claude loads nested instruction files on demand when it reads files below them.
4. Codex walks root → launch CWD and stops at the current working directory.
5. Claude path-scoped `.claude/rules/*.md` are prompt rules; Codex `rules/*.rules` are shell policy. Translate Claude prompt rules into concise root `AGENTS.md` path sections or targeted skills — **never** into `.codex/rules`.

Therefore:
- Do NOT translate `CLAUDE.local.md` into an `AGENTS.override.md` that contains only the local additions — that discards the shared guidance. Emit resolved shared + local, or keep local differences in a selected Codex profile's instruction file.
- Keep hard enforcement OUT of instruction files. Use hooks, sandbox, and rules for hard controls.
- Codex caps combined project docs at `project_doc_max_bytes` (32 KiB default). Split and validate truncation; confirm with Codex's active-instruction sources and Claude's `/context`.

**Losses to report:** nested on-demand instruction discovery is weaker in Codex; the byte cap may truncate a large CLAUDE.md; override-replace vs concatenate can resolve the same words differently.

---

## 6. Settings  —  `settings.json` ↔ `config.toml`

Fidelity: **NATIVE_TRANSFORM**. Never paste JSON into TOML. Split a Claude `settings.json` by concern:

```
Model / default behavior      -> config.toml top-level or profile
MCP servers                   -> [mcp_servers.*] (see MCP playbook)
Subagent concurrency          -> [agents]
Hook registrations            -> hooks.json / [hooks]
Shell command permissions     -> sandbox/approval + rules/*.rules (see Permissions playbook)
Prompt instructions           -> AGENTS.md or skills
Environment variables         -> config-supported env policy or launcher
Claude-only UI/preferences    -> DOCUMENT_ONLY or DROP
```

| Claude settings key | Codex equivalent |
|---|---|
| `model`, `modelSettings.<id>.effortLevel` | top-level `model`, `model_reasoning_effort` |
| `env.CLAUDE_CODE_SUBAGENT_MODEL` | `[agents] default_subagent_model` and `default_subagent_reasoning_effort` |
| `env.CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, `env.CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | `[agents] max_concurrent_threads_per_session`, `max_depth` |
| `hooks` | native `hooks.json`; command/MCP handlers require contract validation |
| `permissions.allow`, `ask`, `deny` | `approval_policy`, `sandbox_mode`, `rules/*.rules` |
| `enabledPlugins` | `[plugins."<name>"] enabled` |
| `skillListingBudgetFraction`, `tui` and other UI preferences | DOCUMENT_ONLY or DROP |

`settings.local.json` has **no exact Codex file**. Use, in order: (1) one-off CLI override for truly temporary changes; (2) `~/.codex/<repo-or-purpose>.config.toml` selected with `--profile`; (3) a gitignored project `.codex/config.toml` only when the repo does not also need a committed team config; (4) `AGENTS.override.md` for instruction content only, never settings.

Validate every key against the **installed** Codex schema. Prefer separate `~/.codex/<name>.config.toml` files over inline `[profiles.*]`; if an inline table exists, confirm against the installed CLI version first, then propose any change to the user rather than applying it silently.

### Global ownership and project leaves

Codex project settings can override user settings; hooks follow the merging rule in §4. Inspect effective values and layer origins from each named project before moving settings. Claude's hook auto-approval layer does not change Codex's native sandbox, approval policy, reviewer, command rules or protected paths. [Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review) changes who reviews eligible prompts, not the permission boundary; a denial requires a materially safer alternative or user intervention.

| Concern | Owner | Reconciliation rule |
|---|---|---|
| Personal sandbox, approval/reviewer choices and writable roots | `~/.codex/config.toml` | Remove redundant project overrides; preserve unrelated user values and managed limits |
| Shared adapters and advisories | `~/.codex/hooks/` and `~/.codex/hooks.json` | Project registrations call the reusable adapter; do not duplicate shared advisories |
| Safe literal ask-tier command prefixes | `~/.codex/rules/*.rules` | Preserve forbidden rules and verify most-restrictive matching |
| Product write/destructive guards, blocklists and hints | Owning project's scripts and `.codex/hooks.json` | Keep product scope explicit and resolve main repo/worktree identity from the event |
| Product MCP wiring and native agents | Project `.codex/config.toml` and `.codex/agents/` | Preserve working project-specific configuration |

Treat each added writable root, mirrored ask-tier command or removed project override as its own scoped decision. Approval for one project or path does not extend to others or permit expanding writable roots.

Reconcile individual fields and registrations against a backup. A project mirror or whole-file generator must not overwrite personal `~/.codex/config.toml`, shared hooks, command rules or unrelated pending edits. Recheck effective origins after reconciliation and native hook trust after definition changes. The relevant native boundaries are documented in [advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced).

**Losses to report:** no `settings.local.json` scope, effective project overrides, managed constraints and possible key-schema drift between versions.

---

## 7. Permissions & rules  —  allow/ask/deny + Bash patterns ↔ sandbox + approval + `rules/*.rules`

Fidelity: **NATIVE_TRANSFORM**, and here Codex is often *stronger* (OS-enforced sandbox/profiles).

1. Rebuild the policy from **intent**, not by string-copying patterns. Define least-privilege filesystem and network profiles and set the approval policy deliberately.
2. Translate only **safe literal command prefixes** into `rules/*.rules` `prefix_rule`. Reject globs, `$VAR` substitutions, pipelines, and generic interpreters when broadening the surface is possible — a too-loose prefix is worse than none.
3. In Codex the **most restrictive** matching rule wins; verify conflicting rules resolve to the safest decision.
4. Keep destructive actions blocked **independently of prompt instructions** (sandbox + rules), and verify secrets cannot be read on either side.

Use native `codex execpolicy check --rules <file> -- <target argv>` for inert classification; it does not execute the target command. A Bash adapter may exempt only a narrowly parsed standalone check, so string guards do not misclassify quoted target argv such as `git push --force`. Compound commands, substitutions and redirected/wrapped checks stay subject to normal guards. This exception classifies diagnostic data; it does not authorize the target action or bypass destructive policy.

For exploration failures, distinguish `rg` exit `1` with empty results from missing files, parser diagnostics, hook denials, sandbox errors and explicit auto-review rejections. Inspect each independent command's outcome; do not suppress real errors with `|| true` merely to remove an interface's failed badge.

**Losses to report:** Claude's ask-tier UX has no exact Codex analog; some Bash patterns are deliberately not translated because they can't be made safe as prefixes.

---

## 8. MCP server  —  `.mcp.json` / `~/.claude.json` ↔ `[mcp_servers.*]` in `config.toml`

Fidelity: **NATIVE_TRANSFORM**. Codex has no general root `.mcp.json` runtime file.

1. Normalize each server's name, transport, command/URL, args, and **environment variable names** (names only — never copy secret values).
2. Emit `[mcp_servers.<name>]` in the trusted project or user `config.toml`. Trusted project required, or the project layer is ignored. See the real example in `codex-native-schemas.md` §4.
3. Never guess a launch command or a tool name. Read them from source; validate with each runtime's MCP listing. Test startup and tool timeouts and parallel-call safety.

**Losses to report:** Claude "local" MCP scope differs from Codex; per-tool approval schema is version-dependent — validate against the installed schema.

---

## 9. Plugin  —  `.claude-plugin/plugin.json` ↔ `.codex-plugin/plugin.json`

Fidelity: **NATIVE_TRANSFORM** for supported components; **GAP** for others.

1. Repackage the supported components (skills, hooks) into the Codex plugin format.
2. **Custom agents, LSP components, and monitor components** are not listed as current Codex plugin package components — install agents separately into `.codex/agents/`, keep LSP/monitor Claude-only or as an external service, and report each gap. No single-bundle parity.
3. Plugins are unavailable in the Codex IDE extension — account for that in project docs.
4. Claude Code plugin agents ignore `permissionMode`, `hooks`, `mcpServers` and `initialPrompt`, so put enforcement in tool lists, settings or hooks outside the plugin agent.

**Losses to report:** every component with no Codex package slot; IDE-extension unavailability.

---

## 10. Plans  —  `~/.claude/plans/` ↔ (no native `.codex/plans`)

Fidelity: **EMULATE** (filesystem convention only). Durable plans live only in `~/llm-plan-links/<plan-folder>/` and never in a repository-local `plans/` tree; follow that library's `CLAUDE.md` for naming, frontmatter and lifecycle, and resolve current plans by role through the project's `ROLES.md`.

Claude Plan mode writes drafts to `~/.claude/plans/`. Treat them as temporary runtime state: promote durable work into the owning project's plan folder and update its role pointer. Codex has no native plans directory; do not create `~/.codex/plans/`.

---

## 11. Memory  —  Claude auto-memory / subagent memory ↔ Codex `~/.codex/memories` / `/memories`

Fidelity: **MANUAL_REDESIGN**. Storage and update behavior differ; there is no safe raw sync.

1. **Never raw-sync memory stores.** Promote only reviewed, durable facts into shared instructions (`AGENTS.md`/`CLAUDE.md`) or a skill.
2. Strip secrets and transient debugging facts before promoting.
3. Claude subagent memory has no guaranteed Codex custom-agent equivalent — do not claim parity; fold the durable content into instructions or a skill instead.

**Losses to report:** memory is redesigned, not mirrored; per-runtime stores stay independent.
