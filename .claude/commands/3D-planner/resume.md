---
description: Resume a paused plan or take over a plan with an expired lock — picks up exactly where it left off
---

## Trigger
`/3D-planner:resume`

## Effect
Loads the session file, checks lock status, and resumes from the saved phase. If the session is paused with your own lock, resumes immediately. If locked by another developer: checks timeout (default 4h) — if expired, declares it and acquires the lock; if not expired, asks if you want to take control. Prints a summary of current phase and remaining steps before resuming.

## Preconditions
Session file must exist with status `paused` or `active`. Returns error if no file exists or if status is `complete`.

## Reference
`.claude/agents/planner/spec.md` — **State Transitions** (`/3D-planner:resume`).
