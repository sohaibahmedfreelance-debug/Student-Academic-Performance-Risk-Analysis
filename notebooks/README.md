# Notebooks

This folder contains the Jupyter notebooks used for the data mining workflow of the **Student Academic Performance & Risk Analysis** project.

## Purpose

The notebooks document the analysis and experiments performed on the UCI Student Performance dataset, from initial exploration to model evaluation.

## Suggested notebook organization

Use clear, numbered filenames so the workflow is easy to follow:

| Suggested file | Contents |
|---|---|
| `01_data_understanding_and_eda.ipynb` | Dataset overview, attribute descriptions, descriptive statistics, and exploratory visualizations |
| `02_preprocessing_and_feature_engineering.ipynb` | Data preparation, categorical encoding, feature engineering, and preparation of model inputs |
| `03_classification.ipynb` | Student risk/category classification experiments and evaluation |
| `04_regression_and_clustering.ipynb` | Final-grade regression and student-pattern clustering experiments |
| `05_model_comparison_and_error_analysis.ipynb` | Comparison of model results, tuning outcomes, and analysis of prediction errors |

These are suggested names; keep the actual filenames consistent with the notebooks committed to the repository.

## Dataset

The notebooks use the UCI Student Performance dataset. It contains two separate files:

- `student-mat.csv` — Mathematics course data (395 instances).
- `student-por.csv` — Portuguese language course data (649 instances).

The CSV files use a semicolon (`;`) as the delimiter. Check `../dataset/README.md` for dataset details, attributes, source, and citation.

## Reproducibility

- Run the notebooks in numerical order when they depend on earlier preparation steps.
- Keep data preparation and evaluation steps documented.
- Set and document random seeds where applicable.
- Do not commit temporary outputs, cache files, or local environment files unless they are required.

## Notes

The final-grade attribute `G3` is the target when predicting final grades. The earlier-period grades `G1` and `G2` may contain information closely related to `G3`; clearly state which prediction scenario is being tested and avoid unintended target leakage.
