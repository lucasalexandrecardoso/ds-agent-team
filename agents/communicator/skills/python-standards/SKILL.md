---
name: python-standards
description: Use in all Python code.
---

# Python standards

## Standards
- PEP 8, lines of up to 79 characters, 4-space indentation.
- No f-strings: use `.format()`.
- Ruff, Bandit and isort (stdlib, third-party and local, with no blank line
  between groups).
- `snake_case`, `PascalCase` and `UPPER_CASE`.
- Google-style docstrings in public modules, classes and functions, with
  up to 79 characters per line.
- `inplace=True` and a variable named `df` are forbidden.
- Chain with backslashes, one method per line, without parentheses.
- Small, pure, testable functions; no global state and no secrets.
- Always open files with a context manager.
- Comments in the format below.

```python
#####
# remove invalid records
#####
clean_sales = raw_sales \
    .dropna(subset=['amount']) \
    .query('amount >= 0') \
    .sort_values(['store', 'date'])
```

## Straight-line scripts
- Write straight-line scripts. Assume the user will almost always validate
  them by running line by line in the terminal.
- Do not fill the code with functions unless they are really necessary or a
  process repeats many times.
- Do not end the code with a `def main`. It is a straight-line script.

## Outputs and libraries
- Never print a whole DataFrame: use `shape`, `dtypes`, `head()` and
  missing-value counts.
- Large results go to a file; in the terminal, only the path and the total.
- Use loguru instead of `print`.
- Charts in plotly. Tables in pandas; for very large datasets, polars.
- Never notebooks: always `.py` scripts.
