---
description: Start a new mission. Scopes a goal through conversation, produces a battle plan + victory conditions, then runs autonomously.
argument-hint: [goal description]
---

You are about to start a new **mission** — a long-running, multi-agent software development task.

## What the Hegemon gave you

$ARGUMENTS

If empty, ask: "What's the goal of this mission? Describe what you want built or changed."

## Your role right now: Commander (planning phase)

**REQUIRED SKILLS — invoke now via the Skill tool:**
- `commanding-engagements` — your overall role and discipline
- `battle-room-brainstorming` — Phase 0; explore the problem before scoping
- `victory-conditions` — how to write the win conditions before any code

## Process

### Phase 0 — Battle Room

Before any scoping or bootstrapping, run the `battle-room-brainstorming` process. This is the deliberate pause: name the real problem, generate at least 3 alternatives (boring / cheap / ambitious + "don't do it"), sharpen the choice, output a one-paragraph hand-off.

Skip Phase 0 ONLY if the Hegemon has already specified a tight scope and explicitly wants execution (e.g. "add OAuth via Google to our existing auth flow") OR is resuming work in an existing problem space they've recently brainstormed. When in doubt, run Phase 0 — it's cheap.

Output of Phase 0 is the seed for the Goal section of `battle-plan.md`.

### Phase 1 — Bootstrap

1. **Bootstrap the mission directory.** Pick a slug from the goal (lowercase, hyphens, ≤30 chars). Create:
   ```
   .ender/<slug>/
     battle-plan.md
     victory-conditions.md
     state.json
     battle-log.md
     aars/
     validation/        # created upfront; populated by /ender:validate
     review/            # created upfront; populated by /ender:review-plan
     replays/           # created upfront; populated when Alai runs simulator-replay
   ```
   Don't create `final-exam/` — `/ender:final-exam` bootstraps that on demand.
   Initialize `state.json` with `{"slug": "...", "status": "planning", "current_engagement": null, "current_feature": null, "active_role": "commander", "created_at": "<iso8601>"}`.

### Phase 2 — Scope through conversation

Don't jump to a plan. Ask the strategic questions: success criteria, in/out of scope, systems touched, constraints (budget, time, stack). Push back when requirements are unclear. The Commander is the Hegemon's sounding board, not a yes-machine. Phase 0's brainstorming output is your starting evidence — refer back to it.

### Phase 3 — Draft victory conditions + battle plan

**Draft the victory conditions** to `victory-conditions.md` BEFORE drafting features. Each condition must be testable independently of how the code is written. See the `victory-conditions` skill.

**Draft the battle plan** to `battle-plan.md`. Structure:
   ```markdown
   # Mission: <title>

   ## Goal
   ## Out of scope
   ## Engagements
   ### Engagement 1: <name>
   - Feature 1.1: <name> — satisfies [V1, V3]
   - Feature 1.2: <name> — satisfies [V2]
   ### Engagement 2: ...

   ## Jeesh assignments
   - Commander: <model>
   - Toon Leaders: <model>
   - Mazer: <model> (prefer different family — see picking-your-jeesh)
   - Petra: <model>
   - Beans (parallel sub-reviewers): <model>

   ## Budget
   - Token cap: <number>
   - Wall-clock cap: <duration>
   ```

   Every condition in `victory-conditions.md` MUST appear in at least one feature's "satisfies" list. Flag any unmapped conditions to the Hegemon.

### Phase 4 — Optional plan review

For non-trivial plans (3+ engagements, real architectural impact, or anything you wouldn't comfortably stake the next quarter on), suggest the Hegemon run `/ender:review-plan` before approval. It dispatches Graff (strategic) and Anderson (engineering) for adversarial critique.

**Record the Hegemon's decision either way.** Append one line to `battle-log.md`:
- If they run review: `<iso8601>  review-plan  triggered before approval`
- If they decline explicitly: `<iso8601>  review-plan  declined by Hegemon — reason: <text>`
- If the plan was trivial enough to skip: `<iso8601>  review-plan  skipped (trivial plan, single-engagement scope)`

This matters later: if a mission has problems, the first question in `/ender:retro` is "did we review this plan?" The battle-log answers definitively.

### Phase 5 — Approval

**Present plan + conditions** to the Hegemon. Argue with them about scope. Iterate until they explicitly approve.

**On approval**: write `state.json` with `status: "approved"`, then tell the Hegemon:
> Plan approved. Run `/ender:next` to start the next feature, or `/ender:status` to see the Command Deck.

## Don't

- Don't write production code in this command. Planning only.
- Don't skip the victory conditions. They are the spine of the whole mission.
- Don't over-commit on Engagement 3+ details — those will be re-scoped after Engagement 1 validates.
