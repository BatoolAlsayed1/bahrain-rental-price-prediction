
# Machine Learning Experiment Log

## Evaluation Strategy

- Validation split: 80/20
- Random state: 42
- Primary evaluation metric: Mean Absolute Error (MAE)
- Objective: Minimize validation MAE

## Experiment 1 - Median Baseline

Used DummyRegressor with the median strategy to establish a reference benchmark.

- Validation MAE: 263.00 BHD

## Experiment 2 - Linear Models

Evaluated different linear regression models and regularization strengths.

| Model | Alpha | MAE |
|---|---:|---:|
| Linear Regression | N/A | 121.27 |
| Ridge | 0.01 | 121.26 |
| Ridge | 0.1 | 121.20 |
| Ridge | 1 | 120.93 |
| Ridge | 10 | 121.20 |
| Lasso | 0.1 | 119.56 |
| Lasso | 0.5 | 130.83 |
| Lasso | 1 | 135.58 |
| ElasticNet | 0.01 | 125.07 |
| ElasticNet | 0.1 | 135.68 |
| ElasticNet | 1 | 157.31 |

### Observation
Lasso with an alpha of 0.1 achieved the lowest MAE among the evaluated linear models. Increasing regularization strength excessively reduced performance in several experiments.

## Experiment 3 - Boosting Models

Evaluated boosting models to capture nonlinear relationships and feature interactions.

| Model | MAE |
|---|---:|
| XGBoost | 111.75 |
| LightGBM | 109.27 |

### Observation
Both boosting models outperformed the evaluated linear models. LightGBM achieved the best validation performance.

## Model Selection

- Best model: LightGBM
- Best validation MAE: 109.27 BHD
- Improvement over median baseline: 58.45%

## Future Experiments

- Hyperparameter optimization
- Additional feature engineering
- Error analysis
- Cross-validation
