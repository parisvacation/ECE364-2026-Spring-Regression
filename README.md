# Track 3: Cigarette Constituent Prediction

See `ECE364_Project_T3_SP26.pdf` for the full project specification.

## Layout

```
data/
    student_train.csv               695 rows, 36 features + 3 targets (Phenol has 390 NaN)
    student_test.csv                190 rows, 36 features, no targets

baseline.ipynb                     from-scratch XGBoost pipeline with feature engineering
prediction.csv                     baseline test predictions, avg R² 0.4018
```

## Running the baseline

```
jupyter notebook baseline.ipynb
```

The notebook trains a `TransformedTargetRegressor(log1p)` with `PuffFeatureEngineer` + `XGBRegressor` for each target using 5-fold CV, and outputs `prediction.csv`.
