# JM1 dataset

[`jm1.csv`](jm1.csv) is the original Drive file from `Datasets_and_Papers`, included with this private project. The [archived notebook](../notebooks/original/SDP_using_Ensemble_Learning_ML_Final_work.ipynb) identifies it as a PROMISE dataset. No data conversion or line-ending normalization was applied. Confirm redistribution rights before making the data public.

| Check | Expected |
| --- | --- |
| SHA-256 | `7f8aff7353f7932c0d058011b554066375e52ef4d8a385454f957b0ad2b60094` |
| Rows × columns | 10,885 × 22 |
| Negative / positive labels | 8,779 / 2,106 |
| Positive share | 19.35% |
| Missing markers | Five `?` values in each of five fields |

## What one row contains

Each row describes a software module. The Boolean column `defects` is true for the positive class, a module with a reported defect. It gives no information about the number, severity or location of individual defects.

| Fields | Role |
| --- | --- |
| `loc`, `v(g)`, `ev(g)`, `iv(g)` | Line count and cyclomatic, essential and design complexity |
| `n`, `v`, `l`, `d`, `i`, `e`, `b`, `t` | Halstead metrics including volume, difficulty, effort and time |
| `lOCode`, `lOComment`, `lOBlank`, `locCodeAndComment` | Code, comment, blank and mixed line counts |
| `uniq_Op`, `uniq_Opnd`, `total_Op`, `total_Opnd`, `branchCount` | Operator, operand and branch counts. The model drops these five fields because they contain missing markers |
| `defects` | Binary target, excluded from all input features and grouping keys |

## Feature choices

The notebook derives one additional indicator named `eval`. It equals 1 when all five conditions hold, `n < 300`, `v < 1000`, `d < 50`, `e < 500000` and `t < 5000`. The name comes from the capstone. It has no connection to the test label.

Multiple rows can have identical values on the 16 retained source metrics. Those rows stay together in the group split. The raw file contains neither a reliable module identifier for linking releases nor a timestamp for temporal validation.

To check the file on Windows, run `Get-FileHash -Algorithm SHA256 -LiteralPath data/jm1.csv` at the repository root. The portable notebook also verifies the digest before parsing the file.
