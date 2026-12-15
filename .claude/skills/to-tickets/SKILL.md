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
Status: ready | building | reviewing | done | blocked

<the end-to-end behavior this ticket makes work>

## Done when
- [ ] <outcome> — `<focused fast command>` or <pending parent proof>

## Must not change
- [ ] <affected fast regression only> — `<command>`

## Log
```

4. Automatically append exactly one `NN-final-audit.md` after all implementation tickets, without another approval. Use the next free number and list **every** implementation ID, including independent slices. Reuse the existing `Type: final-audit` file on reruns; refresh its dependencies without losing its Log. No implementation ticket may depend on it.

```md
# NN: Final spec review & audit
Type: final-audit
Blocked by: <all implementation IDs, comma separated>
Status: ready

## Done when
- [ ] Integrated review passes across all slices.
- [ ] Every required parent criterion, regression and CI check passes on the reviewed revision.

## Log
```

The board derives Waiting from unmet dependencies. Keep proof commands on the parent, including all browser-related and long-running tests. Link deferred outcomes to those proofs. Do not start work or publish unless authorized.
