# Feature Workflow

Choose the lightest path that fits. Use `/grill-with-docs` only for unresolved decisions. Start bugs with `/diagnosing-bugs`; a conclusive repro needs no interview.

## Where things live

| What | Where | Lifetime |
|---|---|---|
| Domain terms | `GLOSSARY.md` (created on first term) | Durable |
| Hard-to-reverse decisions | `docs/adr/NNNN-slug.md` | Durable |
| Plan, proofs, progress | `.scratch/<slug>/spec.md` (+ `issues/NN-*.md`) | Ephemeral, gitignored; `/retro` deletes it after merge |
| Proof of done | Tests in the repo + PR description evidence | Durable via git |

## Loop

1. **Quick fix:** for clear, reversible local work, `/implement` directly with focused checks, one fresh auditor covering standards and verification, and a short result.
2. **Standard feature:** `/to-spec` proposes a short spec and existing test seams for one approval. `/implement` builds with fast non-browser checks, then a fresh reviewer checks the diff and a fresh auditor verifies it. Only Important findings block; nits are advisory.
3. **Complex work:** use a full spec and focused reviewer checkpoints before dependent work relies on risky boundaries. Include a multi-session split in the same approval when needed. `/to-tickets` writes it; `/run-tickets` commits each slice in one worktree, continuing independent work only when clean and safe. Review and audit the whole branch once, then publish one draft PR at handoff. Never merge.

**Final only:** all browser-related and long-running tests, including mixed suites, wait until final verification of the entire spec or standalone fix. The auditor owns the full gate. A deferred check may be the sole proof. Record Local and Live results separately; missing required evidence blocks the parent. Only a passing parent with all tickets done is finished.

Respect explicit holds and approval gates. Outside `/run-tickets`, commit or publish only on request. If installed, serve the dashboard from `.scratch/` on loopback only; see `/run-tickets` setup.

## Phase boundaries

At the end of a phase, take the first that applies:

1. **Continue** if the next phase needs this one as a primary source (grilling -> spec -> implement is always continue) or there is room left.
2. **`/clear`** if nothing in the session matters for what comes next.
3. **`/handoff`** only if the work is travelling: another harness, directory, or person.
4. **Subagent** if the task can run unattended (review, fact-finding).
5. **`/compact <what's next>`** otherwise.

Never compact mid-phase. A blocked spec's Log (root cause, approach, tried / failed / untried) is the resume point.

Adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).
