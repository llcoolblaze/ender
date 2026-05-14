---
name: sparring-the-plan
description: Use after the Commander drafts the battle plan and victory conditions, before the Hegemon approves. Runs adversarial critique passes against the plan to surface scope, strategy, and architecture errors before they compound across the mission.
---

# Sparring the Plan

## Why this exists

Mazer made Ender re-fight every battle, looking for the move he didn't make. Most of Ender's growth happened between battles, not during them.

Plans approved without challenge compound errors across the entire mission. Every feature implemented from a flawed plan amplifies the flaw. Catching a scope error before the first Toon Leader is dispatched costs nothing. Catching it after engagement 2 costs everything.

This skill orchestrates two adversarial critique passes against a draft `battle-plan.md` + `victory-conditions.md`:

- **Graff** — strategic critique. Is this even the right problem? Is the scope right? What would a different problem framing change?
- **Anderson** — engineering critique. Is the architecture sound? Are the engagement boundaries correctly drawn? Are dependencies sequenced right?

## When to invoke

- Between `/ender:start`'s plan draft and the Hegemon's approval
- When a mission has stalled twice and the Hegemon suspects the plan is wrong
- After significant scope changes mid-mission, before continuing
- Voluntarily, when the Commander wants a sanity check on a complex plan

## When NOT to invoke

- Inside a feature implementation (too late)
- For trivial single-feature missions (over-engineered)
- When the Hegemon has firmly declined review and wants to ship — note the decision in `battle-log.md` and move on

## Process

### Phase 1 — Gather inputs

Read:
- `battle-plan.md` (draft)
- `victory-conditions.md` (draft)
- `battle-log.md` (if mission has history — adds context for re-reviews)
- The brainstorming output from `/ender:start` Phase 0, if available

### Phase 2 — Dispatch critics in parallel

Critics are read-only on the plan. They run in parallel because they look at independent dimensions.

Dispatch **Graff** (strategic) — `subagent_type: "graff"`. Give Graff:
- The plan and conditions
- The brainstorming output (if any)
- The Hegemon's stated goal
- Output path: `.ender/<slug>/review/graff-review.md`

Dispatch **Anderson** (engineering) — `subagent_type: "anderson"`. Give Anderson the same plan + conditions and output path `.ender/<slug>/review/anderson-review.md`.

### Phase 3 — Synthesize

Read both reviews. For each finding, classify:

| Class | What it is | Action |
|---|---|---|
| Blocker | The plan is wrong; fix before approval | Edit plan/conditions before showing to Hegemon |
| Concern | Defensible but uncomfortable; surface to Hegemon | Include in the synthesis with rationale |
| Stylistic | Reviewer's taste, not the plan's failing | Note privately, don't escalate |

The Commander's job is synthesis, not pass-through. Don't dump both reports on the Hegemon — produce one prioritized synthesis with explicit recommendations.

### Phase 4 — Present synthesis to the Hegemon

Output structure (write to `.ender/<slug>/review/synthesis.md` and present to Hegemon):

```markdown
# Plan Review — <slug>

## Blockers (must address before approval)
- [Graff] <finding> — recommended change: <action>
- [Anderson] <finding> — recommended change: <action>

## Concerns (defensible but worth your call)
- ...

## Recommendations
- Edit X in battle-plan.md
- Add condition V<N+1>
- Re-order engagements 2 and 3 because <reason>

## Reviewer reports
- See `review/graff-review.md` for full strategic critique
- See `review/anderson-review.md` for full engineering critique
```

### Phase 5 — Decide

The Hegemon decides each blocker and concern. Three outcomes:

- **Accept all recommendations** → Commander edits plan + conditions, presents revised version
- **Accept some, decline others** → Commander notes declined items in `battle-log.md` ("declined Anderson's recommendation re: engagement 3 split — Hegemon prefers single engagement"). Decline reasons matter — they prevent the same review from re-firing later.
- **Decline review entirely** → log it in `battle-log.md` and proceed to approval

After resolution, return to `/ender:start`'s approval step with the (possibly revised) plan.

## What good sparring looks like

- At least one blocker is found in most non-trivial plans. If reviewers find nothing, suspect the reviewers (or the plan reviewer cycle is too short).
- Reviewers cite specific evidence: line in the plan, specific condition, specific engagement
- Reviewers disagree with each other on some findings. Graff cares about scope; Anderson cares about feasibility. Conflict is signal.
- The synthesis is shorter than either review — it's a decision tool, not a transcript

## What bad sparring looks like

- Both reviewers approve with "looks good." Either the plan is genuinely tight, or the reviewers aren't being adversarial. Re-run with sharper prompts if you suspect the latter.
- Stylistic findings escalated as blockers
- The Commander rewrites the plan based on reviews without showing the Hegemon — the Hegemon must see the disagreements
- Reviews invent constraints not in the brief

## Common mistakes

| Mistake | Fix |
|---|---|
| Dispatching reviewers serially | They review independent dimensions; run in parallel for speed and to keep them independent |
| Letting reviewers see each other's output | Independence matters; their disagreements are the value |
| Skipping synthesis and just forwarding both reports to the Hegemon | The Hegemon's attention is the bottleneck. Synthesize. |
| Auto-rewriting the plan to "fix" reviewer findings | Reviewers recommend; Hegemon approves; Commander edits. Don't bypass approval. |
| Running this on every plan | Trivial plans don't need sparring. Reserve for non-trivial scope. |
