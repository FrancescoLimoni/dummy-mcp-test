---
description: Save current progress and suspend the planner — use /3D-planner:resume to continue later
---

## Trigger
`/3D-planner:pause`

## Effect
Sets session status to `paused`, saves the current phase in the session file, and prints a summary to the terminal: current phase, what was completed, what remains. The lock is preserved (not released) so the session file records who paused it and when.

## Preconditions
Active session in any phase (`P1`, `P2`, `P3`, `P3_APPROVED`, `P4`). Returns error if no active session or if plan is already complete.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (`/3D-planner:pause`).
