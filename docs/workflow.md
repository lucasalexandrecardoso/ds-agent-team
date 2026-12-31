# Workflow

## Stages
1. The user describes the problem. The Coordinator proposes the question,
   hypotheses and metrics. **The user approves.**
2. The Data Engineer finds and treats the data, with the domain
   specialists. **The user approves the sources.**
3. The Data Scientist describes and assesses it. **The user decides**
   whether to continue.
4. The ML Engineer proposes the model. **The user approves** before it runs.
5. The Communicator writes the report.
6. Once the user closes the project, the Communicator drafts the posts.

## In every milestone
Applies to data, descriptive analysis, model and validation.

1. The Tech Lead creates the branch and checks the folders.
2. The Coordinator delegates with the
   [delegation](../agents/coordinator/skills/delegation/SKILL.md) skill.
3. The owner executes.
4. The Tech Lead organizes and tests the code.
5. The Reviewer audits. If blocked, go back to step 3.
6. The Tech Lead opens the PR with the verdict.
7. **The user reviews and merges** before the next milestone.

The Communicator writes the checkpoint before step 5, so it goes into the
same PR.

Rules: [governance](governance.md). Project folders:
[code organization](code-organization.md).
