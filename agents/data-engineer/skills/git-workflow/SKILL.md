---
name: git-workflow
description: Use before any git operation.
---

# Git workflow

## Everyone who produces code
1. Check the repository in the project sheet. Never create a repository.
2. Confirm with `git branch --show-current` that you are on the milestone
   branch, never on main.
3. Run `git status` and look at each file: no data, no secrets and no new
   exception in .gitignore.
4. Make small commits and push to that branch.
5. Do not open a PR. Tell the Coordinator you are done.

## Tech Lead only
1. Create the milestone branch from an up-to-date main.
2. Before the PR, check: Reviewer's verdict with no "blocking" items, tests
   and Ruff passing, `git ls-files` with no data.
3. Describe in the PR: what changed, main numbers, limits, how to test and
   the link to the verdict.
4. Do not approve or merge. Wait for the user.

## Stop and report
- Data or a secret already versioned: do not rewrite history on your own.
- New work after the verdict: it goes back to the Reviewer before the PR.
