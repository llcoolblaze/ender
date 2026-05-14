---
name: simulator-replay
description: Use when an AAR returns failed or blocked, when a Toon Leader keeps producing the same bug, when validation surfaces a finding whose root cause is unclear, or when an engagement is mysteriously regressing. Forbids symptom-patches; requires root cause.
---

# Simulator Replay

## Why this exists

Mazer Rackham taught Ender by replaying every battle. Not the wins — the losses. He'd freeze the simulator at the moment Ender made the wrong call, ask what Ender saw, ask what he should have seen. Ender didn't learn by being told the answer. He learned by being asked the right question against the recording.

When a mission produces a failure — a failed AAR, a Mazer review with confusing findings, a regression after a feature merged, a Petra screenshot of broken behavior — the temptation is to patch the symptom and move on. Don't. Replay the simulator.

## The Iron Law

**No fix without root cause.**

- "Tests pass now" is not a root cause.
- "Restarting fixed it" is not a root cause.
- "Added a try/catch" is not a root cause.
- "Worked around it by changing the spec" is not a root cause.

A root cause is a statement of *why* the symptom occurred, traceable to a specific cause in the code, the data, the environment, or the spec. If the next person on the team couldn't read your root cause and prevent it from recurring, it isn't a root cause.

## When to invoke

- Latest AAR has `outcome: failed`
- Latest AAR has `outcome: blocked` and the question raised seems to point at deeper confusion, not just a missing detail
- Mazer review surfaces a finding that doesn't match the AAR's claimed completion
- Petra live-fire fails on a behavior the unit tests covered
- Two consecutive Toon Leaders produce the same class of bug in adjacent features
- The same engagement is being re-validated for the second time

## When NOT to invoke

- Trivial, mechanical bugs (off-by-one in a brand-new function the author hasn't run yet) — let the Toon Leader fix it directly
- The fix is obvious AND the root cause is also obvious in the same glance ("we passed the wrong argument" — fine, fix it, log it)

## Process — four phases, in order

### Phase 1: INVESTIGATE

Observe the failure without theorizing. Gather:

- The exact failing assertion / screenshot / error message — verbatim, including timestamps
- The commit SHA where it last passed, if known
- The commit SHA where it first failed
- The relevant AAR
- Any recent broadcast-state entries that touch the same area
- Reproduction steps — minimal, runnable

If you can't reproduce, that itself is the investigation: why is it intermittent? Threading? Caching? State leak? Time-of-day? Network?

### Phase 2: ANALYZE

Read the code involved. Slowly. Not just the changed lines — the call sites, the assumptions, the inputs.

Ask:
- What did the worker assume that turned out to be false?
- What inputs did the function expect vs. what it actually receives?
- Where is the contract between layers broken?
- Is the failure in the code, in the test, in the spec, or in the validation harness?

Write the analysis down before forming hypotheses. The act of writing surfaces blind spots.

### Phase 3: HYPOTHESIZE

Generate at least 2–3 hypotheses for the root cause. For each:

- **What this hypothesis claims** (one sentence)
- **What would be true if it's right** (a specific observable)
- **What would be true if it's wrong**

Pick the cheapest hypothesis to test first, not the most likely. A 30-second test that eliminates a candidate is worth more than a 30-minute test that confirms one.

Test hypotheses by running code, reading state, or adding instrumentation — not by guessing.

### Phase 4: IMPLEMENT (only after root cause is named)

Now you may fix. The fix must:

1. Address the root cause, not the symptom
2. Include a test that would have caught this — written first (see `aim-before-fire`)
3. Be scoped narrowly — don't drive-by refactor while debugging
4. Be documented in the AAR / handoff under `issues` with the root cause stated explicitly

If you cannot fix root cause cleanly within the current engagement, surface that to the Commander. Scope a follow-up feature. Don't patch and hope.

## Common rationalizations (each one means: keep investigating)

| Excuse | Reality |
|---|---|
| "I see the symptom; the fix is obvious" | The fix to the *symptom* is obvious. The fix to the cause hasn't been named. |
| "Adding a try/catch will handle it" | Catching an exception isn't the same as preventing it. What raised it? |
| "Just retry the operation" | Retries on a non-idempotent operation create the next bug. |
| "The test was wrong" | Sometimes — but usually the test was right and the implementation was wrong. Verify which. |
| "The framework does something weird here" | Maybe. Verify by reading the framework code. Don't outsource your belief. |
| "It only happens sometimes" | Intermittent ≠ random. There's a state difference. Find it. |
| "It works in dev, not in prod" | Then the environment is the cause. Diff the environments before patching. |
| "It's been like this for ages" | Doesn't make it correct. The Iron Law applies to old code too. |

## Output — two artifacts

A replay produces TWO artifacts: a **full replay file** (the investigation) and a **compact root-cause note** appended to the triggering AAR (the durable summary).

### Artifact 1: full replay file

Write to `.ender/<slug>/replays/<feature-id>.md`. Required structure:

```markdown
---
type: simulator-replay
triggered-by: aar <feature-id> (outcome: <failed|blocked>) OR validation/<report>
operator: alai
started_at: <iso8601>
ended_at: <iso8601>
---

# Simulator replay — <feature-id> / <short reason>

## INVESTIGATE
- Symptom: <verbatim failure / error / screenshot reference>
- Last known good state: <commit SHA or "no prior good state">
- Reproduction: <minimal steps>
- Evidence gathered: <log paths, sample data sizes, commit SHAs read>

## ANALYZE
<what you observed by reading the code and evidence. What the worker assumed that wasn't true. Where the contract is broken. Don't theorize yet; describe.>

## HYPOTHESIZE
- **H1:** <claim> — would predict: <observable> — test cost: <low/med/high>
- **H2:** <claim> — would predict: <observable> — test cost: <low/med/high>
- **H3:** <claim> — would predict: <observable> — test cost: <low/med/high>

Test results: H1 <confirmed/rejected with evidence>, H2 ..., H3 ...

## ROOT CAUSE
<one paragraph naming the cause, traceable to specific lines / data / state>

## FIX
<the change, scoped narrowly. Either:
  - a follow-up feature ID for the Commander to add to the plan, OR
  - a commit SHA if applied directly>

Test that would have caught this: <test name + file>
```

### Artifact 2: root-cause note (appended to the triggering AAR)

Open the original AAR and append:

```markdown
## Root cause (simulator replay)
- Symptom: <verbatim failure>
- Root cause: <one sentence, traceable>
- Why this happened: <one or two sentences>
- Why existing tests/validation didn't catch it: <one sentence>
- Fix: <commit SHA or follow-up feature ID>
- Test that would have caught this: <test name + file>
- Full replay: <path to artifact 1>
```

Both artifacts are required. The full file is the investigation; the note is the durable summary attached to the original record. Without the note, future readers of the AAR won't know the failure was investigated. Without the full file, the note is unverifiable.

## Common mistakes

| Mistake | Fix |
|---|---|
| Skipping INVESTIGATE and going straight to HYPOTHESIZE | You're guessing. Slow down and read the evidence first. |
| Picking the most plausible hypothesis and testing only that one | Confirmation bias. Test the cheapest one that could falsify your favorite first. |
| Fixing during ANALYZE because you noticed something else | Note it, don't fix it. Stay on the case. |
| Treating "all tests pass now" as resolution | Tests passing after a fix is necessary, not sufficient. The root-cause note is the deliverable. |
| Letting the Toon Leader investigate their own failure in their original context | Fresh context catches what cost-biased context misses. The Commander dispatches a fresh subagent for the replay. |
