# PowerCo Customer Churn Analysis

## Overview

This project was completed as part of the BCG X Data Science Job Simulation on Forage.

The objective was to investigate whether price sensitivity is the primary driver of customer churn and to develop a machine learning model for predicting churn.

## Project Workflow

1. Exploratory Data Analysis
2. Feature Engineering
3. Random Forest Modelling
4. Model Evaluation
5. Executive Business Recommendations

## Key Findings

- The customer churn rate is approximately 9.7%.
- Customer consumption variables are highly right-skewed.
- Price sensitivity alone does not fully explain customer churn.
- The Random Forest model achieved approximately 90.2% accuracy.
- Recall for churned customers was low due to class imbalance.
- Further class balancing and model optimization are recommended.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
01_PowerCo_EDA.ipynb
02_PowerCo_Feature_Engineering.ipynb
03_PowerCo_Random_Forest_Model.ipynb
README.md
requirements.txt
.gitignore