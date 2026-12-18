# Breast Cancer Outcome Prediction — Integrated ML Classifiers

Ensemble machine learning for survival outcome prediction in breast cancer, built on
clinical and pathological features, with feature-importance analysis to identify which
variables actually carry prognostic weight.

**Published:** *Predicting Breast Cancer Outcomes Using Integrated Machine Learning
Classifiers* — 2025 IEEE 13th Region 10 Humanitarian Technology Conference (R10-HTC).
[doi:10.1109/R10-HTC63995.2025.11394240](https://doi.org/10.1109/R10-HTC63995.2025.11394240)

## Result

A soft-voting ensemble of five classifiers reached **90.93% test accuracy**, beating every
individual model by improving generalisation and reducing overfitting. Feature importance
identified **tumour size, survival duration, T stage and 6th stage** as the strongest
predictors.

## Approach

- Clinical and pathological features: tumour stage, hormone receptor status, lymph node
  involvement, survival outcome
- Label encoding and feature scaling
- Five classifiers: Logistic Regression, Random Forest, KNN, SVM and XGBoost
- Soft-voting ensemble over all five
- Permutation importance for prognostic feature ranking, plus confusion matrices and
  classification reports per model

## Running it

```bash
pip install -r Requirements.txt
python "Breast Cancer Prediction.py"
```

Run it from the repository root — the script reads `Breast_Cancer Dataset.csv`, which is
committed here.

## Files

| File | Purpose |
|---|---|
| `Breast Cancer Prediction.py` | Full pipeline: preprocessing, training, ensembling, evaluation |
| `Breast_Cancer Dataset.csv` | Dataset (open source, via Kaggle) |
| `Requirements.txt` | Python dependencies |

## Author

Zuzer Chathiwala — B.Tech Bioinformatics, Marwadi University.
More work at [zuzer53.github.io](https://zuzer53.github.io).
