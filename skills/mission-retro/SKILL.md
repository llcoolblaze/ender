---
name: mission-retro
description: Use when a mission completes (or is being formally wound down), to capture what worked, what didn't, and what to carry forward to the next mission. Compounds learning across missions.
---

# Mission Retrospective

## Why this exists

After the Bugger War, Ender wrote a book that wasn't a celebration. It was an honest reckoning — what the formics actually wanted, what the IF actually did, what could have gone differently. The book outlasted the war because it was specific, evidence-based, and uncomfortable.

A mission produces three things: code, lessons, and momentum for the next mission. Most teams capture the first and squander the other two. A retrospective is the discipline that captures the second so the next mission inherits it.

## When to invoke

- Mission status reaches a terminal state (all engagements validated, or explicitly wound down)
- After a major engagement boundary, if the engagement was particularly long or fraught
- Mid-mission, when a pattern is clear and worth naming before it recurs (rare — usually wait for completion)
- After a mission was aborted or rescoped — failure retros are the most valuable kind

## When NOT to invoke

- Per-feature ("we just finished feature 1.3, time for a retro") — too granular
- When the mission is mid-engagement and active — wait
- Immediately after a heated debugging session — give 24 hours; the retro will be more honest

## Process

### Phase 1 — Gather evidence

Read:
- `battle-plan.md` (final version, including any follow-ups added during the mission)
- `victory-conditions.md` (final, including any conditions added during)
- All AARs in `aars/`
- All validation reports in `validation/`
- `battle-log.md` (full)
- `final-exam/` reports if a Final Exam was run

Compute:
- Total features attempted vs. completed
- Engagements that passed validation on the first pass vs. with follow-ups
- AAR outcome distribution (complete / partial / blocked / failed)
- Wall-clock elapsed vs. budget
- Tokens used vs. budget (if tracked)

This phase is read-only and quantitative. Don't editorialize yet.

### Phase 2 — Surface the pattern

The prompts you walk depend on the mission's terminal state. Pick the matching set:

#### For a `completed` mission (success retro)

**What worked**
- Patterns that compounded value across the mission
- Decisions that aged well
- Validation findings caught before they shipped

**What didn't**
- Patterns that compounded *cost*
- Decisions that produced rework
- Findings caught too late (Petra finding what Mazer should have, follow-ups that revealed a misframed condition)

**Surprises**
- What you didn't expect — wins or losses
- Model behavior worth planning for
- External constraints that changed mid-mission

**Carry forward**
- Concrete process changes for the next mission
- New skills or templates that emerged
- Things to add to the next `victory-conditions.md` proactively

#### For a `failed` or `aborted` mission (failure retro — different and more important)

The success-retro prompts are celebration-coded. Failures need different load-bearing questions:

**Why didn't we ship?**
- The proximate cause: which engagement / condition / external constraint stopped the mission?
- The root cause: what underlying assumption turned out to be wrong? (If you can't name a root cause, the next attempt will fail for the same reason.)
- When did the mission's trajectory become unsalvageable, in hindsight? What signal did we miss?

**What did we believe at the start that turned out wrong?**
- Specific assumptions from the Battle Room output or the original plan that didn't hold up
- Conditions written with incomplete understanding
- Scope estimates that were off by >2x

**What's the smallest thing we could have done differently?**
- Specific decision points where a different call would have changed the outcome
- Cheaper experiments we could have run first
- Reviewers we could have asked

**What should we never do again?**
- Patterns we should refuse next time even if they look appealing
- Tools / models / approaches that compounded the failure

**Carry forward (failure-specific)**
- New questions for `battle-room-brainstorming` Phase 1
- New conditions to add to default `victory-conditions.md` templates
- Skill edits that would have caught this

Be specific. "We didn't communicate well" is not a retro item. "By engagement 3 it was clear the dual-write helper was fighting us — we kept patching it across 4 features instead of recognizing the design was wrong" is.

### Phase 2.5 — Next disposition (failed/aborted only)

For a failed or aborted mission, the work that was done is real. Decide explicitly what happens to it:

- **Salvage (recommended default).** Identify which engagements produced shippable, isolated value. Cherry-pick those commits into trunk. The rest is research, not waste.
- **Restart.** A new mission with the lessons baked in. The old mission's `victory-conditions.md` and `battle-plan.md` are reference inputs to the next `battle-room-brainstorming`.
- **Scrap entirely.** The whole direction was wrong; nothing is worth keeping. Rare — even failed missions usually have salvageable pieces.

Document the choice in the retro under `## Next disposition`. Include specific commit SHAs to keep / drop, and the proposed next-mission slug if restart.

### Phase 3 — Distill durable lessons

Most retro items are mission-specific. A few are durable — they apply to all future missions. Tag the durable ones.

A lesson is durable if:
- It would apply to a mission with a completely different goal
- It names a generalizable pattern (e.g., "When the Toon Leader has cost bias, fresh-context replays catch X% more issues")
- It survives the question "would this still be true if we changed teams / models / tech stacks?"

Durable lessons can be:
- Proposed edits to existing skills (e.g., "add to `worker-execution`: when X, do Y")
- Proposed new skills
- Updates to model assignments in `picking-your-jeesh`
- Updates to severity escalation rules in `final-exam`

### Phase 4 — Write the retro

Output to `.ender/<slug>/retro.md`. Use the structure matching the terminal state.

**For `completed` missions:**

```markdown
# Mission Retrospective — <slug>

**Terminal state:** completed at <iso8601>
**Duration:** <wall clock> (budget was <budget>)
**Features:** <completed>/<attempted>
**AAR outcomes:** complete: N, partial: N, blocked: N, failed: N
**Engagements passed first-pass validation:** <N>/<total>
**Final Exam run:** yes/no — Readiness Score: <X/10> at completion

## What worked
- <item with reference>

## What didn't
- <item with reference>

## Surprises
- ...

## Carry forward (mission-specific)
- ...

## Durable lessons (cross-mission)
- <lesson> → proposed change to <skill / template>: <one-line summary>

## Stats
| Metric | Value |
|---|---|
| Total Toon Leaders dispatched | |
| Mazer reviews run | |
| Petra runs | |
| Final Exam follow-ups generated | |
| Re-validations required | |
```

**For `failed` or `aborted` missions:**

```markdown
# Mission Retrospective — <slug>

**Terminal state:** failed | aborted at <iso8601>
**Stop reason (from state.json.aborted_reason):** <text>
**Duration:** <wall clock>
**Features shipped before stop:** <completed>/<attempted>
**Engagements that passed validation:** <N>/<total>

## Why we didn't ship
- Proximate cause: <which engagement / condition / external thing>
- Root cause: <underlying assumption that failed>
- Trajectory: <when did this become unsalvageable in hindsight>

## What we believed that turned out wrong
- <specific assumption from the Battle Room output or original plan>

## The smallest thing we could have done differently
- <specific decision point + alternative call>

## What we should never do again
- <pattern, tool, or model assignment to refuse next time>

## Carry forward (failure-specific)
- <new questions for battle-room-brainstorming Phase 1>
- <new default conditions for victory-conditions.md templates>
- <proposed skill edits that would have caught this>

## Next disposition
- **Decision:** salvage | restart | scrap
- **Commits to cherry-pick:** <SHA — one-line justification each>
- **Commits to drop:** <SHA — one-line reason>
- **Proposed next-mission slug (if restart):** <slug>

## Durable lessons (cross-mission)
- <lesson> → proposed change to <skill / template>: <one-line summary>

## Stats
| Metric | Value |
|---|---|
| Total Toon Leaders dispatched | |
| Failed/blocked AARs | |
| Simulator-replay runs | |
| Re-validations attempted | |
| Wall-clock spent past 50% budget | |
```

### Phase 5 — Propose skill updates

For each durable lesson, decide:

- **Skill update needed?** If yes, draft the edit. Don't merge it silently — present to the Hegemon: "Retro found durable lesson X. Proposed edit to skill Y: <diff>. Approve?"
- **New skill needed?** If yes, draft a brief proposal (name, description, when-to-use). Don't write the full skill in the retro — that's a separate exercise.
- **Just keep in retro?** Some lessons are too narrow to encode but worth remembering.

This is how the Ender system improves over missions. Skills evolve from retros; they don't get written in the abstract.

## What good retros look like

- More items in "what worked" and "what didn't" than in "surprises" — surprises are rare in mature missions
- Each item references a specific AAR, validation report, or commit
- The durable-lessons section is small (1–3 items typically). If everything seems durable, you're generalizing too aggressively.
- Hegemon reads the retro and recognizes the mission they ran, not a sanitized version

## What bad retros look like

- Generic items ("we should communicate better")
- No specific references to AARs or validation reports
- All celebration, no honest cost accounting
- Durable lessons that just restate existing skill content
- Hegemon disagrees with a basic factual claim — means evidence wasn't gathered carefully in Phase 1

## Common mistakes

| Mistake | Fix |
|---|---|
| Writing the retro from memory instead of reading the AARs | Read them. Memory is selective. |
| Skipping the stats because "they don't tell the real story" | They tell *part* of the story. Include them. The narrative parts then have a baseline. |
| Tagging too many lessons as durable | Most lessons are mission-specific. Be ruthless about what generalizes. |
| Treating the retro as a deliverable rather than a decision tool | The retro should change what the next mission does. If nothing changes, the retro didn't work. |
| Doing retros only on successful missions | Failure retros teach more. Don't skip them. |
| Auto-editing skills based on retro lessons | Always show the Hegemon. Skills are shared infrastructure. |
