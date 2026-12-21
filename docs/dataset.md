# Dataset Documentation

[← Back to project overview](../README.md) · [Source CSV](../data/india_supplements_sales.csv) · [Data model](data-model.md)

## Source and scope

The project uses a synthetic, transaction-style dataset covering the Indian dietary supplement market. It was supplied for a capstone project; the generation procedure, sampling design and independent provenance are not established in the repository. Brand names and geographic locations are used as scenario dimensions, not as evidence of actual business activity.

| Attribute | Value |
|---|---:|
| Records | 20,000 |
| Fields | 15 |
| Distinct customer IDs | 9,038 |
| Date coverage | 1 Jun 2024 – 30 Jun 2026 |
| States / cities | 15 / 60 |
| Supplement categories / brands | 10 / 10 |
| Marketing channels | 8 |

Each row is a synthetic transaction-style observation, not necessarily a completed purchase. Customer_ID can appear repeatedly. There is no unique order ID in the source file. Counts of rows should not be described as verified orders.

## Data dictionary

| Field | Source type | Definition / observed values |
|---|---|---|
| Customer_ID | Text | Persistent synthetic customer identifier; repeats across records |
| Date | Date string | Observation date, YYYY-MM-DD |
| State | Text | Indian state or territory as recorded |
| City | Text | City associated with the customer |
| Supplement_Category | Text | Product category (10 distinct values) |
| Brand | Text | Supplement brand (10 distinct values) |
| Price_INR | Integer | Unit price in INR, ₹149–₹4,293 |
| Quantity | Integer | Quantity associated with the record, 1–5 |
| Discount_Percent | Integer | Discount percentage, 0–30% |
| Marketing_Channel | Text | Attribution channel, 8 distinct values |
| Customer_Age | Integer | Age in years, 18–59 |
| Customer_Gender | Text | Male, Female, Other |
| Occupation | Text | Occupation segment, 10 distinct values |
| Time_On_Site_Sec | Integer | Recorded time on site in seconds, 5–900 |
| Purchase_Conversion_Pred | Text | Predicted purchase label (Yes / No); not an observed outcome |

## Data-quality validation

The following checks were independently calculated from the supplied 20,000-row CSV.

| Check | Observed result |
|---|---|
| Missing values | 0 across all 15 fields |
| Exact duplicate rows | 0 |
| Non-positive quantities | 0 |
| Non-positive time-on-site values | 0 |
| Customer IDs with conflicting state, city, age, gender or occupation | 0 |
| IDs occurring in multiple records | 4,664 |

The repeated customer-ID count refers to activity in the dataset, not necessarily completed purchases. Of the 6,669 distinct IDs associated with at least one predicted-Yes record, 2,455 have multiple predicted-Yes records.

## Purchase-label distribution

| Label | Records | Share |
|---|---:|---:|
| Yes | 11,486 | 57.43% |
| No | 8,514 | 42.57% |

The label is used as an eligibility filter for illustrative revenue calculations. A predicted-Yes observation is not proof of an actual sale.

## Analytical usage

- Use date, category, brand and geography for performance aggregation.
- Compare marketing channels by record counts, distinct customer IDs and estimated net revenue.
- Use consistent customer-level attributes for segmentation.
- Distinguish all-record activity from predicted-Yes activity.
- Reconnect the CSV in Power BI data source settings if the original local file path is unavailable.

See [data model and KPI definitions](data-model.md) for modelling conventions and [business insights](business-insights.md) for independently calculated findings.
