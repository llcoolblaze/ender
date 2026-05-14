---
name: serial-engagements-parallel-recon
description: Use when tempted to parallelize feature Toon Leaders, or when deciding what to parallelize inside an engagement.
---

# Serial Engagements, Parallel Recon

## The discipline

**Features run serially. Only one Toon Leader or validator active at a time.**
**Within a feature/validator, parallelize ONLY read-only operations.**

## Why not parallel features

The obvious move with N agents is "run N features in parallel for Nx throughput." It doesn't work for software development:

- Toon Leaders step on each other's changes (same files, conflicting edits)
- They duplicate work (both search for the same util)
- They make inconsistent architectural decisions (one calls it `User`, the other calls it `Account`)
- Merging the parallel branches costs more than the parallelism saved

Coordination overhead eats the speed gains while you burn tokens. Ender's Dragon Army worked because soldiers held formation — not because every soldier improvised.

## What you CAN parallelize

Inside a single Toon Leader:
- Searching the codebase (grep, glob)
- Reading multiple files for context
- Researching an external API or doc
- Running independent read-only queries

Inside a validator:
- Running the test suite, type check, lint as separate processes
- Spawning per-feature Beans in parallel — each reviews a different commit, no shared writes

## What you must NOT parallelize

- Writes to source files
- Migrations or schema changes
- `git commit` operations
- Toon Leaders for different features

## Heuristic

> If the parallel ops touch the same file, the same database, or each other's outputs → serialize them.
> If they only read independent things → parallelize freely.

## What this looks like in practice

**Bad:**
```
Dispatch Toon Leader A for feature 1.1 in parallel with
Dispatch Toon Leader B for feature 1.2
```

**Good:**
```
Dispatch Toon Leader A for feature 1.1
  → A parallel-reads 4 files for context
  → A serially edits 2 files
  → A commits, writes AAR
Dispatch Toon Leader B for feature 1.2
```

**Bad (inside Mazer):**
```
Run lint AND edit a fix in parallel
```

**Good (inside Mazer):**
```
Run lint, test, typecheck in parallel (all read-only)
Spawn 5 Beans in parallel (each reads a different commit)
```

## When it feels too slow

Serial feels slow. But mission wall-clock time is mostly spent in Petra's live-fire (driving the live app), not feature execution. Speeding up features by parallelizing doesn't shrink the mission much — and it raises the error rate, which costs much more wall-clock in re-validation and follow-ups.

Correctness compounds. So does drift. Pick correctness. The enemy's gate is down.
