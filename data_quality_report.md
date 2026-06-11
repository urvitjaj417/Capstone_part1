# Data Quality Report — D2C Churn Capstone

**Prepared:** 2025-09-30 (Snapshot Date)  
**Analyst:** Capstone Submission

---

## 1. Dataset Overview

| File | Rows | Columns | Join Key |
|---|---|---|---|
| customers.csv | 2,400 | 9 | customer_id |
| orders.csv | 10,009 | 10 | customer_id |
| support_tickets.csv | 1,921 | 8 | customer_id |
| web_events_snapshot.csv | 2,400 | 10 | customer_id |
| churn_labels.csv | 2,400 | 4 | customer_id |
| rfm_modeling_snapshot.csv | 2,400 | 29 | customer_id |
| intervention_history.csv | 2,400 | 5 | customer_id |

All files join cleanly to `customers.csv` via `customer_id`. Not every customer has support tickets — this is expected (1,921 tickets across 2,400 customers).

---

## 2. Missing Values

| File | Column | Null Count | % Missing | Recommended Treatment |
|---|---|---|---|---|
| customers.csv | loyalty_tier | 1,386 | 57.75% | Treat as "Not Enrolled" category — meaningful business state |
| customers.csv | skin_type | 401 | 16.71% | Impute with mode or keep as "Unknown" category |
| orders.csv | rating | ~80 | ~0.96% | Exclude from averages (do not fill with 0 — that biases sentiment scores) |
| rfm_modeling_snapshot.csv | avg_rating_180d | varies | small | Expected — customers with no ratings get NaN; fill with dataset median or flag as no-rating |

**Key insight:** The 1,386 `loyalty_tier` nulls are not data errors — they represent customers who never enrolled in the loyalty programme. Replacing nulls with "Not Enrolled" preserves this business meaning.

---

## 3. Duplicate-Like Records

| File | Issue | Count | Detail |
|---|---|---|---|
| orders.csv | order_id ending in `_DUP` | 12 records | Intentional simulation of real-world duplicates |

**Recommendation:** Remove the 12 `_DUP` records before any order-level aggregation (revenue totals, frequency counts). They inflate metrics if kept.

---

## 4. Outliers

| File | Column | Normal Range | Outlier Count | Max Value | Recommended Treatment |
|---|---|---|---|---|---|
| orders.csv | gross_amount | ₹149–₹2,343 (99th pct) | 4 records | ₹24,789 | Cap at 99th percentile (₹2,343) or flag and investigate; likely data entry errors |

**Detail:** 95th percentile is ₹1,686 and 99th is ₹2,343. Four records exceed ₹10,000 — these are extreme outliers relative to the rest of the distribution and will distort monetary RFM features if kept uncapped.

---

## 5. Post-Snapshot Data (Critical Leakage Risk)

| File | Column | Post-Snapshot Rows | Risk |
|---|---|---|---|
| orders.csv | order_date > 2025-09-30 | 1,872 rows | **HIGH — will cause target leakage if used as features** |

**Recommendation:** Filter orders to `order_date <= 2025-09-30` before any feature engineering. Post-snapshot orders exist solely to derive the `churn_next_60d` label and must never enter the model feature set.

---

## 6. Join / Key Issues

- All 2,400 `customer_id` values in `customers.csv` are present in `churn_labels.csv`, `web_events_snapshot.csv`, `rfm_modeling_snapshot.csv`, and `intervention_history.csv` — clean 1:1 joins.
- `support_tickets.csv` covers `CUST00001`–`CUST02398`; 2 customer IDs (CUST02399, CUST02400) have no tickets — this is expected, not a gap.
- `orders.csv` is a 1:many join (multiple orders per customer). Aggregation must happen before joining to the customer-level table.

---

## 7. Date Consistency

- `customers.signup_date` ranges from `2024-01-01` to `2025-09-15` — all before the snapshot date. ✓
- `support_tickets.ticket_date` ranges from `2024-01-13` to `2025-09-30` — all on or before snapshot. ✓
- `orders.order_date` spans `2024-01-09` to `2025-11-29` — post-snapshot rows identified and flagged (see Section 5). ⚠️

---

## 8. Columns That May Cause Leakage

| Column | File | Risk | Reason |
|---|---|---|---|
| order_date > 2025-09-30 | orders.csv | Critical | Directly predicts target by revealing post-snapshot behaviour |
| churn_next_60d | rfm_modeling_snapshot.csv | Critical | IS the target variable; must be excluded from feature set |
| split | rfm_modeling_snapshot.csv | Medium | Should not be a feature; used for data partitioning only |

---

## 9. Summary & Recommended Actions Before Modelling

1. **Remove `_DUP` order records** (12 rows) from all aggregations.
2. **Filter orders to `order_date <= 2025-09-30`** before feature engineering.
3. **Replace `loyalty_tier` nulls** with "Not Enrolled" — do not drop.
4. **Cap `gross_amount` outliers** at the 99th percentile (₹2,343) or use a log transform.
5. **Exclude `rating` nulls** from average-rating calculations; treat separately.
6. **Never use `churn_next_60d` or post-snapshot orders as model inputs.**
7. **Verify no `customer_id` mismatches** after joins; use left join from customers as the anchor.
