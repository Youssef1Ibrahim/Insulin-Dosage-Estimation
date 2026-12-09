# Insulin Dosage Estimation

Machine Learning course project. We estimate the insulin dose for a person with
type 1 diabetes from continuous glucose monitoring (CGM), insulin and meal data.
It is a regression problem: the target is the insulin dose at each event.

Team: (names and roles)

## Dataset

AZT1D (Mendeley Data, CC BY 4.0): 25 subjects with type 1 diabetes on automated
insulin delivery, 6 to 8 weeks each. Source, license and column meanings are in
`data/README.md`.

The subjects are split by patient, not by row: 20 patients for training (8,331
rows) and 5 patients for testing (2,186 rows). Splitting by patient keeps the
test set to people the model has never seen.

`data/cleaned.csv`, `data/train.csv` and `data/test.csv` are built by the first
four notebooks. The 25 files as published stay in `data/cgm/`.

## Repository layout

| Path | What is in it |
|---|---|
| `data/` | the dataset as published, plus `cleaned.csv`, `train.csv`, `test.csv` |
| `notebooks/` | the four data notebooks, seven model notebooks, the comparison and the explanations |
| `gui/` | the Streamlit interface and the shipped model it loads |
| `models/` | one `*_metrics.json` per model; the `.joblib` files are gitignored |
| `reports/` | the comparison table and the LIME / SHAP figures |
| `docs/` | course requirements and project notes |
| `src/` | shared code, if more than one notebook needs the same function |

## Notebooks

Run them in this order. Each one writes the files the next one reads.

| # | Notebook | What it does |
|---|---|---|
| 1 | `load_data.ipynb` | loads the 25 subject files and takes a first look |
| 2 | `cleaning.ipynb` | cleans the data and saves `data/cleaned.csv` |
| 3 | `eda.ipynb` | charts and first findings |
| 4 | `features.ipynb` | builds the features, splits by patient, saves `train.csv` and `test.csv` |
| 5 | `linear_regression.ipynb` | baseline |
| 6 | `ridge_lasso.ipynb` | Ridge and Lasso |
| 7 | `decision_tree.ipynb` | one tree |
| 8 | `random_forest.ipynb` | 200 trees, the shipped model |
| 9 | `svr.ipynb` | RBF support vector regression |
| 10 | `knn.ipynb` | k nearest neighbours |
| 11 | `xgboost.ipynb` | the bonus model |
| 12 | `comparison.ipynb` | reads the seven metrics files, builds the table, saves `models/best_model.joblib` |
| 13 | `lime_shap.ipynb` | LIME and SHAP on the shipped model |

Notebooks 5 to 11 are independent of each other. Each one reads `train.csv` and
`test.csv`, fits its model and writes `models/<name>.joblib` and
`models/<name>_metrics.json`. Notebook 12 needs all seven metrics files, and 13
needs `models/best_model.joblib`, which 12 writes.

## Results

Test set: 5 patients, 2,186 rows. CV RMSE is 5-fold cross-validation on the
training patients.

| Model | RMSE | R2 | MAE | CV RMSE | Size (KB) | ms/row |
|---|---|---|---|---|---|---|
| SVR | 4.1982 | 0.2499 | 2.1197 | 3.1676 | 556.2 | 0.0957 |
| Random Forest | 4.2118 | 0.2450 | 2.2771 | 3.0474 | 20136.6 | 0.0151 |
| XGBoost | 4.2187 | 0.2425 | 2.2939 | 3.0554 | 492.7 | 0.0021 |
| Decision Tree | 4.2734 | 0.2227 | 2.3156 | 3.0974 | 8.5 | 0.0004 |
| KNN | 4.2919 | 0.2160 | 2.2901 | 3.1091 | 1945.1 | 0.0593 |
| Ridge and Lasso | 4.3667 | 0.1884 | 2.3758 | 3.2443 | 2.3 | 0.0004 |
| Linear Regression | 4.3833 | 0.1823 | 2.3912 | 3.2576 | 2.3 | 0.0003 |

## The shipped model

Random Forest, chosen by cross-validated RMSE (3.0474, the lowest of the seven).
SVR has the lowest test RMSE (4.1982 against 4.2118) but a worse CV RMSE (3.1676),
so the forest was kept: it was the stronger model on patients it had not seen in
training, and the test set is only five patients. `comparison.ipynb` writes both
numbers, and `gui/best_model.json` records which model is shipped and with which
metrics.

## Interface

```
streamlit run gui/app.py
```

Run it from the repository root. The page lets you pick any model saved in
`models/`, with the shipped one first, then enter the current glucose, the two
earlier readings, the carbs, the basal rate, the hour, the day and the pump mode.
It shows the glucose change over the last five minutes and the estimated dose.

This is a course project, trained on 20 patients. It is not a medical tool.

## Running it

```
py -m pip install -r requirements.txt
```

Python 3.13. The notebooks also run on Colab: when `data/train.csv` is not next
to them they read it from the raw link on GitHub.

## What is not in git

The raw AZT1D archive, the generated `Visual Statistics/` charts and the
`models/*.joblib` binaries are in `.gitignore`. The notebooks rebuild all of them.
