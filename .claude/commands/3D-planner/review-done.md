---
description: Close the design review and move on to writing the PRD
---

## Trigger
`/3D-planner:review-done`

## Effect
Closes **Phase 2 (Design Review)** and transitions to **Phase 3 (PRD Writing)** using the `write-a-prd` skill. Equivalent to choosing "Option B — Proceed to PRD" at the resolution complete gate.

The enriched PRD will include: Overview & Goals, Architectural Decisions, Risks, User Stories, Functional Requirements, Non-Functional Requirements, Acceptance Criteria, Out of Scope, and Milestones.

## Preconditions
- Active session in Phase 2 (`P2`)
- All findings in the current analysis round must be resolved (`current_round_findings == current_round_resolved`)

Returns error if in any other phase, or if unresolved findings remain.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (Phase Transitions), **Phase 2**, and **Phase 3**.
