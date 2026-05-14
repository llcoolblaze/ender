---
description: Formally stop a mission. Records the reason and terminal state (failed | aborted), suggests a retro before the mission goes cold. Destructive — requires explicit confirmation.
argument-hint: [mission-slug] [reason text — required] [--as failed|aborted, default aborted]
---

Stop a mission and record why. Failed and aborted are different shapes of "this mission won't ship as planned":

- **aborted** — stopped for external reasons (priorities shifted, blocked dependency, deprioritized). The plan was still tenable; we chose not to continue.
- **failed** — tried to complete and couldn't. Engagements wouldn't validate, conditions kept slipping, no path forward.

The retro that follows asks different questions for each — choose carefully.

## Process

### Phase 1 — Resolve target

- Parse args: slug (required positional), reason (the rest of the line up to `--as`), optional `--as failed|aborted` (default `aborted`)
- If slug is missing, list active missions (status ∈ {planning, approved, in_progress}) and ask the Hegemon which one.
- If reason is missing, abort is invalid — refuse and ask for one. A mission stop without a reason poisons the retro.

### Phase 2 — Confirm with the Hegemon

This is a destructive state transition. Use `AskUserQuestion` to confirm:

> "Mark mission `<slug>` as `<failed|aborted>` with reason: `<reason>`? Current state: engagement <N>, feature <id>, <X> AARs written. You can re-open the mission later by manually editing state.json, but the abort is the canonical record. Proceed?"

If the Hegemon declines, do nothing. Don't suggest workarounds — they declined.

### Phase 3 — Apply the transition

Edit `state.json`:

```json
{
  ...
  "status": "<failed | aborted>",
  "aborted_at": "<iso8601>",
  "aborted_reason": "<reason>",
  "aborted_at_engagement": <N>,
  "aborted_at_feature": "<id-or-null>"
}
```

Append to `battle-log.md`: `<iso8601>  abort  status=<failed|aborted>  reason="<reason>"`

### Phase 4 — Suggest retro

Tell the Hegemon:
> Mission `<slug>` marked as `<failed|aborted>`. The work is preserved (commits, AARs, validation reports). To capture lessons before the mission goes cold, run `/ender:retro <slug>`. Retros on failed/aborted missions are the most valuable kind.

Don't run the retro automatically — the Hegemon may not be ready to debrief immediately, and forced retros produce sanitized output.

## Don't

- Don't allow abort without a reason. The reason is the seed of the retro.
- Don't delete or rewrite AARs, validation reports, or commits. They're evidence.
- Don't auto-run `/ender:retro`. Let the Hegemon choose when.
- Don't transition a mission already in a terminal state (`completed`, `failed`, `aborted`) to a different terminal state — that's revisionism. If the Hegemon wants to change the verdict, they must say so explicitly, and the original terminal state is preserved in `battle-log.md`.
- Don't accept "we'll come back to this later" as a reason — that's just a pause. Either the mission is stopped or it isn't. If they want to pause, leave it `in_progress` and stop running commands against it.

## Difference from `/ender:resume`

`/ender:resume` picks up a stalled mission. `/ender:abort` formally stops one. If the Hegemon says "this mission is stuck," resume first to diagnose. If after resume the diagnosis is "this won't ship," then abort.
