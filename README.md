# Datathon 2024: Applicant Evaluation Score Prediction

Regression project from a 2024 datathon competition. The goal is to predict the **evaluation score** (`Degerlendirme Puani`) of scholarship applicants from demographic, family and education information (e.g. university type, GPA, parents' employment status, number of siblings).

## Data

- Training set: 65 125 applications with 44 columns
- Test set: 11 049 applications

The competition data is **not included** in this repository. Place `train.csv` and `test_x.csv` under `data/`.

## Methods

- Data cleaning: harmonising inconsistent category spellings, handling missing values and invalid entries
- Feature engineering and one-hot encoding of categorical variables
- Regression models: Linear Regression, Random Forest, XGBoost, LightGBM, CatBoost and a Keras neural network
- Evaluation: MAE, MSE and R²
- Generation of a `submission.csv` file with test-set predictions

## How to run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm catboost tensorflow jupyter
jupyter notebook datathon.ipynb
```
