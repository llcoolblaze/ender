---
feature: <feature-id>
mission: <slug>
started_at: <iso8601>
ended_at: <iso8601>
commit: <sha or "none">
outcome: complete | complete-pending-validation | partial | blocked | failed
---

## Completed
-

## Not completed (in scope but skipped)
- <none, or list with reason>

## Commands run
| Command | Exit code | Notes |
|---|---|---|
|  |  |  |

## Issues discovered (in scope or adjacent)
- <none, or list with recommended action>

## Procedures followed
- Read spec: yes | no
- Read broadcast state (battle-log.md tail): yes | no
- Made single commit: yes | no
- Touched only feature scope: yes | no — <explain if no>

## Victory conditions
| Condition | Satisfied locally? | Evidence |
|---|---|---|
|  |  |  |

<!-- Include the following section ONLY when outcome is `blocked`: -->
## Blocker (required when outcome: blocked)
<specific question the Commander/Hegemon needs to answer; cite the spec or condition that's ambiguous>

<!-- Include the following section ONLY when outcome is `failed`: -->
## Why it failed (required when outcome: failed)
<what was attempted, what didn't work, what root-cause analysis you did before giving up; if you didn't run simulator-replay, say so>
