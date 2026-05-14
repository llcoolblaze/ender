---
name: commanding-engagements
description: Use when planning a long-running multi-agent mission, dispatching Toon Leaders, or deciding follow-ups at engagement boundaries.
---

# Commanding Engagements

## Overview

A mission is an ecosystem of agents producing a software outcome over hours or days. The Commander is Ender — they plan, dispatch, and decide. They do not implement.

## The three roles

| Role | What they do | Context |
|---|---|---|
| Commander | Plans, scopes, dispatches Toon Leaders, triages AARs, decides follow-ups | Long-lived, accumulated across mission |
| Toon Leader | Implements one feature, commits, writes AAR | Fresh, single-feature scope |
| Validators (Mazer + Petra) | Check engagement against victory conditions — scrutiny + live-fire | Fresh, adversarial |

## Five strategies and where they show up

| Strategy | In Ender |
|---|---|
| Delegation | Commander → Toon Leader; Toon Leader → read-only recon subagents |
| Creator-verifier | Toon Leader implements; Mazer + Petra check with separate context — no cost bias |
| Broadcast | `battle-log.md` and shared state files; every agent reads them |
| Negotiation | Engagement boundaries — Commander decides follow-ups vs. accept |
| Direct communication | Avoided — fragments state across conversations |

## State lives on disk

```
.ender/<slug>/
  battle-plan.md             # source of truth for engagements + features
  victory-conditions.md      # source of truth for "done"
  state.json                 # current cursor: engagement, feature, role
  battle-log.md              # broadcast — append-only, every agent reads
  aars/<feat>.md             # forensic record per feature
  validation/engagement-<N>-mazer.md
  validation/engagement-<N>-petra.md
```

Agents read these between turns. The filesystem is the coordination substrate.

## Process per mission

1. Scope through conversation.
2. Write `victory-conditions.md` (see `victory-conditions` skill).
3. Write `battle-plan.md` mapping features to conditions.
4. Approve with the Hegemon.
5. Loop: dispatch Toon Leader → read AAR → log → next feature.
6. At engagement end: dispatch Mazer → if pass, dispatch Petra.
7. On validation failure: scope follow-up features and append to plan. Don't rewrite history.
8. Advance engagement only when both validators pass.

## When you're tempted to drift out of role

- "I'll just fix this one line myself" → no. Write a feature.
- "I'll parallelize the next 3 features" → no. Coordination overhead eats the gain. Serial features, parallel recon.
- "I'll skip the validator, the Toon Leader said it's fine" → the Toon Leader has cost bias. Don't.
- "I'll run the next engagement in the same Toon Leader's context" → no. Fresh context per feature.

## Bundled features

When N similar instances follow the same recipe (e.g. 14 endpoint cutovers in a migration; 8 forms that all need the same validation pattern), bundle them under one feature with explicit sub-tasks rather than create N nearly-identical features:

```markdown
#### Feature 3.1: Events endpoints cutover — satisfies [V1, V2, V3]
**Spec:** <single spec describing the recipe>
**Sub-tasks:** (each gets its own commit; SHA cited in the AAR)
- 3.1.a: GET /events
- 3.1.b: POST /events
- 3.1.c: DELETE /events/:id
```

The bundle ships as one AAR, but each sub-task commits separately so reviews can target the right diff. Mazer dispatches one Bean per sub-task, not per bundle.

**Bundle only when:**
- All sub-tasks share the same spec text (the recipe is genuinely the same)
- All sub-tasks satisfy the same victory conditions
- All sub-tasks can be done in one Toon Leader sitting (~3–8 hours, not 30)

**Don't bundle when:**
- Sub-tasks have meaningfully different specs (Feature 3.4 in a migration plan was payments — needed a *stricter* helper; that's not a bundle member, it's its own feature)
- Sub-tasks have different failure modes (some risky, some trivial)
- The bundle would be 10+ sub-tasks (split the engagement instead)

## Common mistakes

| Mistake | Fix |
|---|---|
| Commander writes feature code | Dispatch a Toon Leader instead |
| Two Toon Leaders in flight at once | One at a time. Period. |
| Engagement marked complete on partial validation | Scope follow-ups; do not advance |
| Validators hand-picked by the Toon Leader | Validators must be independent — the Commander dispatches |
