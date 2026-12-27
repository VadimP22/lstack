---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding issue comments or review findings, fix
known issues, and run repository checks (skip fixes to code being replaced).

Run three read-only delegates in parallel using T3 Code's subagent mechanism:
call `delegate_task` with `role: "review"` once per delegate. Omit model,
provider, and option overrides (or pass the current thread's provider and
model) so every delegate runs on the same model and settings as the current T3
Code thread. Do not use native subagents, other models, or other providers.
Instruct each delegate to review only: no edits, commits, pushes, issue
comments, or subagents.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value or redundant tests and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Running rounds

- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Fix real bugs and run fresh rounds until every delegate hits `N/10` (or is
  satisfied).
- Fight scope creep: never add tests or helpers just to chase nits or higher
  scores. If the branch diff starts to grow meaningfully from review changes,
  stop immediately and check with the user.

## Reporting

Report all results in the thread in Russian. Do not post issue comments or edit
issue descriptions. Use this format:

```markdown
## Ревью council

Раундов: 2

| Делегат | Раунд 1 | Раунд 2 |
| --- | --- | --- |
| Делегат 1 (<model>) | 7/10 | 9/10 |
| Делегат 2 (<model>) | 8/10 | 10/10 |
| Делегат 3 (<model>) | 7/10 | 9/10 |
```

Write `нет оценки` if a delegate omits one; never invent a score.
