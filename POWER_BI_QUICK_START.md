# Power BI quick-start — Meesho Reseller Growth Pipeline

## Files to import
For the fastest setup, import `powerbi_orders_enriched.csv` using Home > Get data > Text/CSV.
This file already joins order records to reseller region, city, and name. It contains 900 rows.

Optional: import the summary CSVs for pre-aggregated visuals:
- `powerbi_monthly_summary.csv`
- `powerbi_category_summary.csv`
- `powerbi_region_summary.csv`
- `powerbi_top_resellers.csv`
- `powerbi_order_status.csv`
- `powerbi_inactive_resellers.csv`

## Recommended data types
- order_date: Date
- quantity: Whole number
- unit_price and revenue: Decimal number
- order_id and reseller_id: Text

## DAX measures (create from the enriched table named `powerbi_orders_enriched`)
```dax
Total Revenue = SUM(powerbi_orders_enriched[revenue])

Total Orders = DISTINCTCOUNT(powerbi_orders_enriched[order_id])

Total Resellers = DISTINCTCOUNT(powerbi_orders_enriched[reseller_id])

Delivered Orders =
CALCULATE(
    [Total Orders],
    powerbi_orders_enriched[status] = "Delivered"
)

Average Order Value = DIVIDE([Total Revenue], [Total Orders])

Delivered Revenue =
CALCULATE(
    [Total Revenue],
    powerbi_orders_enriched[status] = "Delivered"
)

Order Count = COUNTROWS(powerbi_orders_enriched)
```

## Suggested one-page report
1. Cards: Total Revenue, Total Orders, Total Resellers, Delivered Orders.
2. Line chart: order_date (Month) by Total Revenue.
3. Bar chart: category by Total Revenue.
4. Bar chart: region by Total Revenue.
5. Bar chart: reseller_name by Total Revenue (Top N = 10).
6. Donut chart: status by Order Count.
7. Slicers: month, region, category.

## Important interpretation note
The project's SQL revenue definition is `SUM(quantity * unit_price)` across all order statuses unless a query explicitly filters status. This includes delivered, returned, cancelled, and pending orders. Do not label it "delivered sales".
The dataset is seeded/synthetic and represents April–June 2026; do not describe these findings as actual Meesho company results.

## Verified figures from the supplied project
- 900 orders; 24 resellers.
- Total order value (all statuses): ₹1,262,066.92.
- Monthly order value: April ₹419,417.43; May ₹444,594.25; June ₹398,055.24.
- June change vs May: -10.47%.
- Highest category by total order value: Ethnic Wear, ₹365,999.91.
- Highest region by total order value: North, ₹337,125.46.
- Highest reseller by total order value: RS019, ₹75,295.09.
- Resellers with zero orders: RS024 (1 reseller).
- Order status counts: Delivered 638; Returned 115; Cancelled 91; Pending 56.

## Resume wording — use only after building the report in Power BI
"Built an interactive Power BI dashboard to monitor order value, order volume, category performance, regional trends, reseller contribution, and order status using a 900-row order dataset joined to reseller attributes."
