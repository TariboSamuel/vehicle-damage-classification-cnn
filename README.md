# Vehicle Damage Classification (CNN)

A custom Convolutional Neural Network (CNN) for automated multi-class vehicle damage classification to support insurance claim verification.

## Project Overview

This project classifies vehicle damage images into six categories commonly encountered in insurance assessments:
- `0` — **crack**: Surface fractures on lights or body panels
- `1` — **scratch**: Linear abrasions on paintwork
- `2` — **tire_flat**: Deflated or damaged tires
- `3` — **dent**: Depressions in vehicle bodywork
- `4` — **glass_shatter**: Fractured or broken windows and windshields
- `5` — **lamp_broken**: Smashed or non-functional headlights/taillights

The notebook [notebooks/vehicle-damage-insurance-claim-verification.ipynb](notebooks/vehicle-damage-insurance-claim-verification.ipynb) covers data ingestion, stratified splitting, class-imbalance analysis, data augmentation, custom 3-block CNN design, learning-rate hyperparameter tuning, class-weighted training, overfitting analysis, and held-out test evaluation.

## Repository Structure

```text
vehicle-damage-classification-cnn/
├── README.md
├── notebooks/
│   └── vehicle-damage-insurance-claim-verification.ipynb
├── requirements.txt
├── results/
│   └── evaluation-results/
│       └── evaluation-summary.md
└── LICENSE
```

## Dataset

- **Source**: [Vehicle Damage Insurance Verification Dataset (Kaggle)](https://www.kaggle.com/datasets/sudhanshu2198/ripik-hackfest/data)
- **Total Images**: 7,200 (`128 × 128` RGB input size)
- **Splits**: Stratified 70% train (5,040) / 15% validation (1,080) / 15% test (1,080)
- **Training Augmentation**: Rotation (`20°`), width/height shifts (`0.1`), shear (`0.1`), zoom (`0.1`), horizontal flip, rescaled to `[0, 1]`

## Model Architecture & Training

- **Architecture**: 3 convolutional blocks (`Conv2D` 32 → 64 → 128 filters, `3 × 3` kernels, ReLU, `MaxPooling2D`, `BatchNormalization`, `Dropout(0.25)`), followed by `Flatten`, `Dense(64, activation='relu')`, `Dropout(0.50)`, and `Dense(6, activation='softmax')`.
- **Optimisation**: `Adam(learning_rate=0.0001)` selected via an empirical 3-point learning-rate sweep (`0.01`, `0.001`, `0.0001`).
- **Imbalance Handling**: Inverse-frequency class weights (`crack`: `7.0000`, `tire_flat`: `2.2460`, `lamp_broken`: `1.3614`, `glass_shatter`: `1.0120`, `dent`: `0.5773`, `scratch`: `0.5109`).
- **Callbacks**: `EarlyStopping(monitor='val_loss', patience=5, restore_best_weights=True)`, `ReduceLROnPlateau(factor=0.2, patience=3)`.

## Key Results (Held-Out Test Set: 1,080 Images)

- **Test Accuracy**: `35.46%` (random-chance baseline: `16.7%`)
- **Top-2 Accuracy**: `57.41%`
- **Macro F1-Score**: `0.37` | **Weighted F1-Score**: `0.34`
- **Strongest Classes**: `glass_shatter` (F1 = `0.72`, recall = `0.88`) and `tire_flat` (F1 = `0.57`, recall = `0.85`).

See [results/evaluation-results/evaluation-summary.md](results/evaluation-results/evaluation-summary.md) for the full metrics, learning-rate sweep, and per-class breakdown.

## Getting Started

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run `notebooks/vehicle-damage-insurance-claim-verification.ipynb` in Jupyter, Google Colab, or Kaggle (downloads the dataset via `kagglehub`).

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
