---
name: battle-room-brainstorming
description: Use before scoping a mission, when a goal is fuzzy, when the Hegemon describes a problem without naming a solution, or when an existing plan smells like it's solving the wrong problem.
---

# Battle Room Brainstorming

## Why this exists

Ender didn't enter a battle with a plan. He entered the Battle Room and let the formation reveal itself — testing positions, asking what gravity would do, asking what the enemy would expect. The plan was downstream of exploring.

Most missions fail not because the execution is bad but because the *problem statement is wrong*. The Hegemon describes a solution they've already decided on. Without a brainstorming pass, the Commander dutifully scopes the wrong thing.

This skill is the deliberate pause before scoping. **Explore the problem, then commit to a plan.**

## When to invoke

- `/ender:start` Phase 0 — before any scoping conversation begins
- When the Hegemon's request is solution-shaped ("build me a chat app") rather than problem-shaped ("our team can't coordinate across timezones")
- When an existing plan keeps producing follow-ups that change the structure — the original problem was probably misnamed
- When the Hegemon asks "what should we build?" — that's a brainstorming request, not a plan request

## When NOT to invoke

- The Hegemon has already specified a tight scope and wants execution ("add OAuth via Google to our existing auth flow")
- Resuming a mission already in flight (`/ender:resume`)
- Inside a Toon Leader's execution — the spec is fixed at that point

## Process

### Phase 1 — Name the real problem

Ask the Hegemon, in roughly this order:

1. **"Who experiences this problem? When? What do they try right now that doesn't work?"** Force a specific subject. Not "users" — *which* users.
2. **"If you did nothing, what happens in 6 months?"** Surfaces whether the problem is urgent or theoretical.
3. **"Has anyone tried to solve this before? What broke?"** Brings prior art into view. Often there's a graveyard.
4. **"What does success look like, behaviorally?"** Pushes from "I want X feature" toward "X behavior in the world."

Push back when answers are abstract. "Engagement is low" is not a problem — "users abandon during step 3 of onboarding" is.

### Phase 2 — Generate alternatives

The first idea is rarely the right one. Force at least 3 alternatives before committing:

- **The boring obvious one.** What's the textbook approach? Often this is the right answer and the discussion ends here.
- **The cheap one.** What's the smallest possible thing that would test the hypothesis? Most missions can start as a sketch.
- **The ambitious one.** What's the version that would make the Hegemon proud to demo in a year? Sometimes this reframes scope.
- **The "don't do it" option.** What's the case for building nothing? If you can't articulate a good reason to do this, the mission shouldn't exist.

Sketch each alternative in 2–4 sentences. Don't fall in love with the most elegant — pick the one that best fits the constraints the Hegemon named.

### Phase 3 — Sharpen the choice

Pick the leading approach. Ask:

1. **"What would have to be true for this to work?"** Surfaces assumptions.
2. **"What's the cheapest thing we could build that would tell us this is wrong?"** Defines the smallest first engagement.
3. **"What's explicitly out of scope?"** Lists the things the mission will NOT do, so the Commander can hold the line later.

### Phase 4 — Hand off to scoping

Output one paragraph the Commander can use as the input to the scoping conversation:

```
PROBLEM: <one sentence, specific subject, specific symptom>
APPROACH: <one sentence, names the chosen alternative>
ASSUMPTIONS: <what must be true>
OUT OF SCOPE: <things this mission will not do>
SUCCESS LOOKS LIKE: <behavioral, not feature-list>
```

**Where this lives:** the 5-line block above is written into `battle-plan.md` directly, as a `**Battle Room output (Phase 0):**` subsection inside the Goal section. The plan template includes the slot. This is the single source of truth — no separate `brainstorm.md` file. Later commands (`/ender:review-plan`, `/ender:retro`) look here when they reference "the brainstorming output."

## What good brainstorming looks like

- The Hegemon's first proposed solution is rejected at least once before the conversation ends, OR explicitly survives a challenge ("yes, we considered X but here's why it doesn't fit")
- The problem statement gets *more* specific over time, not more abstract
- The Commander can articulate the case against the chosen approach as well as the case for it
- At least one alternative gets seriously considered before being set aside

## What bad brainstorming looks like

- The Commander asks one clarifying question and proceeds to scoping
- Every Hegemon suggestion is accepted verbatim
- "What if we also built..." additions inflate scope without naming the problem each new thing solves
- The conversation ends with a feature list, not a problem statement

## Common mistakes

| Mistake | Fix |
|---|---|
| Skipping to scoping because "the Hegemon said what they want" | Solutions named without problems usually solve the wrong problem. Probe. |
| Generating alternatives mechanically (boring/cheap/ambitious checkbox) | Each alternative needs an honest case. If you can't argue for it, don't list it. |
| Treating brainstorming as a creativity exercise | This is a scoping discipline, not a vibes session. Outputs are concrete: problem statement, chosen approach, assumptions. |
| Letting the conversation run forever | 15–30 minutes is plenty. If you can't name the problem in that time, the Hegemon isn't ready and the mission should pause. |
| Doing this without the Hegemon | Don't brainstorm alone. The whole point is alignment on the *real* problem. |
