# Machine Learning 2026

## Project Overview

This repository contains laboratory work for the Machine Learning course using the Olist Brazilian E-Commerce Public Dataset.

## Prepared by

Gaurav Agrawal  
LinkedIn: https://www.linkedin.com/in/gauravagrawal4321

## Objectives

- Understand relational datasets
- Perform Exploratory Data Analysis (EDA)
- Analyze data quality
- Build an analytical base table
- Engineer features for machine learning
- Build, evaluate, tune, and cluster machine learning models

## Project Structure

- `data/raw/` — Original dataset files
- `data/processed/` — Processed and feature-engineered datasets
- `notebooks/` — Jupyter notebooks
- `reports/` — Reports and documentation
- `figures/` — Generated plots
- `src/` — Python scripts
- `models/` — Machine learning models

## Laboratory Work

| Lab | Topic | Notebook |
|---:|---|---|
| 1 | Olist Dataset Introduction | [Lab01_Olist_Datase_Introduction.ipynb](notebooks/Lab01_Olist_Datase_Introduction.ipynb) |
| 2 | Building the Analytical Base Table | [Lab02_Building_Analytical_Base_Table.ipynb](notebooks/Lab02_Building_Analytical_Base_Table.ipynb) |
| 3 | Data Quality Assessment | [Lab_03 Data quality Assessment.ipynb](notebooks/Lab_03%20Data%20quality%20Assessment.ipynb) |
| 4 | Scikit-Learn Preprocessing and Modeling Pipeline | [Lab_4_Scikit_Learn_Preprocessing_and_Modeling_Pipeline.ipynb](notebooks/Lab_4_Scikit_Learn_Preprocessing_and_Modeling_Pipeline.ipynb) |
| 5 | Linear Regression: OLS and Gradient Descent | [Lab_05.ipynb](notebooks/Lab_05.ipynb) |
| 6 | Feature Selection and Feature Engineering | [LAB_06.ipynb](notebooks/LAB_06.ipynb) |
| 7 | Logistic Regression and Classification Metrics | [LAB_07.ipynb](notebooks/LAB_07.ipynb) |
| 8 | Logistic Regression Hyperparameter Tuning | [Lab_08.ipynb](notebooks/Lab_08.ipynb) |
| 9 | Customer Clustering with K-Means | [Lab_09.ipynb](notebooks/Lab_09.ipynb) |

### Lab Details

#### Lab 1: Olist Dataset Introduction

- Loading the dataset
- Understanding relational relationships
- Data quality analysis
- Missing-value analysis
- Exploratory Data Analysis
- Initial business understanding

#### Lab 2: Building the Analytical Base Table

- Merging Olist datasets
- Creating order-level data
- Building analytical features
- Preparing data for modeling

#### Lab 3: Data Quality Assessment

- Identifying missing values
- Detecting duplicate records
- Handling inconsistent or invalid data
- Cleaning the analytical base table

#### Lab 4: Scikit-Learn Preprocessing and Modeling Pipeline

- Using Scikit-Learn pipelines
- Preprocessing numerical and categorical features
- Building reusable modeling workflows

#### Lab 5: Linear Regression

- Ordinary Least Squares (OLS)
- Gradient descent optimization
- Comparing regression methods
- Evaluating regression performance
- Visualizing loss convergence

#### Lab 6: Feature Selection and Engineering

- Removing identifiers and leakage columns
- Creating ratio-based features
- Encoding time-based features
- Applying cyclic and logarithmic transformations
- Preparing feature-engineered datasets

#### Lab 7: Logistic Regression

- Building a binary classification model
- Handling class imbalance
- Splitting data into training and testing sets
- Evaluating accuracy, precision, recall, F1 score, and ROC-AUC
- Using cross-validation and classification curves

#### Lab 8: Hyperparameter Tuning

- Comparing L1 and L2 regularization
- Tuning logistic regression with `C` values
- Using `GridSearchCV` and stratified cross-validation
- Selecting the best model configuration

#### Lab 9: Customer Clustering

- Preparing customer-level data
- RFM-style customer analysis
- Scaling features
- Applying K-Means clustering
- Using PCA and silhouette analysis
- Visualizing customer segments

## Dataset

The Olist Brazilian E-Commerce Public Dataset is stored in `data/raw/` and is used throughout the laboratory work.

## Author

**Gaurav Agrawal**  
Roll No: 24B5022  
B.Tech CSBS (3rd Year)  
IET DAVV
