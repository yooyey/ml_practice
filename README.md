# Machine Learning Practice

Hands-on practice of end-to-end tabular machine learning in Python:
data preparation, model training, evaluation and model selection.

## Projects

| Notebook | Task | Models | Best result |
|---|---|---|---|
| [notebook_name.ipynb] | Predict [target] from [features] | Linear, Ridge, Lasso, Random Forest, Gradient Boosting, XGBoost, DNN | [Model]: MAE [x.xx], R² [0.xx] |

## Workflow

1. **Data loading & merging**: CSV/JSON files merged on key columns
2. **Cleaning**: missing values, outliers, type conversion
3. **Feature engineering**: one-hot encoding, datetime features (hour, day of week)
4. **Split & scaling**: 80/20 train/validation split, StandardScaler
5. **Modeling**: scikit-learn, XGBoost and TensorFlow/Keras models
6. **Evaluation**: MAE, RMSE, R²; training vs. validation loss curves, early stopping

## Key findings

- [e.g., Gradient Boosting gave the lowest MAE (x.xx), about xx% lower than Linear Regression]
- [e.g., The DNN overfit after ~xx epochs; early stopping restored the best weights]

## Tech stack

Python · pandas · NumPy · matplotlib · seaborn · scikit-learn · XGBoost · TensorFlow/Keras

## Data

[Dataset name and link, e.g., Kaggle "..." dataset (license: ...)]
