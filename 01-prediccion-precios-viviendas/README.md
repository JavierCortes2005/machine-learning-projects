# Project 01: House Price Prediction

## Description

Machine Learning project developed with Python to predict the median house values of different districts in California using the California Housing dataset from Scikit-learn.

The project applies exploratory data analysis, feature preparation, model training, and regression model evaluation techniques.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Dataset

California Housing Dataset, available through Scikit-learn.

It contains 20,640 observations and 8 predictive features, in addition to the target variable.

The target variable, `MedHouseVal`, represents the median house value for each district, expressed in units of $100,000.

## Project Progress

- [x] Dataset loading.
- [x] Initial data exploration.
- [x] Missing values detection.
- [x] Initial outlier analysis.
- [x] Separation of predictive features and target variable.
- [x] Training and test data split.
- [x] Linear Regression model training.
- [x] Linear Regression model evaluation.
- [x] Random Forest model training.
- [x] Random Forest model evaluation.
- [x] Model comparison.
- [x] Final conclusions.

## Model Evaluation

Two regression algorithms were trained and evaluated using the same training and test datasets.

### Linear Regression

| Metric | Result |
|---|---:|
| MAE | 0.5332 |
| MSE | 0.5559 |
| RMSE | 0.7456 |
| R² | 0.5758 |

### Random Forest Regressor

| Metric | Result |
|---|---:|
| MAE | 0.3275 |
| MSE | 0.2554 |
| RMSE | 0.5053 |
| R² | 0.8051 |

### Model Comparison

| Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE | 0.5332 | **0.3275** |
| MSE | 0.5559 | **0.2554** |
| RMSE | 0.7456 | **0.5053** |
| R² | 0.5758 | **0.8051** |

Random Forest achieved better results across all evaluation metrics.

It explains approximately 80.51% of the variance in the target values, compared to 57.58% for Linear Regression.

## Project Visualizations

### Dataset Preview
![Dataset Preview](images/dfhead.png)

### Descriptive Statistics
![Dataset Statistics](images/dfdescribe.png)

### Linear Regression Evaluation
![Linear Regression Metrics](images/evaluacion.png)

### Linear Regression: Actual vs Predicted
![Linear Regression Predictions](images/grafica.png)

### Random Forest Evaluation
![Random Forest Metrics](images/evaluacionforest.png)

### Random Forest: Actual vs Predicted
![Random Forest Predictions](images/graficaforest.png)

### Model Comparison
![Model Comparison](images/comparacionmodelos.png)

## Conclusions

Random Forest Regressor achieved better predictive performance than Linear Regression in this project.

It obtained lower prediction errors and a higher R² score, making it the best-performing model among the two algorithms evaluated.

Further improvements could be explored through hyperparameter tuning, feature importance analysis, and testing additional regression algorithms.

## Status

Completed. Both regression models have been trained, evaluated, and compared.
