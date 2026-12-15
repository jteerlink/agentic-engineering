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
6. Resume from the Logs and branch history. Reconcile interrupted commits before picking; never duplicate a commit. If the parent already passed at the same revision with no changes, resume pending publication only. Otherwise reset stale completion before building.

## Build

1. Resume an interrupted ticket first. Otherwise pick the lowest-numbered ready ticket whose blockers are done. Set the parent to `building`. Run `/implement` with the absolute ticket path in the main checkout from inside the worktree. Run only focused fast non-browser checks, never the full gate or deferred tests.
2. For a done ticket, commit only its changes using its title and log the commit. Check that the worktree is clean before picking again. Before dependent work relies on a risky boundary, ensure its fast checks and reviewer checkpoint passed.
3. On a blocker, record the reason and next action in the ticket Log. Continue independent tickets only if the worktree is clean, no shared failure or approval gate applies, and their dependencies are satisfied. Otherwise stop; never mix unfinished changes into another commit.
4. If any tickets remain when no safe work is ready, mark the parent `blocked` and go to handoff without final tests. If all tickets are done, proceed to final verification.

## Final verification

Enter `/implement` **Final verification** once for the parent spec against `origin/{{repo: base branch, e.g. main}}...HEAD` in the worktree. Review all commits, then audit the full gate and all deferred checks, including every browser-related and long-running test. Commit authorized integrated repairs before rechecking the new revision. Record the final verdict and revision on the parent; failed or incomplete required checks leave it `blocked` even when all tickets are done. On resume retry only after the blocker clears.

## Handoff

1. Publish committed progress once at completion or a blocked handoff. Skip empty branches. Publish earlier only when required for collaboration or remote CI; never trigger deferred tests early. Avoid repeating a push if the remote already matches.
2. Push `git push -u origin tickets/<slug>` then look up `gh pr list --head tickets/<slug> --state open --json url,isDraft`. Create with `gh pr create --draft` only if absent; otherwise edit the existing draft. Include status, changes, ticket evidence, final Local and Live results or pending checks, and blockers. On uncertain PR writes, look up the draft before retrying. Stop on publication failure and log the pending step.
3. Add `PR: <url>` beneath each done ticket's status. Report the draft URL, ticket and parent status, and any next human action. Never imply a blocked handoff passed.
