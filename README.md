# Insulin Dosage Estimation

Machine Learning course project. We estimate the insulin dose for a person with
type 1 diabetes from continuous glucose monitoring (CGM), insulin and meal data.
This is a regression problem.

TODO: team members, roles, and the course/section this is submitted for.

## Dataset

AZT1D: 25 subjects with type 1 diabetes on automated insulin delivery, 6-8 weeks
each. The per-subject CSV files are committed unmodified in `data/cgm/`.
Source, license and citation: see `data/README.md`.

## Repository layout

| Path | What belongs here |
|---|---|
| `data/` | the dataset as published, plus its provenance note |
| `notebooks/` | one notebook per model, run end to end with outputs and markdown |
| `src/` | shared code: loading, cleaning, the split, metrics |
| `models/` | saved models and their metric files (binaries are gitignored) |
| `reports/` | model comparison table, LIME/SHAP figures, final write-up |
| `docs/` | course requirements and project notes |

## Status

TODO: fill in as we go.

- [ ] cleaning pipeline
- [ ] split by subject, shared by every model
- [ ] model 1: TODO
- [ ] model 2: TODO
- [ ] model 3: TODO
- [ ] model 4: TODO
- [ ] model 5: TODO
- [ ] comparison table with model size and inference time
- [ ] LIME / SHAP explanations
