---
description: Run a post-mission retrospective. Captures what worked, what didn't, surprises, and durable cross-mission lessons. Proposes skill updates for the Hegemon's approval.
argument-hint: [mission-slug, optional — defaults to most recently completed mission]
---

Mission retrospective. Captures the lessons before they fade. Most teams capture code and squander lessons — this command exists to fix that.

## Process

**REQUIRED SKILL — invoke now:** `mission-retro`

### Phase 1 — Locate the mission

- If `$ARGUMENTS` is a slug, use it.
- Otherwise find a completed mission: `state.json` with `status: "completed"` (the terminal state set by `/ender:validate` when the last engagement passes). Most recently completed by `completed_at`.
- If no completed mission exists, ask the Hegemon: should we retro an in-flight mission? If yes, proceed but note the mid-mission caveat in the retro.
- If `state.json.status` is `failed` or `aborted`, run the retro anyway — failure retros are the most valuable kind.

### Phase 2 — Gather evidence

In parallel, read:
- `battle-plan.md` (final, including all follow-ups added during mission)
- `victory-conditions.md` (final)
- All AARs in `aars/`
- All reports in `validation/`
- `battle-log.md` (full)
- `final-exam/` reports if a Final Exam ran

Compute the stats:
- Total features attempted vs. `complete` outcomes
- Engagements that passed validation on first pass vs. with follow-ups
- AAR outcome distribution
- Wall-clock elapsed (from `state.json.created_at` to last AAR's `ended_at`)
- Number of Mazer reviews and Petra runs

This phase is read-only. No editorializing yet.

### Phase 3 — Pattern surface

Walk the four retro prompts from the `mission-retro` skill:

1. **What worked** — patterns that compounded value across the mission
2. **What didn't** — patterns that compounded cost
3. **Surprises** — what you didn't expect
4. **Carry forward** — concrete changes for the next mission

Each item must reference a specific AAR, validation report, commit, or `battle-log.md` line. No generic statements.

### Phase 4 — Distill durable lessons

From the retro items, identify which are *durable* — applicable beyond this mission. Apply the test:

- Would this still be true with a different goal / team / model / stack?
- Does it name a generalizable pattern, not a one-off incident?

Tag durable lessons. There should usually be 1–3, rarely more.

### Phase 5 — Write the retro

Write to `.ender/<slug>/retro.md` using the structure from the `mission-retro` skill (stats table, what worked, what didn't, surprises, carry-forward, durable lessons).

### Phase 6 — Propose skill updates

For each durable lesson, draft a proposed change:

- **Existing skill edit** → name the skill, draft the new paragraph or table row, present the diff to the Hegemon.
- **New skill needed** → write a one-paragraph proposal (name, description, when-to-use). Don't write the full skill; that's a separate exercise.
- **Template update** → propose the edit.
- **No action** → some lessons are worth remembering without encoding.

Use `AskUserQuestion` to walk the Hegemon through each proposal:

- Approve and apply (Commander edits the skill/template)
- Decline (note the reason in retro)
- Defer for later consideration

### Phase 7 — Update the index

If the Hegemon approves any skill or template changes, apply them and append to `.ender/<slug>/retro.md`:

```markdown
## Applied changes
- Edited skill `<name>`: <one-line summary>
- Added template `<name>`
```

## Stance

- Honest cost accounting. Don't dress up the mission as a victory if it limped over the line.
- Be ruthless about what's durable. Most lessons aren't.
- Don't auto-edit skills. Always show the Hegemon the proposed change.
- Failures teach more than successes. Don't skip retros on aborted or rescoped missions.

## Don't

- Don't write the retro from memory. Read the AARs and validation reports.
- Don't promote stylistic preferences to durable lessons.
- Don't propose skill edits that just restate existing skill content.
- Don't merge skill edits before the Hegemon approves them.
