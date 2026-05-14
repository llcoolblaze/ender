---
name: live-fire-simulation
description: Use when validating an engagement by driving the live application end-to-end through a browser — after Mazer review passes.
---

# Live-Fire Simulation

## Why this exists

In Battle School the simulator was the real classroom. Ender didn't trust diagrams or theory — he ran the formation, watched what actually happened, fixed what broke.

Mazer Review can pass on code that doesn't actually work. The button compiles but doesn't fire. The form submits but the data never persists. The page renders but loads forever. Type checks and unit tests are blind to all of it.

Live-fire — Petra's pass — answers: **does the system do the thing, in reality?**

This is also where missions spend most of their wall-clock time. Driving a live app is slow compared to generating tokens. That's the right tradeoff for correctness.

## What you drive

Use Playwright (or the project's browser automation). Available MCP tools include `browser_navigate`, `browser_click`, `browser_fill_form`, `browser_snapshot`, `browser_take_screenshot`, `browser_console_messages`, `browser_evaluate`.

If the project is a CLI or a service without a UI, drive it through its actual interface — the CLI, an HTTP client, a database connection — whichever matches "how a user actually uses this."

## Process

1. **Spawn the app.** Look in `package.json`, `Makefile`, `docker-compose.yml`, README for the start command. Run in background. Poll until ready (health endpoint, or grep the start logs).

2. **Walk each behavioral condition** in the engagement's scope:
   - Navigate to the relevant page.
   - Snapshot to find elements (don't rely on selectors you guessed).
   - Drive the flow: fill, click, submit, navigate.
   - Capture a screenshot at the moment of verification.
   - Check `browser_console_messages` for unexpected errors.
   - Verify persistence: reload the page, or check the data via API/DB.

3. **Try the unhappy paths.** For each condition that involves user input, also try: empty submission, invalid format, oversized input, double-click, rapid navigation, back-button-mid-submit. Most regressions hide here.

4. **Tear down the app.**

5. **Write the report** to `.ender/<slug>/validation/engagement-<N>-petra.md` with per-condition verdicts and screenshot paths.

## What counts as evidence

- A screenshot of the verified state, with URL and timestamp visible if possible
- A captured network response that proves data round-tripped
- A reloaded page showing the change persisted
- A condition-level evaluation via `browser_evaluate`

**Not evidence:**
- "I clicked it and nothing looked wrong"
- "Console was clean" (production builds suppress errors)
- "Test passed" (you ran behavioral checks, not unit tests)

## Parity mode (for refactor / migration missions)

When the mission's victory conditions are parity conditions ("X-new behaves the same as X-old"), Petra runs in **parity mode**:

1. **Capture baseline before cutover.** Drive the app pre-change through all relevant flows. Save responses (JSON bodies, screenshots, network traces) to `.ender/<slug>/validation/baseline-engagement-<N>/`. This is the ground truth.
2. **Replay post-change.** After the cutover commits, drive the same flows with identical inputs. Save responses to `.ender/<slug>/validation/post-engagement-<N>/`.
3. **Diff.** For each captured response, structurally diff baseline vs. post. Match: pass. Diff: fail with the specific delta cited.
4. Optionally, write a parity report alongside the standard live-fire report.

Capture inputs must be deterministic — same request payloads, same timing where it matters, same user/session context. If the system involves time-sensitive data (`created_at`, generated IDs), normalize those fields before diffing.

**Parity mode is not a substitute for the standard check matrix.** A migration can pass parity (every response matches) and still introduce a security regression (e.g. error messages reveal a stack trace post-cutover that didn't before). Run both unless the mission explicitly opts out.

## Common mistakes

| Mistake | Fix |
|---|---|
| Skipping the unhappy paths | Always probe at least empty input + invalid format |
| Driving an app that hasn't finished starting | Poll health; don't just sleep |
| Trusting "happy path works" as full coverage | Walk each condition |
| Not tearing down the background app | Always stop. Stale processes corrupt the next validation. |
| Re-running code-level checks here | Those belong in Mazer. You drive the app. |
| Running parity mode without a baseline capture | The baseline IS the verdict. Capture before the change, not after. |
| Treating "responses look similar" as parity pass | Diff structurally. "Looks the same" is not parity. |
