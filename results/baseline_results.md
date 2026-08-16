# Baseline Results

## Model

**TF-IDF + Logistic Regression**

The baseline model uses only the claim/statement text.

## Test Performance

| Metric | Score |
|---|---:|
| Accuracy | 24.63% |
| Macro F1 | 0.21 |
| Weighted F1 | 0.24 |

**Test samples:** 1,267

## Purpose

This baseline establishes the initial performance benchmark for the misinformation detection project.

The next experiment will use BERT on the statement text. Its performance will be compared against this baseline.

## Notes

The baseline is intentionally statement-only. LIAR metadata will be investigated separately to determine whether additional information provides legitimate performance improvements or introduces shortcut learning/data leakage.

Detailed EDA and error-analysis work is documented in the baseline notebook:

`notebooks/01_eda_and_baseline.ipynb`
