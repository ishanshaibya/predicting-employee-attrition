# Experiment log

All CV scores: 5-fold StratifiedKFold (shuffle, random_state=50), ROC-AUC, mean ± std.

| # | Model | Features | CV ROC-AUC | Public LB | Notes |
|---|---|---|---|---|---|
| 1 | DummyClassifier (prior) | none | 0.5000 ± 0.0000 | — | no-skill floor |
| 2 | Single feature (no model) | burnout_score | 0.7784 | — | scored on all rows; nothing learnt, so no CV needed |
| 3 | Single feature (no model) | engagement_score (flipped) | 0.7785 | — | tie with burnout |
| 4 | StandardScaler + LogisticRegression | 20 number columns | 0.8293 ± 0.0017 | — | default settings |
| 5 | ColumnTransformer (scale + one-hot + ordinal education) + LogisticRegression | all 27 columns | 0.8310 ± 0.0017 | 0.83267 | +0.0017 on every fold vs #4; first submission |
| 6 | OrdinalEncoder + DecisionTree (max_depth 8) | all 27 columns | 0.8211 ± 0.0015 | — | best of depths 3/5/8/12/none; no limit overfits (train 1.0, test 0.62) |
| 7 | OrdinalEncoder + RandomForest (100 trees, fully grown) | all 27 columns | 0.8225 ± 0.0018 | — | below LogReg; fully grown trees give near-0/1 votes, so coarse scores |
| 8 | OrdinalEncoder + RandomForest (100 trees, min_samples_leaf 50) | all 27 columns | 0.8310 ± 0.0016 | — | +0.0085 vs #7; ties LogReg #5 fold by fold |
| 9 | OrdinalEncoder + HistGradientBoosting (defaults) | all 27 columns | 0.8346 ± 0.0017 | — | new best; +0.0034–0.0038 on every fold vs LogReg #5 |
| 10 | OrdinalEncoder + HistGradientBoosting (native categories) | all 27 columns | 0.8346 ± 0.0016 | 0.83597 | tie with #9 on CV; submitted |
| 11 | HistGradientBoosting tuned (RandomizedSearchCV, 12 combos) | all 27 columns | 0.8352 ± 0.0016 | — | first tuning attempt, redone from #13; lr 0.05, 15 leaves, min leaf 50, l2 0.1; +0.0004–0.0007 on every fold vs #9; best–worst spread only 0.0009 |
| 12 | HistGradientBoosting tuned (GridSearchCV, 16 combos around #11) | all 27 columns | 0.8352 | 0.83648 | first tuning attempt, redone from #13; lr 0.03, 7 leaves, min leaf 100, l2 0.1; no gain over #11; winner at grid edge, but scores flat |
| 13 | HistGradientBoosting, early stopping off (2000 trees) | all 27 columns | 0.8357 ± 0.0017 | 0.83709 | settings of #12; trains on all rows (no held-out 10%); +0.0003–0.0007 on every fold vs #12; 3000 trees ties |
