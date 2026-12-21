# Data Model and KPI Definitions

[← Back to project overview](../README.md) · [Dataset dictionary](dataset.md) · [Business insights](business-insights.md)

## Model architecture

The Power BI report is organised around a central transaction-style fact table and supporting dimensions. The table names below were inspected from the supplied PBIX model diagram metadata.

![Power BI model view](screenshots/data-model.png)

| Model table | Analytical purpose |
|---|---|
| india_supplements_sales | Central fact table; transaction-style observations |
| Dim_Date | Time-based filtering and trends |
| Dim_Customer | Customer attributes and segmentation |
| Dim_Product | Category and brand analysis |
| Dim_Geography | State, city and geographic zone reporting |
| Dim_ Marketing | Marketing-channel analysis |

The report also contains supporting calculation/helper tables including Revenue Bridge, Funnel Stage, RefreshDate and dedicated measure tables. The screenshot is the authoritative visual reference for the implemented relationships. Exact relationship keys, cardinalities, filter directions and DAX expression bodies were not independently extracted from the compressed model; they should not be inferred from table names alone.

## Data preparation and model design

1. Import the CSV into Power BI via Power Query.
2. Prepare suitable data types for dates, prices, quantities, discounts and categorical fields.
3. Review completeness, duplicate rows and consistency of customer attributes.
4. Organise the central observations and dimension tables for analytical filtering.
5. Define reusable measures and build themed report pages.

A star-schema-style design reduces repeated attributes in the reporting model and makes dimension-based slicing clearer. In a model review, verify that dimension keys are unique and that relationships do not unintentionally multiply fact rows.

## Key KPI definitions

The following are transparent reference definitions derived from the original CSV. They explain the analytical logic verified in the portfolio audit. They are not a verbatim export of the PBIX measures, and model-specific measures may use renamed or derived columns.

| KPI | Reference definition |
|---|---|
| Total records | Count all fact rows |
| Distinct customers | Count distinct Customer_ID across all records |
| Predicted conversion rate | Predicted-Yes records ÷ all records |
| Estimated gross revenue | Sum of Price_INR × Quantity across predicted-Yes records |
| Estimated net revenue | Sum of Price_INR × Quantity × (1 − Discount_Percent / 100) across predicted-Yes records |
| Estimated value per predicted-Yes record | Estimated net revenue ÷ predicted-Yes record count |
| Repeat-record customer rate | IDs with more than one record ÷ distinct IDs in the same filter context |
| Estimated category revenue share | Category estimated net revenue ÷ total estimated net revenue in the comparison scope |

Repeat record activity must not be confused with verified repeat purchasing. Because the raw file has no order identifier, counts and average order-value-style metrics depend on the assumption that one eligible row represents one transaction.

### Example DAX reference measures

These examples use the raw CSV field names and can be adapted to the report's actual model. The original Power BI expressions are not asserted to be identical.

```dax
Total Records =
COUNTROWS('india_supplements_sales')

Distinct Customers =
DISTINCTCOUNT('india_supplements_sales'[Customer_ID])

Predicted Yes Records =
CALCULATE(
    [Total Records],
    KEEPFILTERS('india_supplements_sales'[Purchase_Conversion_Pred] = "Yes")
)

Predicted Conversion Rate =
DIVIDE([Predicted Yes Records], [Total Records])

Estimated Net Revenue =
CALCULATE(
    SUMX(
        'india_supplements_sales',
        'india_supplements_sales'[Price_INR]
            * 'india_supplements_sales'[Quantity]
            * (1 - DIVIDE('india_supplements_sales'[Discount_Percent], 100))
    ),
    KEEPFILTERS('india_supplements_sales'[Purchase_Conversion_Pred] = "Yes")
)

Estimated Value Per Yes Record =
DIVIDE([Estimated Net Revenue], [Predicted Yes Records])

Repeat Record Customers =
COUNTROWS(
    FILTER(
        VALUES('india_supplements_sales'[Customer_ID]),
        CALCULATE([Total Records]) > 1
    )
)

Repeat Record Customer Rate =
DIVIDE([Repeat Record Customers], [Distinct Customers])
```

These measures assume conversion-rate denominators include both Yes and No and that customer IDs are nonblank. Report filters may change the denominator; do not use a purchase-label slicer to compare conversion rates without explicitly defining its behaviour.

## Report design and interactions

The report contains Executive View, Category & Brand, Geography View, Marketing Path, Customer Intel and Key Insights. The PBIX report layout contains date and brand slicers, navigation controls, KPI cards, charts and last-refresh indicators.

For technical review, open the [PBIX report](../dashboard/Supplement_Analysis.pbix) in Power BI Desktop to inspect the exact implemented DAX, Power Query steps, table relationships and report interactions.
