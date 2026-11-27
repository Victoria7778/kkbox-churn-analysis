# KKBox: Subscriptions and Churn Drivers

[Українська версія](README.ua.md)

An analysis of subscription behavior among users of the KKBox streaming service: which factors are associated with churn and where paying users are lost.

**Tools:** DuckDB (SQL), Tableau
**Dashboard:** [PDF](dashboard/dashboard.pdf)

[![Dashboard](dashboard/dashboard.jpg)](dashboard/dashboard.jpg)

## Objective

To understand which subscription and user characteristics are associated with churn, how revenue changed over time, and how cohorts of new paying users are retained, and to propose steps to reduce churn.

## Data

The [WSDM KKBox Churn Prediction Challenge](https://www.kaggle.com/c/kkbox-churn-prediction-challenge) dataset (Kaggle). Three tables were used:

- `members_v3`: user profiles (~6.77M)
- `transactions`: payments and plans (~21.5M, 2015-01 to 2017-02)
- `train`: the `is_churn` label (~993K users)

Not used: `user_logs` (too large) and the `*_v2` files.

## Methodology

1. Loaded the CSVs into DuckDB and ran data quality checks (duplicates, missing values, age anomalies, users without a profile).
2. Cleaning: ages outside 10–80 set to NULL, `YYYYMMDD` dates converted to proper date types.
3. Built a user-level table (`user_features`): attributes of the latest subscription, aggregates of payment history, and profile data. Used a `LEFT JOIN` to the profile table so that the 11.7% of users without a profile were not lost.
4. Calculated churn rate by segment and tested for composition effects (whether acquisition channel and payment method explain differences beyond auto-renew).
5. Analyzed monthly revenue and cohorts (share of a cohort with a payment in month N).
6. Built the visualizations in Tableau.

## Key Findings

Overall churn rate: **6.39%**.

- **Auto-renew** is the main driver: churn is 33.1% without it versus 3.0% with it. Users without auto-renew are 11% of the base but account for ~58% of all churn.
- **Channels and payment methods** mostly reflect the share of users without auto-renew. Within the auto-renew group, churn levels out (2.5–4.9%).
- **Cancellation** in the last transaction: churn of 86.6% versus 4.1% without cancellation.
- **Age:** churn ranges from 19.9% (ages 10–17) to 5.6% (50+).
- **Cohorts:** the steepest drop happens in the first 2 months (retention falls to ~53%), after which the curve is almost flat.
- **Revenue:** the number of paying users nearly doubled (2015 → 2017) while revenue grew by ~30%, meaning the average transaction value declined.

## Recommendations

- Encourage users to enable auto-renew at the very first payment.
- Launch retention campaigns for users who have cancelled their subscription.
- Focus on onboarding during the first two months.

## Limitations

- The relationships found are correlations, not causal effects.
- Age is known for only about 39% of users, and channel codes are anonymized.
- Non-standard plans have small sample sizes.

## How to Reproduce

1. Download the data from Kaggle and extract it into the project folder.
2. Run the scripts in `sql/` in DuckDB in numerical order.
3. Export the aggregated tables (`COPY ... TO`) and open `dashboard/kkbox_churn_dashboard.twbx`.
