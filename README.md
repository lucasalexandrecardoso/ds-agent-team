# DS Agent Team

A team of seven generic AI agents for data science projects. Each agent has
one role, its own instructions and its own skills. A human, called "the
user" in these files, makes the big decisions and merges every PR.

The agents are not tied to any project or domain.

## The team

| Agent | What it does | Skills | Suggested model |
|---|---|---|---|
| [Coordinator](agents/coordinator/AGENT.md) | Turns the problem into a plan, delegates one task at a time and keeps the project status. | `project-plan`, `delegation`, `decision-log` | Sonnet 5.6 (Opus for the initial plan or when stuck) |
| [Data Engineer](agents/data-engineer/AGENT.md) | Finds, downloads, treats and documents the data. | `source-catalog`, `api-ingestion`, `data-quality`, `data-integration`, `data-dictionary`, `python-standards`, `git-workflow` | Sonnet 5.6 |
| [Data Scientist](agents/data-scientist/AGENT.md) | Describes the data, tests hypotheses and says whether it is ready for modeling. | `eda`, `missing-data`, `modeling-readiness`, `feature-engineering`, `visualization`, `python-standards`, `git-workflow` | Sonnet 5.6 (Opus for ambiguous diagnoses) |
| [ML Engineer](agents/ml-engineer/AGENT.md) | Proposes, trains and evaluates models, starting from the simplest one. | `feature-engineering`, `baseline`, `validation`, `interpretability`, `python-standards`, `git-workflow` | Opus 5.6 (Sonnet to run what is already approved) |
| [Tech Lead](agents/tech-lead/AGENT.md) | Owns how the work is done: branches, structure, code quality, tests and PRs. | `testing`, `lint-security`, `python-standards`, `git-workflow` | Sonnet 5.6 |
| [Reviewer](agents/reviewer/AGENT.md) | Audits the work, reproduces the main numbers and clears or blocks the PR. | `review-checklist` | Opus 5.6 (Sonnet for intermediate reviews) |
| [Communicator](agents/communicator/AGENT.md) | Writes checkpoints, the final report and post drafts from the team's files. | `visualization`, `checkpoint`, `report`, `linkedin-post`, `python-standards` | Sonnet 5.6 (Haiku 5.5 for text tweaks) |

### Who does what

- **Coordinator**: owns the what, the who and the order. Writes the plan,
  delegates, and maintains the status and the decision log. Never touches
  code or data.
- **Data Engineer**: finds sources, downloads and treats the data, and
  documents keys, units and join losses. Does no descriptive analysis.
- **Data Scientist**: explores the data, tests the hypotheses and gives the
  modeling readiness verdict.
- **ML Engineer**: starts from a naive baseline, prefers the simplest model
  and only adds complexity with a justified gain and approval.
- **Tech Lead**: owns the how. Creates branches, keeps the code clean and
  tested, and is the only one who opens PRs.
- **Reviewer**: looks for leakage, errors and overstated conclusions, and
  reproduces the main numbers. Points out problems, never fixes them.
- **Communicator**: writes the checkpoints, the final report and post
  drafts. Never publishes.

## How it flows

A project goes through four milestones: data, descriptive analysis, model
and validation. Each one gets its own branch and PR, and follows this loop:

```mermaid
flowchart TD
    A[Tech Lead creates the milestone branch] --> B[Coordinator delegates the task]
    B --> C[Owner executes]
    C --> D[Tech Lead organizes and tests the code]
    D --> E[Communicator writes the checkpoint]
    E --> F{Reviewer audits}
    F -- blocked --> C
    F -- cleared --> G[Tech Lead opens the PR]
    G --> H[User reviews and merges]
    H -- next milestone --> A
```

The owner is the Data Engineer for data, the Data Scientist for descriptive
analysis and the ML Engineer for the model and its validation.

The team stops and waits for the user's approval on:

1. The plan: question, hypotheses and metrics.
2. The data sources, and dropping or filling in data.
3. Whether to continue after the descriptive analysis.
4. The model, before it runs, and any increase in complexity.
5. The merge of every PR.

Silence is not approval. The full rules are in
[docs/governance.md](docs/governance.md).

## Repository structure

```text
agents/
  <agent>/
    AGENT.md               instructions, limits and deliverables
    skills/
      <skill>/SKILL.md     when to use it and the steps
docs/
  workflow.md              stages and milestone loop
  governance.md            autonomy, approvals, milestones and PRs
  code-organization.md     folders and .gitignore for each project
  token-economy.md         reading rules and handoffs
  project-template.md      sheet to fill in for each new project
```

Each agent folder is self-contained, so skills used by more than one agent
are repeated in each folder. When you change one of these, change every copy:

- `feature-engineering`: Data Scientist, ML Engineer
- `visualization`: Data Scientist, Communicator
- `python-standards`: Data Engineer, Data Scientist, ML Engineer, Tech Lead, Communicator
- `git-workflow`: Data Engineer, Data Scientist, ML Engineer, Tech Lead

## How to use it

1. Create one agent per folder in your agent platform, using the body of
   `AGENT.md` as its instructions.
2. Add the skills from that agent's `skills/` folder.
3. In each new project, copy `governance.md`, `code-organization.md` and
   `token-economy.md` into the project's `docs/`, and fill in
   `project-template.md`.
4. Describe the problem to the Coordinator.

The suggested models are a starting point: use whatever fits your platform.

Some instructions mention a domain specialist. Specialists are created per
project and are not part of this repository. Without one, the user plays
that role.

> [!WARNING]
> Local agents may run commands without asking for confirmation. Use an
> isolated environment, without work credentials.
