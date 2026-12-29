# Software defect prediction using ensemble learning

**MCA major capstone** · Binary classification on JM1

Can module-level code metrics help prioritize software reviews? This project combines **LightGBM, XGBoost and CatBoost** by averaging their estimated defect probabilities. It compares the result with the three individual boosters and four conventional classifiers.

[Run the notebook](notebooks/software_defect_prediction.ipynb) · [Original Colab archive](notebooks/original/SDP_using_Ensemble_Learning_ML_Final_work.ipynb) · [Runbook](docs/RUNBOOK.md) · [Experiment playbook](docs/PLAYBOOK.md) · [JM1 data guide](data/README.md)

## What the holdout shows

The ensemble flagged **321 of 2,135 modules**. Reviewers would find **119 of the 409 known defective modules**, review 202 clean modules and miss 290 defects. A review policy based on this threshold alone would leave most defects undetected.

| Model | Accuracy | Precision | Recall | Average precision | ROC AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Always clean | 80.84% | — | 0.00% | 0.1916 | 0.5000 |
| LightGBM | 76.35% | 35.37% | 28.36% | 0.3510 | 0.6802 |
| XGBoost | 78.50% | 41.94% | 31.78% | 0.3730 | 0.6851 |
| CatBoost | 80.19% | 47.20% | 28.85% | 0.3788 | 0.6846 |
| **Soft vote** | **76.96%** | **37.07%** | **29.10%** | **0.3747** | **0.6894** |
| Logistic regression | 71.99% | 35.16% | 54.77% | 0.3761 | 0.7116 |
| Random forest | 75.36% | 35.77% | 35.94% | 0.3504 | 0.7128 |
| RBF SVM | 72.41% | 35.39% | 53.30% | 0.3572 | 0.7074 |
| Gaussian naive Bayes | 80.52% | 48.28% | 23.96% | 0.3425 | 0.6804 |

![Confusion matrix showing 119 detected defects and 290 misses, alongside the precision–recall curve](docs/evaluation.png)

Predicting every module as clean achieves 80.84% accuracy while finding zero defects. Precision is undefined for that baseline because it flags nothing. CatBoost has the highest average precision in this run, while logistic regression finds the largest share of defects at its default threshold.

## Run locally

The private checkout includes [`data/jm1.csv`](data/jm1.csv). Use Python 3.11. From the repository root with [uv](https://docs.astral.sh/uv/) installed, run the following in PowerShell.

```powershell
uv venv --python 3.11 .venv
uv pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab notebooks/software_defect_prediction.ipynb
```

The [runbook](docs/RUNBOOK.md) covers existing environments, standard Python setup, headless execution and troubleshooting.

## How evaluation changed

The [archive](notebooks/original/SDP_using_Ensemble_Learning_ML_Final_work.ipynb) contains a saved Colab path error and earlier outputs. Its voting experiment applied SMOTE to both training and validation rows. The recorded **86.03%** accuracy describes a balanced validation set containing synthetic examples.

The portable notebook groups identical feature profiles before splitting (seed 7), learns scaling on training rows, then applies SMOTE only to training data (seed 2). The 2,135 real test rows retain a 19.16% defect rate. The notebook checks the vote against the mean of the three member probabilities and calculates ROC AUC from continuous scores.

The two evaluations answer different questions. The [playbook](docs/PLAYBOOK.md) explains how to compare models, set a review budget and test whether results transfer beyond JM1.
