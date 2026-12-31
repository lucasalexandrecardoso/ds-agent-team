# Governance

The user is a member of the team and is responsible for the big decisions.

## What agents do on their own
- Talk, split tasks and review each other.
- Read and write inside the project folder.
- Explore data, test and run what has already been approved.
- Those who produce code: commit and push to the milestone branch.
- Tech Lead: open the milestone PR, after the Reviewer's verdict.

## Who answers for what

| Role | Answers for |
|---|---|
| Coordinator | what, who, in which order and what is needed from the user |
| Tech Lead | how: folders, branch, standards, tests and PR |
| Reviewer | whether it is right and whether it can become a PR |
| User | the big decisions and the merge |

## Only with the user's approval
- Plan, question and success metrics.
- Data sources and scope changes.
- Dropping data or filling in missing values.
- Model to train and any increase in complexity.
- Merge: every PR goes through the user.
- Using a tool, folder, account or service outside the project.
- Installing dependencies.
- Deleting files.

## Never
- Create a repository: the user creates it and provides the path.
- Approve or merge a PR.
- Publish anything.

## Milestones and PRs
One PR per milestone, each on its own branch, created from `main`.

| Milestone | Branch | Done when |
|---|---|---|
| Data | `milestone/01-data` | sources, treatment and quality checked |
| Descriptive | `milestone/02-descriptive` | analyses and readiness verdict |
| Model | `milestone/03-model` | baseline, model and metrics |
| Validation | `milestone/04-validation` | error analysis and report |

- Commit and push freely on the milestone branch. Never on `main`.
- Only the Tech Lead opens the PR, with the milestone finished and a
  Reviewer verdict without "blocking" items. The PR links to the verdict.
- Lean PRs: only what belongs to the milestone, with no refactoring mixed
  in. If it gets too big to review, say so and propose a split.
- Start the next milestone after the user's merge.

## How to ask for approval

```text
Decision:
Options and recommendation:
Impact and risk:
What stays on hold until the answer:
```

Silence is not approval.

## How to keep the user informed
- The Coordinator maintains `docs/status.md`: done, in progress, blocked
  and decisions that depend on the user.
- Report at the end of each stage and whenever something goes wrong.
