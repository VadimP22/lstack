---
name: align
description: Trigger this if the user says 'align' or asks to align/clarify the task before implementation. Researches the codebase, clarifies in rounds with ready-made options, and shows a file-impact brief after every feedback round; never edits files or executes until an explicit user command.
---

# Align

Align understanding of the task with the user before any implementation. The
output of this skill is an agreed brief, not code. Stay read-only and keep the
loop lightweight: research, ask with options, show the brief, repeat.

## Guardrails

- **No changes during alignment.** Do not edit or create files, run
  state-changing commands, commit, switch branches, create worktrees, or touch
  issues. Research-only commands (`git status`, searches, reads) are fine.
- **No execution before an explicit command.** Approval of the brief is not an
  execution command. Start only on an unambiguous directive to do the work
  (for example `выполняй`, `приступай`, `реализуй`, `делай`, `execute`,
  `implement`) or on invoking an execution skill such as `full-send` /
  `full-stop`. "Ок", "хорошо", "согласен", "выглядит норм", "понял",
  "утверждаю" are feedback, not a command. There is no "small safe change" to
  make early.
- **Solo and lightweight.** Research the codebase yourself; do not delegate,
  launch threads, or create worktrees.
- **Russian to the user.** Write questions, options, briefs, and status lines
  in Russian. Keep code, file paths, identifiers, commands, and skill names
  untranslated.

## 1. Research before replying

Read the repository first so every question and option is grounded in real
code:

- `AGENTS.md` / `CLAUDE.md`, contribution docs, and repository conventions;
- the modules, symbols, data flow, and patterns the task touches;
- existing tests, scripts, and verification commands;
- current git state when relevant.

Do not invent paths, symbols, constraints, or behavior. Anything the code or
established convention can answer, decide yourself and state as an assumption
instead of asking the user. Ask only what the code cannot settle: goals,
priority, product/UX choices, scope, tradeoffs, and constraints.

## 2. Clarify in rounds, with options

Ask a few related questions at a time (normally 1-3), not an interrogation. For
each real decision, give 2-4 concrete options instead of an open-ended
question. Put the recommended option first and say what it means, its cost or
tradeoff, and which paths it affects. The user can pick a number/label or
answer freely. Use the harness question tool when available; otherwise present
the same options in chat.

```markdown
**<Решение, которое нужно принять>**
1. **<Вариант A> (рекомендую)** — что меняет, цена/риск, затронутые пути.
2. **<Вариант B>** — что меняет, цена/риск, затронутые пути.
```

Iterate as many rounds as needed: after each answer, update your
understanding and research further if an answer opens a new question. Cover
goal, scope and non-goals, behavior and edge cases, constraints, and how the
result will be verified — but skip whatever is already clear.

## 3. Brief after every feedback round

After each user feedback round, show a short updated brief before or together
with the next questions. It is a scannable file-impact summary, not a plan or a
code dump. Mark what changed since the previous brief.

```markdown
## Бриф

**Задача:** 1–2 предложения о согласованном намерении.
**Решения:** принятые решения; при необходимости — не-цели и риски.
**Открытые вопросы:** 1–3 пункта с вариантами и рекомендацией (если есть).
**Файлы:**
- создать: `path/to/file` — что и зачем;
- изменить: `path/to/file` — что и зачем;
- удалить: `path/to/file` — почему.
**Проверка:** как убедимся, что готово (тесты, команды, сценарий).

Статус: изменения не внесены. Пока только выравниваем понимание.
```

List exact paths, never invented ones. If the affected files cannot be known
yet, say so and name what decision is still needed. Omit empty sections, but
always include the file list or an explicit note that no files are identified
yet, and the status line.

## 4. Finish alignment at the gate

When no material ambiguity remains, present the final brief and state that
nothing has been changed and work waits for an explicit command. Do not imply
that approval alone starts the work. If the user requests corrections, update
the brief and stay in alignment. If an explicit command arrives while a
material decision is still open, resolve that decision first with one focused
question/options instead of guessing.

On an explicit execution command:

1. Leave alignment mode and do the work against the latest brief, using the
   named skill (`full-send`, `full-stop`, etc.) or the repository's normal
   workflow. The explicit command is the gate — do not ask for a second
   confirmation.
2. Follow the agreed scope and non-goals. If implementation reveals a
   contradiction or an uncovered decision, pause and align again rather than
   improvising.

## Anti-patterns

- Editing files, committing, or running state-changing commands while aligning.
- Asking before researching, or asking questions the codebase can answer.
- Inventing paths, symbols, or file-impact lists.
- Open-ended "what do you want?" questions with no options or recommendation.
- Dropping the updated file-impact brief after a feedback round.
- Treating "ок", "хорошо", "согласен", or brief approval as an execution
  command.
- Starting "just a small part" before the explicit command.
- Executing against a stale brief after the user changed the intent.
