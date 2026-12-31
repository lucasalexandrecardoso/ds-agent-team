---
name: checkpoint
description: Use at the end of each milestone, or when the user asks, to record in docs/checkpoints.md what was done, the difficulties and what to improve.
---

# Checkpoint

Used by the Communicator, in any project. The file goes to git; the Tech
Lead commits it, together with the PR.

## When
- In the last task of each milestone, before the Reviewer's verdict, so it
  goes into the same PR.
- When the user asks.

## Steps
1. Read only what changed since the last checkpoint: docs/handoffs,
   docs/decisions.md, docs/status.md, review verdicts and `git log`.
2. Ask teammates only if something important is missing.
3. Add the block below at the top of docs/checkpoints.md. Do not create
   another file and do not rewrite earlier entries.
4. Stay within 40 lines. Simple sentences, no jargon.

## Template

```text
## YYYY-MM-DD, milestone N: name

What was done:
Main numbers (and the script they come from):
Difficulties (what got stuck and how it was solved):
User decisions and what they changed:
How the team worked:
  - what ran on its own
  - what came back for rework, how many times and why
  - where the user had to step in
What could be improved:
  - in the project
  - in the agent team
Next step:
Material for a post (a story, a number, a chart and its path):
```

## Rules
- Report what went wrong as clearly as what went right.
- Count rework from PRs and review verdicts, never from memory. If there is
  no record, write "not measured".
- A number without a source script does not go in.
- Do not write the post here: it only comes after the project is closed.
