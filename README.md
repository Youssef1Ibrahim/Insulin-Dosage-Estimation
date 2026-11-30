# Insulin Dosage Estimation

Machine Learning course project. We estimate the insulin dose for a person with
type 1 diabetes from continuous glucose monitoring (CGM), insulin and meal data.
This is a regression problem.

Team: (names and roles to add here)

## Dataset

AZT1D: 25 subjects with type 1 diabetes on automated insulin delivery, 6-8 weeks
each. The per-subject CSV files are committed unmodified in `data/cgm/`.
Source, license and citation: see `data/README.md`.

The notebooks also build three files in `data/`: `cleaned.csv`, `train.csv` and
`test.csv`. What each one holds is in `data/README.md`.

## Notebooks

Run them in this order. Each one reads its input from the raw link on GitHub, so
nothing has to be downloaded by hand.

| Notebook | What it does |
|---|---|
| `notebooks/load_data.ipynb` | loads the 25 subject files and takes a first look |
| `notebooks/cleaning.ipynb` | cleans the data and saves `data/cleaned.csv` |
| `notebooks/eda.ipynb` | charts and first findings about the doses |
| `notebooks/features.ipynb` | builds the features, splits by patient, saves `train.csv` and `test.csv` |

The model notebooks come after these, one per model, then the comparison.

## Repository layout

| Path | What belongs here |
|---|---|
| `data/` | the dataset as published, the cleaned table and the two model files |
| `notebooks/` | the data notebooks, and later one notebook per model |
| `src/` | shared code, once more than one notebook needs the same function |
| `models/` | saved models and their metric files (binaries are gitignored) |
| `reports/` | comparison table, LIME/SHAP figures, final write-up |
| `docs/` | course requirements and project notes |

## Status

Done:

- [x] loading the data
- [x] cleaning the data
- [x] EDA
- [x] features and the split by patient

To do:

- [ ] model notebooks
- [ ] comparison table with model size and inference time
- [ ] LIME / SHAP explanations
