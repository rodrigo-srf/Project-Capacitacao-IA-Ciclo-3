# AI Training Project — Cycle 3

Applied machine-learning project developed during the **Assert IFPB Artificial Intelligence training program**.

The repository explores a supervised-learning workflow for **water potability classification**, including dataset preparation, model experimentation, MLflow-based model handling and evaluation with standard classification metrics.

## Objective

Build and evaluate a machine-learning model aligned with the physical IoT implementation developed during the program's Cycle 3.

The project uses water-quality features to predict the target variable `Potability`, connecting data analysis and machine learning with an IoT-oriented application context.

## Tech stack

- Python
- Pandas
- scikit-learn
- MLflow
- Jupyter Notebook

## Repository structure

```text
Project-Capacitacao-IA-Ciclo-3/
├── Training_Models.ipynb   # Model experimentation and training
├── Best_Model_Load.py      # Load and evaluate the selected model
├── best_model/             # Saved model artifacts
├── water_potability.csv    # Dataset used in the project
└── README.md
```

## Evaluation workflow

`Best_Model_Load.py` loads the saved MLflow model, prepares the water-potability dataset, performs inference on a test split and reports:

- Accuracy
- Precision
- Recall
- F1 score

This provides a reproducible path from stored model artifact to evaluation.

## Skills demonstrated

- Machine-learning experimentation
- Data preprocessing with Pandas
- Classification-model evaluation
- MLflow model loading and experiment organization
- Reproducible Python workflows
- Connecting AI models to an IoT-oriented project context

## Context

This repository is part of a practical AI/IoT training path at **Assert IFPB**.

---

**Portfolio focus:** Python · Machine Learning · MLflow · Data Analysis · IoT
