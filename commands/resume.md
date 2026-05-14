---
description: Resume a stalled mission. Reads state, recent AARs, and battle-log; figures out what's next; surfaces blockers; recommends or executes the next step.
argument-hint: [mission-slug, optional — defaults to most recently active]
---

A mission can stall for many reasons: a Toon Leader wrote a `blocked` AAR, validation surfaced failures that need scoping, a session ended mid-engagement, the Hegemon stepped away. This command picks the mission back up.

## Process

1. **Locate the mission.**
   - If `$ARGUMENTS` is a slug, use that.
   - Otherwise find the mission in `.ender/` with the most recent `state.json` activity.
   - If none exist, tell the Hegemon there's nothing to resume and exit.

2. **Read everything.** In parallel:
   - `state.json` — current cursor (engagement, feature, active role, status)
   - `battle-plan.md` — full feature list
   - `victory-conditions.md` — for context
   - The last 3 AARs in `aars/` (sorted by mtime)
   - Tail of `battle-log.md` (last 30 lines)
   - The most recent file in `validation/` if any

3. **Diagnose the stall.** Determine which case applies — these are the canonical states:

   | Signal | Diagnosis | Next step |
   |---|---|---|
   | `state.json` status = `planning` | Never approved | Re-open scoping conversation with the Hegemon. |
   | Latest AAR `outcome: blocked` | Toon Leader needed clarification | Surface the question to the Hegemon, get an answer, then re-dispatch. |
   | Latest AAR `outcome: failed` | Implementation gave up | Decide: re-scope the feature, simplify, or escalate to the Hegemon. |
   | Latest AAR `outcome: partial` | Feature unfinished | Re-dispatch a Toon Leader with the remaining sub-requirements. |
   | All current-engagement features have `outcome: complete` AARs, but no `validation/engagement-<N>-mazer.md` | Validation never ran | Recommend `/ender:validate`. |
   | `validation/engagement-<N>-mazer.md` or `petra.md` shows failures, but no follow-up features added to plan | Validation findings need scoping | Read the validation report; append follow-up features to `battle-plan.md`; tell the Hegemon. |
   | Current feature has no AAR but `state.json` says `active_role: toon-leader` | Session ended mid-flight | Check git for uncommitted changes — if any, alert the Hegemon (don't auto-discard). Otherwise re-dispatch. |
   | Engagement complete, validation passed, but `current_engagement` not advanced | Bookkeeping miss | Advance `state.json`. Recommend `/ender:next`. |

4. **Present the diagnosis.** One short paragraph: "Mission `<slug>` is stalled because <reason>. Last AAR was `<feature-id>` (`<outcome>`) — `<one-line>`. Recommended next step: `<action>`."

5. **Offer the next step.** Use `AskUserQuestion` if the path forward is ambiguous (e.g., blocked AAR needs the Hegemon's call; validation findings need scoping decisions). Otherwise just recommend the right command (`/ender:next`, `/ender:validate`, `/ender:start` for a fresh mission) and stop.

## Safety rules

- **Never auto-discard uncommitted changes.** If you find an unclean git state, surface it. The Hegemon may have in-progress work the previous Toon Leader didn't finish.
- **Never auto-advance past a validation failure.** Follow-up features must be scoped explicitly — don't sweep failed conditions under the rug.
- **Never auto-edit the `victory-conditions.md`.** Conditions can only change with the Hegemon's approval. If a stall suggests a condition is wrong, raise it.

## Don't

- Don't run the next action without confirming the diagnosis. Resume reads first, suggests second, executes only with consent.
- Don't summarize the whole mission. Focus on what stalled and what unblocks it.
- Don't rewrite history. If an AAR was wrong, repair it via `/ender:aar`, not by silently overwriting.
