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
| 14 | #13 + 5,000 original rows (training folds only) + is_original flag | 27 columns + flag | 0.8357 ± 0.0017 | — | tie with #13 on every fold (−0.0001 to +0.0001); not submitted |
| 15 | #13 + 27 smoothed leave-rate columns from the original data (m=10) | 27 + 27 rate columns | 0.8356 ± 0.0017 | — | tie with #13 (0 on 4 folds, −0.0002 on 1); not submitted; original data adds nothing as rows or rates |
| 16 | CatBoost (defaults: 1000 trees, depth 6), native text columns | all 27 columns | 0.8347 ± 0.0017 | — | −0.0008 to −0.0012 on every fold vs #13; level with default HGB #9; not submitted; candidate ensemble member |
| 17 | Blend: 0.7 × #13 + 0.3 × CatBoost #16 (weight chosen on out-of-fold predictions) | all 27 columns | 0.8359 ± 0.0017 | 0.83735 | +0.0002–0.0003 on every fold vs #13; best weight range 0.6–0.8 is flat |
| 18 | Hill-climbing blend of #13, CatBoost #16 and logistic regression #5 | all 27 columns | 0.8359 ± 0.0017 | — | weights 2/3 HGB, 1/3 CatBoost, 0 logistic regression; same as #17; not submitted |
| 19 | CatBoost strong (3000 trees, lr 0.03), native text columns | all 27 columns | 0.8358 ± 0.0017 | — | +0.0011 vs CatBoost defaults #16; +0.0001 vs #13; not submitted; blend member |
| 20 | LightGBM (2000 trees, lr 0.03, 15 leaves, min child 100, row/column subsampling) | all 27 columns | 0.8358 ± 0.0017 | — | tie with #19; not submitted; weight 0 in blend #22 |
| 21 | XGBoost (2000 trees, lr 0.03, depth 4, min child weight 10, row/column subsampling) | all 27 columns | 0.8360 ± 0.0017 | — | new best single model, +0.0003 vs #13; not submitted; blend member |
| 22 | Hill-climbing blend of all six members (#5, #13, #16, #19, #20, #21) | all 27 columns | 0.8362 ± 0.0017 | 0.83757 | weights 1/3 each for #13, #19, #21; others 0; +0.0004–0.0005 on every fold vs #13, +0.0003 vs #17 |
| 23 | XGBoost (settings of #21) + per-value rate columns (TargetEncoder, m=20, inner 5 folds) + count columns | 27 raw + 27 rate + 20 count | 0.8362 ± 0.0017 | — | new best single model; +0.0001 to +0.0004 on every fold vs #21; not submitted |
| 24 | Logistic regression on per-value rate columns (log-odds) + log counts | 27 rate + 20 count | 0.8338 ± 0.0016 | — | +0.0028 vs logistic regression #5; below the trees; blend member candidate |
| 25 | Hill-climbing blend of eight members (#22's six + #23 + #24) | all | 0.8365 ± 0.0017 | 0.83803 | weights 1/2 #23, 1/4 #19, 1/4 #21; others 0; +0.0003 vs #22, +0.0007 to +0.0009 on every fold vs #13 |
| 26 | Logistic regression stack of the same eight members (log-odds, C=1) | all | 0.8365 ± 0.0017 | — | tie with #25 (0.0000 to +0.0001 per fold); not submitted; #24 gets weight 0.19 here |
| 27 | CatBoost strong (settings of #19) + per-value rate columns + count columns | 27 raw + 27 rate + 20 count | 0.8362 ± 0.0017 | — | +0.0003 to +0.0005 on every fold vs #19; not submitted; blend member |
| 28 | LightGBM (settings of #20) + per-value rate columns + count columns | 27 raw + 27 rate + 20 count | 0.8361 ± 0.0017 | — | +0.0001 to +0.0005 on every fold vs #20; not submitted |
| 29 | Hill-climbing blend of ten members (#25's eight + #27 + #28) | all | 0.8366 ± 0.0017 | 0.83805 | weights 1/3 each for #27, #23, #21; others 0; +0.0001 on 2 folds, 0 on 3 vs #25 (near tie) |
| 30 | Logistic regression stack of the same ten members (C=1) | all | 0.8366 ± 0.0017 | — | tie with #29; not submitted |
| 31 | LightGBM per-value (#28) + 45 pair-rate columns (pairs of the 10 strongest columns) | 27 raw + 72 rate + 20 count | 0.8356 ± 0.0018 | — | −0.0004 to −0.0008 on every fold vs #28; rare combinations give noisy rates; not submitted |
| 32 | Hill-climbing blend of eleven members (#29's ten + #31) | all | 0.8366 ± 0.0017 | 0.83810 | weights 1/4 #23, 1/4 #27, 1/8 each #19, #21, #28, #31; 0 to +0.0002 per fold vs #29 (0.83664 vs 0.83659); best public LB, +0.00005 vs #29 |
| 33 | Logistic regression stack of the same eleven members (C=1) | all | 0.8366 ± 0.0017 | — | tie with #32; not submitted |
| 34 | MLP (PyTorch, 2 layers 256/128, SiLU, dropout 0.2; early stopping on 10% of training rows) | 20 quantile-normal numbers + one-hot text + flag | 0.8315 ± 0.0017 | — | just above logistic regression #5 (+0.0005); weight 0 in blend; best epochs 4–12, so the learning rate barely decays |
| 35 | MLP with per-value embeddings (8 numbers per value, values seen < 20 times share one code) + 20 quantile-normal numbers; 6 epochs, one-cycle learning rate, weight decay 5e-2, dropout 0.3; no early stopping | 27 embedded + 20 numbers | 0.8323 ± 0.0018 | — | +0.0008 vs #34; settings chosen on pile 1 (0.8344–0.8357 across 10 tries); hill-climbing weight 0 |
| 36 | Logistic regression stack of #32's eleven members + #34 + #35 (C=1) | all | 0.8367 ± 0.0017 | — | +0.00003 vs the same stack without networks (0.83663 → 0.83666; 0 to +0.00005 per fold): too small to trust; not submitted |
| 37 | #35 averaged over 5 seeds (50–54) per pile | 27 embedded + 20 numbers | 0.8342 ± 0.0017 | — | +0.0017 to +0.0021 on every fold vs #35; best neural network so far, still about 0.002 below the trees |
| 38 | Hill-climbing blend of #32's eleven members + #34, #35, #37 | all | 0.8367 ± 0.0017 | — | #37 gets weight 1/14; 0.83664 → 0.83666 (−0.00000 to +0.00003 per fold): too small to trust; stack with the networks also +0.00003; not submitted |
| 39 | #37 + per-value rate columns (TargetEncoder, m=20, inner 5 folds) + count columns as extra inputs; 5 seeds | 27 embedded + 20 numbers + 27 rates + 20 counts | 0.8349 ± 0.0017 | — | +0.0005 to +0.0009 on every fold vs #37; best neural network; about 0.0013 below XGBoost per-value #23 |
| 40 | Hill-climbing blend of #32's eleven members + #34, #35, #37, #39 | all | 0.8367 ± 0.0017 | 0.83812 | #39 gets weight 1/9; 0.83664 → 0.83667 (0 to +0.0001 per fold, none worse); stack with the networks 0.83668 (0 to +0.00011 per fold) |
