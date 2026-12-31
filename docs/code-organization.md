# Code organization

Applies to every project. For code style, see the
[python-standards](../agents/tech-lead/skills/python-standards/SKILL.md)
skill. For context usage, see [token economy](token-economy.md).

## Folders

```text
Repository/
  data/
    raw/                 .gitignore
    treated/             .gitignore
    01_script.py
    README.md
  descriptive/
    checks/              check_ scripts
    results/             .gitignore
    01_script.py
    README.md
  model/
    results/             .gitignore
    01_script.py
    README.md
  model_descriptive/
    results/             .gitignore
    01_script.py
    README.md
  docs/
    handoffs/
    knowledge/
    checkpoints.md
    decisions.md
    status.md
  tests/
  .gitignore             secrets, environment and cache
  README.md
```

If functions repeat across scripts, create `utils/`.

- `data/` only downloads and treats data.
- Descriptive work, exploration and checks live in `descriptive/`; every
  `check_` script goes to `descriptive/checks/`.
- Outputs of these analyses go to `descriptive/results/`.

## Before the first commit
- In `data/raw`, `data/treated` and every `results`, create a `.gitignore`
  with this content:

```gitignore
*
!.gitignore
```

- At the root, use the `.gitignore` below and check with `git status`.
- If the repository already exists, use `git ls-files` to check for
  versioned data or secrets, and tell the user.

```gitignore
# extra protection against misplaced data
*.csv
*.parquet
*.feather
*.xls
*.xlsx
*.jsonl
*.txt
!requirements*.txt
*.zip
*.db
# models and logs
*.pkl
*.joblib
*.log
# secrets
.env
.env.*
!.env.example
# environment and cache
.venv/
__pycache__/
.ruff_cache/
.pytest_cache/
.ipynb_checkpoints/
# reference material
docs/knowledge/*.pdf
```

## Code outputs
- Never print a whole DataFrame.
- To inspect: `shape`, `dtypes`, `head()` and missing-value counts.
- Wide table: select only the columns you need.
- Large results go to a file; in the terminal, only the path and the total.
- Use loguru instead of `print`, without dumping large objects.
