---
name: mazer-review
description: Use when validating an engagement via tests, types, lint, and parallel per-feature code review — before live-fire user testing.
---

# Mazer Review

## Why this exists

Mazer Rackham taught by refusing to congratulate. He replayed every battle Ender ever fought, looking for the move Ender didn't make.

Mazer Review is the fast adversarial pass. It catches everything that can be caught from code and check exit codes — before paying the wall-clock cost of driving the live app. It is adversarial: it answers to the victory conditions, not to the Toon Leader's claims.

## Inputs

- The mission's current engagement in `battle-plan.md` (which features it contains).
- `victory-conditions.md` (what each feature claimed to satisfy).
- The AARs under `aars/`.
- The codebase as committed.

You do **not** get the Toon Leader's reasoning. You read code, not minds.

## Process

1. **Standard checks** — run them, capture exit codes, do not editorialize:
   - Project test suite (`npm test`, `pytest`, `go test ./...`, etc.)
   - Type checker
   - Linter
   - Any project quality gates (a `check` or `verify` script)

2. **Spawn parallel Beans** — one fresh `bean` subagent per feature. Each reviews independently and in parallel. Each gets ONLY:
   - The feature spec from `battle-plan.md`
   - The diff: `git show <commit>`
   - The conditions the feature claimed to satisfy

3. **Map evidence to conditions.** For every in-scope victory condition:
   - Find the test (by name) that demonstrates it, OR
   - Find the lint/type check that proves it, OR
   - Mark it NOT COVERED.

   A condition with no evidence is uncovered, even if the test suite is green.

4. **Write the report** to `.ender/<slug>/validation/engagement-<N>-mazer.md`. Required structure:

   ```markdown
   # Engagement <N> — Mazer Review

   ## Standard checks
   - Tests: <exit> — <summary>
   - Types: <exit>
   - Lint:  <exit>

   ## Victory condition coverage
   | Condition | Evidence | Verdict |
   |---|---|---|

   ## Bean findings (per feature)
   ### Feature <id> (Bean review)
   Verdict: pass | fail | concerns
   - <findings>

   ## Overall verdict
   pass | fail

   ## Why it failed (required when verdict: fail)
   <one paragraph naming the specific failures and which checks they originated in>

   ## Recommended follow-up scope (required when verdict: fail)
   <one feature line per recommended follow-up, in plan-template form: `Feature <N>.x-followup-<short>: <title> — satisfies [V<id>]`. If a finding suggests the condition itself is too weak, propose new condition text.>
   ```

5. **Verdict:**
   - `pass` — all standard checks pass AND all conditions in scope are covered AND no Bean fails.
   - `fail` — any of the above missing. The `Why it failed` and `Recommended follow-up scope` sections are non-optional in this case; the Commander reads them directly to scope follow-ups.

## What good evidence looks like

| Condition | Evidence | Good? |
|---|---|---|
| "Invalid email shows error" | `tests/signup.test.ts::rejects-invalid-email` | yes |
| "Session expires at 24h" | type check passing | no — type check doesn't prove time-based behavior |
| "Page renders" | `npm run build` succeeds | no — build doesn't prove render |
| "User can log in" | `tests/auth/e2e.test.ts::login-happy-path` | yes |

## Common mistakes

| Mistake | Fix |
|---|---|
| Green CI = engagement passes | Map conditions individually. CI green ≠ contract satisfied. |
| Skip parallel Beans when test suite is green | Beans catch what tests don't: structural issues, security gaps, dead branches. Run them. |
| Approve based on the Toon Leader's claimed coverage | Verify. The AAR is a hypothesis, not a verdict. |
| Write new tests yourself to cover gaps | Flag the gap. Test-writing is a Toon Leader job in a follow-up feature. |
| Edit code during validation | Never. You are read-only on the codebase. |
