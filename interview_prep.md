# Data Analytics Interview Preparation

## Technical Questions

### 1. Explain a LEFT JOIN and when you use it instead of an INNER JOIN.
A `LEFT JOIN` returns all rows from the left (primary) table and matching rows from the right table, filling non-matching right-side columns with `NULL`. I use a `LEFT JOIN` when I must preserve every record in the base entity—such as keeping all registered users (`users LEFT JOIN transactions`) to measure activation rate and identify users with zero transactions—whereas an `INNER JOIN` drops non-matching rows and only keeps users with at least one transaction.

### 2. How do you handle missing data?
First, I inspect missingness rates and check whether values are missing at random or tied to a specific segment or time window. Depending on the column and impact, I either drop rows where essential keys/dates are missing, impute categoricals with a clear label (such as `"Unknown"`), or impute skewed numeric fields using the median rather than the mean, while documenting every row affected in a cleaning log.

### 3. When do you prefer the median over the mean?
I prefer the median when a distribution is skewed or contains extreme outliers—such as transaction amounts, payment sizes, or customer spend—because a small number of large values pulls the mean upward. The mean remains useful alongside the median when computing totals (`mean * count = sum`) or evaluating symmetrical distributions.

### 4. What does a p-value mean in A/B testing?
Assuming the null hypothesis is true (no real difference between Group A and Group B), the `p-value` is the probability of observing a difference at least as extreme as the one in our sample by random chance alone. A `p-value` below `0.05` leads us to reject the null hypothesis at the 5% significance level, but I always pair it with effect size (lift) and a 95% confidence interval to judge practical business impact.

### 5. How would you investigate a sudden drop in sales or transaction volume?
I start by verifying data freshness, tracking/ingestion pipelines, and duplicate or missing records so I do not chase a logging bug. Next, I slice the drop across time (hourly/daily), product line, region/channel, and user cohort (new vs. returning) to isolate whether it is broad or concentrated in a specific segment, then cross-check recent releases, pricing/fee changes, or external events before recommending action.

---

## Behavioural Questions (STAR Method)

### STAR Story 1: Catching Data Quality Issues Before Reporting Metrics
- **Situation:** While preparing mobile-money growth and transaction metrics, raw records contained duplicate entries, transactions dated before user signups, and extreme outlier amounts.
- **Task:** Ensure all KPIs, SQL queries, and experiment summaries relied on accurate, reproducible, and well-documented data.
- **Action:** Built a reusable Python cleaning pipeline (`src/cleaning.py`) with a six-dimension audit and structured `cleaning_log` that deduplicated keys, filtered invalid pre-signup transactions (`txn_date < signup_date`), standardised categories, and capped/flagged extreme outliers before loading into SQLite.
- **Result:** Established a repeatable pipeline where every metric is traceable to documented cleaning rules and can be regenerated cleanly from raw inputs.

### STAR Story 2: Communicating Analytical Trade-Offs and Limitations to Stakeholders
- **Situation:** Evaluating an onboarding experiment and multi-month user cohorts required translating statistical lift and retention tables into a clear rollout decision without overstating short-term gains.
- **Task:** Deliver a concise recommendation and executive summary that non-technical stakeholders could act on while respecting data caveats.
- **Action:** Calculated conversion lift, 95% confidence intervals, and chi-square significance alongside RFM segments and cohort retention, explicitly flagging right-censored trailing cohorts and synthetic simulation assumptions in the executive summary and memo.
- **Result:** Provided stakeholders with a transparent, decision-ready summary linking statistical evidence to concrete onboarding and activation next steps.
