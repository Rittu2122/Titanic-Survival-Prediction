# Titanic Survival Prediction

A machine learning project that predicts passenger survival using the Kaggle Titanic dataset.

## Project Overview

- Exploratory data analysis (EDA) and missing-value analysis
- Feature engineering and grouped median age imputation
- Logistic Regression, Decision Tree, Random Forest and XGBoost
- Five-fold cross-validation and model evaluation

## Results

Logistic Regression achieved the following results in the original notebook:

| Metric | Score |
| --- | --- |
| Validation accuracy | 84.36% |
| Mean cross-validation accuracy | 83.29% |
| ROC-AUC | 0.8739 |

Grouped age imputation reduced MAE from 11.4 to 8.3 years on temporarily masked known ages.

## Dataset

Source: [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data).

- `train.csv`: Training dataset (891 passengers).
- `test.csv`: Unlabeled test dataset (418 passengers).

## How to Run

Environment: Python 3.14.2 and Jupyter Notebook (VS Code).

1. Clone or download the repository. Keep `train.csv` and `test.csv` in the same directory as the notebook. If the CSV files are not included, download them from the dataset source above.
2. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open `Titanic_survival.ipynb` and run all cells.

The notebook generates `titanic_model.pkl`. Reported scores are validation and cross-validation results, not Kaggle test scores.
