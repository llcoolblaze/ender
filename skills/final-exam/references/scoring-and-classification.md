# Scoring & Classification

## Type taxonomy

Every finding is one of:

| Type | Meaning |
|---|---|
| 🔴 BROKEN | Functionality exists but doesn't work |
| 🟠 MOCK | Functionality exists but uses fake/hardcoded data |
| 🟡 MISSING | Feature or flow doesn't exist yet but is expected |
| 🔵 UX | Feature works but the flow / experience is poor |
| ⚪ POLISH | Minor cosmetic or copy issue |
| 🟣 SECURITY | Security vulnerability or compliance gap |
| 🟤 A11Y | Accessibility barrier / WCAG violation |
| 🟢 PERF | Performance issue (queries, bundle, images, pagination) |
| 🟦 LEGAL | Compliance gap (privacy, ToS, cookies, GDPR/CCPA, data retention) |
| ⚙️ INFRA | Infrastructure gap (error tracking, monitoring, CI/CD, backups) |
| 🔎 SEO | Missing meta tags, OG cards, sitemap, canonical URLs |
| 📐 CONTENT | Inconsistent terminology, unhelpful error messages, placeholder text |

## Severity tiers

| Severity | Definition |
|---|---|
| **P0** | Launch-blocking. Blocks the core use case or creates legal/security/financial liability. Cannot ship. |
| **P1** | Significantly degrades a key flow. Should fix before launch. |
| **P2** | Friction or confusion. Workaround exists. Fix in first post-launch sprint. |
| **P3** | Nice to have / polish. Backlog. |

## Severity escalation rules

These rules **automatically** elevate severity. Apply them during the consolidation pass.

| Rule | Elevation |
|---|---|
| Exploitable security vulnerability (data exposure, injection, missing server-side auth) | auto-P0 |
| Hardcoded secret / API key / Bearer token committed to source | auto-P0 |
| `.env` file tracked in git | auto-P0 |
| Concurrency issue causing data corruption (double payment, lost write, ghost record) | auto-P0 |
| Atomic operation that isn't atomic (partial state on failure in money / inventory flow) | auto-P0 |
| Auth enforced in UI but not server-side | auto-P0 |
| Mock data in a payment or auth path | auto-P0 |
| A11Y barrier preventing task completion for keyboard or screen-reader users | auto-P1 |
| WCAG AA violation affecting all users | auto-P1 |
| Rate limiting missing on signup / login / password-reset | auto-P1 |
| Same finding affects all ICPs | +1 tier (P2 → P1, P1 → P0) |
| Same finding affects ≥75% of expected user base | +1 tier |
| `http://` (not https) in production paths | auto-P1 |
| RLS / row-level security missing on user-data tables | auto-P0 |

If a finding hits more than one rule, keep the *highest* severity.

## Deduplication

When Dink and one or more Cadets surface the same underlying issue:

1. Merge into a single finding.
2. List all sources (`Dink + Cadet:sarah + Cadet:marcus`).
3. List all affected ICPs.
4. Take the *highest* severity from any source.
5. Combine evidence (file:line from Dink, screenshot path from Cadet).

Heuristic for "same underlying issue":
- Same file:line range
- Same endpoint name
- Same UI screen + same symptom

Don't be overly aggressive — two findings that look similar but point to different root causes should stay separate.

## Launch Readiness Score (1–10 per dimension)

Compute each dimension from the consolidated findings. The full Score is the average.

### Functionality
- 10: zero BROKEN findings
- 7–9: only P2/P3 BROKEN
- 4–6: P1 BROKEN findings present
- 1–3: P0 BROKEN findings present

### Data integrity
- 10: zero MOCK findings in production paths
- 7–9: a few MOCK findings, all P2/P3 (e.g. demo content in onboarding tour)
- 4–6: P1 MOCKs present (key features wired to fake data)
- 1–3: P0 MOCKs present (payment / auth / core CRUD)

### UX completeness
- 10: every flow has happy / error / empty / loading states; no dead ends
- 7–9: minor gaps
- 4–6: significant missing states or dead ends
- 1–3: core flows have unrecoverable dead ends

### Feature coverage
- 10: every nav item leads to a real implementation; no expected-by-persona feature is missing
- 7–9: minor gaps for secondary ICPs
- 4–6: primary ICP has expected features missing
- 1–3: core feature for the primary use case is missing

### Security posture
- 10: no SECURITY findings; auth enforced server-side; secrets in env; rate limits present; RLS in place
- 7–9: only P2/P3 SECURITY findings
- 4–6: P1 SECURITY findings
- 1–3: any P0 SECURITY finding (auto-fail to ≤3)

### Accessibility
- 10: passes keyboard-only navigation across all flows; WCAG AA clean
- 7–9: minor a11y issues; no blockers
- 4–6: several P1 a11y issues; some users can't complete flows
- 1–3: keyboard / screen-reader users blocked from core flows

### Performance
- 10: no PERF findings; pagination everywhere; reasonable LCP / INP / CLS
- 7–9: a few P2/P3 PERF findings
- 4–6: P1 PERF findings (N+1 queries, missing pagination on heavy lists)
- 1–3: app slow enough that the persona abandons

### Infrastructure readiness
- 10: error tracking + logging + CI + health endpoints all present
- 7–9: minor gap (e.g. logging is `console.log` but error tracking is wired)
- 4–6: error tracking missing, or CI absent, or no health endpoints
- 1–3: production is operating blind (no monitoring, no logs, no CI)

The overall **Launch Readiness Score** is the unweighted average of these eight, rounded to one decimal. Display each dimension in the report so the Hegemon sees where the failures concentrate.

## What "ready to launch" looks like

There is no universal threshold, but useful heuristics:

| Score | State |
|---|---|
| ≥ 9.0 | Ship it. Plan post-launch monitoring. |
| 7.5 – 8.9 | Ship to closed beta. Address remaining P0/P1 before public launch. |
| 5.5 – 7.4 | Substantial work remains. Run the full mission remediation cycle. |
| < 5.5 | Not ready. Stop talking about launch dates and rebuild the core. |

These thresholds are advisory. A score of 9.0 with one P0 in the payment path is still not ready. Read the findings, not just the score.

## Feeding findings into the mission

When the Hegemon approves "generate follow-up engagements," the consolidation pass appends features to the active mission's `battle-plan.md`. Map P0 and P1 only:

```
- Feature <N>.<x>-fe-<short>: Replace mocked Stripe handler in src/services/payment.ts with real Stripe SDK calls — satisfies [V<id-or-new>]
```

If a finding implies a new behavioral guarantee that wasn't in `victory-conditions.md`, append a new condition (V<n+1>) using behavioral phrasing, and map the feature to it. Never silently rewrite an existing condition.

If P0/P1 findings would meaningfully expand the engagement (more than ~5 features), create a fresh engagement labeled "Final Exam Remediation" and put them there. That keeps the existing engagement's history clean.

P2/P3 findings go to the report only. The Hegemon decides if they merit additional scope.
