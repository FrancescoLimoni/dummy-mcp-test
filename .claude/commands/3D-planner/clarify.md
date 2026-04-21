---
description: Amend a specific GitHub issue or the published PRD without restarting the plan
---

## Trigger
`/3D-planner:clarify`

## Effect
Opens a clarification flow. Agent asks "What do you want to clarify?" and offers the sub-flows available for the current state:

**Sub-flow A — Specific GitHub Issue:** Edit the issue directly on GitHub. Change is logged and confirmed with the user before applying. Available from `P4`, `P5`, and `COMPLETE`.

**Sub-flow B — The PRD:** Reopen the PRD, make the amendment, re-publish to GitHub, flag any existing issues that may be affected. Available from `P3_APPROVED`, `P4`, `P5`, and `COMPLETE`. When used from `P3_APPROVED`, the state returns to `P3` and a new `/3D-planner:approve-prd` is required.

No destructive changes are made without explicit user confirmation.

## Preconditions
Active session with finalized artifacts (PRD must exist for sub-flow B, issues must exist for sub-flow A). Returns error if in `P1`, `P2`, `P3`, or `PAUSED`.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (`/3D-planner:clarify`).
