# Models

This folder stores the trained machine learning models and any supporting artifacts required by the project application.

## Purpose

The models support the project's analysis of student academic performance, including:

- **Classification:** predicting the student performance or academic-risk category defined by the project.
- **Regression:** predicting the final grade (`G3`).
- **Clustering:** exploring groups or patterns among students.

## Suggested organization

```text
models/
├── classification/
├── regression/
├── clustering/
├── preprocessing/
└── README.md
```

Save each model with a descriptive filename that identifies its task and algorithm. For example:

- `classification_random_forest`
- `regression_random_forest`
- `clustering_kmeans`
- `preprocessing_pipeline`

These are naming examples, not a statement that these exact artifacts have already been trained.

## Saving and loading

If using Python and scikit-learn, models and preprocessing pipelines may be persisted with `joblib`. Keep the saving and loading code in the project notebooks or application code, and document the library versions used.

Example:

```python
import joblib

joblib.dump(model, "models/classification/model_name.joblib")
loaded_model = joblib.load("models/classification/model_name.joblib")
```

Update the path to match the actual model and folder.

## Important practices

- Save the fitted preprocessing steps together with, or consistently alongside, the model.
- Use the same feature names, order, encoding, and transformations at inference time as during training.
- Record the target, input features, algorithm, and evaluation metrics for each final model.
- Keep experimental models separate from the final models used by the app.
- Do not commit large, unused, or temporary artifacts.

## Integration with the app

The application should load the selected trained model and its matching preprocessing pipeline. The app should not silently retrain a different model when a user requests a prediction.
