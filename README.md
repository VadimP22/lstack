# tstack

The agent skills I use every day, cleaned up so anyone can use them. They
target a feature-branch workflow: work happens on a feature branch and lands by
fast-forward merge into the repository's default branch. Skills never push to
`origin`; pushing is left to the user. `council` and `sol-loop` use T3 Code's
subagents on the current thread's model.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `align` | "align" | Aligns on the task before implementation: researches the codebase, clarifies in rounds with ready-made options, and shows a file-impact brief after each feedback round; never starts work without an explicit command. |
| `full-send` | "full send" | Takes a change to a fast-forward merge into the default branch with nobody watching: proves it, reviews it with `sol-loop`, commits it, checks it, merges it, and updates a linked issue. |
| `full-stop` | "full stop" | Same as `full-send`, but stops with the feature branch ready until you approve the merge. |
| `council` | "council" | Gets review from three delegates on the same model as the current T3 Code thread, and loops until they agree. |
| `sol-loop` | "sol loop" | Reviews a change in a loop with a second agent on the current T3 Code thread's model. |
| `file-commit` | "file a commit" | Creates a concise commit that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's feature branch and keeps their credit. |
| `babysit-fb` | "babysit" | Runs the repository's tests, linters, and checks on a feature branch, and fixes the real failures. |
| `modernize` | "modernize" | Rebases an old feature branch and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `leaving-issue-comments` | (automatic) | Formats comments that an agent posts on issues (GitHub, Linear, and other trackers). |

Some skills call others. Install the ones they need too:

- `full-send` uses `sol-loop`, `file-commit`, `babysit-fb`, and `leaving-issue-comments`.
- `full-stop` uses `full-send`.
- `takeover` uses `modernize`, `file-commit`, `babysit-fb`, and `leaving-issue-comments`.
- `file-commit`, `babysit-fb`, `modernize`, and `catch-up` use `leaving-issue-comments`.

## Install

```bash
git clone https://github.com/t3dotgg/tstack
cp -R tstack/skills/* ~/.claude/skills/   # Claude Code
cp -R tstack/skills/* ~/.codex/skills/    # Codex
```

## Requirements

- Git.
- Access to your issue tracker when using issue features (for example an
  authenticated [GitHub CLI](https://cli.github.com) for GitHub issues, or
  Linear/T3 Code issue integrations).
- `council` and `sol-loop` require T3 Code subagents (`delegate_task`) on the
  same model as the current thread.
- Merge lock polling uses T3 Code scheduled tasks (`schedule_task`).

## Make them yours

These are starting points. Edit them. Put personal settings, like repository
conventions or issue tracker details, in your `CLAUDE.md` or `AGENTS.md`, so
you can update the skills without losing them.

## License

[MIT](LICENSE)
