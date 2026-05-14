---
description: Inspect or repair After-Action Reports. Use when an AAR looks malformed, when context seems lost between features, or to view an AAR in detail.
argument-hint: [mission-slug] [feature-id, optional]
---

Inspect or repair After-Action Reports — the connective tissue between Toon Leaders.

## Modes

**No feature-id given:** list all AARs in the mission, one line each, with outcome and timestamp. Highlight any that look malformed (missing required sections).

**Feature-id given:** render the full AAR, then check it against the template:
- Has every required section? (completed / not-completed / commands-run / issues / procedures-followed)
- Are exit codes present for every command listed?
- Does the claimed outcome match the evidence in the file?

If the AAR is malformed, ask the Hegemon: do they want to (a) regenerate by re-reading the commit and asking a Toon Leader subagent to redo just the AAR, (b) hand-edit, or (c) leave it and accept the drift?

## Why this command exists

The mission self-heals at engagement boundaries — but only if AARs are honest. A Toon Leader that says "complete" but skipped half the spec poisons the validation step. This command is the lint for AARs.

**REQUIRED SKILL — invoke now:** `after-action-reports`

## Don't

- Don't auto-regenerate without the Hegemon's consent. The original AAR is evidence.
- Don't edit an AAR to make it "look better." If reality was messy, the AAR should be messy.
