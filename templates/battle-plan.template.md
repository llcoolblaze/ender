# Mission: <title>

## Goal
<one paragraph — what success looks like>

**Battle Room output (Phase 0):**
- PROBLEM: <one sentence, specific subject, specific symptom>
- APPROACH: <one sentence, names the chosen alternative>
- ASSUMPTIONS: <what must be true>
- OUT OF SCOPE: <things this mission will not do>
- SUCCESS LOOKS LIKE: <behavioral, not feature-list>

## Out of scope
- <thing>
- <thing>

## Engagements

### Engagement 1: <name>

#### Feature 1.1: <short title> — satisfies [V1, V3]
**Spec:** <2–5 lines: what to build, the approach if non-obvious, decisions pinned by the Commander (e.g. "node-pg-migrate, raw SQL, no ORM"), normalization rules, anything a Toon Leader would otherwise have to guess>
**Out of scope:** <if there's a meaningful distinction between this feature and the next>
**Depends on:** <optional — list feature IDs that must complete first, e.g. "Feature 1.1 (schema)">
**Overrides:** <optional — if this feature uses a modified version of a helper or pattern defined in an earlier feature, name it: "Uses a stricter dual-write than Feature 2.2 — both writes must succeed or both fail (no Mongo-only success path)">

#### Feature 1.2: <short title> — satisfies [V2]
**Spec:** ...

<!-- Bundled feature pattern: when N similar instances follow the same recipe,
     bundle them under one feature with explicit sub-tasks. Each sub-task gets
     its own commit, but the bundle has one AAR. Use sparingly — sub-tasks
     should share the same victory conditions and the same spec text. -->

#### Feature 1.3: <short bundle title> — satisfies [V<id>]
**Spec:** <single spec covering all sub-tasks; describe the recipe once>
**Sub-tasks:** (each commits separately; commits cited in the AAR's Commands run table)
- 1.3.a: <instance 1>
- 1.3.b: <instance 2>
- 1.3.c: <instance 3>

#### Follow-ups (added during validation)
<empty at first; appended by /ender:validate when findings need new features>

### Engagement 2: <name>

#### Feature 2.1: <short title> — satisfies [V4]
**Spec:** ...

## Jeesh assignments
- Commander: <model>
- Toon Leaders: <model>
- Mazer: <model — different family preferred>
- Petra: <model>
- Beans (parallel sub-reviewers): <model>

## Budget
- Token cap: <number>
- Wall-clock cap: <duration>

## Victory condition → feature coverage check
- Every condition ID must appear in at least one feature's `satisfies` list above. List any orphans here and resolve before approval.
- Every feature should appear with at least one V on its `satisfies` line. UI/scaffolding features that don't satisfy any existing condition need either a new condition (preferred) or explicit justification here.
