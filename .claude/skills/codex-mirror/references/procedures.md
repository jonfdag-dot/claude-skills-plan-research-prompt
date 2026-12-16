# Procedures — Rebuild, Surgical, Audit

The end-to-end workflows behind the request router in `SKILL.md`. Pick the procedure there, then follow its section here. Every procedure shares the core loop (detect → inventory → normalize → translate → register both sides → validate → report) and the fidelity classes in `SKILL.md`.

Table of contents:
1. Shared safety rails (read before any write)
2. Procedure REBUILD — regenerate a whole scope
3. REBUILD — global scope specifics (`~/.claude` → `~/.codex` + `~/.agents`)
4. REBUILD — project scope specifics
5. Procedure SURGICAL — one artifact (the everyday case + skill-creator's caller path)
6. Procedure AUDIT — read-only parity diff
7. Verification battery (shared)
8. Rollback
9. skill-creator cross-reference

---

## 1. Shared safety rails (read before any write)

These hold for REBUILD and SURGICAL. AUDIT writes nothing.

- **Back up author-controlled config first**, to a timestamped dir outside both runtimes, e.g. `~/agent-config-backups/<YYYYMMDDThhmmssZ>/`. Back up only author-controlled files (see inventory), never caches/history/secrets.
- **Never touch, copy, or overwrite generated state or secrets.** Claude: `file-history/`, `paste-cache/`, `projects/`, `sessions/`, `shell-snapshots/`, `tasks/`, `telemetry/`, `cache/`, `ide/`, `node_modules/`, `backups/`. Codex: `auth.json`, `history.jsonl`, `log/`, `logs_*.sqlite*`, `sessions/`, `cache/`, `shell_snapshots/`, `plugins/cache`, `.tmp/`, `state_*.sqlite`, `memories/` (user data — promote reviewed facts, never bulk-replace). Exclude by **type**, not filename.
- **Reconcile, do not clobber, `config.toml`.** It holds Codex-native settings that do not derive from Claude (typically `model`, `model_reasoning_effort`, `approval_policy`, `sandbox_mode`, `[agents]`, and Codex-only `[mcp_servers.*]` blocks with their per-tool tables). Regenerate only the sections that derive from a Claude source; preserve every Codex-only block byte-for-byte and report what you kept.
- **Secrets are references, never values.** Carry env-var *names*; never read or copy a secret value.
- **Preserve foreign/managed sentinel blocks** (sections another tool generates and maintains) byte-for-byte.
- **A destructive "replace" is approval-gated.** State the operation, its effect, the backup path, and the rollback before deleting or overwriting anything. If the user has not explicitly approved a replace this session, propose the diff and stop.
- **Version-gate syntax.** The `codex` CLI may be absent from PATH. If it is, treat Codex as a file tree you maintain and mark any version-sensitive key (hook schema, approval-policy values, model names) as unverified in the report. Validate against the installed CLI and current docs when available.

---

## 2. Procedure REBUILD — regenerate a whole scope

Use when the user wants the entire Codex side of a scope rebuilt/replaced to match the Claude side. Runs the core loop over every author-controlled artifact in the scope, behind a backup + reconcile.

**R0 — Preflight.** Detect runtimes and versions (`claude --version`; `codex --version` or note absent). Resolve the scope: global (`~/.claude` ↔ `~/.codex` + `~/.agents`) or a repo (`<repo>/.claude` ↔ `<repo>/.codex` + `<repo>/.agents`). For a repo, record whether the project is **trusted** — untrusted projects ignore `.codex/` config, hooks, and rules entirely, so a rebuild there is inert until trusted. Announce the plan and the backup path; get approval for the replace.

**R1 — Backup + inventory.** Copy author-controlled config to the timestamped backup dir. Inventory every author-controlled surface using `references/mirror-contract.yaml` `mappings` as the checklist. Mark generated state and secrets as excluded. Produce the worklist.

**R2 — Instructions → `AGENTS.md`.** Follow `pairing-playbooks.md` §5. Keep `CLAUDE.md` canonical for portable behavioral policy and reconcile that policy into `AGENTS.md`, preserving Codex-specific runtime guidance. Diff existing files before editing; do not overwrite native differences or reverse policy ownership.

**R3 — Settings → `config.toml` (RECONCILE).** Follow `pairing-playbooks.md` §6. Split the Claude `settings.json` by concern. **Merge** into the existing `config.toml`: refresh Claude-derived sections (MCP servers that exist in Claude, `[agents]` concurrency, model/sandbox intent), preserve every Codex-only block. Never paste JSON into TOML. Report the preserved blocks explicitly.

**R4 — Subagents → `.codex/agents/*.toml` and/or `~/.codex/agents/*.toml`.** One TOML per Claude `.md` agent (`pairing-playbooks.md` §3). Required fields `name`, `description`, `developer_instructions`. Map read-only/tool intent to sandbox, not prose. Report memory + hook gaps.

**R5 — Skills → `.agents/skills/<name>/`.** One twin per Claude skill (`pairing-playbooks.md` §1). Target `.agents/skills/`, **never** `.codex/skills/`. Strip Claude-only frontmatter; shorten descriptions for the Codex catalog budget; add `agents/openai.yaml` where invocation policy or MCP deps matter. This is the bulk of a rebuild. Compute skill and command counts from the current inventory; do not reuse a snapshot.

**R6 — Commands → explicit-only command skills.** `pairing-playbooks.md` §2. Each Claude command becomes `.agents/skills/commands/<name>/` with `allow_implicit_invocation: false`. Report the `/name` → `$name` invocation loss.

**R7 — Hooks → `hooks.json` + `hooks/`.** Follow `pairing-playbooks.md` §4 for command/MCP handler contracts, native patch payloads, concurrent merged registrations and owning project/worktree resolution. Report skipped prompt/agent or incompatible handlers. Verify native hash trust separately from discovery and execution; keep independent security boundaries.

**R8 — Permissions & rules.** `pairing-playbooks.md` §7. Rebuild least-privilege sandbox/approval from intent; translate only safe literal command prefixes into `rules/*.rules`; most-restrictive wins. Keep destructive blocks independent of prompt instructions.

**R9 — MCP → `[mcp_servers.*]`.** `pairing-playbooks.md` §8. Normalize each server; env-var names only; never guess commands. Requires a trusted project for project scope. Preserve each existing `[mcp_servers.*]` block that is already correct.

**R10 — Plugins, plans, memory.** Plugins: repackage supported components, install custom agents separately, report LSP/monitor/IDE gaps (`pairing-playbooks.md` §9). Plans: convention only (`~/llm-plan-links/<plan-folder>/`). Memory: never raw-sync; promote only reviewed durable facts (`pairing-playbooks.md` §§10–11).

**R11 — Register both sides.** Codex side: correct paths + concise descriptions + `openai.yaml`. Claude side: for any skill authored/changed on the Claude side during the rebuild, complete [native registration](../../skill-creator/references/ecosystem-nesting.md) (folder, frontmatter, `skills/INDEX.md`, callers, STATIC verification). A rebuild that only writes files but skips registration is not done.

**R12 — Verify** (see §7) from the scope root and a representative subdirectory.

**R13 — Parity report.** List every emitted file (both sides), every fidelity class, every residual gap and unverified version-sensitive line, and the preserved Codex-only blocks. State the backup path and rollback. If anything is gapped, say so — the one unacceptable outcome is a twin that looks paired but silently lost a behavior.

---

## 3. REBUILD — global scope specifics

Source `~/.claude` → targets `~/.codex` (config, agents, hooks, rules) + `~/.agents/skills` (skills).

Mapping (author-controlled only; everything else is generated state, excluded):

| `~/.claude` | Codex target | Step |
|---|---|---|
| `CLAUDE.md` (portable policy source) | reconcile into `~/.codex/AGENTS.md`, retaining Codex-specific guidance | R2 |
| `settings.json` | reconcile into `~/.codex/config.toml` | R3 |
| `agents/*.md` | `~/.codex/agents/*.toml` | R4 |
| `skills/<name>/` | `~/.agents/skills/<name>/` | R5 |
| `commands/*.md` | `~/.agents/skills/commands/<name>/` | R6 |
| `hooks/` + settings hooks | `~/.codex/hooks.json` + `~/.codex/hooks/` | R7 |
| `rules/*.md` (prompt rules) | `AGENTS.md` path sections / skills — NOT `.codex/rules` | R2/R8 |
| Bash permission patterns | `~/.codex/rules/*.rules` (`prefix_rule`) | R8 |
| `.mcp.json` / `~/.claude.json` | `~/.codex/config.toml [mcp_servers.*]` | R9 |
| Plan artifacts | `~/llm-plan-links/<plan-folder>/` convention | R10 |
| `bin/`, `scripts/` | neutral bin / shared logic + adapters | R10 |

Preserve in `~/.codex/config.toml`: `model`, `model_reasoning_effort`, `approval_policy`, `sandbox_mode`, `[agents]`, Codex-only `[mcp_servers.*]` blocks + their per-tool tables — unless the user is intentionally changing them. Preserve `~/.codex/rules/default.rules` unless replacing policy.

The human `skills/INDEX.md`, and any custom catalog or router you maintain for Claude, are **Claude-only** — they have no Codex counterpart and are **not** mirrored. Codex uses its native catalog scan. Do not invent a Codex index file.

---

## 4. REBUILD — project scope specifics

Source `<repo>/.claude` (+ root `CLAUDE.md`, `AGENTS.md`) → targets `<repo>/.codex` + `<repo>/.agents/skills`.

Discover root instruction files and the current `.claude`, `.codex`, and `.agents` surfaces from disk before building the worklist. Compute counts from that inventory, reconcile existing twins, and create only absent author-controlled targets; do not assume a tree is missing.

| Project source | Codex target | Notes |
|---|---|---|
| root `CLAUDE.md` (portable policy source) | root `AGENTS.md` | Reconcile portable policy into any existing mirror; preserve native runtime guidance |
| `.claude/agents/*.md` | `.codex/agents/*.toml` | one TOML per agent; map tool limits to sandbox settings |
| `.claude/commands/*.md` | `.agents/skills/commands/<name>/` | explicit-only skills; report `/name`→`$name` |
| `.claude/hooks/` | `.codex/hooks.json` + `.codex/hooks/` | native command/MCP contracts; skipped handlers and hash-trust limits |
| `.claude/skills/` | `.agents/skills/` | twin each; register per side |
| `settings.json` | `.codex/config.toml` | trusted project required, else inert |
| `settings.local.json` | no exact target | CLI/profile/gitignored strategy |
| plain project documents | reference them from `AGENTS.md` or keep as repo docs | docs, not a runtime surface — DOCUMENT_ONLY |

Trust gate: confirm Codex trusts `<repo>` before the project `.codex/` layer does anything. Register project skill twins on both sides — Claude side in `<repo>/.claude/skills/` with any project index updated, Codex side via correct path + concise description.

---

## 5. Procedure SURGICAL — one artifact

The everyday case, and the path skill-creator calls. Use when one (or a few) artifacts are added, edited, renamed, or removed on one side and need the twin created, refreshed, or deleted on the other.

1. **Identify** the artifact kind, scope, and direction (Claude→Codex or Codex→Claude).
2. **Assign a fidelity class** (`SKILL.md` table).
3. **Follow the artifact's playbook** in `pairing-playbooks.md` (§1 skill, §2 command, §3 agent, §4 hook, §5 instructions, §6 settings, §7 permissions, §8 MCP, §9 plugin, §10 plans, §11 memory).
4. **Emit the native target file** using the exact schema in `codex-native-schemas.md`.
5. **Register both sides** (dual-registration law): Codex side = correct path + concise description + optional `openai.yaml`; Claude side = native registration (folder, frontmatter, `skills/INDEX.md`, callers, STATIC verification) when a Claude skill was authored/renamed.
6. **Verify** the one artifact (§7, scoped): discovery, invocation, and — for hooks/permissions — allow/block behavior.
7. **Report**: file(s) emitted both sides, fidelity class, residual losses.

**Revision / patch variant.** When the artifact already has a twin and the user wants it optimized: re-read both sides, diff intent vs current twin, apply the minimal change to the twin, update affected registration, and reuse valid evidence. Run only checks invalidated by the revision or native-specific proof not established on the source. Do not regenerate the whole scope for a one-artifact patch — that is a REBUILD and costs far more.

**Removal variant.** Deleting an artifact on one side: remove the twin on the other, then check nothing referenced it (Codex `openai.yaml` deps, hooks; Claude `skills/INDEX.md` rows, callers, agent `skills:` lists and any custom catalog). A dangling reference is a silent hole.

---

## 6. Procedure AUDIT — read-only parity diff

Use when the user wants to know what is out of sync. **Write nothing; propose only.**

1. Run the read-only audit commands in `SKILL.md` (skill diff, agent diff, instruction presence).
2. Classify each artifact: paired / drifted (twin exists but stale) / unpaired / never-mirror.
3. Rank the worklist by blast radius: instructions and permissions first, then agents and hooks, then skills, then commands.
4. Report the diff + worklist. Offer to run SURGICAL on the top items or a scoped REBUILD. Do not translate anything in this mode.

---

## 7. Verification battery (shared)

Scale to changed surfaces and the canonical [verification policy](../../skill-creator/references/verification-and-eval-admission.md), not a fixed battery. The following checks are conditional on their surface changing. STATIC is default; model-backed checks require admission. Native parity alone never requires a model run or invalidates existing evidence:

- **Parsers pass:** JSON/TOML/YAML/frontmatter all parse on both sides.
- **Secret scan passes:** no secret values landed in any emitted file.
- **No canonical skills in `.codex/skills`;** all skill twins are under `.agents/skills`. Pre-existing `.codex/skills` wrappers from an older layout are legacy: leave them in place until the user decides on discovery and trust.
- **No legacy inline profiles introduced** where separate profile files were intended (but do not rewrite a working inline profile without approval — §1).
- **Instruction discovery** resolves from scope root AND a representative subdirectory; check Codex `project_doc_max_bytes` truncation and Claude `/context`.
- **Project trust** confirmed for any repo `.codex/` layer.
- **MCP servers** list correctly in each runtime; startup/tool timeouts and parallel-call safety tested where the CLI is available.
- **Agent discovery** works; required TOML fields present; model names valid.
- **Hook discovery + trust:** hashes reviewed/trusted; allow/block/post fire as intended; security guards fail closed: each Claude command or HTTP guard carries `"onFailure": "block"`, each guard denies an unreadable payload, and a forced crash of one guard leaves its tool blocked.
- **Explicit command-skill invocation** works (`$name` / `/skills`).
- **Sandbox filesystem/network** enforce least privilege.
- **Generated state excluded;** no caches/history/transcripts staged.
- **Foreign sentinel blocks** byte-preserved.
- **Counts computed from disk**, not asserted (skill twin count, agent count).
- **Claude registration:** `quick_validate.py` passes, links resolve and the index entry is present. No automatic eval rows, baselines or regression campaign.

---

## 8. Rollback

Every REBUILD and destructive SURGICAL states its rollback before writing:
- Author-controlled config is restorable from the timestamped backup dir.
- Codex-only preserved blocks were never modified, so `config.toml` reverts by restoring the backup.
- Generated state and secrets were never touched, so nothing operational needs recovery.
- Re-authentication is independent per runtime — no credential was moved, so none needs restoring.

State the exact restore command form in the report (e.g. restore `config.toml`, `agents/`, `hooks/`, `rules/`, and `~/.agents/skills/` from `<backup-dir>`), so the user can undo in one step.

---

## 9. skill-creator cross-reference

For scopes that use Codex, `skill-creator` hands twin work to this skill in both directions. When a skill is created, added, imported, copied, edited, optimized, re-described, renamed, moved, delisted, or removed there, run the **SURGICAL** procedure from the source runtime to its native twin, update both registrations, and apply the one-pass rule in [the runtime scope contract](../../skill-creator/references/codex-cascade.md). The done-line report includes both paths, fidelity, registration, validation, and residual loss. If Codex is not in use for that scope, record the explicit N/A result rather than skipping silently.
