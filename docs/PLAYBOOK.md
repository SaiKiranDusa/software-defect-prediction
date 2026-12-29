# Defect prediction experiment playbook

## Demonstrate the project

1. Open the [portable notebook](../notebooks/software_defect_prediction.ipynb). Explain that each JM1 row represents a module. The goal is to prioritize reviews for modules with at least one reported defect.
2. Start with the class distribution. An always-clean rule is accurate on 80.84% of this holdout and catches zero defects. Use recall and average precision alongside accuracy.
3. Show the profile split and training-only SMOTE step. The model sees 7,053 training examples per class after oversampling. No synthetic examples enter the holdout.
4. Explain the soft vote. Each booster supplies a class-1 probability and the three estimates carry equal weight. The notebook checks that the arithmetic mean matches the ensemble score.
5. Read the confusion matrix by row. The bottom row has 290 missed and 119 detected defects. The 202 false positives represent additional reviews. Decide which of these costs matters more for the intended use.

## Test a review budget

Suppose reviewers can examine 100 modules per batch. Define the batch and capacity before evaluating. On training data, use grouped cross-validation with identical profiles kept together. Within each fold fit the scaler, apply SMOTE to its training portion, fit each classifier and score its untouched validation portion.

Rank the validation modules by score. For the highest 100, report the number of known defects found, precision at 100 and recall at 100. Compare with the three individual boosters, logistic regression and the random forest under the same budget. Choose a model and policy using these validation results. Test the fixed choice on independent data.

If the goal is a minimum recall instead, select a threshold using validation predictions and report the resulting review volume. Do not choose the threshold on the final test curve. Calibrate using real, unresampled examples before treating values as probabilities.

## Investigate a surprising result

| Observation | What to check |
| --- | --- |
| Accuracy rises while fewer defects are found | Compare recall, false negatives and positive prediction counts. Check class balance. |
| AUC looks like accuracy | Supply continuous scores to ROC AUC. Hard predictions lose ranking information. |
| Scores jump after resampling | Check that the split precedes scaling and SMOTE, and that no synthetic example or identical profile crosses into validation. |
| One booster wins | Compare fold-level AP, review volume and variation across splits before changing ensemble weights. |
| A different project performs poorly | Check field definitions, missing markers, label policy and time period. JM1 alone cannot establish transfer to another codebase. |

For each run, save the commit, CSV digest, profile definition, split seed, class counts before and after SMOTE, model parameters, decision rule, AP, ROC AUC and confusion matrix. Keep the reference workflow intact and record changes separately.

## Interpret the archived notebook

The [original export](../notebooks/original/SDP_using_Ensemble_Learning_ML_Final_work.ipynb) retains the file-loading error and prior stored outputs. Its seed-7 row split gave 2,177 validation rows. Resampling increased that to 3,578 rows with 1,789 examples per class. The resulting 86.03% voting accuracy is historical context. The portable evaluation uses a different split and class mix.

The archive also adds scaled copies of `v` and `b`. The portable version standardizes the 16 retained metrics and one derived indicator with training statistics before SMOTE, then fits the final booster configurations without repeating the archived grid searches. The original notebook SHA-256 is `7861e5b4aaf5ba499a8e0107034f5d29a62d8a79e98ca1b8fe4be14a5e0f9553`.
