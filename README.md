# Part 1 — Data Audit, EDA & Business Understanding

## Overview
This repository covers Part 1 of the D2C Customer Churn Capstone. It performs a full data audit, exploratory analysis, churn-risk hypothesis generation, and a business memo.

## Dataset
Download from the shared Google Drive folder and place CSVs in a `data/` subfolder.

## Setup
```bash
pip install -r requirements.txt
```

## Run
```bash
python eda_audit.py
```
This generates 7 charts in `./charts/`, prints schema info, and summarises the 5 churn-risk hypotheses.

Alternatively open `eda_audit.ipynb` in Jupyter for the notebook version.

## Key Outputs
- `charts/` — 7 EDA charts
- `data_quality_report.md` — full audit of missing values, duplicates, outliers, leakage risks
- `business_memo.md` — concise memo to product/marketing/support teams
- `eda_audit.py` — reproducible analysis script

## Churn Rate (Overall)
**46.96%** of customers churn in the 60-day window after the snapshot date.

## Top 5 Churn Risk Hypotheses
1. **Recency** — customers with no order in 90+ days churn at 78–91%
2. **Web Inactivity** — 0 sessions in 30 days → 66% churn rate
3. **No Loyalty Enrolment** — non-enrolled churn at 48% vs 37% for Platinum
4. **High Return Rate** — >50% return rate → 75% churn rate
5. **Acquisition Channel** — Google Search / Instagram cohorts churn at 50% vs 40% for Organic
