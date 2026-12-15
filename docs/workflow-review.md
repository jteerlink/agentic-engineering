# Where to shorten the development workflow

Review of the shipped templates under `skills/agentic-engineering/assets/`. These are recommendations, not active instructions. Counts describe the written process, not measured runtime.

## Change the unit of verification

For routine multi-session work, keep a focused test and a local commit per ticket. Review and audit the integrated change once. Keep a checkpoint before dependent work builds on a risky change, such as a migration, permission change, or shared API contract.

| Five routine tickets, no repairs | Current | Proposed |
|---|---:|---:|
| Fresh reviewer and auditor calls | 11 | 2 |
| Explicit full CI gate runs | 11 | 1 at final audit |
| Pushes | 5 | 1 at handoff |
| Draft PR creates or edits | 6 | 1 with final evidence |
| Local ticket commits | 5 | 5 |

`skills/run-tickets.md:21–35` invokes `/implement` for each ticket, publishes after each commit and audits the branch again. `skills/implement.md:12–15` and `agents/auditor.md:19` each require CI. The count excludes baseline and regression commands that may also invoke CI, remote checks and retries. Slow proofs are already deferred to the end; keep that rule.

Give the final reviewer the same base-to-HEAD diff as the auditor, including all ticket commits. `agents/reviewer.md:14` currently expects uncommitted changes, so moving that call alone would make it review an empty diff. Run the independent audit on the reviewed revision. Keep mandatory repository checks and invalidate results after changes. Publish earlier on a blocked handoff or when remote CI or collaboration requires it. Batching trades earlier remote backup for fewer round trips.

## Remove routine interruptions

| Priority | Current requirement | Proposed rule |
|---|---|---|
| 1 | A no-spec `/implement` runs CI before editing, after building and at audit, then drafts a full PR description (`skills/implement.md:10–17`, `agents/auditor.md:14`). | For clear, reversible, local changes, run the relevant check and use one fresh checker for the diff and required gate. Return a short result. Skip spec status, log and PR prose unless needed. Escalate on uncertainty, boundary changes or explicit gates. |
| 2 | Reviewer can pass with nits, but every suggested fix triggers edits, retesting and re-review (`agents/reviewer.md:27`, `skills/implement.md:14`). | Only Important findings block. Report nits together; no extra cycle solely for nits. |
| 3 | The user agrees on test seams, approves the spec, then approves the ticket split (`skills/to-spec.md:15–18`, `skills/tdd.md:15`, `skills/to-tickets.md:17`). | Use the existing public test interface by default. Present the seam and proposed split with the spec for one approval. Ask separately when coverage, cost or scope changes, or when requested. Keep explicit holds on implementation and publishing. |
| 4 | Even a conclusive repro calls for exhaustive minimization and 3–5 hypotheses (`skills/diagnosing-bugs.md:27–41`). | If the failing test isolates the cause, go straight to the fix and regression check. Expand the investigation only if evidence conflicts or the first prediction fails. |
| 5 | Every criterion needs a fast failure, even when only a browser can observe it (`skills/to-spec.md:16,36–37`). | Allow one meaningful test to cover several criteria. Attach end-to-end confirmation to the same behavior. When only a slow test can demonstrate the defect, allow it as the red/green check instead of inventing a proxy. |

## Keep completion honest

- `skills/run-tickets.md:35` leaves final failure in the log while `dashboard.html:395` considers all tickets done sufficient. Set the parent spec to verifying, blocked or done and require a successful parent check before folding it away. Distinguish required live checks that did not run from optional evidence.
- `skills/run-tickets.md:14,23` stops the entire run at one blocker. Continue independent tickets only after isolating unfinished changes and ruling out a shared failure. Never commit a blocked ticket's edits with another ticket.
- `skills/implement.md:10` stops on any red baseline. Stop for relevant or unexplained failures. For demonstrated unrelated failures, record the baseline and compare at handoff; never call a failing gate green.

## Try first

Start with advisory nits and a single owner for the final full gate. Then compare one small fix and one five-ticket feature against the existing process on the same starting revisions. Record elapsed time, user interruptions, full suite runs, review calls, and defects found only at integration. Seed a cross-ticket regression and verify it blocks completion. Use the shipped templates for this comparison: this repo's installed `.claude/skills/implement/SKILL.md` lacks the shipped slow-proof exclusion and reviewing transition.
