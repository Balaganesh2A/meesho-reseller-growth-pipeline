# Meesho Reseller Growth Pipeline -- Data Quality Report

## 1. Project dataset

-   Dataset: Synthetic, seeded portfolio dataset (not actual Meesho
    company data)
-   Orders checked: 900
-   Resellers checked: 24
-   Observation period: April--June 2026
-   Database: SQLite (`data/meesho_reseller.db`)
-   Tables: `orders`, `resellers`

## 2. Data quality checks and results

### Orders table

  ------------------------------------------------------------------------------------------------------
  Check                 SQL approach                                                              Result
  --------------------- --------------------------------------------------- ----------------------------
  Total order records   `COUNT(*)`                                                                   900

  Missing values        `SUM(CASE WHEN column IS NULL THEN 1 ELSE 0 END)`      0 in every checked column
                        across all 9 columns                                

  Duplicate order IDs   `GROUP BY order_id HAVING COUNT(*) > 1`                          0 duplicate IDs

  Invalid quantities or `quantity <= 0 OR unit_price <= 0`                                        0 rows
  prices                                                                    

  Missing or            `order_date IS NULL OR DATE(order_date) IS NULL`                          0 rows
  unparseable dates                                                         

  Category distribution `GROUP BY category`                                            5 category values

  Category whitespace   Compare `category` with `TRIM(category)`                Displayed values matched
  check                                                                             their trimmed values

  Order status          `GROUP BY status`                                                4 status values
  distribution                                                              
  ------------------------------------------------------------------------------------------------------

### Missing-value check -- orders

The nine columns checked were:

-   `order_id`
-   `reseller_id`
-   `category`
-   `product_name`
-   `quantity`
-   `unit_price`
-   `order_date`
-   `month`
-   `status`

Result: 0 NULL values were found in each of these columns across 900
records.

### Order status distribution

  Status         Orders      Share
  ----------- --------- ----------
  Delivered         638     70.89%
  Returned          115     12.78%
  Cancelled          91     10.11%
  Pending            56      6.22%
  **Total**     **900**   **100%**

### Category distribution

  Category                    Orders
  ------------------------ ---------
  Beauty & Personal Care         142
  Ethnic Wear                    220
  Home & Kitchen                 170
  Kids Wear                      159
  Western Wear                   209
  **Total**                  **900**

## 3. Resellers table

  Check                                       Result
  ----------------------------------------- --------
  Total reseller records                          24
  Duplicate `reseller_id` values                   0
  Missing `reseller_id` values                     0
  Missing `reseller_name` values                   0
  Missing `city` values                            0
  Missing `region` values                          0
  Orders with no matching reseller record          0

The reseller missing-value check covered the four columns listed above.

## 4. Reseller activity finding

One reseller had no orders during the observed period:

  Reseller ID   Reseller name            Orders
  ------------- ---------------------- --------
  RS024         Ahmedabad Reseller 6          0

This is an observed activity result only. The dataset does not establish
why this reseller had no orders.

## 5. SQL used for key checks

### Missing values in orders

``` sql
SELECT
    COUNT(*) AS total_orders,
    SUM(CASE WHEN order_id IS NULL THEN 1 ELSE 0 END) AS missing_order_id,
    SUM(CASE WHEN reseller_id IS NULL THEN 1 ELSE 0 END) AS missing_reseller_id,
    SUM(CASE WHEN category IS NULL THEN 1 ELSE 0 END) AS missing_category,
    SUM(CASE WHEN product_name IS NULL THEN 1 ELSE 0 END) AS missing_product_name,
    SUM(CASE WHEN quantity IS NULL THEN 1 ELSE 0 END) AS missing_quantity,
    SUM(CASE WHEN unit_price IS NULL THEN 1 ELSE 0 END) AS missing_unit_price,
    SUM(CASE WHEN order_date IS NULL THEN 1 ELSE 0 END) AS missing_order_date,
    SUM(CASE WHEN month IS NULL THEN 1 ELSE 0 END) AS missing_month,
    SUM(CASE WHEN status IS NULL THEN 1 ELSE 0 END) AS missing_status
FROM orders;
```

### Duplicate order IDs

``` sql
SELECT order_id, COUNT(*) AS duplicate_count
FROM orders
GROUP BY order_id
HAVING COUNT(*) > 1;
```

### Invalid quantities and prices

``` sql
SELECT *
FROM orders
WHERE quantity <= 0
   OR unit_price <= 0;
```

### Missing or unparseable order dates

``` sql
SELECT *
FROM orders
WHERE order_date IS NULL
   OR DATE(order_date) IS NULL;
```

### Orders with no matching reseller

``` sql
SELECT
    o.reseller_id,
    COUNT(*) AS total_orders
FROM orders o
LEFT JOIN resellers r
    ON o.reseller_id = r.reseller_id
WHERE r.reseller_id IS NULL
GROUP BY o.reseller_id;
```

### Duplicate reseller IDs

``` sql
SELECT reseller_id, COUNT(*) AS total_count
FROM resellers
GROUP BY reseller_id
HAVING COUNT(*) > 1;
```

### Resellers with no orders

``` sql
SELECT
    r.reseller_id,
    r.reseller_name,
    COUNT(o.order_id) AS total_orders
FROM resellers r
LEFT JOIN orders o
    ON r.reseller_id = o.reseller_id
GROUP BY r.reseller_id, r.reseller_name
HAVING COUNT(o.order_id) = 0;
```

## 6. Conclusion

The SQL checks performed on the supplied SQLite database found no NULL
values in the nine checked `orders` columns or the four checked
`resellers` columns. No duplicate order IDs or reseller IDs,
non-positive quantities or prices, unparseable order dates, or unmatched
order-to-reseller references were returned. The category and status
groupings produced five categories and four statuses respectively.

One reseller, RS024, had no orders in the observed period. This finding
should be investigated separately; the available data does not explain
its cause.

These checks are limited to the conditions tested above. They do not
prove that every field is semantically correct, that every business rule
is satisfied, or that the synthetic data represents actual Meesho
operations. The original database was queried for these checks; no
data-cleaning updates or deletions were performed.
