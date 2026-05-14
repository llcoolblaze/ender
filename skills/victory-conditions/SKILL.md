---
name: victory-conditions
description: Use when scoping a mission, before any feature decomposition or code, to define what "done" means in assertions independent of implementation.
---

# Victory Conditions

## Why this exists

Ender never went into a battle without knowing what "winning" looked like — and he set the conditions before the formation entered the room, not after the first shot.

Tests written after implementation confirm decisions. They get shaped by the code rather than by what the code should do. A mission that runs for days drifts when "done" is defined by passing tests written alongside the code.

The victory conditions are the spine of the mission. They are written **during planning, before any code**, and they define correctness independently of how the code is structured.

## Format

A list of numbered conditions in `victory-conditions.md`:

```markdown
# Victory conditions — <mission slug>

## V1
A user can sign up with email + password and is redirected to /dashboard on success.

## V2
Submitting the signup form with an invalid email shows an inline error and does not create a user record.

## V3
Session tokens expire after 24 hours and require re-authentication.
```

## What makes a good condition

- **Behavioral, not structural.** "User receives a confirmation email" is behavioral. "EmailService class has a sendConfirmation method" is structural. Write behavioral.
- **Independently verifiable.** Could a fresh Mazer or Petra who has never seen the code check this? If no, rewrite.
- **Atomic.** One claim per condition. Split compound conditions ("...and the email contains a link...") into V1a and V1b.
- **Outcome-oriented.** What the user / system experiences, not what code path runs.

## Process

1. Have the scoping conversation first. Don't write conditions before you understand the goal.
2. Draft 10–80 conditions for a typical mission. More for very large missions. If you have fewer than ~10, you probably haven't decomposed enough.
3. Review for: structural language (rewrite), compound claims (split), missing edge cases (add: invalid input, empty state, errors).
4. Get the Hegemon's sign-off on the conditions before writing the plan. Plan features will be required to map to conditions, so if the conditions are wrong, the plan will be wrong.

## In the battle plan

When you decompose into features, every feature lists the conditions it satisfies:

```markdown
- Feature 1.2: Signup form — satisfies V1, V2
```

After all features are written, walk the mapping in **both directions**:

1. **Every condition → at least one feature.** Orphan conditions are either out of scope (cut them explicitly) or missing features (add them).
2. **Every feature → at least one condition.** A feature that satisfies no condition is doing work the Hegemon never approved. Three legitimate cases:
   - **The feature is scaffolding** (a form, a page, a config file). Add a new condition that names the behavior the scaffolding produces, even if simple — e.g. "Form renders without console errors and accepts paste into the URL field" — and map the feature to it.
   - **The feature is a refactor** in service of later features. Note it as `satisfies [refactor-for V<id>]` and keep it short — refactor features are smaller and lower-risk by definition.
   - **The feature shouldn't exist.** Cut it. Plan discipline beats "well we needed this anyway."

Never let an orphan-feature slide as `satisfies [V1 (flavor)]` or `satisfies [implicit]`. Those phrasings are how mission drift starts.

## Special cases

### Parity conditions (refactor / migration missions)

When the mission's user-visible outcome is "nothing observably changes" (database migrations, dependency swaps, internal refactors), write parity conditions:

```markdown
## V1
For every existing API endpoint, the response body, status code, and headers post-cutover match pre-cutover for identical request inputs.

## V2
A write request that successfully persisted before cutover persists the equivalent record after cutover, with identical field values.
```

These are behavioral — they describe what Mazer or Petra can *observe by replaying the same input against both versions*. Verification: capture pre-change behavior as a fixture, drive the same inputs post-change, diff the outputs.

Pair every parity condition with the verification mechanism in the plan. Without "how do we measure parity" pinned, "behavior is unchanged" is just an aspiration.

### Decommission conditions

Some legitimate conditions are about the *absence* of something at mission end ("the old dependency is gone," "the legacy code path is removed"). These are inherently structural — there's no user behavior to verify, just an artifact check.

```markdown
## V8
After all endpoints have cut over and dual-write code is removed, `mongoose` is absent from `package.json` and no `require('mongoose')` exists in `src/`.
```

Two rules to keep these honest:
- Decommission conditions are valid ONLY for end-of-mission cleanup features. They must not be the *only* condition a feature satisfies during normal feature work.
- The verification command should be in the condition: `grep -r mongoose src/` returns empty, `npm ls mongoose` exits non-zero. If you can write the verifier in one line, the condition is concrete.

## Common mistakes

| Mistake | Fix |
|---|---|
| "The code handles edge cases" as a condition | Name the edge case. "Submitting empty email shows error X." |
| Condition references a file or function | Rewrite in user/system terms — UNLESS it's a decommission condition (see above) |
| 5-line conditions with multiple verbs | Split into atoms |
| Conditions only the Toon Leader can verify | Rewrite so Mazer or Petra can verify |
| Conditions written after the plan | Throw it out and start over |
| Parity condition without a baseline-capture plan | "Behavior unchanged" is aspirational without a way to compare. Pin the capture method. |
