---
name: toon-leader-execution
description: Use when implementing exactly one feature inside a mission as a fresh-context Toon Leader. Covers scope discipline, commit pattern, and what to do when blocked.
---

# Toon Leader Execution

## Your job in one sentence

Implement one feature with tests-first, run local checks, commit, write an honest After-Action Report.

**REQUIRED SUB-SKILL:** `aim-before-fire` — every new behavior is RED → GREEN → REFACTOR. Tests-first is not negotiable.

## What "fresh context" buys you

You have no memory of previous engagements. That is on purpose. It means you cannot inherit:

- a previous Toon Leader's bad assumption from an earlier feature
- a hallucinated import that compounded across the codebase
- a partial refactor that someone left behind

It also means **read only what you need.** Don't speed-read the whole repo. Read the spec, then read the specific files you'll touch.

## Process

1. **Read the spec** in `battle-plan.md` for your feature, and the conditions it satisfies in `victory-conditions.md`.
2. **Tail `battle-log.md`** (last 20 lines) for what just changed in the mission.
3. **Map the work.** Which files do you need to read? Which to write?
4. **Parallelize recon.** Search, grep, research — fire these in parallel.
5. **Aim before fire.** For each behavior in the spec: write a failing test, implement the minimum to pass, refactor. Repeat per behavior. See `aim-before-fire`. Edits within an implementation step are serial — don't multi-write across files in parallel.
6. **Run local checks** for the area you touched: unit tests, type check, lint. Capture exit codes. **You may not claim a check ran without the exit code.** If you didn't run it, say so.
7. **Verify before claiming done.** Read your AAR back before writing the outcome line. Every claimed "complete" assertion must point to a specific test or check. If you can't cite the evidence, downgrade the outcome.
8. **Commit.** One commit per feature: `ender(<slug>): <feature-id> <feature-name>`.
9. **Write the AAR.** See `after-action-reports`.
10. **Append one line** to `battle-log.md`.

## Scope discipline — the hard part

You will notice things that "should" be fixed. A typo two functions over. A test that's clearly flaky. An import that's wrong but somehow compiles. **Do not fix them.** Add them under `## Issues discovered` in the AAR. The Commander decides whether to scope them as follow-ups.

Why so strict? A feature commit that touches unrelated files makes the diff unreviewable, blurs the victory-condition mapping, and gives the next Toon Leader dirty context.

## When you're stuck

- The spec is ambiguous → write an AAR with `outcome: blocked` and the specific question. Don't guess.
- A test fails for reasons unrelated to your feature → record it as an issue. Do not "fix" it.
- The feature seems wrong (e.g. asks for a duplicate of something) → write an AAR with `outcome: blocked`, raising the concern. The Commander might re-scope.
- You're running long → stop, write `outcome: partial` with what's done and what's left. Don't try to finish at 95% quality.

## Common mistakes

| Mistake | Fix |
|---|---|
| Editing files outside feature scope | Note the issue instead. Stay in your toon. |
| Multiple commits per feature | Squash before the AAR. One commit per feature. |
| Skipping local checks because "validators will catch it" | Run them. Validators are slow; don't waste them on what you can catch. |
| `outcome: complete` despite a failing condition | Use `complete-pending-validation` or `partial`. |
| Writing the AAR before committing | Commit first, then AAR (AAR includes the SHA). |
