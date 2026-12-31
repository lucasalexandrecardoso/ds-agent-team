---
name: data-quality
description: Use after each data treatment.
---

# Data quality

## Steps
1. Check types, units, time zone, duplicates and keys.
2. Count rows before and after each join and explain the difference.
3. Report the percentage of missing values by column and period.
4. Look for impossible values and gaps in time.
5. Compare totals with an official source, if there is one.

## Where to save
- Scripts in `descriptive/checks/`, never in `data/`.
- Outputs in `descriptive/results/`.

## Stop and report
- Duplicate key, unexplained row loss or a total that does not match: do
  not move on to the next stage.
