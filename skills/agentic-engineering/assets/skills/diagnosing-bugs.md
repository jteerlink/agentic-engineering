---
name: diagnosing-bugs
description: Diagnosis loop for wrong results, crashes, flaky behavior, or slow runs — build a tight red-capable loop before forming any hypothesis. Use when the user says "diagnose"/"debug this" or reports something broken, wrong, or slow.
---

<!-- Adapted from mattpocock/skills (diagnosing-bugs), MIT License, Copyright (c) 2026 Matt Pocock -->

# Diagnosing Bugs

Reproduce the reported symptom with the cheapest deterministic fast check available:

1. An existing public test or new regression fixture.
2. Offline replay of captured inputs. {{repo: prior-art replay test, or delete}}
3. A focused comparison between revisions or configurations.

Reserve all browser-related and long-running tests for final verification of the whole spec or fix, including live reproduction ({{repo: live run command}}). When only those can demonstrate the symptom, use existing evidence and code inspection, record the deferred check, and ask for missing evidence if the cause cannot be established.

If the repro isolates the cause, proceed directly. Otherwise narrow the inputs and test the most likely explanation one variable at a time. Rank alternatives only if evidence conflicts or the prediction fails. Check whether the behavior is intentional before changing it.

Carry the repro into `/implement` as the regression check; reuse an observed fast failure. For broader or risky changes, get an approved `/to-spec` first. Remove temporary diagnostics before verification. Report the confirmed cause and evidence.
