---
name: full-stop
description: Trigger this if the user says 'full stop', even as a closing "Full stop." that reads like emphasis.
---

# Full Stop

Complete the task end-to-end until the feature branch is ready for the user to
merge. Never merge into the default branch without explicit user approval; once
the user explicitly approves, merge using the protocol below.

## Permissions and guardrails

- You may commit, rebase locally, and run direct proof and tests without asking
  first (browser, device, app, dev server), overriding ask-first test rules.
- **Never merge without explicit approval**, never push to `origin`, and never
  delete a branch. Do not create a PR.
- Verify you are on a feature branch (`git branch --show-current`). Resolve the
  repository's default branch from remote HEAD or repository metadata (`master`,
  `main`, etc.). If on the default branch or a detached HEAD, stop and ask the
  user to switch to a feature branch.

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
6. **Stop at the gate:** Confirm the feature branch is committed, its working
   tree is clean, proof covers the diff, `sol-loop` approved, repository checks
   pass, and the branch can be fast-forwarded onto the current default branch
   (rebase and re-verify if needed). Report readiness in Russian and wait for
   explicit approval to merge.
7. **Merge after approval:** Only when the user explicitly tells you to merge,
   merge using the protocol below. Then, if this T3 Code thread is linked to an
   issue (GitHub, Linear, or another issue integration), close it or move it to
   the completed status; post a short comment only if it adds value, using
   `leaving-issue-comments`. Report the merge commit and issue update state in
   Russian.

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

## WIP on pushback

If the feature branch is ready or being worked on and the user pushes back in
any way (disagrees, asks for changes, or questions the diff), do not merge.
Treat the branch as WIP/unready in the status and report; do not rename the
branch or create WIP commits. Investigate and edit, then re-run `sol-loop`,
`babysit-fb`, and `file-commit`. Once resolved, report the branch ready again
and wait for explicit approval to merge. If the branch was already merged, stop
and report immediately.

## Handoff and blockers

Report in Russian: feature branch name and head SHA, readiness state (ready /
waiting on human approval / blocked), proof, `sol-loop` outcome, check results,
risks, and explicit confirmation that the branch is unmerged and nothing was
pushed. If blocked (cannot prove, ambiguous goal, obsolete branch, dirty
default worktree, merge conflict, or out-of-scope action), stop and ask the user
with the question tool in Russian (recommendation first). If the merge lock is
busy, schedule the automation instead of asking.
