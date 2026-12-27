---
name: file-commit
description: Create a concise commit. Use when the user asks to file, make, or create a commit.
---

# File Commit

Before committing, review the diff against the repository's default branch
(usually `master` or `main`) to make sure its contents match the goal. Stage
only the changes that belong to the task; leave unrelated user edits alone.

Follow the repository's commit conventions (check `AGENTS.md`, `CLAUDE.md`,
contributing docs, and recent git history). When the repository has no
conventions, use Conventional Commits. Prefer a concise, human-readable subject
that explains why the change matters. Write the commit message in Russian unless
repository conventions explicitly require another language:

BAD

> ❌ perf(server): согласовать permessage-deflate на websocket

GOOD

> ✅ perf(server): уменьшить размер websocket-фрейма на 70%+ сжатием

Open the commit body with a simple explanation of the problem based on the
user's original prompt, then briefly explain the solution. Do not lead with an
implementation inventory:

BAD

> ❌ Убрал неявный перенос workspace из всех точек входа "нового треда" (cmd+n / cmd+shift+o, боковые панели v1/v2, командная палитра). Новые треды наследуют только проект из контекста; ветка, worktree и режим окружения всегда берутся из настроенных дефолтов. Удалил buildContextualThreadOptions, startNewThreadInProjectFromContext и механизм seed-context боковой панели v1.

GOOD

> ✅ Мой дефолт "новая worktree" игнорировался при создании новых тредов в существующих worktree. Неочевидно. Теперь настройки всегда применяются.

Include a brief `Проверка` section stating how you proved the change (repro
command output, temporary test run before cleanup, scenario run, or
before/after captures). When no permanent test cleared the repo's bar, write
`Тесты: нет` and show the proof instead.

End the commit message with the model name and harness that made the changes,
for example `Создано с <model> в <harness>.` Include subagent models that wrote
part of the change. Use the human-readable model name reported by the harness,
runtime info, or model catalog rather than a raw slug. Treat models reported by
the harness as public by default; do not omit or replace a known model name
because it is newer than your training cutoff or unfamiliar. Use the harness
name alone only when the harness does not expose a model identity, and never
substitute another model's name.

Before committing, check the message, quotes, and attachments for secrets and
private details.

Create exactly one commit with `git commit`. Do not push; pushing is the user's
job. If the user also asked to babysit the branch, continue with `babysit-fb`.
Do not post issue comments unless it serves the user's request. When a comment
is needed, use `leaving-issue-comments`.
