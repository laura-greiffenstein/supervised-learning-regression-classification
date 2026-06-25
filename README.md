# Supervised Learning for Regression and Classification

This project compares supervised machine learning models across two different prediction problems: housing price regression and heart disease classification.

The objective is to show a complete modeling workflow for structured/tabular data, including exploratory analysis, data cleaning, preprocessing, model comparison, performance evaluation, and interpretation of key variables.

## Analytical Context

Supervised learning is used when historical data includes a known target variable and the goal is to learn patterns that can be used to estimate outcomes for new observations.

This project includes two complementary cases:

1. **Housing price prediction**  
   A regression problem where the objective is to estimate residential property prices based on housing characteristics, location-related attributes, quality indicators, and sale conditions.

2. **Heart disease risk classification**  
   A binary classification problem where the objective is to estimate whether a patient is at risk of heart disease based on clinical and diagnostic variables.

Together, both notebooks demonstrate how model selection and preprocessing decisions change depending on whether the target is continuous or categorical.

## Objectives

- Build and compare regression models for housing price prediction.
- Build and compare classification models for heart disease risk detection.
- Apply data cleaning and preprocessing pipelines for tabular datasets.
- Evaluate models using appropriate metrics for each problem type.
- Interpret model behavior through coefficients and feature importance.
- Present results in a clean and reproducible portfolio structure.

## Datasets

### Ames Housing Dataset

The housing regression notebook uses the Ames Housing dataset, which contains residential property records with numerical and categorical variables related to construction, quality, area, garage, basement, neighborhood, and sale characteristics.

- Target variable: `SalePrice`
- Task type: Regression
- Main file: `ames_house_prices.csv`
- Data dictionary: `ames_data_dictionary.txt`

### Heart Disease Dataset

The classification notebook uses a clinical dataset with patient-level variables related to age, chest pain type, blood pressure, cholesterol, maximum heart rate, exercise-induced angina, ST slope, and heart disease status.

- Target variable: `target`
- Task type: Binary classification
- Main file: `heart_disease.csv`

## Methodology

The project is divided into two workflows.

### 1. Housing Price Regression

The regression workflow includes:

- Exploratory data analysis
- Missing value treatment
- Identification of categorical and numerical variables
- One-hot encoding for categorical variables
- Train-test split
- Model training and comparison
- Error evaluation using MAE, RMSE, and R²
- Feature interpretation using coefficients and feature importance

Models evaluated:

- Linear Regression
- Log-Transformed Linear Regression
- Log-Transformed Ridge Regression
- Log-Transformed Lasso Regression
- Log-Transformed Elastic Net
- Random Forest Regressor
- XGBoost Regressor
- Neural Network Regressor

### 2. Heart Disease Classification

The classification workflow includes:

- Exploratory data analysis
- Duplicate record removal
- Treatment of clinically implausible zero values
- Train-test split with stratification
- Model training and comparison
- Performance evaluation using Accuracy, Precision, Recall, and F1 Score
- Feature interpretation using tree-based importance and logistic regression coefficients

Models evaluated:

- Logistic Regression
- Regularized Logistic Regression
- Random Forest Classifier
- XGBoost Classifier
- Neural Network Classifier

## Main Outputs

The notebooks generate:

- Model performance comparison tables
- Regression and classification metric summaries
- Feature importance outputs
- Visual comparisons of model performance
- Interpretation of the strongest predictors for each task

## Project Structure

```text
supervised-learning-regression-classification/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── raw/
│       ├── ames_house_prices.csv
│       ├── ames_data_dictionary.txt
│       └── heart_disease.csv
│
├── notebooks/
│   ├── 01_housing_price_regression.ipynb
│   └── 02_heart_disease_classification.ipynb
│
├── outputs/
│   ├── metrics/
│   └── feature_importance/
│
└── reports/
    └── figures/
```

## Technologies Used

- Python
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn
- XGBoost
- Jupyter Notebook

## How to Run

1. Clone or download the repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebooks in Jupyter or VS Code.
4. Run the notebooks in order:

```text
01_housing_price_regression.ipynb
02_heart_disease_classification.ipynb
```

## Limitations

This project is intended for learning and portfolio purposes.

The housing price model should not be used for real estate valuation without additional validation, geographic context, and market updates.

The heart disease classification model is not a medical diagnostic tool. Clinical prediction models require rigorous validation, calibration, and expert review before any real-world use.

## Author

Laura Greiffenstein Moreno  
Economist and Data Analytics Specialist  
Focused on applied analytics, business decision-making, and machine learning for structured data.
