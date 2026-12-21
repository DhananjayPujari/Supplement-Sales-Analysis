# Business Insights and Recommendations

[← Back to project overview](../README.md) · [Dataset dictionary](dataset.md) · [KPI definitions](data-model.md)

## Executive summary

This is a synthetic e-commerce analytics case study, not an analysis of verified Indian supplement-market transactions. The observations below were independently recalculated from the supplied CSV. For revenue analysis, include only records whose predicted purchase label is Yes and apply unit price × quantity × (1 − discount percentage / 100).

| Metric | Value |
|---|---:|
| Total observations | 20,000 |
| Predicted-Yes records | 11,486 |
| Predicted conversion rate | 57.43% |
| Estimated gross revenue | ₹2,10,17,336 |
| Estimated net revenue | ₹1,80,77,836.75 |
| Estimated value per predicted-Yes record | ₹1,573.90 |

## 1. Product mix

Whey Protein leads estimated net revenue at ₹88.34 lakh, contributing 48.86% of the total. Creatine Monohydrate and Multivitamin follow at approximately ₹24.94 lakh and ₹15.83 lakh.

**Business hypothesis:** Investigate category concentration, inventory allocation and cross-category bundles. Before acting, compare actual sell-through, unit margins and stock availability.

## 2. Brand performance

MuscleBlaze, Optimum Nutrition and HealthKart lead estimated net revenue in this synthetic scenario. Their approximate contributions are ₹35.13 lakh, ₹29.38 lakh and ₹28.32 lakh respectively.

**Business hypothesis:** Explore brand assortment and price positioning by customer segment and category. Avoid interpreting simulated rankings as proof of real-world brand market share.

## 3. Marketing channel reach versus revenue

Google Search reaches the most distinct customer IDs across all records (2,960), compared with Instagram Ads (2,935). Instagram Ads leads estimated net revenue (₹36.27 lakh), followed by Google Search (₹33.95 lakh).

**Business hypothesis:** Investigate the difference between reach and revenue estimates. Validate using observed attribution, acquisition costs, campaign budgets and actual conversion before reallocating marketing resources.

## 4. Geographic performance

Maharashtra leads estimated net revenue at approximately ₹25.60 lakh. Haryana has the highest predicted-Yes share of observations (61.45%).

**Business hypothesis:** Test region-specific campaigns and assess local demand. Conversion percentages should be accompanied by sample sizes, and the predicted label must not be interpreted as a confirmed sale.

## 5. Customer segmentation and repeat activity

The 26–35 age group contributes approximately ₹82.59 lakh in estimated net revenue, followed by the 18–25 group at ₹62.16 lakh.

Across all observations, 4,664 of 9,038 distinct customer IDs appear more than once. Restricting the analysis to predicted-Yes observations, 2,455 of 6,669 IDs occur more than once (36.81%). These are record-level repeat indicators, not verified customer retention rates.

**Business hypothesis:** Evaluate segment-specific messaging and retention experiments with genuine purchase histories and cohort definitions.

## Dashboard summary

![Key Insights report page](screenshots/key-insights.png)

## Analytical boundaries

- Actual sales, margins, marketing ROI and acquisition costs cannot be established from this dataset.
- Predicted purchase labels are not observed conversion outcomes. No independent validation of the prediction mechanism is documented.
- Row counts are not guaranteed to represent distinct orders; a separate order ID is not provided.
- Descriptive comparisons do not establish causal effects.
- Recommendations are hypotheses to test with real data, not claims about actual commercial outcomes.
