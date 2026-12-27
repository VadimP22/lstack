---
name: leaving-issue-comments
description: Use whenever leaving comments on issues (GitHub, Linear, T3 Code issue integrations, or other trackers).
---

# Leaving Issue Comments

Apply this to every agent-authored comment you post on the user's behalf on an
issue, whether through T3 Code's issue integrations (GitHub, Linear, etc.), a
CLI, an API, or another tracker.

Prefix every such comment with this attribution note. On GitHub (and other
trackers that support Markdown alerts), use the callout form:

```md
> [!NOTE]
> 🤖 **<model> отвечает от имени <user>**

Текст комментария начинается здесь.
```

On Linear or trackers that do not render `[!NOTE]` alerts, use the same text as
a regular blockquote (or a bold line if blockquotes are unsupported), then the
comment below it:

```md
> 🤖 **<model> отвечает от имени <user>**

Текст комментария начинается здесь.
```

Use the human-readable name of the model that wrote the comment, as reported by
the harness, runtime info, or model catalog, and the user's name or account
name. Treat models reported by the harness as public by default; do not omit or
replace a known model name because it is newer than your training cutoff or
unfamiliar.

Use the harness name alone only when the harness does not expose a model name.
Do not guess or substitute another model's name.

Before posting, check the entire comment, including quoted text and
attachments, for secrets and private details.

Keep the attribution inside the note and the actual reply outside it. The
context line must start with the robot emoji. Do not add a horizontal rule,
Setext underline, heading, signature footer, or a second attribution.

Apply this format to top-level issue comments, replies, status comments, and
written explanations used before closing, reopening, or changing the status of
an issue. Do not add it to issue titles or descriptions, commit messages, or
text the user explicitly asked to post verbatim without attribution.

Write the comment itself in Russian in a direct style:

- Lead with the conclusion.
- Cite the relevant code, behavior, check, or reproduction.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.

Preview the final Markdown before posting so quoting and blank lines render as
shown in the target tracker. After posting, verify that the tracker returned the
comment or its URL. Close or change an issue's status only after its response
was posted successfully.
