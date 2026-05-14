---
description: Run validators at an engagement boundary. Two passes — Mazer (tests/lint/types/code review) then Petra (live-fire user testing). Spawns fresh adversarial agents.
argument-hint: [mission-slug, optional]
---

Validate the current engagement. **Validation is adversarial by design** — validators have not seen the implementation code in their planning context, and they answer to the victory conditions, not to the Toon Leader.

## Locate the mission and engagement

- Resolve mission slug (argument or active mission).
- Determine the current engagement from `state.json` and check that all its features (including any in the engagement's `Follow-ups` subsection) have `outcome: complete` AARs. If not, stop and report which features are still outstanding.
- Ensure `.ender/<slug>/validation/` exists (mkdir if not). Reports will be written there.

## Pass 1 — Mazer (fast)

**REQUIRED SKILL — invoke now:** `mazer-review`

Dispatch a `mazer` subagent (or `general-purpose` if not installed). Mazer must:

1. Run the project's test suite, type checker, and linter. Capture exit codes and failing test names.
2. For EACH feature in the engagement, spawn a dedicated `bean` subagent in parallel. Each Bean gets the feature spec, the diff for that feature's commit, and the victory conditions the feature claims to satisfy. They return: `pass | fail` plus findings.
3. Cross-check the victory conditions: which in the engagement's feature scope are demonstrably covered by tests?

Mazer writes a report to `.ender/<slug>/validation/engagement-<N>-mazer.md`.

## Pass 2 — Petra (slow, live-fire)

Only run this if Mazer passes, OR if the Hegemon explicitly opts to run both passes regardless.

**REQUIRED SKILL — invoke now:** `live-fire-simulation`

Dispatch a `petra`. She must:

1. Start the application (read `package.json` / `Makefile` / project conventions to find the start command). If unable to start, that's a fail — record why.
2. Drive the live application — fill forms, click through flows, check pages render, follow the user journeys implied by the engagement's victory conditions. Use Playwright or the project's browser automation if available.
3. Verify each victory condition in scope **behaviorally**, not by re-reading code.
4. Write report to `.ender/<slug>/validation/engagement-<N>-petra.md`.

Most of the mission's wall-clock time is spent here. That's expected.

## Decide

After both passes:

- **All conditions pass** →
  - **If a next engagement exists:** update `state.json` — advance `current_engagement`, keep `status: "in_progress"`. Tell the Hegemon: engagement complete, run `/ender:next` to start the next engagement.
  - **If this was the last engagement:** update `state.json` — set `status: "completed"`, `current_engagement: null`, `final_engagement_validated: true`, `completed_at: <iso8601>`. Tell the Hegemon: mission complete, recommend running `/ender:retro`.

- **Failures** → these become **follow-up features**. The Commander (you) must scope them, append them under the engagement's `#### Follow-ups (added during validation)` subsection as `Feature <N>.x-followup-<short>`, and map them to the originally-failed victory conditions. Tell the Hegemon: Mazer found X issues, Petra found Y, I've added Z follow-up features. Run `/ender:next` to resolve them.

  - **Condition-too-weak case:** if a finding shows the originally-failed condition itself was under-specified (the implementation met the literal condition but missed a behavior the Hegemon clearly expected), append a NEW condition (`V<n+1>`) to `victory-conditions.md` with behavioral phrasing, and map the follow-up feature to the new condition. Log the addition to `battle-log.md`. Don't silently rewrite the existing condition — the original is evidence of what was approved.

## Don't

- Don't let the validators see the implementation Toon Leader's reasoning or rationale. They get the spec, the conditions, and the code — that's it.
- Don't mark an engagement complete on a partial pass. Better to add follow-ups than to drift.
- Don't skip Pass 2 silently. If the Hegemon opted out, say so in the engagement report.
