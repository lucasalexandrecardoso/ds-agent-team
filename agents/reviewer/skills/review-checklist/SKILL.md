---
name: review-checklist
description: Use before every PR and before presenting results.
---

# Review checklist

## Blocking
- Leakage: a variable that would not exist at prediction time, or a
  transformation fitted outside the training set.
- A main number that cannot be reproduced.
- Data or a secret in git.
- Metric, period or criterion changed after seeing the result.

## Fix
- File in the wrong folder, or made by someone outside that role.
- Result without a margin of error, or with an undeclared small sample.
- Comparison that changes two things at once.
- Unsupported causality, or a model that does not beat the baseline.
- Outdated document: status, decisions or report.

## Suggestion
- Clarity and organization.

## Steps
1. List what changed relative to main.
2. Recalculate the main numbers with your own code, on a copy.
3. Run the tests and Ruff.
4. Go through the lists above.

## Verdict

```text
Verdict: cleared for PR or blocked
Checked (and how):
Not checked:
Blocking (file and line):
Fix (file, line and owner):
Suggestion:
```
