---
name: aim-before-fire
description: Use when implementing any new behavior, before writing implementation code. Required for Toon Leader execution. Forbids writing implementation first and tests after.
---

# Aim Before Fire

## Why this exists

Ender's Dragon Army won because soldiers held their formation and fired only on call. Untrained soldiers fire first and aim where the smoke is. Trained soldiers aim, then fire.

Tests written after implementation confirm decisions. Tests written before implementation catch bugs. The difference is whose voice the test obeys — the spec's, or the code's.

## The Iron Law

**No implementation without a failing test first.**

This applies to:
- New features
- Bug fixes
- Refactors that change behavior (not pure-rename refactors)
- Edge cases discovered during implementation

It does NOT apply to:
- Pure renames (no behavior change)
- Adding logging / instrumentation
- Configuration tweaks with no logic
- Documentation
- The simulator-replay phase (you may write a reproducer test before the root cause is named — that's correct)

## Process

### 1. RED — Write a failing test

For the behavior you're about to implement, write a test that:
- States the behavior in the test's name
- Sets up the minimal context required
- Asserts the expected outcome
- *Fails* when you run it now (because the implementation isn't there yet)

The test should fail for the right reason. If it errors out because of a missing import, that's not a real failure. Fix the import and re-run until you see the assertion fail.

If the test passes immediately, one of:
- The behavior already exists (you don't need to implement)
- The test isn't actually testing what you think (rewrite)
- The test asserts something tautological (rewrite)

### 2. GREEN — Write the minimum code to pass

Write only what makes the failing test pass. Resist the urge to:
- Implement the next feature you can see coming
- Add error handling for cases the test doesn't exercise
- Refactor surrounding code for elegance

Run the test. It passes. The whole suite passes.

### 3. REFACTOR — Clean up with tests as a safety net

Now you may refactor: rename, extract, simplify. Run the test after every change. If the test fails during refactor, you broke something — revert that step.

### 4. Repeat

The next test names the next behavior. Each cycle is small. Each cycle ends with a passing suite.

## What "test" means

Tests at any layer that the project supports:
- Unit tests (your default)
- Integration tests (when the unit doesn't tell the truth about behavior)
- e2e tests (rare for individual features; Petra does most of this at engagement boundaries)
- Property tests / fuzz tests (when input space is large)

Pick the *cheapest* test that would catch the failure mode. A unit test for a pure function. An integration test for a database query. e2e only for cross-system flows.

## Common rationalizations (each one means: stop and write the test)

| Excuse | Reality |
|---|---|
| "This is too simple to test" | Simple code breaks. Test takes 30 seconds. Write it. |
| "I'll write the test after" | Tests-after = "what does this code do?" Tests-first = "what should it do?" Different questions, different answers. |
| "I already know it works" | Then writing the test is fast. Do it. |
| "The test for this is hard to write" | That's a signal the design needs work, not that the test is optional. Write it; iterate the design. |
| "I'm just exploring" | Exploring without tests is fine — but don't ship the exploration. Throw the spike away and TDD the real thing. |
| "It's a refactor; no behavior change" | If there's truly no behavior change, you don't need a new test. But verify behavior is unchanged by running the existing suite. |

## Red flags — STOP and start over

- Implementation written before any test
- "I'll test it manually" — manual testing doesn't compound
- Test written after, then forced to pass — that's tests-after with extra steps
- Test name matches the implementation function ("testGetUserById") instead of the behavior ("returns user when id exists, returns null when not")
- All assertions in one test method — split them
- Test passes when commented out — it's not asserting what you think

All of these mean: delete the implementation, write the test first.

## Inside a Toon Leader's execution

The Toon Leader's process from `toon-leader-execution` is:

1. Read spec + victory conditions
2. Read broadcast state
3. Map the work
4. **Implement.** Replace this step with: aim-before-fire cycles. Each behavior in the spec is a RED → GREEN → REFACTOR cycle.
5. Run local checks
6. Commit
7. Write AAR

The AAR's `Commands run` table should include `npm test -- <area>` (or equivalent) with exit code 0 — that's the evidence the test suite passes.

The AAR's `Victory conditions` table should reference, for each condition: the test file and the test name that demonstrates it. "Manually verified" is not an answer.

## When the test seems impossible

If you can't write a test for a behavior, one of three things is true:

1. **The design needs work.** Decouple. Inject dependencies. Move the side effect to the edge. The test will become writable.
2. **The behavior is at the wrong layer.** Push the behavior to a place where it's testable, even if that means a small architecture shift.
3. **The behavior genuinely can't be unit-tested** — it requires real-network/real-time/real-clock. Petra's live-fire pass catches this at engagement boundaries; the Toon Leader should still write whatever tests are possible at the unit/integration level.

Never ship behavior with no test as evidence. If the only evidence is "Petra will see it," mark the AAR `outcome: complete-pending-validation` so the validation gate is explicit.

## Common mistakes

| Mistake | Fix |
|---|---|
| Multi-assertion test for unrelated behaviors | Split. Each test asserts one thing. |
| Test that depends on external state (real DB, real network) | Mock at the boundary; integration-test the boundary itself separately. |
| Snapshot tests as the only coverage | Snapshots verify "did anything change," not "is the behavior right." Use sparingly. |
| Skipping REFACTOR because "it's fine" | Tech debt compounds. Take the 60 seconds. |
| Letting the test suite slow until you stop running it | Tests you don't run aren't tests. If they're slow, the AAR notes it as an issue for follow-up. |
