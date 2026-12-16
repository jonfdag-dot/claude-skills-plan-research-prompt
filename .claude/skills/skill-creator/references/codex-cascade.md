# Runtime scope

This starter provisions Claude only. Cross-runtime parity is explicitly N/A by default, and no Codex configuration, native catalog or agent definition is installed. The bundled [codex-mirror](../../codex-mirror/SKILL.md) skill is a translation procedure to select on request; its presence does not provision Codex. A request to maintain the copied Claude skills does not imply creating another runtime.

If a task explicitly adds Codex to a scope, use `codex-mirror` for that scope: make one source-to-target pass per logical edit, do not let the derived twin trigger another pass, and reconcile twins that changed independently before overwriting either side. For any added runtime, translate its discovery, invocation, tools, permission policy, models and metadata natively. Preserve portable intent, report residual differences and keep generated state, credentials and session history out of the port. A folder copy cannot establish behavioral parity.
