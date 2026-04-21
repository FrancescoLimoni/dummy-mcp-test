---
description: Close the design review loop and move on to writing the PRD
---

## Trigger
`/3D-planner:review-done`

## Effect
Closes **Phase 2 (Design Review)** and transitions to **Phase 3 (PRD Writing)** using the `write-a-prd` skill. The enriched PRD will include: Overview & Goals, Architectural Decisions, Risks, User Stories, Functional Requirements, Non-Functional Requirements, Acceptance Criteria, Out of Scope, and Milestones.

## Preconditions
Active session in Phase 2 (`P2`). Returns error if in any other phase.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (Phase Transitions) and **Phase 3**.
