---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

Complete the task end-to-end unattended, from current state to a fast-forward
merge of the feature branch into the repository's default branch.
Only assume this autonomy when the user explicitly says "full send".

## Permissions granted

- Merge the feature branch into the default branch once the merge gate passes.
- Run whatever direct proof or tests the change needs without asking first
  (including browser, simulator/device, app, or dev-server checks). This
  overrides ask-first test rules, not repo rules on *how* to test or what
  permanent CI tests to keep.
- Use T3 Code automation to retry a busy merge lock.

Never push to `origin` and never delete any branch; pushing and branch cleanup
are the user's job. Do not create a PR.

## Before starting

Verify you are on a feature branch (`git branch --show-current`). Resolve the
repository's default branch from remote HEAD or repository metadata (`master`,
`main`, etc.). If you are on the default branch or a detached HEAD, stop and ask
the user to switch to a feature branch. If the working tree has user changes
that are unrelated to the task, leave them alone and stop if they overlap.

## Steps

1. **Finish the change:** Make the smallest change that solves the goal.
2. **Prove it:** Verify every change directly (repro before/after, repo checks,
   or running the app for UI/runtime work). Delete temporary repro tests unless
   they clear the repo's testing bar.
3. **Review with `sol-loop`:** Run the `sol-loop` skill until the reviewer
   approves. Fix real findings; push back on nits and scope creep.
4. **Check the branch:** Run the `babysit-fb` skill against repository
   conventions and fix real failures. If those fixes change behavior after
   `sol-loop`, re-run `sol-loop` on the final diff.
5. **Commit:** Use `file-commit` to create a concise commit on the feature
   branch. Do not push.
6. **Merge:** When the merge gate passes, merge into the default branch using
   the protocol below.
7. **Update the linked issue:** If this T3 Code thread is linked to an issue
   (GitHub, Linear, or another issue integration), after the merge succeeds
   close it or move it to the completed status. Post a short comment only if it
   adds value, using `leaving-issue-comments`. Report if the tracker cannot be
   updated.
8. **Report:** In Russian, share the feature branch, merge commit, proof,
   `sol-loop` outcome, check results, decisions made, and issue update state.

## Merge gate

All true on the latest feature-branch commit:

- Proof covers every change in the diff.
- `sol-loop` approved, with no open blockers or `should` findings.
- Repository checks from `babysit-fb` pass.
- The feature branch can be fast-forwarded onto the current default branch. If
  the default branch moved, rebase and re-verify first.
- The change is committed and the feature branch working tree is clean.

## Merge protocol

1. **Lock:** Atomically acquire `<git-common-dir>/tstack-merge.lock` (for
   example, create the directory with `mkdir`). If the lock is held, do not
   sleep or poll manually: schedule a T3 Code automation with `schedule_task`
   (`schedule: { type: "interval", everyMs: 120000 }`,
   `bindToCurrentThread: true`). Give the prompt all context (repo path,
   feature branch, default branch, lock path, and these instructions) and tell
   the run to check the lock and resume this protocol. End the turn. Stop the
   automation with `delete_scheduled_task` once the lock is acquired or the
   merge is abandoned. If T3 Code scheduling is unavailable, stop and report
   the busy lock to the user.
2. **Lock check:** With the lock held, find the worktree that has the default
   branch checked out (`git worktree list --porcelain`). If it is dirty or
   unavailable, release the lock and ask the user. Read the current default
   branch tip. If the feature branch does not contain it
   (`git merge-base --is-ancestor <default> <feature>`), release the lock,
   rebase the feature branch onto the default branch, resolve conflicts, re-run
   `babysit-fb` and `sol-loop` when the diff changed, commit any fixes with
   `file-commit`, and retry. Limit retries (three is reasonable); on conflict,
   failed checks, or exhausted retries, release the lock and ask the user.
3. **Fast-forward:** In the default-branch worktree run
   `git merge --ff-only <feature>`. Never force and never create a merge
   commit. Release the lock on every path. Never push.

## Asking the user

If blocked (cannot prove the change, merge gate cannot pass, ambiguous goal,
obsolete branch, dirty default worktree, merge conflict, or out-of-scope action
like prod/data deletion), stop and use the harness question tool in Russian
with the branch, blocker, and options (recommendation first). If the merge lock
is busy, schedule the automation instead of asking. Decide everything else
yourself and list those calls in the final report.
