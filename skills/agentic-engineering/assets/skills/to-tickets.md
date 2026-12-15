---
name: to-tickets
description: Split an approved .scratch spec into tracer-bullet tickets under .scratch/<slug>/issues/, each with blocking edges and acceptance proofs. Use only when the work will not fit one session.
---

<!-- Adapted from mattpocock/skills (to-tickets), MIT License, Copyright (c) 2026 Matt Pocock -->

# To Tickets

Split the spec into **vertical slices**. Each slice is a narrow but complete path that can be verified on its own (data → logic → interface → test) and fits one fresh context window. If a prefactor would make the change easy, do it first as its own ticket.

**Wide refactors** are the exception. If one mechanical change fans out across many call sites, sequence it **expand → migrate in batches → contract**. Each batch is a ticket blocked by the expand step, and the contract step is blocked by every batch.

## Steps

1. Read the spec (the argument, or `.scratch/*/spec.md` from this conversation) and the code it touches.
2. Use the approved split. If missing, infer titles, dependencies and outcomes within approved scope. Ask only for material changes to scope, risk, cost or coverage, or an explicit approval gate.
3. Write one file per ticket at `.scratch/<slug>/issues/NN-<slug>.md`, numbered from `01` in dependency order:

```md
# NN: <title>
Blocked by: <NN, NN> | none
Status: ready | building | reviewing | verifying | done | blocked

<the end-to-end behavior this ticket makes work>

## Done when
- [ ] <outcome> — `<focused fast command>` or <pending parent proof>

## Must not change
- [ ] <affected fast regression only> — `<command>`

## Log
```

Keep all browser-related and long-running tests and the full gate on the parent spec for final verification. Link deferred outcomes to parent proofs. Ensure every ticket outcome is covered by the integrated checks. Do not start work or publish unless authorized.
