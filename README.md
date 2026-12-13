# IRF Quality Benchmarking & Suppression Risk Predictor

## Business Problem
CMS requires Inpatient Rehabilitation Facilities (IRFs) to report 4/4 quality measures
each cycle. Facilities at risk of suppression risk a payment reduction and drop out of
the referral pool. This project predicts which facilities are at highest risk based on
their current measure performance, so network operations can prioritize outreach.

## Data
Three CMS tables (single snapshot):
- `raw/measure_reference.csv` — measure metadata
- `raw/irf_facility_scorecard.csv` — raw facility-level measure values
- `raw/irf_composite_index.csv` — derived composite scores and benchmark status

260 facilities across 10 CMS regions.

## Methodology
- **Target:** `high_risk = 1` when a facility has ≥2 negative scores (proxy for
  suppression risk; 8 of 260 facilities qualify).
- **Features used:** four raw performance measures — pressure ulcer SIR, falls SIR,
  discharge-to-community rate, potentially preventable readmission rate.
- **Models:** Logistic Regression (baseline) and Random Forest (final).
- **Evaluation:** holdout AUC and 5-fold cross-validated AUC.
- **Explainability:** SHAP summary plot.

### Important modeling note: target leakage
Initial runs produced AUC = 1.0 because the composite score, benchmark flags, and
per-measure issue flags are mathematically derived from the same raw scores that define
the target. I removed all derived features and trained on the four raw performance
measures only. Final honest performance:

- Random Forest holdout AUC: **[fill from model_report.txt]**
- 5-fold CV AUC: **[fill from model_report.txt]**

## Deliverables
- `src/features.py` — feature engineering
- `src/train.py` — model training and evaluation
- `src/predict.py` — scores every facility and assigns outreach tier
- `outputs/facility_risk_scores.csv` — per-facility risk probability, tier, driver,
  recommended outreach
- `outputs/shap_summary.png` — feature importance plot
- Power BI dashboard: Facility Risk Report page

## How to Run
```bash
pip install -r requirements.txt
python src/train.py
python src/predict.py