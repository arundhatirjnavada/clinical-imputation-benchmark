# Clinical Imputation Benchmark

## Overview

Missing data is a fundamental challenge in clinical machine learning. This project provides a systematic benchmark of imputation strategies under realistic missingness settings.

We simulate:

* **MCAR** (Missing Completely At Random)
* **MNAR** (Missing Not At Random)

and evaluate their impact on predictive performance and calibration.

---

## Key Contributions

* Comparison of **6 imputation methods**

  * Mean, Median, KNN, MICE, MissForest, Zero
* Evaluation under **MCAR and MNAR**
* **Missingness indicator ablation study**
* **Calibration analysis**
* Multiple runs with **mean ± std reporting**

---

## Experimental Setup

### Models

* Logistic Regression (LR)
* Random Forest (RF)
* XGBoost (XGB)

### Missingness Simulation

* **MCAR**: uniform random masking
* **MNAR**: value-dependent masking

### Missing Rates

* 0%, 30%, 70%

### Metrics

* **AUROC** — discrimination
* **AUPRC** — class imbalance performance
* **Brier Score** — calibration

---

## Key Findings

* MissForest performs best at high missingness
* MNAR significantly degrades performance
* Missingness indicators improve results under MNAR
* Calibration varies across models and imputers

---

## Project Structure

```text
clinical-imputation-benchmark/
│
├── notebooks/
│   └── pipeline.ipynb
│
├── results/
│   └── summary_results.csv
│
├── figures/
│   ├── fig_calibration.pdf
│   └── fig_ablation_indicator.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## How to Run

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Launch notebook

```bash
jupyter notebook notebooks/pipeline.ipynb
```

### 3. Run all cells

This will:

* run experiments
* save results to `results/`
* save figures to `figures/`

---

## Data

Expected files:

* `patient.csv`
* `vitalPeriodic.csv`
* `lab.csv`

Due to privacy constraints, datasets are not included.

---

## Reproducibility

* Fixed random seed (`SEED = 42`)
* Multiple runs (`N_RUNS = 5`)

---

## Future Work

* Add deep learning imputers (e.g., GAIN)
* Extend to temporal models
* External validation

---

## License

Research and educational use only.
