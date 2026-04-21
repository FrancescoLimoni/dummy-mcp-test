---
description: Start planning a new feature or product — the Planner will guide you through requirements, review, PRD, and issue creation
---

## Trigger
`/3D-planner:start`

## Effect
Mandatory entry point. Creates a new session file, acquires the lock, and begins **Phase 1 (Requirements Gathering)** using the `grill-me` skill. The git branch is **not** created here — it is created later at the `P3_APPROVED → P4` transition, when the plan is fully approved and can be given a meaningful name. If a completed plan already exists (session file with status `complete`), starts a fresh session for a new plan. If a session is already active, returns an error and suggests `/3D-planner:abort`.

## Preconditions
No active session. If a session exists with status `active` or `paused`, the command is blocked.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (Phase Transitions) and **Phase 1**.
