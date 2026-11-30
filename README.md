# Network Intrusion Detection on NSL-KDD

Multi-class intrusion detection on the NSL-KDD dataset (KDDTrain+, 125,973 records, 41 features). Compares Random Forest and Logistic Regression, tests how the amount of SMOTE oversampling affects rare attack classes, and evaluates on the official KDDTest+.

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
- SMOTE applied to the training set only. The test set is untouched.
  - Full SMOTE: all classes balanced to 53,874 records (default behavior)
  - Partial SMOTE: only R2L and U2R oversampled to chosen sizes

## Results

Evaluated on the held-out 20% split of KDDTrain+ (not the official KDDTest+).

Per-class recall:

| Model | DoS | Probe | R2L | U2R | normal |
|---|---|---|---|---|---|
| Random Forest | 1.000 | 0.997 | 0.975 | 0.900 | 0.999 |
| Random Forest + full SMOTE | 1.000 | 0.997 | 0.980 | 0.800 | 0.999 |
| Random Forest + partial SMOTE (R2L 5000, U2R 1000) | 1.000 | 0.996 | 0.965 | 0.900 | 0.999 |
| Logistic Regression | 0.998 | 0.970 | 0.849 | 0.600 | 0.990 |
| Logistic Regression + full SMOTE | 0.999 | 0.988 | 0.920 | 0.800 | 0.948 |
| Logistic Regression + partial SMOTE (R2L 5000, U2R 1000) | 0.998 | 0.968 | 0.930 | 0.700 | 0.983 |

Overall accuracy: RF 0.999, RF + full SMOTE 0.999, RF + partial SMOTE 0.999, LR 0.990, LR + full SMOTE 0.970, LR + partial SMOTE 0.987.

## SMOTE size sweep (Logistic Regression)

| R2L / U2R target size | R2L recall | R2L precision | U2R recall | U2R precision |
|---|---|---|---|---|
| 2000 / 200 | 0.894 | 0.672 | 0.700 | 0.875 |
| 5000 / 1000 | 0.930 | 0.567 | 0.700 | 0.333 |
| 10000 / 2000 | 0.940 | 0.505 | 0.700 | 0.233 |
| 20000 / 5000 | 0.970 | 0.420 | 0.700 | 0.106 |

## Official KDDTest+ evaluation (Random Forest, binary)

Random Forest (100 trees) trained on the full KDDTrain+ (125,973 records), evaluated on the official KDDTest+ (22,544 records). The 5 predicted categories were merged into normal / attack, because the Zenodo KDDTest+ labels are binary.

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| attack | 0.969 | 0.611 | 0.749 | 12,833 |
| normal | 0.654 | 0.974 | 0.783 | 9,711 |

Overall accuracy: 0.767.

Confusion matrix (rows: actual, columns: predicted):

| | predicted normal | predicted attack |
|---|---|---|
| actual normal | 9,456 | 255 |
| actual attack | 4,992 | 7,841 |

## Findings

- Accuracy hides rare-class failures, so per-class recall was tracked.
- Random Forest outperformed Logistic Regression on R2L (0.975 vs 0.849) and U2R (0.900 vs 0.600).
- Full SMOTE raised Logistic Regression recall on R2L (0.849 to 0.920) and U2R (0.600 to 0.800), but precision dropped sharply (R2L 0.768 to 0.336, U2R 0.857 to 0.054) and normal recall fell from 0.990 to 0.948.
- Partial SMOTE gave a middle ground for Logistic Regression: R2L recall 0.930 with precision 0.567, and normal recall 0.983.
- In the size sweep, larger oversampling raised R2L recall (0.894 to 0.970) while lowering its precision (0.672 to 0.420). U2R recall stayed at 0.700 while its precision fell from 0.875 to 0.106.
- SMOTE had no clear effect on Random Forest, in either the full or partial setting.
- U2R has only 10 test samples, so one misclassified record shifts recall by 10 percentage points.
- On the official KDDTest+, accuracy dropped from 0.999 (internal split) to 0.767. The model rarely raised false alarms (255 of 9,711 normal records) but missed 4,992 of 12,833 attacks (attack recall 0.611).
- The internal split and KDDTest+ results are not comparable. The internal split shares its distribution with the training data, while KDDTest+ has a different class distribution.

## Limitations

- The internal split comes from KDDTrain+, so its results are not comparable to evaluations on KDDTest+.
- Oversampling sizes were chosen by comparing results on the same internal test split, so the reported scores may be optimistic.
- Each configuration was run once with a single random seed.
- The official KDDTest+ evaluation covers Random Forest only, in binary form. SMOTE and Logistic Regression were not evaluated on KDDTest+.
