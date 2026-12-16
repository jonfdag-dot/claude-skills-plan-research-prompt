# Ready-to-paste prompts

Copy-paste prompts a user pastes into a fresh Claude Code session to trigger each `codex-mirror` procedure cleanly. Each is written to route to this skill and name its procedure, so a session with no prior context still does the right thing. Keep them here so "the rewiring" is always the same process. Adjust the bracketed parts before pasting.

---

## Prompt 1 — Full REBUILD of the global Codex side from `~/.claude`

> Use the **codex-mirror** skill, **REBUILD** procedure, global scope. Rebuild my entire OpenAI Codex configuration so it is a full native twin of my Claude Code global config at `~/.claude`, replacing the current stale Codex config — but as a behavioral rebuild, **not** a byte copy.
>
> Requirements:
> - Back up all author-controlled Codex config to a timestamped dir first and tell me the path.
> - Keep `~/.claude/CLAUDE.md` canonical for portable policy and reconcile it into `~/.codex/AGENTS.md`, preserving Codex-specific runtime guidance.
> - **Reconcile** `~/.codex/config.toml` — refresh Claude-derived sections but preserve my working Codex-only blocks (`model`, `sandbox_mode`, `approval_policy`, `[agents]`, `[mcp_servers.*]` and their per-tool tables). Show me the diff before applying.
> - Compile each `~/.claude/agents/*.md` to `~/.codex/agents/*.toml`.
> - Twin every `~/.claude/skills/<name>/` into `~/.agents/skills/<name>/` (NOT `.codex/skills`), with Codex-native metadata and short catalog-safe descriptions.
> - Convert `~/.claude/commands/*.md` into explicit-only command skills under `~/.agents/skills/commands/`.
> - Port command hooks to `~/.codex/hooks.json` + `~/.codex/hooks/`; redesign or flag the rest.
> - Rebuild permissions as sandbox/approval + `rules/*.rules`; translate only safe literal prefixes.
> - Never copy secrets or generated state (auth, history, sessions, logs, caches, memories).
> - Register twins on both sides and run the verification battery.
> - Give me a parity report: every file emitted, every fidelity class, every residual gap, the preserved Codex-only blocks, the backup path, and the one-step rollback.
>
> This is a destructive replace of author-controlled config — show me the plan and the diff and wait for my explicit go-ahead before overwriting anything.

---

## Prompt 2 — Mirror one project's `.claude` → `AGENTS.md` + `.codex` + `.agents/skills`

> Use the **codex-mirror** skill, **REBUILD** procedure, project scope for `[repo]`. Reconcile its current Codex surfaces with native twins of the author-controlled `.claude` artifacts, using the skill's procedural framework.
>
> Requirements:
> - Inventory the current root instruction files and `.claude`, `.codex`, and `.agents` trees from disk. Confirm Codex trusts `[repo]`; if not, tell me — the project `.codex` layer is inert until trusted.
> - Keep `CLAUDE.md` canonical for portable policy and reconcile that policy into `AGENTS.md`, preserving native runtime guidance and existing edits.
> - Reconcile current `[repo]/.codex/` targets: `config.toml` from `.claude/settings.json` (trusted-project), `agents/*.toml` from discovered `.claude/agents/*.md`, `hooks.json` + `hooks/` from discovered `.claude/hooks/` (command hooks; flag the rest), and `rules/*.rules` for safe shell policy. Create only missing targets.
> - Reconcile discovered `.claude/skills/` with twins under `[repo]/.agents/skills/`, plus discovered `.claude/commands/` as explicit-only command skills; compute counts from disk.
> - Treat plain project documents as docs (reference them from AGENTS.md; don't turn them into runtime files). `settings.local.json` has no exact Codex target — use a CLI/profile/gitignored strategy and tell me which.
> - Back up anything you replace, register twins on both sides (Claude side in the project's own `.claude/skills/`), run the verification battery, and give me the parity report with residual gaps.

---

## Prompt 3 — SURGICAL: add a new skill (or agent/command/hook) to the Codex side

> Use the **codex-mirror** skill, **SURGICAL** procedure. I just added `[skill-name]` under `[~/.claude/skills or <repo>/.claude/skills]`. Create its Codex twin under the matching `.agents/skills/` (NOT `.codex/skills`), strip Claude-only frontmatter, add `agents/openai.yaml` if it needs invocation policy or MCP deps, register it on both sides, verify discovery, and report the twin path plus any residual gaps. Don't rebuild anything else.

---

## Prompt 4 — SURGICAL patch/revision of an existing Codex twin

> Use the **codex-mirror** skill, **SURGICAL** procedure, revision variant. The Claude artifact `[name]` at `[path]` changed. Diff its intent against the existing Codex twin at `[.agents/skills or .codex/agents path]`, apply the minimal change to bring the twin back into parity, re-register, re-verify, and report just what changed. Do not regenerate the whole scope.

---

## Prompt 5 — AUDIT: read-only parity check

> Use the **codex-mirror** skill, **AUDIT** procedure, `[global or <repo>]` scope. Don't write anything. Diff my Claude config against my Codex config, classify every author-controlled artifact as paired / drifted / unpaired / never-mirror, rank the gaps by blast radius, and give me a worklist. Then tell me whether to fix the top items surgically or do a scoped rebuild.

---

## Notes

- Prompts 1 and 2 perform a destructive replace of author-controlled config; the skill will back up and show a diff first, and wait for approval before overwriting. That gate is intentional.
- Prompts 3–5 are the common case and are non-destructive (3 adds, 4 patches one twin, 5 audits).
- The `codex` CLI may be absent from PATH; when it is, the skill treats Codex as a maintained file tree and flags version-sensitive syntax as unverified rather than guessing.
