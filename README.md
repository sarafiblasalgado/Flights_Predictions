# Flights Predictions

Predicting flight delays using machine learning. The goal was to build a model that could tell, before a flight departs, whether it would be significantly delayed, and to compare how different classifiers handle a problem with class imbalance and noisy features.

## What it does

Takes flight data (airline, origin, destination, departure time, etc.) and predicts whether a flight will be delayed. Focused on understanding which features matter and how different models trade off precision vs. recall on a real, messy dataset.

## Models used

Compared several classifiers including Random Forest and boosting methods. The analysis includes cross-validation, feature importance, and discussion of the business trade-off between false positives and false negatives.

## Structure

```
Flights_Predictions/
├── notebook.ipynb     # Full analysis and model comparison
├── report.pdf         # Written report with methodology and results
└── data/              # Flight dataset
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebook.ipynb` and run all cells.
