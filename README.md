# Phishing Website Detection

Compares six classifiers on PhiUSIIL page features. The training split determines feature selection, scaling and oversampling.

## Getting started

Use an isolated Python environment from the project directory.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Place PhiUSIIL_Phishing_URL_Dataset.csv next to the notebook. See data-source.txt. Start `jupyter lab` and run the cells in sequence. Full-data training can be slow.

## Project files

- Start with `phishing-detection.ipynb`.

## Notes

The interactive example reads real feature rows from the test set. A URL alone cannot supply all page features. The old fixed confidence rule was removed. Historical slides may report different results.

## Data

Provide the input dataset separately. No source records, fitted models or saved notebook outputs are included.
