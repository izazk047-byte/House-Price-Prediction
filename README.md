# House Price Prediction

## Project Overview

This project focuses on predicting residential house sale prices using Machine Learning regression algorithms.

The project uses the Ames Housing Dataset, which contains information about residential properties and their characteristics.

The main goal is to build a machine learning model that can estimate house prices based on different property features.

## Dataset Information

- Dataset: Ames Housing Dataset
- Total Records: 1,460
- Total Columns: 81
- Target Variable: `SalePrice`
- Problem Type: Supervised Machine Learning
- Learning Task: Regression

## Project Structure

```text
House-Price-Prediction/
│
├── Clean Data/
│   ├── X_train_processed.npz
│   ├── X_test_processed.npz
│   ├── y_train.csv
│   └── y_test.csv
│
├── Models/
│   └── best_house_price_model.pkl
│
├── Notebook/
│   └── House-Price_Prediction.ipynb
│
├── Raw Dataset/
│   ├── train.csv
│   └── data_description.txt
│
├── README.md
└── requirements.txt
```

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Joblib

## Machine Learning Workflow

1. Data Loading and Exploration
2. Exploratory Data Analysis (EDA)
3. Missing Value Handling
4. Feature Engineering and Feature Selection
5. Train-Test Split
6. Numerical and Categorical Preprocessing
7. Model Training
8. Model Comparison
9. Cross-Validation
10. Hyperparameter Tuning
11. Model Evaluation
12. Residual Analysis
13. Model Saving and Loading

## Models Used

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

## Final Model Performance

The tuned Gradient Boosting model achieved the following test results:

| Evaluation Metric | Result |
|---|---:|
| MAE | 16,952.30 |
| MSE | 745,560,151.80 |
| RMSE | 27,304.95 |
| R² Score | 0.9028 |

Best Hyperparameters:

```python
{
    'model__learning_rate': 0.05,
    'model__max_depth': 3,
    'model__n_estimators': 200
}
```

Best cross-validation R² score: 0.8613.

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd House-Price-Prediction
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Open the Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook inside the `Notebook` folder and run its cells.

## Model Saving

The trained machine learning pipeline is saved in the `Models` folder using Joblib.

The saved pipeline includes preprocessing, feature selection, and the trained Gradient Boosting model.

## Learning Outcomes

Through this project, I practiced:

- Python for data science.
- Data cleaning and preprocessing.
- Exploratory data analysis.
- Regression algorithms.
- Feature selection.
- Scikit-learn pipelines.
- Cross-validation and hyperparameter tuning.
- Regression evaluation metrics.
- Residual analysis.
- Saving and loading machine learning models.

## Author

**Muhammad Izaz**

GitHub: [izazk047-byte](https://github.com/izazk047-byte)