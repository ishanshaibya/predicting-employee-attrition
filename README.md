# Predicting Employee Attrition

Predicting the probability that an employee will leave their company, for the Kaggle competition [Predicting Employee Attrition](https://www.kaggle.com/competitions/playground-series-s6e12) (Playground Series, Season 6, Episode 12).

**Status:** in progress (competition ends 31 December 2026)

## The problem

- **Task:** binary classification. For each employee in the test set, predict the probability that they leave (the `attrition` column).
- **Metric:** ROC-AUC. 1.0 means a perfect ranking; 0.5 means random guessing.
- **Data:** synthetic HR data that Kaggle generated from the public "Employee Attrition & HR Analytics 2026" dataset.

## Plan

- Validate every model with the same 5-fold stratified cross-validation, and report the mean and standard deviation of ROC-AUC.
- Start with simple baselines, and keep a more complex model only if it beats the previous best on cross-validation.
- Do all preprocessing inside scikit-learn pipelines, so nothing leaks from the validation folds.

## Results

Added as experiments are completed.

## How to run

1. Create the environment:
   ```
   conda create -n attrition python=3.11
   conda activate attrition
   pip install -r requirements.txt
   ```
2. Download the competition data from Kaggle and place `train.csv`, `test.csv` and `sample_submission.csv` in a `data/` folder.