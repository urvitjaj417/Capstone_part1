# Business Memo — Pre-Retention Campaign Investigation

**To:** Product, Marketing & Customer Support Teams  
**From:** Data Analytics  
**Date:** 2025-09-30  
**Re:** Key Findings Before Launching the Retention Campaign  

---

## Executive Summary

Analysis of 2,400 customers shows an overall churn rate of **46.96%** over the next 60 days. This is high enough to warrant structured intervention — but the data reveals that a blanket discount strategy will be wasteful. The patterns below show exactly where to focus.

---

## Finding 1: Recency is the Strongest Leading Indicator

Customers who last ordered **more than 90 days ago** churn at a rate of **78–91%**, compared to just **12%** for customers who ordered within the last 30 days.

| Days Since Last Order | Churn Rate | Customer Count |
|---|---|---|
| 0–30 days | 11.9% | 671 |
| 31–90 days | 37.3% | 802 |
| 91–180 days | 78.7% | 597 |
| 180+ days | 91.4% | 302 |

**Action required:** The 302 customers with no order in 6+ months are almost certainly churned already. Before spending budget on them, test whether a small win-back offer produces any response — if not, shift those resources to the 31–90 day window where intervention has a better ROI.

---

## Finding 2: Customers with Zero Recent Orders are a Separate Problem

302 customers (12.6% of the base) placed **zero orders in the last 180 days**. Their churn rate is 91.4%. These are not "at-risk" — they have already disengaged. A standard retention discount is unlikely to work here; a re-engagement or win-back campaign with a compelling reason-to-return is needed.

---

## Finding 3: Web Inactivity Tracks Churn Closely

Customers with **0 sessions in the last 30 days** churn at 66.3%. Those with 10+ sessions churn at only 20.9%. This means the web/app activity data can serve as a near-real-time early warning signal — no model needed.

| Sessions (30d) | Churn Rate |
|---|---|
| 0 | 66.3% |
| 1–2 | 63.9% |
| 3–5 | 50.9% |
| 6–10 | 36.5% |
| 10+ | 20.9% |

**Action required:** Customers with 0 sessions in the last 14 days should trigger an automated push notification or email re-engagement sequence before the next purchase window closes.

---

## Finding 4: High Return Rate is a Serious Risk Signal

Customers who returned **more than 50% of their orders** churn at 75.0%. This group likely had a poor product-fit experience. Discounting them further without addressing the underlying product or delivery issue will not build loyalty.

**Action required:** Before offering a discount to a high-return customer, the support team should review their ticket history for `product_reaction` or `wrong_item` complaints. The problem is likely fulfilment or product matching, not price.

---

## Finding 5: Not-Enrolled Loyalty Customers are a Quick Win

57.75% of customers have no loyalty tier. Non-enrolled customers churn at 48.3% versus 37.1% for Platinum customers. Enrolling at-risk, non-enrolled customers in even the Silver tier — with a small joining incentive — could move a meaningful portion of them into a more retained segment.

---

## Finding 6: Current Campaigns are Not Differentiating

All campaign types show nearly identical churn rates (45–51%). Customers who received `new_launch` campaigns actually churn slightly *more* (51.0%) than those who received no campaign (45.2%). This suggests either poor targeting or that campaigns are being sent after the customer has already decided to disengage.

**Action required:** Segment campaign delivery by customer risk score before the next send. High-risk customers need a retention offer (discount, free shipping), not a product launch announcement.

---

## Recommended Investigation Priorities

1. **Validate the 91-day recency threshold** — test a win-back campaign on a randomly selected 10% of the 91–180d group before committing full budget.
2. **Audit product-return reasons** for the high-return segment — is this a logistics issue, a product-match issue, or a fraud pattern?
3. **Implement a real-time sessions trigger** — customers with 0 web sessions in 7 days should enter an automated re-engagement flow immediately.
4. **Test a loyalty enrolment offer** — offer Silver tier enrolment to non-enrolled customers in the 31–90 day recency window. Measure 60-day purchase rate vs control.
5. **Fix campaign targeting** — do not send `new_launch` communications to customers with recency > 60 days. They need a retention message, not product news.

---

*This memo is based on pre-snapshot data only. Post-snapshot order data must not be used for targeting decisions.*
