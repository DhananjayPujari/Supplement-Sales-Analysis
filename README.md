<div align="center">

<img src="docs/banner.svg" alt="Supplement Sales Analysis — Sales and Marketing Intelligence Dashboard" width="100%">

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://www.microsoft.com/en-us/power-platform/products/power-bi)
[![Power Query](https://img.shields.io/badge/Power_Query-0D9488?style=flat-square)](#data-preparation-and-modelling)
[![DAX](https://img.shields.io/badge/DAX-13263D?style=flat-square)](#data-preparation-and-modelling)
[![CSV](https://img.shields.io/badge/CSV-EE6123?style=flat-square)](#dataset-overview)

[![Power BI Report](https://img.shields.io/badge/Open_Power_BI_File-EE6123?style=for-the-badge&logo=powerbi&logoColor=white)](dashboard/Supplement_Analysis.pbix)

[Dashboard Showcase](#dashboard-showcase) · [Key Findings](#key-analytical-findings) · [Data Model](#data-preparation-and-modelling) · [Run Locally](#run-locally)

</div>

> **Portfolio case study:** This report uses synthetic Indian supplement-market data. The purchase-conversion label is predicted, not a verified transaction outcome. Revenue estimates and findings are illustrative, not evidence of actual brand or market performance.

## Project Overview

Supplement Sales Analysis is a multi-page Power BI business intelligence report designed around the analytical needs of an e-commerce supplement business. It brings together product performance, geographic demand patterns, marketing channels and customer segmentation in one interactive reporting interface.

The project demonstrates the workflow from a structured CSV dataset to Power Query preparation, dimensional modelling, DAX calculations, dashboard design and business-oriented data storytelling.

## Business Objectives

- Identify leading supplement categories and brands by estimated revenue.
- Compare performance across states, cities and marketing channels.
- Examine customer demographics, repeat activity and revenue concentration.
- Communicate business hypotheses for category planning, marketing and customer engagement.

## Dataset Overview

**20,000 records · 9,038 unique customer IDs · 15 fields**

- **Period:** 1 June 2024 – 30 June 2026
- **Coverage:** 15 states, 60 cities, 10 categories, 10 brands and 8 marketing channels
- **Data quality:** No missing values or exact duplicate rows in the supplied CSV; no inconsistencies in the checked customer demographics.
- **Source:** Synthetic transaction-style data provided for the capstone project.

[Explore the source dataset](data/india_supplements_sales.csv)

## Key Analytical Findings

The revenue figures below use records marked with a predicted purchase of **Yes**, applying the calculation Price × Quantity × (1 − Discount% / 100). They are estimates for this synthetic scenario, not observed realised revenue.

| Finding | Result |
| :--- | :--- |
| Estimated net revenue | ₹1.81 crore |
| Highest-revenue category | Whey Protein — ₹88.34 lakh (48.86%) |
| Leading brands | MuscleBlaze, Optimum Nutrition and HealthKart |
| Leading channel by estimated revenue | Instagram Ads |
| Largest distinct-customer reach (all records) | Google Search |
| Highest-revenue state | Maharashtra — ₹25.60 lakh |
| Highest predicted conversion rate by state | Haryana — 61.45% |

**Business interpretation:** Category concentration suggests investigating inventory priorities and product-mix dependence. Differences between channel reach and estimated revenue motivate further marketing analysis. Geographic and customer segmentation can help develop targeted campaign hypotheses. Actual marketing ROI, profitability and causal effects cannot be established without cost data and observed outcomes.

## Dashboard Showcase

### Executive View

An overview of estimated revenue, average order value, discount indicators, predicted conversion, trends and channel activity.

![Executive View](docs/screenshots/executive-view.png)

<details>
<summary><b>Category &amp; Brand — Product Performance</b></summary>

Explore category contribution, brand rankings, average pricing, units and quarterly trends.

![category-brand](docs/screenshots/category-brand.png)

</details>

<details>
<summary><b>Geography View — Regional Intelligence</b></summary>

Compare state and city performance, geographic coverage and predicted conversion rates.

![geography-view](docs/screenshots/geography-view.png)

</details>

<details>
<summary><b>Marketing Path — Channel Analysis</b></summary>

Compare channel revenue estimates, customer reach, discount indicators and predicted conversion.

![marketing-path](docs/screenshots/marketing-path.png)

</details>

<details>
<summary><b>Customer Intel — Customer Segmentation</b></summary>

Explore customer demographics, repeat-customer indicators, orders per customer and engagement.

![customer-intel](docs/screenshots/customer-intel.png)

</details>

<details>
<summary><b>Key Insights — Business Data Story</b></summary>

A concise summary of major analytical findings for business stakeholders.

![key-insights](docs/screenshots/key-insights.png)

</details>

## Data Preparation and Modelling

The report uses a central sales table with supporting dimensions for date, customer, product, geography and marketing. Dedicated measure tables organise analytical calculations.

![Power BI data model](docs/screenshots/data-model.png)

- Data import and preparation using Power Query.
- Dimensional modelling for report navigation and aggregation.
- DAX measures for revenue, order value, discount indicators, predicted conversion and customer metrics.
- Date and brand filters, page navigation and dedicated report views.

## Technical Documentation

Explore the detailed analytical and technical
documentation behind this project.

- [Dataset Documentation](docs/dataset.md)
- [Data Model & DAX Measures](docs/data-model.md)
- [Business Insights & Recommendations](docs/business-insights.md)

## Technology Stack

**Power BI Desktop · Power Query · DAX · CSV · Dimensional modelling · Data visualization**

## Repository Structure

```text
Supplement-Sales-Analysis/
├── README.md
├── dashboard/
│   └── Supplement_Analysis.pbix
├── data/
│   └── india_supplements_sales.csv
└── docs/
    ├── dataset.md
    ├── data-model.md
    ├── business-insights.md
    ├── banner.svg
    └── screenshots/
        ├── executive-view.png
        ├── category-brand.png
        ├── geography-view.png
        ├── marketing-path.png
        ├── customer-intel.png
        ├── key-insights.png
        └── data-model.png
```

## Run Locally

1. Download or clone this repository.
2. Open the PBIX file in the dashboard folder using Power BI Desktop.
3. If the source path needs updating, use **Transform data → Data source settings → Change Source** and select the included CSV.
4. Refresh the report and explore the dashboard pages.

A compatible Power BI Desktop version is required. The README screenshots can be viewed without installing Power BI.

## Limitations

- The dataset is synthetic and does not represent actual market transactions.
- Predicted purchase labels are not confirmed purchase outcomes. Estimated revenue, conversion and repeat-purchase indicators must be interpreted accordingly.
- Marketing spend, product costs and observed profitability are not provided; ROI and margins cannot be inferred.
- Observed associations do not establish causation.

---

<div align="center">

**Dhananjay Pujari** · Data Analytics & Data Science Portfolio

[GitHub Profile](https://github.com/DhananjayPujari)

</div>
