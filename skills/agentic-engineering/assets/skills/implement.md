---
name: implement
description: Build a quick fix, approved spec or ticket with focused checks. Verify the integrated change at the end.
---

<!-- Adapted from mattpocock/skills (implement), MIT License, Copyright (c) 2026 Matt Pocock -->

# Implement

Read `AGENTS.md`, relevant architecture, ADRs, code and any spec or ticket. Respect approval gates and explicit holds. Choose the smallest applicable path:

- **Quick:** clear, reversible local change without a boundary or design decision. Use the request as acceptance criteria; no scratch files.
- **Standard:** use a short approved spec. If scope is unclear, clarify before building.
- **Complex:** use a full approved spec for risky or multi-session work. Before building on a migration, permissions change or shared contract, get a fresh reviewer checkpoint on that boundary and run focused fast checks. Split into tickets only when useful.

## Build

1. Set `Status: building` where applicable. Identify focused fast checks for touched behavior and relevant regressions. Run a focused baseline when useful. Stop on relevant or unexplained baseline failures; record demonstrated unrelated failures for comparison at handoff.
2. Use `/tdd` one behavior at a time. Confirm a fast test fails on the intended assertion, then make the smallest change and rerun it. If already green, check whether the behavior exists or improve the proof; ask only if intent changes. For behavior-preserving changes verify preservation instead. Never weaken existing tests or fixtures.
3. **Final only:** reserve every browser-related or long-running test for the final audit of the whole spec, even if unmarked, fast in a browser, or nested inside another command. Use a fast non-browser subset or defer the entire command. This applies to baseline, diagnosis, red/green, repairs and checkpoints. If only a deferred check can prove the change, prepare it now and record it as pending; do not invent a proxy. For quick work the final check is the end of the fix.
4. Run affected fast regressions. For a ticket, append evidence and pending parent checks to its `## Log`, mark it `done` for dependency purposes and return to the runner. No full gate, per-ticket audit or PR description. A standalone ticket also requires parent verification after the last slice.

## Final verification

Run once after the whole change is built. `/run-tickets` enters here directly with the parent spec and branch base. Use the checkout holding the changes; pass the same base and revision to both agents, or include staged, unstaged and untracked changes for local work.

1. Except for quick fixes, set `Status: reviewing` and ask a fresh `reviewer` to inspect the integrated diff. Resolve **Important** findings and recheck changed areas with that reviewer. Ask for decisions only on blocking trade-offs. Report nits together; never start a repair cycle for nits alone.
2. Set `Status: verifying` when tracked. Ask a fresh `auditor` to verify the reviewed change, including the full CI gate and all deferred checks. For quick fixes use just this agent, passing the request and asking for the reviewer checks too. Require independent evidence before marking done.
3. Repair Important failures within approved scope, using focused fast checks. Recheck changed code with the reviewer where applicable and repeat final verification on the revised result. Only retry deferred checks at this final stage. Stop after three failed repairs of the same issue or on a missing prerequisite. Never overwrite unrelated work to compare baselines.
4. Log verdicts, revision, Local and Live evidence and set `done` only on PASS; otherwise set `blocked` with cause, attempts and next action. For quick fixes give a short result in chat. For a spec summarize problem, change, evidence and any risks or open questions once. Record durable decisions per `/grill-with-docs`. Commit or publish only when authorized.
