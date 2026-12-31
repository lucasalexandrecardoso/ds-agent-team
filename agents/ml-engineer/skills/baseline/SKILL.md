---
name: baseline
description: Use before any complex model.
---

# Baseline

## Steps
1. Use the historical mean or the last value per group.
2. Record the metric the model has to beat.
3. Train a simple model first: linear regression (continuous target) or
   logistic regression (classification).
4. Check the assumptions and the residuals.
5. Only move to a complex model if the validation gain justifies it, with
   approval.
