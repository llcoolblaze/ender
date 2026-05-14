---
description: Spar the draft battle plan. Dispatches Graff (strategic critique) and Anderson (engineering critique) in parallel, synthesizes findings, presents recommendations before the Hegemon approves.
argument-hint: [mission-slug, optional — defaults to active mission]
---

Sparring the plan before the Hegemon approves it. Plan errors compound across the whole mission — catching them now is worth orders of magnitude more than catching them in engagement 2.

## Process

**REQUIRED SKILL — invoke now:** `sparring-the-plan`

### Phase 1 — Locate the mission

- If `$ARGUMENTS` is a slug, use it.
- Otherwise find the most recently active mission in `.ender/`.
- The mission status should be `planning` or `approved` (re-review is allowed). If `in_progress`, ask the Hegemon to confirm — re-reviewing mid-mission has scope implications.

### Phase 2 — Gather inputs

Read:
- `.ender/<slug>/battle-plan.md`
- `.ender/<slug>/victory-conditions.md`
- `.ender/<slug>/battle-log.md` (tail; for re-reviews)
- The brainstorming output — embedded in `battle-plan.md`'s Goal section under `**Battle Room output (Phase 0):**`. If absent, the plan was created without Phase 0; note that in the synthesis but proceed.

Ensure `.ender/<slug>/review/` exists.

### Phase 3 — Dispatch critics in parallel

The critics review independent dimensions. Dispatch both at once via the `Agent` tool:

- `subagent_type: "graff"` — output to `.ender/<slug>/review/graff-review.md`
- `subagent_type: "anderson"` — output to `.ender/<slug>/review/anderson-review.md`

Pass to each:
- Paths to plan + conditions
- The Hegemon's stated goal (extract from plan's Goal section)
- For Anderson only: the project root (so they can scan architecture)
- For Graff only: brainstorming output if present

If the agents aren't installed, fall back to `general-purpose` and inline the critic role from the corresponding agent definition.

### Phase 4 — Synthesize

When both reviews return, read them. Produce `.ender/<slug>/review/synthesis.md`:

```markdown
# Plan Review Synthesis — <slug>
**Reviewed:** <iso8601>
**Graff verdict:** <approve | approve-with-concerns | reject — rewrite>
**Anderson verdict:** <same>

## Blockers
- [Graff] <finding> — recommended change: <action>
- [Anderson] <finding> — recommended change: <action>

## Concerns (Hegemon's call)
- ...

## Recommendations
1. Edit X in battle-plan.md
2. Add condition V<N+1>
3. Re-order engagements
...

## Where reviewers disagreed
- Graff said X; Anderson said Y. Recommended resolution: <Commander's call>

## Reviewer reports
- Strategic: review/graff-review.md
- Engineering: review/anderson-review.md
```

The synthesis is the deliverable. Don't dump both raw reviews on the Hegemon.

### Phase 5 — Present to the Hegemon

Present the synthesis. Then use `AskUserQuestion` to drive the decision:

- For each **blocker**: accept the recommendation (Commander will edit) or override with reason (logged to `battle-log.md`).
- For each **concern**: accept, override, or defer to first follow-up engagement.
- For the **disagreements**: Hegemon picks a resolution.

### Phase 6 — Apply approved changes

For accepted recommendations:
- Edit `battle-plan.md` and/or `victory-conditions.md` directly.
- Append one line per change to `battle-log.md`: `<iso8601>  review  <change summary>`.
- Update `state.json` with `last_reviewed_at: <iso8601>`.

For declined recommendations, log the decline with the Hegemon's reason — that prevents the same review from re-firing later with the same findings.

### Phase 7 — Hand back to `/ender:start` approval flow

When changes are applied, present the revised plan to the Hegemon for approval. The flow is the same as the end of `/ender:start`: explicit approval moves status to `approved`, and the Hegemon runs `/ender:next` to begin execution.

### Handling `reject — rewrite` verdicts

If either reviewer returns `reject — rewrite` (not "approve-with-concerns"), the plan needs structural revision, not line edits:

1. Don't try to patch around the rejection in synthesis. Surface it to the Hegemon as the top finding.
2. The Hegemon decides: re-run `/ender:start` from Phase 0 (Battle Room) with the rejection in hand, OR override the reviewer with a stated reason logged to `battle-log.md`.
3. If re-running `/ender:start`, the existing `state.json`, `battle-plan.md`, and `victory-conditions.md` are renamed to `*.v1.md` (preserve as evidence), and Phase 0 starts fresh. Don't silently overwrite.

## Don't

- Don't dispatch the critics serially. Their independence is the value; parallel dispatch keeps them from anchoring on each other.
- Don't let the critics see each other's reviews before writing their own.
- Don't auto-apply changes without the Hegemon's approval. The plan belongs to the Hegemon.
- Don't run this on trivial plans (1–2 engagements, no architectural impact). Sparring is for non-trivial scope.
- Don't surface stylistic findings as blockers. Be ruthless about classification.
