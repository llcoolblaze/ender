---
name: picking-your-jeesh
description: Use when assigning models to mission roles, or when a mission is failing in ways that suggest the wrong model is in the wrong seat.
---

# Picking Your Jeesh

## Why this exists

Ender's jeesh wasn't six clones. Bean was the analyst. Petra was the precision shot. Alai was the moral center. Crazy Tom was the wildcard. Ender knew exactly which one to send where — because none of them was best at everything.

No single model is best at planning AND implementation AND validation. Locking the whole mission into one model means you inherit that family's weakest capability. Picking your jeesh is the skill of mentally modeling how different LLMs interact, where they fail, and how those failures compound over a multi-day run — then deliberately choosing which model sits in which seat.

## What each seat needs

| Role | Wants | Typical good fit |
|---|---|---|
| Commander | Slow, careful reasoning. Good at scoping ambiguity, holding context across long planning conversations, deciding follow-ups. | The most capable thinking-mode model you have. |
| Toon Leader | Fast code fluency. Idiomatic code, codebase navigation, scope discipline. | A strong code-focused model. Speed matters because you'll run many. |
| Mazer | Precise instruction-following. Will not invent evidence. Reads diffs literally. | A precise instruction-follower. Different *family* from the Toon Leaders if possible. |
| Petra | Patience and methodicalness. Tries unhappy paths. Doesn't conclude "looks fine" without evidence. | Similar to Mazer — precise, methodical. |
| Bean | Skeptical reading, brief output. | Smaller, fast models are often fine — tight scope. |

## Why a different family for validators

If your Toon Leader and your Mazer are the same model family, they share blind spots. A pattern the Toon Leader reaches for confidently — say, a particular auth idiom — is one Mazer will also wave through. Cross-family validation is structural protection against shared training-data bias.

If you can only afford one family, at least vary the version: a different model + temperature combination beats identity.

## Jeesh assignments go in the battle plan

```markdown
## Jeesh assignments
- Commander: <model>                # planning quality matters most
- Toon Leaders: <model>             # speed × volume; prefer code-strong
- Mazer: <model>                    # precision; different family if possible
- Petra: <model>
- Beans (parallel sub-reviewers): <model>
```

## Open-weight models

Ender's structure is a force multiplier. The victory conditions + engagement checkpoints + AAR discipline let you run successful missions on models below frontier — the system compensates for the model. Don't dismiss open-weight options just because a single-agent benchmark looks worse.

## When to re-assign mid-mission

- Mazer keeps approving work that Petra later fails → Mazer is too generous. Swap family.
- Toon Leaders keep producing the same class of bug → blind spot. Swap.
- Commander keeps producing fuzzy plans → upgrade Commander or use thinking mode.

## Common mistakes

| Mistake | Fix |
|---|---|
| Same model in every seat | Diversify. At minimum, cross-family Mazer + Petra. |
| Cheapest model for Commander to save tokens | Planning errors compound across the whole mission. Spend on the Commander. |
| Most expensive model for everything | Toon Leaders run dozens of times. Token cost dominates. Use a fast strong model, not the strongest. |
| Locking model choice early and never revisiting | Re-assign when failure patterns suggest a mismatch. |
