---
description: Execute the next feature in the active mission. Dispatches a fresh Toon Leader with clean context, then writes an After-Action Report.
argument-hint: [mission-slug, optional — defaults to active mission]
---

Run the next feature of a mission. This is the workhorse command.

## Locate the mission

- If `$ARGUMENTS` is a slug, use that.
- Otherwise find the mission in `.ender/` with the most recent `state.json` activity.
- If no mission found or status is not `approved` / `in_progress`, stop and tell the Hegemon.

## Pick the next feature

1. Read `battle-plan.md` and `state.json`.
2. **Bootstrap if needed.** If `state.json.current_engagement` is null AND `status` is `approved`, set `current_engagement: 1` and `status: "in_progress"`. Write back.
3. The next feature is the first one in the current engagement (including any "Follow-ups" subsection) that does NOT have a corresponding `aars/<feature-id>.md` file marked `outcome: complete`.
4. If the current engagement is fully complete: stop and tell the Hegemon to run `/ender:validate` before advancing. Do not auto-advance — validation gates engagement boundaries.

## Dispatch a Toon Leader (creator-verifier discipline)

The active conversation is the Commander. The Toon Leader MUST be a fresh subagent — clean context, no accumulated baggage. Use the `Agent` tool with `subagent_type: "toon-leader"` (or `general-purpose` if the Ender agents aren't installed yet).

**REQUIRED SKILLS — invoke now via the Skill tool before dispatching:**
- `toon-leader-execution`
- `after-action-reports`
- `serial-engagements-parallel-recon`

**Toon Leader prompt template** — populate from the plan + conditions.

**Extract tightly. Don't pass the whole plan.** From `.ender/<slug>/`:
- The single `#### Feature <id>` section's body from `battle-plan.md` (the `**Spec:**`, `**Sub-tasks:**`, `**Depends on:**`, `**Overrides:**` lines if present). NOT the rest of the plan.
- The full text of every `## V<n>` block from `victory-conditions.md` that this feature satisfies (look at the `satisfies [V<n>, V<m>]` list). NOT unrelated conditions.
- Last 20 lines of `battle-log.md`.

This keeps the Toon Leader's context tight. On a 30+ feature plan, passing the whole plan multiplies per-dispatch token cost ~10x for zero benefit.

```
You are an Ender Toon Leader. Your role is to implement exactly ONE feature, then commit, then write a structured After-Action Report. You are NOT the Commander. Do not re-scope. Do not work ahead.

Mission: <slug>
Feature: <feature-id> — <feature-name>

Feature spec (verbatim from battle-plan.md):
<inline — the one feature section, nothing else>

Victory conditions this feature must satisfy (verbatim from victory-conditions.md):
<inline — only the relevant V<n> blocks>

Working directory: <project root>
Mission directory: .ender/<slug>/
Recent broadcast state (last 20 lines of battle-log.md):
<inline>

Required process:
1. Read the spec and victory conditions. If something is genuinely blocking and unclear, write an AAR with outcome:"blocked" and stop — do NOT guess.
2. Implement the feature, tests-first (see the aim-before-fire skill). Parallelize ONLY read-only operations (search, research). Writes are serial.
3. Run the project's local tests/lints for the area you touched. Capture every exit code.
4. Make a single git commit: "ender(<slug>): <feature-id> <feature-name>"
5. Write the AAR to .ender/<slug>/aars/<feature-id>.md following the AAR template. Append a one-line summary to .ender/<slug>/battle-log.md.

Return only: the path to the AAR and the commit SHA.
```

## After the Toon Leader returns

1. Read the AAR. If it's missing or malformed, that is a Toon Leader failure — note it in `battle-log.md` and tell the Hegemon.
2. Update `state.json`: increment completed feature count, clear `current_feature`, set `active_role: "commander"`.
3. Append to `battle-log.md`: `<iso8601>  <feature-id>  <outcome>  <one-line summary>`
4. Report to the Hegemon:
   - Feature completed (or blocked / failed)
   - Path to AAR
   - What's next: another `/ender:next`, or `/ender:validate` if engagement is done

## Don't

- Don't run the Toon Leader in your own context. Clean context is the whole point.
- Don't skip the AAR. No AAR = the feature did not happen, from the mission's perspective.
- Don't advance past an engagement boundary without validation.
