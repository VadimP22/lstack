---
name: babysit-fb
description: Run repository checks on a feature branch and fix real failures. Use when the user asks to monitor, watch, check, or babysit a feature branch.
---

# Babysit Feature Branch

Run the repository's own checks on the current feature branch and fix real
failures. There is no CI or review bot to wait for; do not poll, sleep, or use
`watch_pull_request`. Never push to `origin`; pushing is the user's job.

## Repository conventions

Read repository guidance first: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`,
README, package/build config, and task scripts. Run every test, lint, type
check, build, formatting, and other check the repository requires. Use the
repository's own commands. If it defines no checks, run relevant existing checks
and state clearly what remains unverified.

## Checks and fixes

- Act only on failures from the current working tree. Verify every finding
  against the code before changing anything, and separate real breaks from
  flakes.
- Prove each fix and re-run the affected checks. Repeat until all required
  checks pass or you are blocked.
- Keep the branch small: keep a permanent test only if it clears the repo's
  testing bar, and prefer deleting or narrowing code. If fixes start growing the
  branch meaningfully, stop immediately and check with the user.
- Report results in Russian. When an issue comment is needed, use
  `leaving-issue-comments`.

## Base branch

- Resolve the repository's default branch (`master`, `main`, etc.). Check
  whether it moved ahead and whether new default-branch commits touch the files
  this branch changes. If the working tree is clean, rebase onto the default
  branch when needed and re-run checks. If there are uncommitted changes, do not
  rebase; report the drift for the caller to handle after committing.
- If another change or branch makes this work obsolete, report it and ask
  before closing or deleting anything.
- Merge only if explicitly requested; otherwise report that the feature branch
  is ready. When merging, follow the merge protocol from `full-send`. Never
  push and never delete the branch.
