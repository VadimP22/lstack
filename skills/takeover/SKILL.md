---
name: takeover
description: Take over existing work. Use when the user asks to take over a feature branch, PR, or agent thread, or requests a takeover.
---

# Takeover

Take responsibility for finishing someone else's feature branch and the
original goal while preserving the original contributors' credit. Do not
defend an implementation just because another agent already built it.

Read the source feature branch, plus any PR, issue, or thread context,
including review findings and the user's later corrections. Resolve the handoff
to the actual code and current head, and account for uncommitted work. Treat the
handoff as context, not proof.

For a replacement branch, import the original commits onto a new feature branch
and add your fixes separately. Honor an explicitly requested in-place or stacked
continuation instead. Do not overwrite unrelated work or change the original
branch or PR without authorization.

Preserve Git authorship and existing co-author trailers. Credit the original
contributors in the commit message and link the original PR when there is one.
If the work will be squashed, preserve human author/co-author credit in the
merge commit too, using verified identities rather than guessed emails. Model
attribution is not a substitute for contributor credit.

Use `modernize` to update the continuation against its intended base and
current architecture. Rework what is necessary to finish the same goal, not
unrelated features. Simplify the implementation without dropping intended
behavior or surfaces. Recheck the source branch too: it may have improved while
you were working.

Independently verify the original failure and realistic workflows, following
repository guidance and permissions. Green mocked tests do not prove the user
experience works. State what remains unverified.

Use `babysit-fb` to verify the branch and `file-commit` to commit the finished
work rather than stopping at creation. Use `leaving-issue-comments` for any
issue comments. Never push to `origin`; pushing is the user's job. Merge the
feature branch only when explicitly authorized, following the merge protocol
from `full-send`. Do not delete or close the original branch/PR without
authorization.

Report in Russian what you inherited, what you changed, how you verified it, how
credit was preserved, and any remaining decision.
