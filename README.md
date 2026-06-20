# Origin Open Schemas (v1.0)

Open, machine-readable schemas for agent-authored code review and merge. These
are the lingua franca for agents and forges to exchange **structured** diffs,
conflicts, merge decisions, and provenance — instead of line-diffs and
`<<<<<<<` conflict text. Published openly (MIT) as the interoperability wedge.

| Schema | What it describes |
|--------|-------------------|
| `SemanticDiff.json` | A typed, AST-level change graph for a PR (entities added/removed/renamed, signature changes, call-graph delta, risk signals) — not a line diff. |
| `ConflictDescriptor.json` | A merge conflict as a **structured object** (the conflicting entities + ranked, confidence-scored resolution candidates), not `<<<<<<<` markers. |
| `MergeState.json` | A machine-readable merge decision (PASS / ESCALATE / BLOCK) with per-lane verdicts and evidence. |
| `AgentContext.json` | Signed provenance for an agent's verdict (agent id, model, input digest, reasoning summary, confidence, signature) — so review decisions are auditable. |

Status: **v1.0 draft**, carried from the origin-lite engine and now the standard
for the Origin forge. Versioning: no breaking changes within a major; breaking
change ⇒ major bump + deprecation window.
