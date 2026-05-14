---
name: after-action-reports
description: Use when a Toon Leader finishes a feature, when reading or repairing AARs, or when context appears to be lost between features in a mission.
---

# After-Action Reports

## Why this exists

Battle School graduates didn't end a sparring session and walk off — they debriefed. Every move replayed, every loss named.

The mission self-heals at engagement boundaries, but only if AARs are honest forensic records. An AAR that says "complete" when work was partial is worse than one that says "failed" — the Commander can act on failure, but cannot act on a lie.

A Toon Leader's job is not done when the code is written. It is done when the AAR is written.

## Required template

Every AAR is `.ender/<slug>/aars/<feature-id>.md`:

```markdown
---
feature: <feature-id>
mission: <slug>
started_at: <iso8601>
ended_at: <iso8601>
commit: <sha or "none">
outcome: complete | complete-pending-validation | partial | blocked | failed
---

## Completed
- <thing>
- <thing>

## Not completed (in scope but skipped)
- <thing> — <reason>

## Commands run
| Command | Exit code | Notes |
|---|---|---|
| `npm test -- auth` | 0 | 12 passed |
| `npm run lint` | 1 | warning in unrelated file, left as-is |

## Issues discovered (in scope or adjacent)
- <issue> — recommended action: <action>

## Procedures followed
- Read spec: yes
- Read broadcast state (battle-log.md tail): yes
- Made single commit: yes
- Touched only feature scope: yes | no — <explain if no>

## Victory conditions
| Condition | Satisfied locally? | Evidence |
|---|---|---|
| V1 | yes | tests/auth.test.ts::login |
| V2 | unverified | needs Petra live-fire |

## Blocker (required when outcome: blocked)
<specific question the Commander/Hegemon needs to answer; cite the spec or condition that's ambiguous>

## Why it failed (required when outcome: failed)
<what was attempted, what didn't work, what root-cause analysis you did; if you skipped simulator-replay, say so>
```

Omit the `Blocker` / `Why it failed` sections when the outcome doesn't require them. Include them verbatim when it does — the Commander parses these for routing decisions, and missing them on a blocked/failed AAR makes the report unusable for resume.

## Outcomes — pick exactly one

- `complete` — implemented; local checks pass; every in-scope condition has cited evidence (test name, check command) in the Victory conditions table
- `complete-pending-validation` — implemented; local checks pass; some conditions need live-fire to confirm
- `partial` — some sub-requirements deferred (list under "Not completed")
- `blocked` — cannot proceed without Commander/Hegemon clarification (specify the question)
- `failed` — attempted, could not make it work (specify why)

### The Iron Rule of `complete`

You may NOT claim `outcome: complete` if any of these are true:

- The Commands run table does not include the verification command(s) for the area you touched
- Any command in the Commands run table has a non-zero exit code (unless explicitly noted as expected)
- Any in-scope victory condition's Evidence cell is empty, says "manually verified," or says "I think so"
- You commented out a failing test to make the suite pass
- You wrote the test after the implementation and it passed on first run (that's tests-after wearing a tests-first costume — see `aim-before-fire`)

If any of these is true, the correct outcome is `complete-pending-validation`, `partial`, or `failed`. The Iron Rule is the line between honest reporting and drift.

## How the Commander uses this

- Reads the AAR before declaring the feature done.
- Catches drift: a `complete` outcome with empty victory-condition evidence is suspicious.
- At engagement boundaries, the set of AARs + the victory conditions drive what Mazer and Petra check.
- If an AAR lists an issue under "Issues discovered," the Commander decides whether to scope a follow-up feature or accept the drift.

## Common mistakes

| Mistake | Fix |
|---|---|
| Outcome `complete` but Not-completed has entries | Use `partial` |
| Commands table omitted | Re-do — the table is non-optional |
| "All tests pass" without naming which tests ran | List the actual commands |
| Issues left out because "they're not really my problem" | List them. The Commander decides scope. |
| AAR written before the commit lands | Write it after; include the SHA |
