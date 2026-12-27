---
name: modernize
description: >-
  For getting old feature branches up to date. Use when asked to rebase a
  feature branch or "modernize".
---

# Modernize

Modernize the idea, not just the branch. A clean rebase does not prove the
feature branch still belongs.

## Guardrails

- Use a disposable worktree if the active checkout is dirty or in use.
- Modernizing authorizes rebasing the feature branch locally only. Never push
  to `origin`, merge into the default branch, delete the branch, or post
  unasked issue comments (`leaving-issue-comments` if asked). Never force-push.

## Check intent and drift

Fetch remote refs if a remote exists, resolve the repository's local default
branch, and record the feature branch's pre-rebase head SHA. Read the feature
branch's goal, any linked issue/PR and reviews, and its full diff. Inspect
commits and merged/open work on the default branch since divergence for
conceptual conflicts:

- Was the problem already solved or replaced?
- Did APIs, types, schemas, or ownership boundaries change?
- Was the touched code deleted, moved, or intentionally simplified?
- Would landing this restore old behavior or create two ways to do the same
  thing?

## Choose a disposition before rewriting

- **MODERNIZE:** Goal and shape still fit. Rebase onto the current local default
  branch, resolve conflicts to preserve intent and newer invariants (reassess
  if a conflict reveals an architecture clash), inspect `git range-diff` and
  final diff, run focused checks, and leave the rebased branch local with its
  new head SHA. Do not push.
- **REWORK:** Goal still holds, but a mechanical rebase keeps the wrong design.
  Explain the smallest rewrite and stop before rewriting unless rework was
  asked.
- **CLOSE:** Superseded, obsolete, or not worth the cost. Cite concrete
  evidence and stop. Do not rebase, delete the branch, or close issues without
  permission.

## Report

In Russian, lead with `MODERNIZE`, `REWORK`, or `CLOSE` and the reason. Include
the feature branch name and head SHA, meaningful base-branch changes or
conceptual conflicts, rebase/check results, and the remaining decision or
unverified gaps.
