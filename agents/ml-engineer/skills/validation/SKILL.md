---
name: validation
description: Use when evaluating models.
---

# Validation

## Before training
1. Choose the metric by the cost of the error and fix the target.
2. Split into train, validation and test. With temporal data, respect
   time; with repeated entities, split by group.
3. Calculate whether the test set has enough cases to detect the target.
   If the margin is larger than the expected gain, warn before training.

## When evaluating
4. Regression: MAE, RMSE, relative error and bias of the total.
5. Classification: confusion matrix, precision, recall, F1, PR-AUC or
   ROC-AUC and calibration; watch out for class imbalance.
6. Fit transformations on the training set only.
7. Compare with the baseline, always with a margin of error.
8. Count how many options you tried on the same data: many attempts make
   the validation optimistic.

## Final test
9. Open it only once, with approval, with script and criteria already
   frozen.
10. Do not adjust anything afterwards. Report the result even if it is bad.
