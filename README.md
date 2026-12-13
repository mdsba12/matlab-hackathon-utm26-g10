# UTM MathWorks Hackathon 2026: ICU diabetes prediction

Team: [team name] · Team number: [number]

A MATLAB classifier that estimates whether an ICU patient has diabetes mellitus (`diabetes_mellitus`), using the WiDS Datathon 2021 data (from MIT GOSSIS). We compare several models, evaluate on held-out labelled data, and check the model's reasoning with explainable AI (XAI).

## (a) File to run first

`main.m`, in the project root. Open it in MATLAB (desktop or MATLAB Online) and press **Run**, or type `main` in the Command Window. Expected run time is about 10 to 15 minutes. For a quick test, set `cfg.quick = true` at the top of `main.m`.

## (b) Required toolboxes

- MATLAB R2024a or later
- Statistics and Machine Learning Toolbox (`cvpartition`, `fitclinear`, `fitcensemble`, `fitctree`, `fitcnet`, `perfcurve`, `confusionchart`, `shapley`, `glmfit`)

No other toolboxes are needed. Check with `ver` in the Command Window.

## (c) Where the dataset goes

Put the three WiDS CSV files in a `data/` folder next to `main.m`, with exactly these names:

```
project/
├── main.m
├── README.md
├── data/
│   ├── TrainingWiDS2021.csv
│   ├── UnlabeledWiDS2021.csv
│   └── SolutionTemplateWiDS2021.csv
└── results/          (created automatically by main.m)
```

The data is not included in this repository. It comes from the WiDS Datathon 2021 and the MathWorks hackathon starter materials. `main.m` stops with a clear message if a file is missing.

## Method

1. **Split first.** A stratified 80/20 split sets aside a held-out test set (26,031 rows) before any preprocessing. It is not used until step 5.
2. **Prepare the data** (all statistics learned from the 80% training part only):
   - Identifiers dropped: `encounter_id`, `hospital_id`, `icu_id` and the unnamed index column.
   - Physiologically impossible values set to missing (age, BMI, height, weight, heart rate, blood pressure, respiratory rate, temperature, SpO2).
   - Columns that are constant or more than 50% missing are dropped (76 columns).
   - Missingness flags (`*_isna`) for columns with at least 5% missing, because a lab not being ordered can itself carry information.
   - Median imputation, one-hot encoding (rare categories grouped), and standardisation.
   - Six clinical features added: glucose swing, glucose acuity ratio, BUN/creatinine ratio, BUN/albumin ratio, shock index, creatinine range.
   - Result: 190 model features.
3. **Compare models** on an inner validation split (20% of the training part). 13 settings across five model families, each logged to `results/iterations.csv`:
   - Logistic regression with ridge penalty (`fitclinear`), four penalty strengths. Linear baseline.
   - LogitBoost ensemble (`fitcensemble`), 50 and 150 cycles, plus a deeper-tree version (63 splits).
   - RUSBoost ensemble (`fitcensemble`), 50 and 150 cycles. Undersamples the majority class for the roughly 4:1 class imbalance.
   - Decision tree (`fitctree`), 20 and 100 splits.
   - Neural network (`fitcnet`), layers [32] and [64 32].
   - Not used: Naive Bayes (fails on constant one-hot columns), SVM (too slow on about 100,000 rows), k-nearest neighbours (weak on mixed clinical features).
4. **Select the final model** by highest validation PR-AUC, because the positive class is only 21.6% and PR-AUC is not inflated by the many negatives. The decision threshold maximises F2 on validation data, which favours finding patients with diabetes over avoiding false alarms. The threshold search runs over score quantiles, because boosted-model scores are compressed.
5. **Evaluate once** on the held-out test set. Raw scores are converted to probabilities with Platt calibration fitted on validation data, which does not change AUROC or PR-AUC.
6. **Explain the model** with XAI (below), using validation data only.
7. **Write the submission file** `results/submission.csv` (`encounter_id`, `diabetes_mellitus` probability), in the order of the solution template.

## Validation results (13 settings)

| Model family | Best setting | Validation PR-AUC | Validation AUROC |
|---|---|---|---|
| LogitBoost, deeper trees | 63 splits, 150 cycles | 0.604 | 0.849 |
| LogitBoost | 150 cycles | 0.592 | 0.844 |
| Neural network | layers [32] | 0.577 | 0.840 |
| Logistic regression (ridge) | lambda = 0.01 | 0.546 | 0.824 |
| RUSBoost | 150 cycles | 0.540 | 0.817 |
| Decision tree | 100 splits | 0.523 | 0.799 |

The deeper-tree LogitBoost is selected. All 13 runs are in `results/iterations.csv`.

## Held-out test results

Filled from `results/metrics.txt` after running. Test-set values only.

| Metric | Held-out test |
|---|---|
| Model selected | LogitBoost, deeper trees (63 splits), 150 cycles |
| AUROC | [fill] |
| PR-AUC | [fill] |
| Sensitivity | [fill] |
| Specificity | [fill] |
| PPV | [fill] |
| F2 | [fill] |
| Confusion matrix [TN FP; FN TP] | [fill] |

The class balance is 21.6% positive, so a model that always says "no diabetes" would reach about 78% accuracy. We therefore report the confusion matrix, PR-AUC, sensitivity, specificity and F2, not accuracy alone.

## Explainable AI (XAI)

Accuracy-type metrics show how often the model is right. XAI checks that it is right for sensible reasons. All XAI uses validation data only.

1. **Permutation importance:** shuffle one feature and measure the PR-AUC lost. Top features in our run: `d1_glucose_max`, `glucose_swing`, `arf_apache`, `bmi`, `age`, `d1_platelets_min`, `glucose_apache`. This matches clinical expectation, and no identifier columns appear, so there is no sign of leakage.
2. **Partial dependence:** how average predicted risk changes with the top numeric features, in original units.
3. **Deletion test (faithfulness):** remove the top-ranked features versus random features. A faithful ranking hurts PR-AUC more.
4. **Failure cases:** occlusion explanations for the most confident false negative and false positive.
5. **Shapley values:** one correctly flagged patient (best effort: skipped with a message if the step errors).

## Figures in `results/`

| File | Content |
|---|---|
| `confusion_matrix.png`, `confusion_matrix_normalized.png` | Held-out test, counts and shares of each true class |
| `roc_curve.png`, `pr_curve.png` | Held-out test |
| `threshold_curve.png` | Held-out test: F2, precision and recall against the threshold |
| `roc_by_family.png` | Validation ROC, best setting per model family |
| `learning_curve.png` | PR-AUC against training size (validation and training) |
| `boosting_curve.png` | Validation deviance against boosting cycles |
| `feature_importance.png`, `permutation_importance.csv` | XAI: permutation importance |
| `pdp_top_features.png` | XAI: partial dependence |
| `deletion_test.png` | XAI: faithfulness check |
| `failure_false_negative.png`, `failure_false_positive.png` | XAI: failure cases |
| `shapley_example.png`, `feature_index.csv` | XAI: one patient (labels x1, x2, ... map to `feature_index.csv`) |
| `iterations.csv`, `metrics.txt`, `submission.csv` | Model comparison, final metrics, predictions |

## Limitations

- **Stress hyperglycaemia (main limitation).** ICU glucose rises with sepsis, trauma and corticosteroids, so a high glucose can reflect acute illness rather than diabetes. Glucose features are the model's top drivers, and the dataset has no HbA1c to separate chronic diabetes from acute stress. Some false alarms are therefore expected.
- **Label quality.** The label is a recorded diagnosis, not a value confirmed by a lab test in this work.
- **Between-hospital calibration.** The data come from several hospitals with different workflows. One random held-out split does not show that predicted probabilities are calibrated at each site.
- **Unit bounds.** Impossible-value rules are applied only to variables with clear units. Laboratory values are not bounded.

## AI tools disclosure

| Tool | Used for | How the team verified it |
|---|---|---|
| Claude (Anthropic) | Drafting and revising `main.m`, this README and the slides; research on explainable AI methods | The team ran `main.m` in MATLAB, fixed the errors that appeared, checked each step against MathWorks documentation, and checked every number in the slides against `results/metrics.txt` and `results/iterations.csv` |
| Gemini | Research on methods | Checked each step against MathWorks documentation, and checked every number in the slides against `results/metrics.txt` and `results/iterations.csv` |

The organisers' notice said to check with them before using AI tools and also that AI tools are allowed with a note in the README. [Confirm with the organisers and note their answer here.]

## References

- Lundberg and Lee (2017). A unified approach to interpreting model predictions. NeurIPS.
- Ribeiro, Singh and Guestrin (2016). "Why should I trust you?" Explaining the predictions of any classifier. KDD.
- Friedman (2001). Greedy function approximation: a gradient boosting machine. Annals of Statistics.
- Breiman (2001). Random forests. Machine Learning.
- Friedman, Hastie and Tibshirani (2000). Additive logistic regression: a statistical view of boosting. Annals of Statistics.
- Seiffert et al. (2010). RUSBoost: a hybrid approach to alleviating class imbalance. IEEE Transactions on Systems, Man, and Cybernetics, Part A.
- Saito and Rehmsmeier (2015). The precision-recall plot is more informative than the ROC plot on imbalanced datasets. PLoS ONE.
- Dungan, Braithwaite and Preiser (2009). Stress hyperglycaemia. The Lancet.
- Raffa et al. (2022). Global Open Source Severity of Illness Score (GOSSIS). Critical Care Medicine.
- WiDS Datathon 2021 dataset and data dictionary; MathWorks documentation for `fitcensemble`, `fitclinear`, `fitctree`, `fitcnet`, `perfcurve`, `confusionchart` and `shapley`.
