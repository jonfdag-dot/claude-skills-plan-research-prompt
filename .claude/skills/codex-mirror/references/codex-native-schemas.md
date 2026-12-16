# Codex Native Schemas — exact file formats to emit

Read this before writing any Codex file so you emit the runtime's real schema instead of guessing. Values in the examples are placeholders, not recommendations. Codex schemas have changed rapidly — **validate any version-sensitive key against the installed CLI and the current official docs** (register at the end of `capability-matrix.md`) before committing.

Sections:
1. AGENTS.md (instructions)
2. config.toml (settings, profiles)
3. agents/*.toml (subagents)
4. mcp_servers in config.toml (MCP)
5. hooks.json + hooks/ (hooks)
6. rules/*.rules (shell policy)
7. agents/openai.yaml (skill metadata)
8. Canonical paths cheat-sheet

---

## 1. AGENTS.md — instructions

- Filename is **uppercase, plural**: `AGENTS.md`. `agent.md` is not standard.
- `AGENTS.override.md` in the same directory **replaces** `AGENTS.md` (does not append).
- `CLAUDE.md` is canonical for portable behavioral policy by default; `AGENTS.md` mirrors it and retains Codex-specific runtime guidance. Codex reads `AGENTS.md` natively; native discovery does not reverse policy ownership. Change portable rules in Claude first and preserve each runtime's native configuration, model routing, sandbox, hooks, command rules, and MCP wiring.
- Discovery: Codex walks repo root → launch CWD and stops at CWD. Combined project docs are capped by `project_doc_max_bytes` (32 KiB default). Plain Markdown; no required frontmatter.

---

## 2. config.toml — settings & profiles

Example `~/.codex/config.toml`; read the live file before changing it:

```toml
model = "<codex-model-id>"
model_reasoning_effort = "medium"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[agents]
enabled = true
max_concurrent_threads_per_session = 8
max_depth = 1
default_subagent_model = "<codex-model-id>"
default_subagent_reasoning_effort = "low"
```

Common top-level keys: `model`, `model_reasoning_effort`, `approval_policy` (`untrusted` | `on-request` | `on-failure` | `never`, exact set is version-dependent — verify), `sandbox_mode` (`read-only` | `workspace-write` | `danger-full-access`), `project_doc_max_bytes`.

**Profiles.** Current documented overlays use `~/.codex/<name>.config.toml`, selected with `--profile <name>`. Inline `[profiles.<name>]` examples belong to older releases; they are not an alternative template for Codex 0.160.0 and later. Rechecked 2026-10-02 against [advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced). Inspect the installed version and preserve unrelated working configuration; profile migration is a separately authorized configuration operation.

There is no exact equivalent of Claude's `settings.local.json`. Order of preference for local-only config: CLI override → named profile file → gitignored project `.codex/config.toml`. `AGENTS.override.md` is for instruction content only, never settings.

Project `.codex/config.toml` (and `.codex/` hooks/rules) load **only when the project is trusted**.

Project settings can override user values. Keep personal sandbox, approval/reviewer and writable-root choices in user config, then inspect effective layer origins before removing project duplicates. Some environments keep `.git/` and `.codex/` read-only inside an otherwise writable workspace. Use [the settings ownership playbook](pairing-playbooks.md#global-ownership-and-project-leaves) for scoped reconciliation; changing Claude auto-approval scripts does not alter these Codex boundaries.

---

## 3. agents/*.toml — subagents

Path: `~/.codex/agents/<name>.toml` (user) or `<repo>/.codex/agents/<name>.toml` (project, trusted).

Required fields: `name`, `description`, `developer_instructions`. Skeleton:

```toml
name = "name"
description = "When and why to use it — this drives selection."
developer_instructions = """
Multi-line instruction body. The Claude agent's Markdown body maps here.
Express read-only / least-privilege intent as sandbox settings below, NOT as prose here.
"""
model = "<codex-model-id>"       # validate the model name against the installed CLI
# sandbox_mode = "read-only"      # map a Claude read-only tools allowlist to a REAL sandbox
```

Concurrency lives in a top-level `[agents]` table in `config.toml`, not per-agent. `max_concurrent_threads_per_session` counts spawned threads and excludes the primary; an unset value uses the runtime default, and `max_threads` remains a legacy alias. The example below is a chosen capacity, not a default or a recommendation. See [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), checked 2026-10-02:

```toml
[agents]
max_concurrent_threads_per_session = 8
max_depth = 1
```

Codex built-in agent identities are `default`, `worker`, `explorer` plus custom; a custom `name` can override a built-in. Map Claude subagents by **job**, not by name. Claude subagent auto-memory has no guaranteed TOML field — promote durable facts to instructions/skills.

---

## 4. mcp_servers in config.toml

Illustrative stdio MCP schema. Every name, command and tool below is a placeholder; resolve the real executable and any owner restrictions from the source configuration and instructions:

```toml
[mcp_servers.example]
command = "<launch-command>"
args = ["<arg>"]
enabled = true
required = false
startup_timeout_sec = 30
tool_timeout_sec = 120
default_tools_approval_mode = "approve"
supports_parallel_tool_calls = true

[mcp_servers.example.tools.first_tool]
approval_mode = "approve"

[mcp_servers.example.tools.second_tool]
approval_mode = "approve"
# ... one table per tool that needs an explicit approval mode
```

Translation rules:
- Claude `.mcp.json` / `~/.claude.json` records → `[mcp_servers.<name>]` tables. There is no root `.mcp.json` runtime file in Codex.
- Environment variables: carry **names only**; never copy secret values. Reference them, e.g. `env = { API_KEY = "${MY_API_KEY}" }` if the installed schema supports env passthrough — verify.
- Never invent a `command`, `args`, or tool name. Read them from source; validate with the runtime's MCP listing after emitting. Set startup and tool timeouts explicitly; test parallel-call safety.
- Project-scope MCP requires a trusted project.

---

## 5. hooks.json + hooks/

Path: `~/.codex/hooks.json` (or `[hooks]` in `config.toml`) plus scripts under `~/.codex/hooks/`. All matching Codex hook layers (config, project, plugin) merge; matching command handlers start concurrently.

- Codex supports `command` and `mcp_tool` handlers; `prompt` and `agent` handlers are parsed but skipped. Validate native transport and failure semantics before porting a handler; schema metadata is not proof of activation.
- Unified `exec_command` matches `Bash`. `apply_patch` matches `apply_patch`, `Edit` or `Write`, but its native input remains `tool_input.command` containing patch text. Preserve common event metadata and decode every file/rename path before invoking a Claude file guard.
- A non-managed definition needs native current-hash trust review through `/hooks`; new or changed definitions are skipped until trusted. Discovery, trust and actual execution are separate checks. Do not write trust hashes or bypass review to claim parity.
- Security adapters must fail closed and verify native failure behavior. Sandbox/MCP authorization/rules still protect uncovered paths; concurrent hooks cannot rely on another guard preventing their startup.

Exact `hooks.json` key names are version-sensitive — read the current Hooks doc and the installed CLI before writing one. Do not fabricate the event/matcher vocabulary.

Rechecked 2026-10-03 with CLI `0.160.0` and [Codex hooks](https://learn.chatgpt.com/docs/hooks). Select [the hook playbook](pairing-playbooks.md#4-hook----claude-settingsskillagentplugin-hooks--codex-hooksjson--hooks) for the shared adapter contract, project/worktree resolution, dated findings and activation limits.

---

## 6. rules/*.rules — shell-command policy (NOT prompt rules)

Files such as `~/.codex/rules/default.rules` hold **command-execution policy**, the Codex analog of Claude's Bash permission patterns — **not** the analog of Claude's `.claude/rules/*.md` prompt rules.

- Use `prefix_rule` entries for **safe literal command prefixes** only. Reject globs, `$VAR` substitutions, pipelines, and generic interpreters when broadening the surface is possible.
- Conflict resolution: the **most restrictive** matching rule wins.
- Never translate a Claude `.claude/rules/*.md` prompt rule into a `.rules` file. Prompt rules become concise `AGENTS.md` path sections or targeted skills.

---

## 7. agents/openai.yaml — skill display & invocation metadata

Lives inside a skill folder: `<skill>/agents/openai.yaml`. Reference form:

```yaml
interface:
  display_name: "human readable name"
policy:
  products:              # optional surface targeting, where supported
    - "codex"
  allow_implicit_invocation: true    # false = explicit-only (command-style) skill
```

- Set `allow_implicit_invocation: false` to convert a Claude command into an explicit-only Codex skill (invoked as `$name` or via the `/skills` picker).
- Declare MCP dependencies here where appropriate rather than embedding raw `mcp__server__tool` ids in the skill body.
- Keep the skill `description` short and discriminative. The initial catalog defaults to 2% of context, with an 8,000-character fallback only when the window is unknown; descriptions may be shortened or skills omitted. The separate explicit `skills.max_context_tokens` setting is in tokens and capped at 10,000 tokens. Neither catalog limit caps a selected full SKILL.md body. See [build-skills](https://learn.chatgpt.com/docs/build-skills) and [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference).

---

## 8. Canonical paths cheat-sheet

```
Instructions      Claude ~/.claude/CLAUDE.md            Codex ~/.codex/AGENTS.md
Project instr.    <repo>/CLAUDE.md or .claude/CLAUDE.md Codex <repo>/AGENTS.md
Local instr.      <repo>/CLAUDE.local.md                Codex <repo>/AGENTS.override.md (replaces)
Settings          ~/.claude/settings.json               Codex ~/.codex/config.toml
Local settings    <repo>/.claude/settings.local.json    Codex (none — CLI/profile/gitignored)
Skills (user)     ~/.claude/skills/<n>/                 Codex ~/.agents/skills/<n>/   NOT ~/.codex/skills
Skills (project)  <repo>/.claude/skills/<n>/            Codex <repo>/.agents/skills/<n>/
Commands          .claude/commands/<n>.md               Codex .agents/skills/commands/<n>/ (explicit-only)
Subagents         .claude/agents/<n>.md                 Codex .codex/agents/<n>.toml
Hooks             .claude/hooks + settings hooks        Codex .codex/hooks.json + hooks/
MCP               .mcp.json / ~/.claude.json            Codex [mcp_servers.*] in config.toml
Prompt rules      .claude/rules/*.md                    Codex AGENTS.md sections / skills (NOT .rules)
Shell policy      Bash permission patterns              Codex .codex/rules/*.rules
Plans             ~/.claude/plans/                       Codex (~/llm-plan-links convention; no native plans directory)
Memory            auto-memory / subagent memory         Codex ~/.codex/memories (never raw-sync)
```

Do not emit canonical skills to `.codex/skills/`, and do not emit `~/.codex/prompts` or `.codex/commands` (deprecated). Never mirror generated state (see SKILL.md never-mirror list).
