---
description: Lock and publish the PRD to GitHub — does not start issue creation yet, you will be asked to confirm before proceeding
---

## Trigger
`/3D-planner:approve-prd`

## Effect
Locks the PRD and publishes it to GitHub. Transitions to **P3_APPROVED** state. The Planner then asks: "PRD published. When you're ready to proceed with issue decomposition, confirm." Issue creation does **not** start automatically — a separate conversational confirmation is required. This gives the team time to review the published PRD before proceeding.

## Preconditions
Active session in Phase 3 (`P3`). Returns error if PRD has not been written yet or if already approved.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (Phase Transitions) and **P3_APPROVED — Conversational Gate**.
