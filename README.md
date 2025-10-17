# Credit Risk Assessment with Missing Data Handling

Abhishek Kumar
DA25C002

## Overview
This project demonstrates how different missing data handling strategies impact the performance of a credit risk classification model. Using the **UCI Credit Card Default Clients Dataset**, missing values are artificially introduced to simulate a realistic scenario. Four datasets are then created using three imputation strategies and listwise deletion. Logistic Regression models are trained on each dataset, and their performance is compared.

---

## Problem Statement
You are tasked with assessing credit risk using a dataset that contains missing values in key features. Missing data prevents the direct application of most classification algorithms, so handling it properly is critical. This project explores three imputation strategies:

1. **Median Imputation (Simple/Baseline)**
2. **Linear Regression Imputation**
3. **Non-Linear Regression Imputation (Decision Tree or KNN Regression)**

Additionally, a fourth dataset is created using **Listwise Deletion** (removing all rows with missing values). Each dataset is then used to train a **Logistic Regression** classifier, and the results are compared.

---

## Dataset
- **Source:** [UCI Credit Card Default Clients Dataset on Kaggle](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset)
- **Target Variable:** `default payment next month`
- **Note:** Missing values are artificially introduced in 2–3 numerical columns (5–10%) to simulate a Missing At Random (MAR) scenario.

---

## Project Tasks

### Part A: Data Preprocessing and Imputation
1. **Load and Prepare Data:**  
   - Load the dataset and introduce MAR missing values in selected columns (e.g., `AGE`, `BILL_AMT1`).
   - Identify missing values and create dataset copies for each imputation strategy.

2. **Imputation Strategies:**  
   - **Dataset A – Median Imputation:** Fill missing values with the median of the column. Median is preferred over mean as it is robust to outliers.  
   - **Dataset B – Linear Regression Imputation:** Use a linear regression model to predict missing values based on other features, assuming Missing At Random (MAR).  
   - **Dataset C – Non-Linear Regression Imputation:** Use a non-linear regression model (Decision Tree or KNN) for predicting missing values, capturing complex patterns.

---

### Part B: Model Training and Performance Assessment
1. **Data Split:**  
   - Split all four datasets (A, B, C, D) into training and testing sets.  
   - Dataset D is created via Listwise Deletion (all rows with missing values removed).

2. **Feature Standardization:**  
   - Apply `StandardScaler` to standardize features in all datasets.

3. **Classifier Training and Evaluation:**  
   - Train a Logistic Regression classifier on each training set.  
   - Evaluate each model using a full classification report including **Accuracy, Precision, Recall, and F1-score**.

---

### Part C: Comparative Analysis
1. **Results Comparison:**  
   - Create a summary table comparing the performance metrics (especially F1-score) for the four models:
     - Model A: Median Imputation  
     - Model B: Linear Regression Imputation  
     - Model C: Non-Linear Regression Imputation  
     - Model D: Listwise Deletion  

2. **Efficacy Discussion:**  
   - Discuss trade-offs between Listwise Deletion and Imputation. Listwise Deletion may reduce dataset size, negatively impacting model performance, even if imputation introduces some estimation error.  
   - Compare linear vs. non-linear regression imputation in terms of capturing relationships between missing features and predictors.  
   - Conclude with a recommended strategy for handling missing data based on both performance metrics and conceptual reasoning.

---

## Submission Requirements
- A **Jupyter Notebook** with:  
  - Complete, well-commented code  
  - Visualizations (e.g., missing data heatmap, ROC curves)  
  - A clear narrative explaining findings  
- Reproducible results  
- Summary tables and plots to support analysis  

---

**Goal:** Demonstrate how different missing data strategies affect classification performance and provide actionable insights on selecting an appropriate imputation technique for credit risk assessment.
