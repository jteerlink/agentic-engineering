---
name: to-spec
description: Turn the current conversation into an ephemeral spec at .scratch/<slug>/spec.md (problem, decisions, done-when proofs, must-not-change, seams) for /implement. No interview; synthesize what was discussed. Skip for small fixes.
---

<!-- Adapted from mattpocock/skills (to-spec), MIT License, Copyright (c) 2026 Matt Pocock -->

# To Spec

Write down what was decided, without running a new interview. The spec is a working document: it is gitignored and deleted after merge. Anything that must outlive it goes in `GLOSSARY.md`, `docs/adr/`, tests, or the PR description.

## Steps

1. If you haven't already, read `AGENTS.md`, `ARCHITECTURE.md`, `GLOSSARY.md`, the relevant ADRs, and the source and tests in the area. Use the glossary's terms throughout.
2. Infer the highest useful existing public test seam. {{repo: name the usual highest seam, e.g. a scenario/fixture test, and its prior-art file}} Note any coverage gap. Ask separately only for material trade-offs or explicit approval requirements.
3. Keep standard specs to problem, solution, acceptance checks, relevant regressions and Log. Include decisions, seams, exclusions and risks as needed; use the full template for complex work. Map every behavior to a runnable proof; one command can cover several. Use independent expectations from {{repo: the repo's source of truth, e.g. production actuals, a spec doc}} or a worked example. {{repo: if the repo has recorded real data (e.g. a fixture of production actuals), add "If the change alters existing output, at least one Done-when proof must check against <that data>, not only literals."; otherwise delete this sentence}}
4. For new behavior prefer a fast failing assertion. Mark every browser-related or long-running test `(slow)` including regression suites containing them. Only the final auditor runs these after the entire spec is built. A deferred proof can stand alone; no early run or artificial fast test. Label behavior-preserving checks and optional evidence explicitly. All other checks are required.
5. Present the spec, proposed seams and any multi-session ticket split (titles, dependencies, outcomes) together for one approval. Respect prior approvals and explicit holds. Write `.scratch/<slug>/spec.md` with `Status: approved` after approval. Continue only as authorized; otherwise show the next command (`/to-tickets` for a split, `/implement` otherwise).

## Template

```md
# <title>
Status: draft | approved | building | reviewing | verifying | done | blocked

## Problem
<what the user sees today, in their words>

## Solution
<what they will see afterwards>

## Decisions
- <decision and why; link docs/adr/NNNN-*.md if one was written>

## Done when
- [ ] <observable behavior> — proof: `<command>` (fails today)
- [ ] <browser-only or long-running behavior> — proof: `<command>` (slow)

## Must not change
- [ ] Existing behavior stays the same — proof: `{{repo: regression suite command}}` (final gate)
- [ ] <other behavior to protect> — proof: `<command>`

## Testing seams
- <seam>: catches <x>, misses <y>. Prior art: <similar test>

## Out of scope
- <explicit non-goals>

## Risks & gates
- <AGENTS.md invariants touched, approvals needed, live checks that need credentials or network>

## Tickets (multi-session only)
- <title> — blocked by <IDs or none> — <outcome>

## Log
<written by /implement: reviewer and auditor verdicts with local and live results; if blocked: root cause, approach, tried / failed / untried>
```

Keep paths and code out of Decisions and Solution, because they go stale. Paths belong only in proof commands and seams. If the spec has no Done-when items, it is not a spec yet.
