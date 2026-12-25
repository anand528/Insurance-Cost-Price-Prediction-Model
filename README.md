# Insurance Cost Prediction using Machine Learning

**Capstone Project:** PRCP-1021  
**Repository name:** `Insurance-Cost-Prediction`  
**Description:** Insurance Cost Prediction using Machine Learning regression algorithms.

## Project Overview

This project uses machine learning regression techniques to estimate individual medical insurance charges from personal and health-related information. The dataset contains the following input features:

- Age
- Sex
- BMI
- Number of children
- Smoking status
- Region

The target variable is `charges`.

## Objectives

- Understand and clean the insurance dataset.
- Perform exploratory data analysis (EDA) and visualize relationships between features and insurance charges.
- Prepare numerical and categorical features for machine learning.
- Train and compare multiple regression algorithms.
- Evaluate model performance using MAE, MSE, RMSE, and R².
- Select the best-performing model and document project challenges and conclusions.

## Algorithms Evaluated

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Model Results

The following results were obtained from the project's test-set evaluation:

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Gradient Boosting | 2517.467831 | 1.821824e+07 | 4268.283018 | 0.900856 |
| Random Forest | 2663.328798 | 2.237258e+07 | 4729.965694 | 0.878249 |
| Decision Tree | 2804.811633 | 3.495303e+07 | 5912.108673 | 0.809786 |
| Linear Regression | 4177.045561 | 3.547802e+07 | 5956.342894 | 0.806929 |

**Selected model:** Gradient Boosting Regressor. It achieved the lowest RMSE and MAE and the highest R² score among the four evaluated models on this test split.

These are the results from one train-test split, not a guarantee of performance on all future data.

## Project Structure

```text
Insurance-Cost-Prediction/
├── Insurance_Cost_Prediction.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
```

## How to Run

1. Clone or download this repository.
2. Place your project notebook in the repository root and name it `Insurance_Cost_Prediction.ipynb`.
3. Obtain the dataset separately and place the CSV file in the `data/` directory. Check the dataset's source and redistribution terms before uploading it.
4. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `Insurance_Cost_Prediction.ipynb` and run the cells in order.

> Update the dataset path in the notebook if your CSV filename or folder location differs.

## Dataset

The project was developed using the commonly used medical insurance cost dataset with 1,338 original records and seven columns. One duplicate record was removed, leaving 1,337 records for analysis.

The dataset file is intentionally not included in this repository package. See [`data/README.md`](data/README.md) for instructions.

## Limitations

- The model uses only the features available in the dataset.
- Evaluation is based on a single 80:20 train-test split.
- Extensive hyperparameter tuning and external validation were not performed.
- Predictions are estimates and should not be treated as actual insurance quotes.

## Project Report

The Jupyter Notebook contains the complete project workflow, including data understanding, data cleaning, EDA, preprocessing, model training, model evaluation, report on challenges faced, and final conclusion.
