# Predicting Employee Attrition

Predicting the probability that an employee will leave their company, for the Kaggle competition [Predicting Employee Attrition](https://www.kaggle.com/competitions/playground-series-s6e12) (Playground Series, Season 6, Episode 12).

**Status:** in progress (competition ends 31 December 2026)

## The problem

- **Task:** binary classification. For each employee in the test set, predict the probability that they leave (the `attrition` column).
- **Metric:** ROC-AUC. 1.0 means a perfect ranking; 0.5 means random guessing.
- **Data:** synthetic HR data that Kaggle generated from the public "Employee Attrition & HR Analytics 2026" dataset. The training set has 699,689 employees and 27 features; 17.8% of them left.

## What the data shows

Full analysis: [notebooks/01_eda.ipynb](notebooks/01_eda.ipynb)

![Share of employees who left, for 7 key features](images/key_features.png)

![Share of employees who left, for 8 more features](images/more_features.png)

![Correlation between number features and leaving](images/correlation_heatmap.png)

- **Workload and wellbeing matter most.** Leaving rises sharply with burnout (1.7% → 51.8%) and overtime (6.8% → 38.2%), and falls sharply with engagement (52.2% → 1.6%), manager support, work-life balance and performance rating.
- **The size of a pay rise matters more than pay itself.** 32.8% of employees with the smallest raises left, against 9.6% with the largest; income alone has a weaker effect (21.1% → 14.2%).
- **Remote workers leave least** (11.3%, against 23.8% onsite). Among people who do commute, longer commutes still go with more leaving.
- **Some features barely matter on their own:** department, marital status, education and use of AI tools all stay within 1.5 points of the overall rate.
- **Some features overlap.** Age, job level, income and years of experience move together (correlations 0.56–0.82), and so do the wellbeing measures (burnout, overtime, work-life balance, engagement).
- These are associations, not causes.

## Plan

- Validate every model with the same 5-fold stratified cross-validation, and report the mean and standard deviation of ROC-AUC.
- Start with simple baselines, and keep a more complex model only if it beats the previous best on cross-validation.
- Do all preprocessing inside scikit-learn pipelines, so nothing leaks from the validation folds.

## Results

| Model | CV ROC-AUC | Public LB |
|---|---|---|
| Dummy (same prediction for everyone) | 0.5000 | — |
| Burnout score alone (no model) | 0.7784 | — |
| Logistic regression, number columns | 0.8293 ± 0.0017 | — |
| Logistic regression, all columns | 0.8310 ± 0.0017 | 0.83267 |
| Decision tree (depth 8) | 0.8211 ± 0.0015 | — |
| Random forest (at least 50 employees per leaf) | 0.8310 ± 0.0016 | — |
| Gradient boosting (HistGradientBoosting, defaults) | 0.8346 ± 0.0016 | 0.83597 |
| Gradient boosting, tuned | 0.8352 | 0.83648 |
| Gradient boosting, tuned, early stopping off (2000 trees) | 0.8357 ± 0.0017 | 0.83709 |
| Blend: 0.7 × gradient boosting + 0.3 × CatBoost | 0.8359 ± 0.0017 | 0.83735 |
| XGBoost (2000 trees) | 0.8360 ± 0.0017 | — |
| Blend: gradient boosting + CatBoost + XGBoost (hill climbing) | 0.8362 ± 0.0017 | 0.83757 |
| XGBoost + per-value leave-rate and count features | 0.8362 ± 0.0017 | — |
| CatBoost + per-value leave-rate and count features | 0.8362 ± 0.0017 | — |
| Blend, adding per-value XGBoost | 0.8365 ± 0.0017 | 0.83803 |
| Blend, adding per-value CatBoost and LightGBM | 0.8366 ± 0.0017 | 0.83805 |
| Blend of 11 models, adding a LightGBM with pair features | 0.8366 ± 0.0017 | 0.83810 |
| Neural network (MLP) on the raw columns | 0.8315 ± 0.0017 | — |
| Neural network with per-value embeddings, average of 5 seeds | 0.8342 ± 0.0017 | — |
| Neural network, adding per-value leave-rate and count features | 0.8349 ± 0.0017 | — |
| Blend of 12 models, adding the neural network | 0.8367 ± 0.0017 | 0.83812 |

Full log: [experiments.md](experiments.md)

**What moved the score:** gradient boosting over simpler models, small trees with more of them, giving each exact value of a column its own leave rate (per-value features), and blending models that are built differently (XGBoost, CatBoost, LightGBM). **What did not:** deep trees, the original 5,000-row dataset (as extra rows or as features), logistic regression in the blends, and pairs of columns as features (worse on their own; they only help a little inside the blend). By the end, each new boosting model added only about 0.0001. A neural network (PyTorch) with per-value embeddings, averaged over 5 seeds, reached 0.8349 and earns a share of the final blend, but adds only about 0.00003.

## How to run

1. Create the environment:
   ```
   conda create -n attrition python=3.11
   conda activate attrition
   pip install -r requirements.txt
   ```
   For notebook 05 on an NVIDIA GPU, install the GPU build of PyTorch instead of the default one:
   ```
   pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
   ```
2. Download the competition data from Kaggle and place `train.csv`, `test.csv` and `sample_submission.csv` in a `data/` folder.
3. For notebook 03 only (experiments #14–15), download the original "Employee Attrition & HR Analytics 2026" dataset and save it as `data/original/employee_attrition_hr_2026.csv`.
4. Run the notebooks in order, from the `notebooks/` folder: `01_eda` → `02_baselines` → `03_trees` → `04_ensemble` → `05_neural_net`. Notebooks 04 and 05 read the predictions saved in `preds/` by the notebooks before them; submission files are written to `submissions/`. On a 16-thread laptop CPU, 01 and 02 take minutes, 03 about 2 hours and 04 about 5 hours (mostly CatBoost); 05 takes about 20 minutes on a laptop GPU (RTX 3050).