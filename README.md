# Phishing Website Detection

A Jupyter notebook comparing six classifiers on the PhiUSIIL dataset using a held-out test set and training-only feature selection.

## Experiment

The notebook compares logistic regression, a decision tree, nearest neighbors, random forest, XGBoost and a linear support vector machine. Each model sees the same held-out split.

```mermaid
flowchart LR
    A[Tabular features] --> B[Stratified split]
    B --> C[Training rows]
    C --> D[Select 15 features and scale]
    D --> E[SMOTE]
    E --> F[Train six models]
    B --> G[Test rows]
    G --> H[Apply fitted transforms]
    H --> I[Evaluate]
    F --> I
```

## Reproduce the comparison

Use a Python 3.11 environment. Place `PhiUSIIL_Phishing_URL_Dataset.csv` beside the [notebook](phishing-detection.ipynb). The [dataset reference](data-source.txt) points to the source. Raw records and saved notebook output are excluded.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

```powershell
jupyter lab
```

Open the notebook and run the cells in order. Full training can take time, especially the linear SVM.

## Read the results

The notebook reports accuracy, precision, recall and F1. Here `0` means phishing and `1` means legitimate. Check which class a metric treats as positive before interpreting it. Use `inspect_example(0)` to inspect a held-out example. The model expects a feature row and cannot classify an arbitrary URL string by itself.
