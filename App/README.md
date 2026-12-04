# App

This folder contains the interactive web application for **Student Academic Performance & Risk Analysis**.

## Purpose

The application presents project results through an accessible interface and allows users to interact with the trained machine learning models.

The planned application features are:

1. **Student performance prediction:** use the trained model to estimate the selected academic outcome.
2. **What-If Analysis:** let users change input values and observe how the model's prediction changes.
3. **Smart Data Mining Assistant (Bonus):** answer questions about the dataset, analysis, and model results using the project's actual information.

## Suggested organization

```text
App/
├── app.py
├── pages/
├── components/
├── utils/
├── assets/
└── README.md
```

Adapt this structure to the actual implementation. If the project uses Streamlit, `app.py` can be the application entry point.

## Running the application

From the project root, install the dependencies listed in the project's dependency file, then run the app using the command appropriate to the framework.

For a Streamlit application whose entry point is `App/app.py`:

```bash
streamlit run App/app.py
```

## Model integration

- Load the final trained model from the `models/` folder.
- Apply the exact preprocessing steps used during training.
- Validate user inputs before making predictions.
- Display the prediction clearly and explain what it represents.

## What-If Analysis

The What-If feature should update inputs and run the actual trained model again. It should not display manually invented prediction values.

Predictions show model-estimated associations, not proof that changing one factor will cause a particular academic outcome.

## Smart Data Mining Assistant

The assistant should ground its answers in the project's dataset descriptions, analysis results, and model evaluation outputs. It should not invent metrics or claim that an experiment was performed when it was not.

## Deployment

Add the public deployment URL here after the application has been deployed:

- **Live application:** _Add deployment URL_

Also document any required environment variables or setup steps, but never commit secret keys or credentials.
