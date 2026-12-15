---
name: run-tickets
description: Build approved tickets in one worktree, commit each slice, verify the integrated spec and publish one draft PR at handoff. Never merge.
---

# Run Tickets

Running this skill authorizes commits, push and one draft PR for this spec. Never merge, mark ready or deploy. Use only the spec and ticket statuses and Logs for progress.

## Setup

1. The main checkout is the first path in `git worktree list`. Tickets live there (`.scratch/<slug>/issues/*.md`), because `.scratch/` is gitignored and does not exist inside a worktree. Read the spec and the tickets.
2. **Board.** If `docs/harness/dashboard.html` exists, make sure the ticket board is up so the user can watch: if `curl -sf http://127.0.0.1:8765/ | grep -q '<slug>/'` fails, run `ln -sf ../docs/harness/dashboard.html .scratch/dashboard.html` in the main checkout, then start `python3 -m http.server 8765 --bind 127.0.0.1 -d .scratch` there in the background so it outlives the run (if port 8765 is taken by something else, use 8766). Leave it running, and open `http://127.0.0.1:<port>/dashboard.html` in the default browser (`open` on macOS, `xdg-open` on Linux, `start ""` on Windows). If the board was already up, just tell the user the URL.
3. Confirm the parent is approved or resuming. Respect holds. A blocked ticket stays blocked until its cause is resolved.
4. Worktree: reuse `.claude/worktrees/<slug>` if `git worktree list` shows it. Otherwise, from the main checkout, run `git fetch` and then `git worktree add --no-track .claude/worktrees/<slug> -b tickets/<slug> origin/{{repo: base branch, e.g. main}}`. If branch `tickets/<slug>` already exists, run `git worktree add .claude/worktrees/<slug> tickets/<slug>` instead. Never put it under `.scratch/`, because the dashboard serves that folder.
5. If the worktree is dirty, resume only when the active ticket or parent Log establishes ownership of every change. Otherwise stop and report the leftovers. Resolve ignored harness files from the main checkout; run checks and inspect diffs in the worktree.
6. Reconcile interrupted commits from Logs and branch history. Ensure exactly one `Type: final-audit` using `/to-tickets` step 4, adding it to older runs if missing. Stop on duplicates. If the parent and audit passed for this unchanged scope and revision, resume pending publication only. For older completed runs, backfill the audit verdict only from matching integrated evidence. If implementation reopens, scope changes or the reviewed revision changes, reset the audit to `ready` and parent to `building`, retaining prior evidence.

## Build

1. Consider **implementation tickets only**. Resume interrupted work first. Otherwise pick the lowest-numbered ready slice whose blockers are done. Set the parent to `building`. Record starting HEAD in the ticket Log before editing; pass it and the absolute ticket path to `/implement` inside the worktree. Run only focused fast non-browser checks.
2. Commit only the slice's changes after its scoped reviewer passes and it is `done`. Use its title and log the commit. Check that the worktree is clean before picking again.
3. On a blocker, record the reason and next action in the ticket Log. Continue independent tickets only if the worktree is clean, no shared failure or approval gate applies, and their dependencies are satisfied. Otherwise stop; never mix unfinished changes into another commit.
4. If implementation remains but no safe work is ready, mark the parent `blocked` and go to handoff without final tests. Once every implementation ticket is done and committed, select the final audit directly, never through Build.

## Final verification

1. Require all implementation dependencies done and committed. Enter `/implement` **Final verification** once with the parent spec against `origin/{{repo: base branch, e.g. main}}...HEAD`. Mirror each phase on both audit ticket and parent: `reviewing` for integrated review across slices, then `verifying` for the independent auditor. Run the full gate, all acceptance and regression checks, including browser-related and long-running tests, only here.
2. On resume continue the interrupted phase using evidence for the same revision. Commit only actual authorized repairs before renewed review; never create a placeholder audit commit. Record revision, verdicts, Local and Live results and unresolved findings in the parent Log and summarize them in the audit Log.
3. Mark both `done` only after integrated PASS. On unresolved failure or missing required evidence set both `blocked`, record next action and hand off. Resume only after the blocker clears.

## Handoff

1. Publish committed progress once at completion or a blocked handoff. Skip empty branches. Publish earlier only when required for collaboration or remote CI; never trigger deferred tests early. Avoid repeating a push if the remote already matches.
2. Push `git push -u origin tickets/<slug>` then look up `gh pr list --head tickets/<slug> --state open --json url,isDraft`. Create with `gh pr create --draft` only if absent; otherwise edit the existing draft. Include status, changes, ticket evidence, final Local and Live results or pending checks, and blockers. On uncertain PR writes, look up the draft before retrying. Stop on publication failure and log the pending step.
3. Add `PR: <url>` beneath each done ticket's status. Report the draft URL, ticket and parent status, and any next human action. Never imply a blocked handoff passed.
