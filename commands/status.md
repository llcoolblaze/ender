---
description: Command Deck. Show the state of all active missions — current engagement, active role, recent AARs, budget burn.
---

Read mission state and present a "Command Deck" view to the Hegemon.

## Process

1. **Find missions.** List `.ender/*/state.json` (skip dirs starting with `_` like `_final-exam-*`). If none exist, tell the Hegemon: "No missions yet. Run `/ender:start <goal>` to launch one." and stop.

2. **For each mission**, read:
   - `state.json` — current status, active role, current engagement/feature
   - `battle-plan.md` — total engagements/features for progress %
   - `aars/*.md` — count, find most recent by mtime
   - `battle-log.md` (tail) — recent broadcasts

3. **Determine the focused mission** — the one to render in full detail. Rule, in order:
   - The mission whose `state.json` has the most recent `mtime`, OR if tied
   - The mission whose `battle-log.md` has the most recent `mtime`, OR if tied
   - The mission with `status: "in_progress"` over any other status
   - If still ambiguous, pick alphabetically by slug

4. **Group missions by status** for display:
   - Active (status ∈ {planning, approved, in_progress})
   - Terminal (status ∈ {completed, failed, aborted})

5. **Display strategy depending on mission count:**

   | Total active missions | Display |
   |---|---|
   | 1–10 | Full compact view for every active mission; one-line summary for terminal missions |
   | 11–25 | One-line summary for non-focused missions; full compact view ONLY for the focused mission and any with `outcome: blocked` or `failed` AARs in the last 24h |
   | 26+ | One-line summary only for everyone except the focused mission; mention the count of terminal missions; recommend using a slug arg for details |

6. **Compact view per mission:**
   ```
   ## <slug>  [<status>]
   Goal: <one-line from plan>
   Progress: <completed>/<total> features  •  Engagement <E>/<N>
   Active: <role> on <feature> (<relative time since state.json mtime>)
   Last AAR: <feature> — <outcome> (<relative time>)
   ```

7. **One-line summary:**
   ```
   - <slug> [<status>] — <completed>/<total> features, E<E>/<N>, last active <relative time>
   ```

8. **For the focused mission**, after its compact view, also show:
   - Latest AAR summary (extracted, not the whole file)
   - Any unresolved issues from `battle-log.md` (lines containing `blocked`, `failed`, `mismatch`, or `error`)
   - The next 1–3 features queued

9. **Suggest the next action**: e.g., "Run `/ender:next` to start the next feature" or "Validators flagged issues — run `/ender:validate` to triage."

## Don't

- Don't dump entire files. Summarize.
- Don't take any action. This command is read-only.
