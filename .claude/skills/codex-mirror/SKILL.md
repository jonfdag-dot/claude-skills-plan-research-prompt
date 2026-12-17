---
name: codex-mirror
description: "Audit or reconcile Claude Code and Codex skills, agents, instructions, hooks and settings. Discover local conventions, compare native registration and runtime behavior, and report unresolved differences. Use for cross-runtime migration or drift checks. Excludes ordinary skill authoring."
metadata:
  route: "Audit or reconcile Claude Code and Codex instructions, agents, skills and automation"
  status: active
  chain-next: none
  evals: none
---

# Codex Mirror — Claude Code ↔ OpenAI Codex configuration parity

## Discover the local setup

Start with the user’s scope, active instructions and runtime-reported configuration sources. Treat the paths below as public defaults or schema examples. Resolve actual locations from the environment and launch context. Trace registrations, links and generated headers back to their owners using [local discovery](references/procedures.md#9-local-discovery). This skill works without companion skills or a custom workspace manager.

Keep local paths, names, commands and private policy in the local workspace. When preparing a shareable package, apply the [release checks](references/procedures.md#release-checks) to the exact files being distributed.

## Mental model: two runtimes, one intent

Claude Code and OpenAI Codex overlap on almost every capability (instructions, skills, subagents, commands, hooks, MCP, plugins, permissions, plans, memory), but they do **not** load the same paths, schemas, precedence rules, or lifecycle surfaces. So the goal is **behavioral parity, never file-level parity**. Never copy a whole `.claude/` tree into `.codex/`, or the reverse. Think like a compiler: read the source artifact, understand what behavior it encodes, then emit the target runtime's *native* file for that behavior.

Default to curated native pairing in both directions. Where the workspace already defines a generator, identify the canonical source, generated outputs, shared registrations and curated native files. Change generated behavior at its source and verify affected consumers. The neutral-source compiler in `references/capability-matrix.md` remains an alternative.

### The two trees

```
Claude Code                                  OpenAI Codex
───────────                                  ────────────
~/.claude/               (global)            ~/.codex/                (user config + state)
  CLAUDE.md                                    config.toml            <- settings live here
  settings.json                                AGENTS.md              <- instructions
  skills/<name>/SKILL.md                       rules/*.rules          <- SHELL policy, not prompts
  agents/*.md                                  agents/*.toml          <- subagents
  commands/*.md                                hooks.json + hooks/
  hooks/                                        memories/
  rules/*.md            (prompt rules)        ~/.agents/skills/<name>/ <- CANONICAL skills live here
                                              ~/.codex/skills/         <- .system only; DO NOT use
<repo>/.claude/          (project)           <repo>/.codex/ + <repo>/.agents/skills/
```

Canonical Codex skills go in **`~/.agents/skills/`**, never `~/.codex/skills/` (which holds only `.system`). This is the single most common wrong turn — see the false-equivalence table in `references/capability-matrix.md`.

Codex `/import` (0.169.0 and later, `claude-code-local-skills`) copies untranslated Claude skills into `~/.agents/skills` for names without a twin and skips existing ones; do not use it for skills, because translation through this skill remains the parity route.

Skill counts are computed from disk on every audit, never quoted from a snapshot, because generated, plugin-owned, and project-specific entries change independently. `~/.claude/skills/synced/` holds claude.ai-synced copies that sync overwrites; exclude it from audits and from the mirror list.

Portable behavioral policy is canonical in `CLAUDE.md`; `AGENTS.md` mirrors it and retains Codex-specific runtime guidance. Change portable rules in Claude first, then reconcile the Codex mirror. Preserve each runtime's native configuration, model routing, sandbox, hooks, command rules, and MCP wiring.

## Request router — decide the procedure first

Every request is one of three procedures. Decide which before touching anything; if the ask is ambiguous, say which you picked and why. Full step-by-step playbooks are in `references/procedures.md`; ready-to-paste user prompts are in `references/ready-prompts.md`.

| If the request sounds like… | Procedure | Scope |
|---|---|---|
| "rewire / rebuild / replace the whole Codex side", "make a full replica of the Claude folder in Codex", "mirror the entire `.claude` tree", "regenerate `.codex` from scratch" | **REBUILD** | a whole scope (global `~/.claude` → `~/.codex` + `~/.agents`, or a repo's `.claude` → `.codex` + `.agents`) |
| "add / port / patch this skill\|agent\|command\|hook\|setting to Codex", "make a Codex twin of X", "revise the Codex version of Y", a change to one or a few artifacts | **SURGICAL** | one or a few artifacts |
| "audit parity", "what's out of sync", "which skills lack a Codex twin", "does this have a Codex equivalent" | **AUDIT** (read-only) | a whole scope, no writes |

**REBUILD means rebuild, not a byte copy.** "Exact replica" is realized as *one native Codex twin per author-controlled Claude artifact* plus a **reconciled** (never clobbered) `config.toml`. A literal `cp -r` of `.claude` into `.codex` is the framework's #1 anti-pattern — it breaks discovery (verify the active runtime’s search paths), breaks schemas (JSON≠TOML), and destroys working Codex-native config (your `[agents]` table, your `[mcp_servers.*]` blocks) and secrets. See `references/procedures.md` §Rebuild.

All three procedures share the core loop and fidelity classes. REBUILD covers a whole scope behind a backup and reconciliation. SURGICAL changes individual artifacts. AUDIT inventories and performs applicable read-only checks under `references/procedures.md` §§6–7, then proposes changes. Report configuration, native discovery and runtime behavior separately. Mark blocked or unexercised checks unverified.

For changes in either direction, trace the affected artifact to its source, inspect its callers and verify registration in each scope that uses both runtimes. Record single-runtime consumers as out of scope.

## Shared capabilities

The supported scopes are global (`~/.claude` ↔ `~/.codex` + `~/.agents`) and each project that uses both runtimes (`<repo>/.claude` ↔ `<repo>/.codex` + `<repo>/.agents`). Inventory every scope that uses Codex when a shared capability changes. Keep portable global skills global; keep product-bound skills local; record unchanged consumers instead of copying them. For each skill cascade, emit a capability ledger with file tree counts, fidelity class, registration, constraints, validation, and every residual gap. Never copy `.codex/skills`, generated indexes, caches, sessions, auth, telemetry, logs, or memories.

## Fidelity classes — assign exactly one to every artifact

Every artifact you touch gets one class. The class decides whether you emit a native file, a wrapper, documentation, or nothing. A successful mirror **may contain gaps; it never hides them.**

| Class | Meaning | What you emit |
|---|---|---|
| `NATIVE_1TO1` | Same behavior, minor path change only | Native target file |
| `NATIVE_TRANSFORM` | Native target exists but schema/precedence/invocation differ | Native target file + a loss note on what shifted |
| `EMULATE` | Needs a wrapper, convention, or generated bridge | Wrapper/convention + a loss note |
| `MANUAL_REDESIGN` | Concept exists but source behavior can't be preserved safely | A redesign proposal, not an automatic file |
| `DOCUMENT_ONLY` | Keep in migration docs, not runtime files | A note in the parity report |
| `GENERATED_STATE` | Runtime cache/history/state | **Nothing — never mirror** |
| `DROP` | Obsolete, redundant, or unsafe to translate | Nothing + a one-line reason |

## The core loop

In AUDIT, skip translation and registration writes. Keep the inventory in the response.

1. **Detect runtime & versions.** `claude --version`; `codex --version` (if the CLI is absent, treat Codex as a file tree you maintain, and flag any version-sensitive syntax as unverified). Record `$CLAUDE_CONFIG_DIR`, `$CODEX_HOME`, the repo root, and whether the Codex project is **trusted** (untrusted projects ignore `.codex/` config, hooks, and rules entirely).
2. **Inventory author-controlled surfaces only.** Everything in `references/mirror-contract.yaml` under `mappings`. Mark caches/history/transcripts/auth/telemetry as `GENERATED_STATE` **by type, not by filename** — see the never-mirror list below.
3. **Normalize.** Write a neutral record for the artifact (id, kind, scope, trigger, tools, permission/model policy, dependencies, secrets-by-reference, fidelity, target paths, losses). Never *infer* executable commands, MCP launch commands, secret values, tool names, or destructive-policy exceptions — read them from source or ask.
4. **Translate per capability.** Open `references/pairing-playbooks.md` and follow the playbook for that artifact kind step by step. Emit the target's native file using the exact schema in `references/codex-native-schemas.md`.
5. **Register on BOTH sides** (the dual-registration law below).
6. **Validate** discovery, precedence, permissions, and hook behavior per the playbook's checklist.
7. **Report every residual gap** in a parity report. This is mandatory even on a clean pass.

## Settings and hooks diagnosis

For settings, scripts, approvals or hook failures, read [the hook and settings playbooks](references/pairing-playbooks.md#4-hook----claude-settingsskillagentplugin-hooks--codex-hooksjson--hooks). Keep a local record of the operation, exit status and redacted diagnostic before attributing a failure to permissions. For example, `rg` exit `1` with no matches is an empty search, while a hook denial, parser error or sandbox rejection needs its own evidence. Never hide failures with blanket success fallbacks.

Resolve effective Codex layers and native hook payloads before translating Claude policy. Claude allow/ask/deny rules and approval scripts do not govern Codex. Keep reusable adapters, personal permission settings and shared advisories global; leave product guard registrations and owning scripts in project leaves. Reconcile fields rather than regenerating personal globals from project settings. Verify discovery, native hash trust and actual execution separately; report unexercised activation and intentional gaps. Keep old hook dependencies until cached sessions close or reload. See the playbook's dated adapter pitfalls for versions and limits.

Start with static checks. Use the verification criteria in [procedures §7](references/procedures.md#7-verification-battery-shared) to decide which behavior requires a live check. Report any remaining uncertainty.

## Dual registration — the law that makes a twin real

Authoring the twin file is only half the job. Each runtime has a *different* registration surface, and skipping either leaves the twin invisible:

| | Claude side | Codex side |
|---|---|---|
| Discovery mechanism | Native skill discovery in the active scope | Native skill catalog at session start |
| Registration action | Validate frontmatter and links. Update any locally required registration and callers. | Verify the active skill root, description and invocation metadata. |
| Budget/limit that bites | Listing truncates description plus `when_to_use` at 1,536 chars; per-session budget | Initial catalog defaults to 2% of context, with an 8,000-character fallback only when the window is unknown; explicit `skills.max_context_tokens` is capped at 10,000 tokens. Descriptions may be shortened or skills omitted; selected skill bodies have a separate load lifecycle |
| "Done" means | Required registration and static checks pass, live discovery confirmed in a fresh session or reported as unverified | Canonical path and invocation policy verified, live catalog and implicit exposure checked or marked unverified |

Verify the registration that each runtime actually resolves. Preserve a shared source when both runtimes support it. Create separate native metadata only where needed.

## Per-capability quick map (the checklist codex requires, in one screen)

Full step-by-step playbooks live in `references/pairing-playbooks.md`. This is the index:

| Capability | Claude source | Codex target | Fidelity | The one thing not to get wrong |
|---|---|---|---|---|
| Instructions | `CLAUDE.md` | `AGENTS.md` (uppercase, plural) | TRANSFORM | Codex picks ONE file per dir; `AGENTS.override.md` **replaces**, does not append |
| Local instructions | `CLAUDE.local.md` | `AGENTS.override.md` / profile | EMULATE | Override must contain resolved shared text + local, or shared guidance is lost |
| Prompt rules | `.claude/rules/*.md` | AGENTS path sections / skills | MANUAL_REDESIGN | Codex `rules/*.rules` are **shell policy**, not prompt rules — never target them |
| Settings | `settings.json` | `config.toml` (+ hooks/rules/instructions) | TRANSFORM | Split by concern; never paste JSON into TOML; secrets stay by reference |
| Local settings | `settings.local.json` | *no exact file* | MANUAL_REDESIGN | Use CLI override, a `~/.codex/<name>.config.toml` profile, or a gitignored project config |
| Skills | `.claude/skills/<n>/` | `.agents/skills/<n>/` | 1:1 core / TRANSFORM meta | Target `.agents/skills`, NOT `.codex/skills`; strip raw `mcp__server__tool` ids |
| Commands | `.claude/commands/<n>.md` | `.agents/skills/commands/<n>/` explicit-only skill | EMULATE | `/name` becomes `$name` or the `/skills` picker — report the invocation loss |
| Subagents | `.claude/agents/<n>.md` | `.codex/agents/<n>.toml` | TRANSFORM | Requires `name`, `description`, `developer_instructions`; map read-only intent to a real sandbox, not prose |
| Hooks | settings/skill/agent/plugin hooks | `hooks.json` + `hooks/` | TRANSFORM / GAP | Verify command/MCP payload and failure contracts; prompt/agent handlers are skipped; native hash trust and execution need separate proof |
| MCP | `.mcp.json` / `~/.claude.json` | `[mcp_servers.*]` in trusted `config.toml` | TRANSFORM | Trusted project required; never copy secret values; never guess launch commands |
| Permissions | allow/ask/deny + Bash patterns | sandbox + approval + `rules/*.rules` prefix_rule | TRANSFORM | Translate only safe literal prefixes; most-restrictive match wins; keep hard blocks out of prose |
| Plugins | `.claude-plugin/plugin.json` | `.codex-plugin/plugin.json` | TRANSFORM / GAP | Custom-agent, LSP, and monitor components have no current Codex package slot — install separately, report the gap |
| Plans | Runtime drafts | Project-defined storage if present | EMULATE | Discover retention and ownership before moving anything. |
| Memory | auto-memory / subagent memory | `~/.codex/memories` / `/memories` | MANUAL_REDESIGN | Never raw-sync; promote only reviewed durable facts; strip secrets and transient debug notes |

## Never mirror (generated state — exclude by type)

Claude: `file-history/`, `paste-cache/`, `projects/`, `sessions/`, `shell-snapshots/`, `tasks/`, `telemetry/`, `cache/`, `ide/`, `node_modules/`, `backups/`, `skills/synced/`. Codex: `auth.json`, `history.jsonl`, `log/`, `logs_*.sqlite*`, `sessions/`, `cache/`, `shell_snapshots/`, `plugins/cache`, `.tmp/`, `state_*.sqlite`. Credentials and auth stores are **never** copied — re-authenticate each runtime independently.

## Initial audit probes

1. Locate both runtimes and inspect the active configuration origins and launch roots. Record which sources are unavailable.
2. Enumerate in-scope instructions, local capability directories and registered names. Compare both directions by scope, name, resolved path and intended invocation mode. Confirm that linked targets and bundled resources exist.
3. Compare effective instruction order, overrides and truncation with the expected source chain. Inspect the native picker and automatic prompt separately. Use safe, authorized runtime probes where applicable.

Report the diff as a worklist ranked by blast radius (instructions and permissions first, then agents and hooks, then skills, then commands). Do not translate anything in this mode; propose.

## Reference files (read the one you need, when you need it)

- `references/procedures.md` — the three end-to-end procedures (REBUILD a whole scope, SURGICAL one artifact, AUDIT read-only), global and project rebuild specifics, shared safety rails, verification battery, and rollback. Read this first once you know the procedure from the router above.
- `references/ready-prompts.md` — copy-paste user prompts that trigger each procedure cleanly (the "rewiring" prompts). Hand these to the user or run them yourself.
- `references/pairing-playbooks.md` — the per-artifact step-by-step checklists (the operational heart). Read the section for the artifact kind you are pairing.
- `references/codex-native-schemas.md` — exact Codex file formats (AGENTS.md semantics, `config.toml`, `agents/*.toml`, `hooks.json`, `rules/*.rules`, `agents/openai.yaml`), with example values. Read before emitting any Codex file so you don't guess a schema.
- `references/capability-matrix.md` — the full capability matrix, the 10 high-risk false equivalences, Codex limitations vs advantages, and the neutral-source alternative architecture.
- `references/mirror-contract.yaml` — machine-readable source→target mapping and fidelity policy; use as the inventory checklist in step 2.
- Official docs register is at the bottom of `references/capability-matrix.md`. Codex schemas have changed rapidly; **validate any version-sensitive syntax against the installed CLI and current docs** before writing it.

## Close every run with a parity report

```
Artifact(s):        <what was paired>
Direction:          Claude→Codex | Codex→Claude | audit
Fidelity:           <class> per artifact
Emitted:            <target files written, both sides>
Registered:         <resolved registration and invocation policy per runtime, or reason unavailable>
Configuration:      <scope, checks, evidence, unresolved differences>
Native discovery:   <launch contexts, expected vs observed, evidence>
Runtime behavior:   <operations exercised, failures, limits, untested paths>
Residual gaps:      <every loss, unpaired item, or unverified version-sensitive line>
Not done / verify:  <e.g. codex CLI absent → hook trust + catalog budget unverified>
```

If nothing is gapped, say so explicitly. The one unacceptable outcome is a twin that looks paired but silently lost a behavior.
