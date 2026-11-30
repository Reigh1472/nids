# Network Intrusion Detection on NSL-KDD

Multi-class intrusion detection on the NSL-KDD dataset (KDDTrain+, 125,973 records, 41 features). Compares Random Forest and Logistic Regression, and tests the effect of SMOTE oversampling on rare attack classes.

## Dataset

Attack types are grouped into 5 categories:

| Category | Records |
|---|---|
| normal | 67,343 |
| DoS | 45,927 |
| Probe | 11,656 |
| R2L | 995 |
| U2R | 52 |

## Method

- Stratified 80/20 train/test split (random_state=42): 100,778 / 25,195
- One-hot encoding of protocol_type, service, flag (122 features after encoding)
- StandardScaler fit on the training set only
- Models: Random Forest (100 trees), Logistic Regression (max_iter=1000)
- SMOTE applied to the training set only, balancing all classes to 53,874 records. The test set is untouched.

## Results

Evaluated on the held-out 20% split of KDDTrain+ (not the official KDDTest+).

Per-class recall:

| Model | DoS | Probe | R2L | U2R | normal |
|---|---|---|---|---|---|
| Random Forest | 1.000 | 0.997 | 0.975 | 0.900 | 0.999 |
| Random Forest + SMOTE | 1.000 | 0.997 | 0.980 | 0.800 | 0.999 |
| Logistic Regression | 0.998 | 0.970 | 0.849 | 0.600 | 0.990 |
| Logistic Regression + SMOTE | 0.999 | 0.988 | 0.920 | 0.800 | 0.948 |

Overall accuracy: RF 0.999, RF + SMOTE 0.999, LR 0.990, LR + SMOTE 0.970.

## Findings

- Accuracy hides rare-class failures, so per-class recall was tracked.
- Random Forest outperformed Logistic Regression on R2L (0.975 vs 0.849) and U2R (0.900 vs 0.600).
- SMOTE raised Logistic Regression recall on R2L (0.849 to 0.920) and U2R (0.600 to 0.800), but precision dropped sharply (R2L 0.768 to 0.336, U2R 0.857 to 0.054) and normal recall fell from 0.990 to 0.948.
- SMOTE had no clear effect on Random Forest.
- U2R has only 10 test samples, so one misclassified record shifts recall by 10 percentage points.

## Limitations

- The test split comes from KDDTrain+, so results are not comparable to evaluations on KDDTest+.
- Full oversampling to the majority class was used. Partial oversampling was not tested.
