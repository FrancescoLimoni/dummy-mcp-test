---
description: Terminate the current plan — deletes session state, cannot be resumed
---

## Trigger
`/3D-planner:abort`

## Effect
Hard stop. Asks for confirmation: "Are you sure? The plan will be terminated." On confirmation, deletes the session file. The plan cannot be resumed after abort — a new `/3D-planner:start` is required.

Abort does **not** clean up GitHub artifacts. Any PRD or issues already published to GitHub remain as-is.

## Preconditions
Active or paused session. Returns error if no session exists or if plan is already complete.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (`/3D-planner:abort`).
