---
name: catch-up
description: Trigger this if the user says 'catch up' or 'catch me up'.
---

# Catch Up

Get the user back into flow on an old thread with minimal cognitive load, or
clear it out if the work is no longer needed.

A "catch up" request authorizes closing this thread's own issues and changing
their status, posting the teammate handoff comment, rebasing locally, cleaning
up task-started resources, and settling on Drop. Never merge into the default
branch, never push, never delete a feature branch unless the user explicitly
asks, and never act on a teammate's branch or issues. Use
`leaving-issue-comments` for every issue comment.

## 1. Check if the work is still needed

Fetch latest `origin` (if present) and verify against the live issue tracker and
the current default branch:

- Was our feature branch already merged into the default branch, abandoned, or
  deleted?
- Does the problem still exist on the default branch (not fixed, removed, or
  obsoleted by newer architecture)?
- Is a core teammate already further along (merged fix, further-along open
  feature branch, or issue/PR)?
- Is it still significant enough to deserve the user's attention?

Choose **DROP** only when the evidence is clear. Choose **CONTINUE** when the
work is still needed or when dropping is a borderline call.

## 2A. DROP — close, notify, clean up, settle

1. **Close and update:** Close this thread's issues and obsolete issues we
   opened, or move them to the appropriate status, with a one-line reason. If
   closing in favor of a teammate's open work, leave the shared bug/feature
   issue open for them. Do not delete the feature branch unless the user
   explicitly asked.
2. **Notify:** If closed in favor of a teammate's open work, post a comment in
   the shared issue via `leaving-issue-comments` saying ours (link the branch or
   original PR if one exists) was closed in favor of theirs and asking them to
   let the user know directly if theirs won't land. If there is no shared issue,
   report it in the thread instead.
3. **Clean up:** Stop task-started processes and resources (dev servers,
   watchers, tunnels, preview processes, temp databases/branches) strictly by
   recorded handle (task ID, PID after checking its command line, DB/branch
   name) — never by port, process name, or pattern. Leave shared data,
   unhandled items, and user-owned dirty worktree files untouched and note them.
4. **Settle:** If every close and comment succeeded, call `t3_thread_organize`
   with `settle` as your last tool call when in T3 Code, then post a brief
   receipt in Russian. On any failure, report the blocker and leave the thread
   unsettled.

## 2B. CONTINUE — modernize and ELI5

1. **Modernize:**
   - Check base-branch changes since divergence for conceptual conflicts
     (changed APIs, invariants, or deleted/moved paths) — a clean rebase does
     not prove the implementation still fits.
   - If the goal still holds but the implementation no longer fits, stop before
     rewriting and note the smallest credible rewrite in the ELI5.
   - Otherwise rebase onto the current local default branch (use a disposable
     worktree if the active one has uncommitted user edits), verify intent with
     `git range-diff`, and run focused checks for the touched area. Keep
     everything local: never push or delete the branch, and leave dirty user
     edits untouched.
2. **ELI5:** Leave the thread unsettled and summarize in plain Russian so the
   user can scan it in 15 seconds (no commit logs or diff play-by-play):
   - **Что это:** одно предложение о проблеме и почему это всё ещё важно.
   - **Где сейчас:** feature-ветка и коммит, связанные issues, что сделано,
     статус ребейза/переработки, локальные проверки и ревью.
   - **Что осталось:** 1–3 пункта о реальных блокерах или оставшейся работе.
   - **Следующий шаг:** одно конкретное действие или одно решение,
     рекомендация первой.
