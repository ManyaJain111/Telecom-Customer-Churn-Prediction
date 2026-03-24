# Customer Churn Prediction

Kaggle competition: [https://www.kaggle.com/competitions/playground-series-s6e3](https://www.kaggle.com/competitions/playground-series-s6e3)

## Overview

This project builds a machine learning pipeline to predict customer churn. The training data is augmented with the original Telco Customer Churn dataset to improve performance and generalization.

## Approach

1. Data Preparation

   * Combined competition training data with the original Telco dataset
   * Converted TotalCharges to numeric and handled missing values
   * Converted target variable Churn to binary

2. Exploratory Analysis

   * Identified strong relationships between churn and tenure, contract type, internet service, and support features
   * Observed higher churn for new users, fiber optic users, and customers without security or support

3. Feature Engineering

   * Created risk indicators such as contract type, payment method, and service usage
   * Built interaction features like charge per tenure and total services used
   * Applied ordinal encoding for categorical variables
   * Added transformations such as log(tenure) and new customer flag

4. Modeling

   * Trained multiple models using 5-fold stratified cross-validation:

     * HistGradientBoosting
     * XGBoost
     * LightGBM
     * CatBoost

5. Ensembling

   * Combined models using weighted averaging
   * Applied stacking with Ridge regression on out-of-fold predictions
   * Final predictions selected based on cross-validation AUC

## Result

Achieved approximately 0.915 AUC on cross-validation.

## Output

Final predictions are probability scores saved in submission.csv.

