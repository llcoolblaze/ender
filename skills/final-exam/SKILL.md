---
name: final-exam
description: Use when running a launch-readiness audit, when about to ship a product, when asked to find what's broken/mocked/missing before beta, or when feeding pre-launch findings into a mission as follow-up work.
---

# The Final Exam

## What this is

Ender's final simulation turned out to be the real war. The Final Exam treats your pre-launch test the same way: every finding is a real one, and they ship together.

This skill orchestrates **two adversarial passes** against a project and a **consolidation pass** that turns findings into work:

1. **Dink** — forensic codebase auditor. Hunts mocks, ghost code, broken connectivity, security gaps. Reads code only, never runs it.
2. **Cadets** — persona-driven beta-user simulators. Each one is given an ICP and drives the live application end-to-end through that persona's lens, with up to 17 check categories per screen.
3. **Consolidation** — dedupe, classify by type and severity, score launch readiness, optionally feed P0/P1 findings back into a mission as follow-up engagements/features.

## When to use this skill

- Preparing for production launch
- "What would beta users find broken?"
- Suspected mock/demo data still in production paths
- Need a prioritized remediation roadmap
- Mid-mission, to verify an engagement actually shipped value (validators check victory conditions; Final Exam checks launch readiness end-to-end)

## When NOT to use

- During active feature work (use `/ender:validate` for engagement-boundary validation)
- For a single feature's correctness (that's a Mazer + Petra job)
- When the app can't be started at all (fix that first; Final Exam needs a live app)

## Roles

| Agent | Role |
|---|---|
| Commander (you) | Orchestrate the exam, calibrate depth, scope follow-ups |
| Dink | Forensic codebase audit (read-only) |
| Cadet | Persona-driven live-app simulation (one per ICP, serial) |

The Commander does not perform the audit itself. Dispatch Dink and Cadets.

## Process

### Phase 1 — Reconnaissance

1. Identify tech stack (read `package.json` / `pyproject.toml` / `go.mod` / etc.).
2. Find the app start command (`npm run dev`, `make dev`, `docker compose up`, etc.).
3. **Quick mode:** use defaults, skip calibration questions.
   **Full mode:** ask the Hegemon 3–5 calibration questions (production environment, legacy folders, auth provider, intentional dev mocks, ICPs).
4. Bootstrap the exam directory (see Output structure below).

### Phase 2 — Dink's forensic sweep

Dispatch the `dink` subagent. Dink runs the full grep library and writes the forensic report. See `references/forensic-patterns.md` for the pattern library Dink uses.

### Phase 3 — Cadet simulation

For each ICP, dispatch a fresh `cadet` subagent **serially** (not parallel — Cadets share live app state and would trample each other). Each Cadet:
- Receives one persona, the flow inventory, the depth mode, and an output path
- Drives the live app, applies the check matrix from `references/cadet-checks.md`
- Captures evidence (screenshots, network responses, console messages)
- Writes a persona report
- Tears down the app before exiting

### Phase 4 — Consolidation

Read all reports. Produce `gap-report.md`:
1. Deduplicate findings across Dink and Cadets.
2. Classify by type (BROKEN / MOCK / MISSING / UX / POLISH / SECURITY / A11Y / PERF / LEGAL / INFRA / SEO / CONTENT).
3. Apply severity escalation rules from `references/scoring-and-classification.md`.
4. Score launch readiness across the 8 dimensions.

### Phase 5 — Hand off to the mission flow

Offer the Hegemon three options:
- **Generate follow-up engagements** — append P0/P1 findings as features to the target mission's `battle-plan.md`. Map to new victory conditions where needed.
- **Export roadmap document** — Sprint-organized Epic/Story plan, no mission integration.
- **Just the report** — stop, let the Hegemon decide manually.

The Final Exam never silently rewrites the battle plan. Follow-ups are negotiation, not delegation — the Hegemon must approve.

## Output structure

```
<exam-dir>/
  reconnaissance.md            # stack, app start cmd, ICPs, calibration answers
  dink-report.md               # forensic codebase findings
  cadets/<persona-slug>.md     # one per persona
  gap-report.md                # consolidated, prioritized
  followups.md                 # proposed feature additions, if requested
```

`<exam-dir>` is `.ender/<mission-slug>/final-exam/` when run inside a mission, otherwise `.ender/_final-exam-<iso8601>/`.

## Dink's report — required format

```markdown
# Dink — Forensic Codebase Audit

## Stack
- Language(s):
- Framework(s):
- Build:
- Database:
- Auth:
- Deploy target:

## Findings

### P0 — Launch blockers
- `<file>:<line>` — <one-line> — type: BROKEN/MOCK/SECURITY/etc.

### P1 — Significant
...

### P2 — Friction
...

### P3 — Polish
...

## Connectivity matrix
| Feature | UI | Handler | Service | API | DB | Status |
|---|---|---|---|---|---|---|
| Login | ready | yes | yes | /auth/login | real | 🟢 |
| Dashboard | ready | yes | mock | /stats | static JSON | 🔴 |

## Ghost code inventory
- `src/services/payment.ts:10` — returns `success: true` without calling Stripe
- `src/components/UserProfile.tsx:42` — hardcoded user `{ name: "Test User" }`

## Security archaeology
- ...

## Infrastructure
- Error tracking: yes/no — <evidence>
- Structured logging: yes/no
- CI: yes/no — <file>
- Health endpoint: yes/no
- Tests present: yes/no — count: <N>

## Open questions
- <ambiguity surfaced during audit>
```

## Gap report — required format

```markdown
# Final Exam — Gap Report
Date: <iso8601>
Depth: quick | full
ICPs simulated: <list>
Total findings: <N>

## Launch Readiness Score: <X>/10

| Dimension | Score | Notes |
|---|---|---|
| Functionality | <N>/10 | |
| Data integrity | <N>/10 | |
| UX completeness | <N>/10 | |
| Feature coverage | <N>/10 | |
| Security posture | <N>/10 | |
| Accessibility | <N>/10 | |
| Performance | <N>/10 | |
| Infrastructure | <N>/10 | |

## Top 3 launch blockers
1. <one-line>
2. <one-line>
3. <one-line>

## P0 — Launch blockers
| ID | Type | Source | Location | Finding | Affected ICPs |
|---|---|---|---|---|---|
| F-001 | MOCK | Dink + Cadet:Sarah | src/services/payment.ts:10 | Returns success without Stripe call | all |

## P1 — Pre-launch
...

## P2 — First sprint
...

## P3 — Backlog
...

## Per-ICP impact
- Sarah (high-volume): <count P0+P1 affecting>
- Marcus (first-time): <count>
- ...

## Broken endpoints
| Endpoint | Expected | Actual | Evidence |
|---|---|---|---|

## Mock/demo data
| Location | What | Source |
|---|---|---|

## Missing features by ICP
...
```

## Follow-up generation

When the Hegemon approves "Generate follow-up engagements," for each P0 and P1 finding:

1. Determine if it satisfies an existing victory condition or implies a new one.
2. If new, append `V<N+1>` to `victory-conditions.md` with a behavioral phrasing.
3. Append a feature to the target engagement (or create a new engagement `Engagement <N>: Final Exam Remediation`):
   ```
   - Feature <N>.<x>-fe-<short>: <one-line title> — satisfies [V<id>]
   ```
4. Append one line to `battle-log.md`: `<iso8601>  final-exam  added <N> followups`
5. Update `state.json` if a new engagement was added.

After this, the Commander's normal flow takes over — `/ender:next` dispatches Toon Leaders to fix the findings; `/ender:validate` confirms each engagement passes.

## Calibrating depth

| Mode | What it does | When to use |
|---|---|---|
| `quick` | Top 2 ICPs, FUNCTIONAL/DATA/ENDPOINT/UX/MISSING-FEATURE only, P0/P1 only | Sanity check; 30-minute pre-demo pass |
| `full` | All ICPs, all 17 check categories, all severities, security/a11y/perf/infra/legal/SEO/concurrency | Real launch readiness; can take hours of wall-clock |

Default to `full` if the Hegemon asked for a launch-readiness audit. Default to `quick` if they asked for a sanity check.

## Common mistakes

| Mistake | Fix |
|---|---|
| Running Cadets in parallel against the same app | Serial. They share state and will trample each other. |
| Letting Cadets propose fixes | They document; the Commander scopes. Reset prompt scope. |
| Skipping reconnaissance and asking the Hegemon nothing | Calibration questions cut false positives by half. Ask them in `full` mode. |
| Auto-appending P2/P3 findings to the mission plan | Only P0/P1 auto-flow. P2/P3 go to the report; the Hegemon decides. |
| Silently overwriting victory conditions | Never. Append, never rewrite. |
| Treating the Final Exam as a substitute for engagement-level validation | They're complementary. Engagement validation = "does this feature work?" Final Exam = "is the whole product launch-ready?" |
| Running `full` mode without the Hegemon's go-ahead | Wall-clock cost is real. Confirm depth before starting. |
