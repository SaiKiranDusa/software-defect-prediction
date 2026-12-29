# Runbook for Software defect prediction

## Choose a starting point

- **Existing workspace** — If `.venv\Scripts\python.exe` is already present, open PowerShell in `software-defect-prediction` and skip to the data check.
- **Fresh checkout** — Use a 64-bit Python 3.11 environment. These commands use [uv](https://docs.astral.sh/uv/) to manage Python and the environment. Installation requires internet access. CPU execution is sufficient.

```sh
git clone https://github.com/SaiKiranDusa/software-defect-prediction.git
cd software-defect-prediction
uv venv --python 3.11 .venv
uv pip install -r requirements.txt
uv pip check
```

For a standard Python installation without uv, use `py -3.11 -m venv .venv` and `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` on Windows. On macOS or Linux use `python3.11 -m venv .venv` and `.venv/bin/python -m pip install -r requirements.txt`. Substitute `.venv/bin/python` for the Windows interpreter below.

## Check the data

The clone includes [data/jm1.csv](../data/jm1.csv). Compare the digest to the [data guide](../data/README.md) if you suspect a changed file. The first code cell performs the same check.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath data/jm1.csv
```

The notebook requires no Drive mount or external data service.

## Run interactively

```powershell
.\.venv\Scripts\python.exe -m jupyterlab notebooks/software_defect_prediction.ipynb
```

Choose **Python 3 (ipykernel)** and **Restart Kernel and Run All Cells** in the Kernel menu. Running individual cells against an old kernel can mix results from different splits. Use the notebook under `notebooks/original/` only to inspect the historical work.

## Run without a browser

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 --output-dir artifacts --output run.ipynb notebooks/software_defect_prediction.ipynb
```

A successful run exits with code 0 and writes `artifacts/run.ipynb`. The command replaces the previous local run. Change the output name to keep a comparison. The tracked files stay unchanged.

## Acceptance checks

- The input has 10,885 rows, 2,106 positives and 8,817 distinct profiles after feature selection.
- Training starts with 8,750 rows and reaches 14,106 rows after SMOTE. The holdout stays at 2,135 rows, including 409 positives. Profile overlap is zero.
- The notebook confirms the soft vote equals the mean of all three class-1 probabilities. The comparison table has nine rows including the constant benchmark.
- The reference vote has AP about 0.3747 and ROC AUC about 0.6894. Its confusion matrix is `[[1524, 202], [290, 119]]` with actual classes on rows.
- The last plot shows the confusion matrix and precision–recall curve.

Small floating-point variations are possible across platforms. If counts change or the result moves substantially, confirm the data digest, package versions and split before drawing conclusions.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `ModuleNotFoundError` or an incompatible Python version | Run `.\.venv\Scripts\python.exe -V` and `uv pip check` in this repository. Reinstall the listed dependencies with Python 3.11. |
| A path starts with `/content/` | Open [the portable notebook](../notebooks/software_defect_prediction.ipynb) and restart the kernel. The archive preserves Colab paths. |
| Missing or altered JM1 | Check `git status -- data/jm1.csv`. Save any edits separately, then recover the tracked file from a clean clone. |
| A run takes longer than expected | The SVM and 398-tree random forest are the slowest comparisons. Close competing jobs or raise the per-cell timeout. |
| LightGBM reports a missing OpenMP library on macOS | Install the system OpenMP runtime for your architecture and restart the kernel. |
| Jupyter shows old outputs | Check the last execution counter and output filename. Re-run the headless command and open the new artifact. |

## Return to the reference run

Save experimental changes in a branch or a separate copy. Use a clean checkout of the recorded commit, repeat the data check, then run the headless command. Compare the output with the checks above. The [playbook](PLAYBOOK.md) explains how to evaluate a change.
