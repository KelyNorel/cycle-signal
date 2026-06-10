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
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Methods

- Time-series preprocessing and missing data handling for longitudinal wearable-style data
- Subject-level feature engineering: rolling cycle statistics, phase length variability
- Leave-one-subject-out cross-validation to prevent data leakage
- Model interpretability with SHAP values

## Key Findings
- **Bimodal EDO distribution** explained by cycle length subpopulations: short/normal 
  cycles (≤30 days) ovulate around day 13–16; long cycles (>30 days) around day 18–20. 
  Cycle length is a strong predictor of ovulation timing.
- **Cycle irregularity is rare** in this cohort: only 4/159 subjects show high 
  cycle-to-cycle variability (std > 7 days), reflecting a relatively healthy population.
- **Luteal phase is stable** across subjects (mean 13.3 days, std 2.2), consistent 
  with clinical literature. Most variability in cycle length comes from the follicular phase.



> Updated as analysis progresses.