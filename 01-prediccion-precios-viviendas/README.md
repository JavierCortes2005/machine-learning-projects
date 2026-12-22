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

## Project Progress

- [x] Dataset loading.
- [x] Initial data exploration.
- [x] Missing values detection.
- [x] Initial outlier analysis.
- [x] Separation of predictive features and target variable.
- [x] Training and test data split.
- [x] Linear Regression model training.
- [x] Linear Regression model evaluation.
- [ ] Random Forest model training.
- [ ] Model comparison.
- [ ] Final conclusions.

## Initial Results: Linear Regression

| **Metric** | **Result** |
|---|---:|
| MAE | 0.5332 |
| MSE | 0.5559 |
| RMSE | 0.7456 |
| R² | 0.5758 |

The model explains approximately 57.58% of the variance in the target values on the test set.

## Project Visualizations

### Dataset Preview
![Dataset Preview](images/dfhead.png)

### Descriptive Statistics
![Dataset Statistics](images/dfdescribe.png)

### Linear Regression Evaluation
![Evaluation Metrics](images/evaluacion.png)

### Actual vs Predicted Values
![Actual vs Predicted](images/grafica.png)

## Status

In progress. Currently working on comparing different regression algorithms.
