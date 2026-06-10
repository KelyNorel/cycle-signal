# cycle-signal

End-to-end time-series analysis of menstrual cycle dynamics using real-world 
longitudinal data, with a focus on ovulation timing prediction — directly relevant 
to wearable-based women's health applications.

## Project Overview

This project analyzes physiological and cycle-level data from 159 subjects across 
1,665 menstrual cycles to characterize cycle variability and build predictive models 
for ovulation timing.

## Key Questions

- How does cycle length relate to ovulation timing across individuals?
- What cycle-level features best predict the estimated day of ovulation?
- How stable is ovulation timing within a subject across multiple cycles?

## Dataset

**Marquette University Natural Family Planning (NFP) Dataset**  
Fehring, R.J. (2012). Menstrual Cycle Data. e-Publications@Marquette.  
https://epublications.marquette.edu/data_nfp/7/

- 1,665 cycles from 159 subjects
- Up to 45 cycles per subject (mean: 10.5)
- Variables include: cycle length, estimated day of ovulation, luteal phase length,
  menses duration, bleeding intensity, and fertility window metrics

> Data is not included in this repository. Download the CSV from the link above
> and place it at `data/raw/cycles.csv`.

## Project Structure
```
cycle-signal/
├── data/
│   ├── raw/          # Original dataset (not tracked by git)
│   └── processed/    # Cleaned datasets (not tracked by git)
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_modeling.ipynb
├── src/              # Reusable helper functions
├── outputs/
│   ├── figures/
│   └── models/
├── requirements.txt
└── README.md
```
## Notebooks

| Notebook | Description |
|---|---|
| `01_data_exploration` | Data loading, cleaning, and exploratory analysis |
| `02_feature_engineering` | Longitudinal feature construction, rolling statistics |
| `03_modeling` | Ovulation timing prediction: baseline → Random Forest → XGBoost |

## Setup

```bash
git clone https://github.com/KelyNorel/cycle-signal.git
cd cycle-signal
pyenv activate cycle-signal
pip install -r requirements.txt
```

## Methods

- Time-series preprocessing and missing data handling for longitudinal wearable-style data
- Subject-level feature engineering: rolling cycle statistics, phase length variability
- 5-fold GroupKFold cross-validation to prevent data leakage across subjects
- Model comparison: Linear Regression, Ridge, Random Forest, XGBoost

## Key Findings
![Distributions](outputs/figures/key_variables_distribution.png)

- **Bimodal EDO distribution** explained by cycle length subpopulations: short/normal 
  cycles (≤30 days) ovulate around day 13–16; long cycles (>30 days) around day 18–20. 
  Cycle length must be accounted for in any population-level ovulation model.

- **Luteal phase is stable; follicular phase drives variability.** Mean luteal phase 
  = 13.3 days (std=2.2), consistent with clinical literature. Cycle-to-cycle 
  variability is almost entirely explained by follicular phase length.

- **Cycle irregularity is rare** in this cohort: only 4/159 subjects show high 
  cycle-to-cycle variability (std > 7 days), reflecting a relatively healthy population.

- **Data leakage detection.** Initial models showed R²≈0.97 due to cycle-end 
  features included as predictors. Redesigning to prospective-only features dropped 
  R² to 0.50 — the honest performance of a real-time prediction system.

![Coefficients](outputs/figures/lr_coefficients.png)

- **Personal history dominates ovulation timing prediction.** `rolling_mean_edo` 
  alone accounts for nearly all predictable variance (MAE=1.80 days, R²=0.491), 
  with 7 additional features providing only 0.012 days of improvement.

- **Linear model outperforms tree-based ensembles.** Random Forest and XGBoost 
  underperform Linear Regression, indicating the signal is smooth and low-dimensional. 
  Complex models offer no advantage and add unnecessary inference cost.

- **Model stabilizes after ~3 cycles.** Prediction error does not meaningfully 
  improve beyond 3 prior cycles — personalization reaches near-optimal performance 
  within the first 3 months of device use.

![Predictions](outputs/figures/predicted_vs_actual.png)

- **Final model: Linear Regression — MAE=1.79 days, R²=0.498, zero bias.** 
  Predicts ovulation timing within ~1.8 days on held-out subjects using only 
  cycle history, with no systematic over- or under-prediction.


## Limitations & Future Work

- **No continuous physiological signals.** This dataset contains cycle-level 
  summaries, not the raw wearable signals (skin temperature, HRV, respiratory rate) 
  that modern devices like Oura Ring capture at minute resolution. Continuous signals 
  would enable within-cycle prediction updates as the cycle progresses.

- **Homogeneous cohort.** Participants were recruited for a natural family planning 
  study — predominantly married, not using hormonal contraception, and actively 
  tracking fertility. This limits generalizability to broader populations including 
  irregular cycles, PCOS, perimenopause, or hormonal contraceptive users.

- **Cold-start problem unsolved.** The model requires at least 2-3 prior cycles 
  to generate meaningful predictions. A population-level prior (stratified by cycle 
  length) could improve first-cycle predictions.

- **No within-cycle features.** In a real wearable setting, temperature shift and 
  HRV changes during the current cycle could update predictions in real time — 
  something not possible with this dataset.

- **Future direction:** integrating continuous wearable signals (e.g. mcPHASES 
  dataset on PhysioNet) with longitudinal cycle history would enable a true 
  within-cycle prediction model — the architecture underlying commercial 
  women's health features.

---

**Author:** Raquel (Kely) Norel, PhD  
**Domain:** Time-Series Analysis / Women's Health / Predictive Modeling  
**Status:** ✅ Complete