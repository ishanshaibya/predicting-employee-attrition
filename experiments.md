# Experiment log

All CV scores: 5-fold StratifiedKFold (shuffle, random_state=50), ROC-AUC, mean ± std.

| # | Model | Features | CV ROC-AUC | Public LB | Notes |
|---|---|---|---|---|---|
| 1 | DummyClassifier (prior) | none | 0.5000 ± 0.0000 | — | no-skill floor |
| 2 | Single feature (no model) | burnout_score | 0.7784 | — | scored on all rows; nothing learnt, so no CV needed |
| 3 | Single feature (no model) | engagement_score (flipped) | 0.7785 | — | tie with burnout |
| 4 | StandardScaler + LogisticRegression | 20 number columns | 0.8293 ± 0.0017 | — | default settings |
| 5 | ColumnTransformer (scale + one-hot + ordinal education) + LogisticRegression | all 27 columns | 0.8310 ± 0.0017 | 0.83267 | +0.0017 on every fold vs #4; first submission |