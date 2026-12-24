# Evaluation Results Summary

Results recorded from `notebooks/vehicle-damage-insurance-claim-verification.ipynb` on the held-out test set (1,080 images).

## Learning-Rate Sweep (8 Epochs Each)

| Learning Rate | Val. Accuracy (Epoch 8) | Val. Loss (Epoch 8) |
| --- | --- | --- |
| `0.01` | `0.1639` | `1.7954` |
| `0.001` | `0.0269` | `1.7896` |
| **`0.0001`** *(selected)* | **`0.3120`** | **`1.6835`** |

## Overfitting Analysis (Final Training Stopped at Epoch 13)

| Metric | Training | Validation | Gap |
| --- | --- | --- | --- |
| **Accuracy** | `0.4200` | `0.3324` | `0.0876` |
| **Loss** | `1.2284` | `2.0344` | `0.8059` |

## Held-Out Test Set Metrics

| Metric | Value |
| --- | --- |
| **Test Accuracy** | `0.3546` (35.46%) |
| **Test Loss** | `1.6337` |
| **Top-2 Accuracy** | `0.5741` (57.41%) |
| **Macro Precision** | `0.44` |
| **Macro Recall** | `0.51` |
| **Macro F1-Score** | `0.37` |
| **Weighted Precision** | `0.52` |
| **Weighted Recall** | `0.35` |
| **Weighted F1-Score** | `0.34` |

## Per-Class Classification Report

| Class | Precision | Recall | F1-Score | Support |
| --- | --- | --- | --- | --- |
| `crack` | `0.04` | `0.62` | `0.08` | 26 |
| `scratch` | `0.55` | `0.10` | `0.17` | 352 |
| `tire_flat` | `0.43` | `0.85` | `0.57` | 80 |
| `dent` | `0.54` | `0.16` | `0.25` | 312 |
| `glass_shatter` | `0.61` | `0.88` | `0.72` | 178 |
| `lamp_broken` | `0.45` | `0.42` | `0.44` | 132 |
