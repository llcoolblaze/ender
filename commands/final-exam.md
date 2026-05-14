---
description: Launch readiness audit. Dink runs the forensic codebase pass, Cadets run persona-driven live-fire across all ICP flows. Produces a prioritized gap report — optionally feeds findings back as follow-up engagements in a mission.
argument-hint: [depth: quick | full]  [optional mission slug to feed findings into]
---

The **Final Exam**. What Ender thought was a simulation turned out to be the real war. This command treats your "pre-launch test" the same way — every finding is a real one, and they ship together.

You are about to coordinate two adversarial passes against the project:

1. **Dink's forensic sweep** — codebase audit for mocks, ghost code, broken connectivity, security gaps
2. **Cadet simulation** — multiple ICP personas driving the live app end-to-end, in parallel

Then consolidate findings into a prioritized gap report. Optionally feed P0/P1 findings back into a mission as follow-up engagements.

## Arguments

- First arg: depth — `quick` (P0/P1 only, 2 ICPs, 5 check categories) or `full` (default; all ICPs, all 17 check categories)
- Second arg: mission slug to receive follow-up engagements — optional. If omitted, the report is standalone.

$ARGUMENTS

## Process

**REQUIRED SKILL — invoke now via the Skill tool:** `final-exam`. Read the full process there. This command is the dispatcher; the skill is the discipline.

### Phase 1 — Reconnaissance

1. **Detect project root** — current working directory unless overridden.
2. **Identify tech stack** by reading `package.json` / `pyproject.toml` / `go.mod` / `Cargo.toml` / etc.
3. **Find the app start command** — `package.json` scripts, `Makefile`, `docker-compose.yml`, README.
4. **Ask 3–5 calibration questions** via `AskUserQuestion` ONLY if depth = `full`. For `quick`, skip and use defaults. Questions:
   - Which environment represents production logic? (so we don't audit dev-only mock paths)
   - Which folders are legacy / not actively used?
   - What auth provider is in use?
   - Are there any intentionally mocked services for development that we should ignore?
   - What are the 2–4 core ICPs (user types)? (If user can't list them, we'll infer from the product and confirm.)
5. **Bootstrap the exam directory.** Either inside the mission (`.ender/<slug>/final-exam/`) or standalone (`.ender/_final-exam-<iso8601>/`).
   ```
   <exam-dir>/
     reconnaissance.md            # stack, app start cmd, ICPs, calibration answers
     dink-report.md               # forensic codebase findings
     cadets/<persona-slug>.md     # one per persona
     gap-report.md                # consolidated, prioritized
     followups.md                 # proposed feature additions (if mission given)
   ```

### Phase 2 — Dink's forensic sweep

Dispatch a `dink` subagent (or `general-purpose` if not installed). Pass:
- Project root
- Tech stack notes
- Output path: `<exam-dir>/dink-report.md`

Dink runs the mock-hunter grep library, builds the connectivity matrix, inventories ghost code, runs security archaeology, checks infrastructure. Returns when the report is written.

### Phase 3 — Cadet simulation

For each ICP (2 in `quick`, all in `full`), dispatch a `cadet` subagent in **series** (not parallel — they share the live app and DB). Each Cadet receives:
- Persona definition (name, role, goals, pain points, tech comfort, key features, success metrics)
- Flow inventory (entry / core / edge / exit flows for this persona)
- App start command
- Depth mode (`quick` or `full`)
- Output path: `<exam-dir>/cadets/<persona-slug>.md`

After each Cadet, the live app is torn down before the next one starts.

> Why serial? Two Cadets hitting the same DB simultaneously trample each other's state, producing noise findings. Serial Cadets each get a clean run. The Cadets themselves parallelize read-only browser ops (snapshot, console messages, evaluate) where safe.

### Phase 4 — Consolidate

Read `dink-report.md` + all `cadets/*.md`. Produce `gap-report.md`:

1. **Deduplicate.** If Dink and a Cadet both flagged the same thing, merge into one finding listing both as sources.
2. **Classify by type** — BROKEN / MOCK / MISSING / UX / POLISH / SECURITY / A11Y / PERF / LEGAL / INFRA / SEO / CONTENT.
3. **Severity escalation** per `references/scoring-and-classification.md`:
   - Exploitable security vulnerability → auto-P0 or P1
   - A11Y barrier preventing task completion for keyboard/screen-reader users → P1
   - Concurrency issue causing data corruption (double payment, lost data) → P0
   - Issue affects all ICPs → escalate one level
4. **Score launch readiness** across 8 dimensions: Functionality, Data Integrity, UX Completeness, Feature Coverage, Security Posture, Accessibility, Performance, Infrastructure Readiness. 1–10 each. Average is the overall Readiness Score.
5. **Write the report** using the structure in `final-exam/SKILL.md` under "Gap report".

### Phase 5 — Decide what happens next

Present the report summary to the Hegemon. Then offer (via `AskUserQuestion`):

| Option | What it does |
|---|---|
| **Generate follow-up engagements** | Convert P0/P1 findings into engagement+feature additions in the target mission's `battle-plan.md` (one feature per fix, mapped to new victory conditions if needed). Requires a mission slug. |
| **Export roadmap document** | Write `followups.md` as a structured Epic/Story/Sprint plan (Sprint 0 = P0, Sprint 1 = P1, etc.) — no mission integration. |
| **Just the report** | Stop here. Hegemon will decide manually. |

**If "generate follow-up engagements" is chosen:**

Decide where the follow-ups go based on mission state:
- **If `state.json.status` is `completed`** (mission was already done before Final Exam ran): create a brand-new engagement `Engagement <N>: Final Exam Remediation` and put follow-ups there. Move state back: `status: "in_progress"`, `current_engagement: <N>`. Don't retroactively modify completed engagements — their AARs and validation reports are evidence of what shipped.
- **If `state.json.status` is `in_progress`** (mission still in flight): append follow-ups to the current engagement's `#### Follow-ups (added during validation)` subsection. If the current engagement is already heavy with follow-ups (≥5), create a new engagement instead.

Then:
- For each P0 and P1 finding, append a feature line in plan-template form: `Feature <N>.x-fe-<short>: <title> — satisfies [V<id>]`.
- If the finding implies a new victory condition (e.g., "user can complete signup with valid email" was not adequately covered), append it to `victory-conditions.md` and map the new feature to it.
- Log an entry to `battle-log.md`: `<iso8601>  final-exam  <N> followups added (engagement <N>)`.
- Tell the Hegemon: report saved to `<path>`, X follow-ups appended to mission `<slug>` in Engagement <N>. Run `/ender:next` to start fixing them.

## Don't

- Don't run Cadets in parallel against the same app. State contamination poisons the results.
- Don't propose fixes inside Dink's or Cadets' reports. They document, the Commander scopes.
- Don't auto-add P2/P3 findings to the mission plan. Surface them; the Hegemon decides if they're in scope for this launch.
- Don't skip the Hegemon's approval before adding follow-ups. Mission plan changes are negotiation, not delegation.
- Don't run a `full` exam without the Hegemon's go-ahead if depth wasn't specified — it can take significant wall-clock time.
