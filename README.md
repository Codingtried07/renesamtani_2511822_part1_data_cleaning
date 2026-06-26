# Part 1 - Retail Orders Data Cleaning & Analysis

**Author:** Rene Samtani  
**Student ID:** 2511822  

## Problem Summary

A retail company exports order-level sales data from multiple internal systems. The raw dataset contains text inconsistencies, mixed date formats, duplicate records, missing values, invalid discounts, calculation mismatches, and order status problems. This project delivers a clean, validated, analysis-ready version of the data alongside summary reports for business review.

## Dataset Description

| Property | Detail |
|----------|--------|
| Source file | `data/raw_orders.xlsx` |
| Raw row count | 932 |
| Cleaned row count | 912 |
| Columns | 21 original + 8 derived = 29 total |
| Key fields | order_id, customer_name, segment, region, state, city, category, sub_category, ship_mode, order_date, ship_date, quantity, unit_price, cost, discount, sales, profit, payment_status, order_status |


## Tools Used

- **Python 3** - pandas, numpy, openpyxl
- **Microsoft Excel** - for review, screenshots, and pivot table validation
- All output files are standard `.xlsx` readable in Excel without macros


## Cleaning Steps Performed

1. **Preserved raw file** - all cleaning done on a separate `cleaned_orders.xlsx`
2. **Removed 20 exact duplicate rows** - first occurrence kept
3. **Standardised text fields** - TRIM (strip + collapse spaces), PROPER (Title Case), and explicit variant mapping across 10 columns
4. **Filled missing region** - 26 blanks → `"Unknown"`, flagged as warning
5. **Filled missing ship_mode** - 22 blanks → `"Unknown"`, flagged as warning
6. **Parsed and standardised dates** - 5+ mixed formats resolved to `YYYY-MM-DD`; 22 ship-before-order rows flagged
7. **Cleaned discount** - 16 negative values flagged invalid; 26 missing values treated as 0 where valid
8. **Added 8 calculated columns** - see table below
9. **Assigned data_quality_flag** - clean / warning / invalid per row

## Calculated Columns Added

| Column | Formula / Logic |
|--------|----------------|
| `cleaned_discount` | Validated discount; INVALID if negative |
| `calculated_sales` | quantity × unit_price × (1 − cleaned_discount) |
| `calculated_profit` | calculated_sales − cost |
| `profit_margin` | calculated_profit / calculated_sales |
| `shipping_delay_days` | ship_date − order_date (days) |
| `order_month` | Month extracted from order_date |
| `order_year` | Year extracted from order_date |
| `data_quality_flag` | clean / warning / invalid |


## Business Rules Applied

| Rule | Action |
|------|--------|
| Missing region | Filled as "Unknown", flagged warning |
| Missing ship_mode | Filled as "Unknown", flagged warning |
| Missing discount (valid row) | Treated as 0 |
| Negative discount | Flagged invalid |
| Ship date before order date | Flagged invalid |
| Cancelled / Returned orders | Excluded from completed sales pivots |
| Failed / Refunded payment orders | Excluded from completed sales pivots; summarised separately |


## Data Quality Summary

| Metric | Count |
|--------|-------|
| Raw rows | 932 |
| Exact duplicates removed | 20 |
| Final cleaned rows | 912 |
| Duplicate order_ids flagged | 63 |
| Missing region filled | 26 |
| Missing ship_mode filled | 22 |
| Negative discounts flagged | 16 |
| Ship-before-order flagged | 22 |
| Clean records | 770 |
| Warning records | 39 |
| Invalid records | 103 |


## Pivot Report Summary (`outputs/pivot_summary.xlsx`)

| Sheet | Description | Sorting / Filter |
|-------|-------------|-----------------|
| `1_Region` | Sales & profit by region | Sorted by sales descending |
| `2_Category` | Sales & profit by category & sub-category | Sorted by category, then sales desc |
| `3_Ship_Mode` | Order count & avg shipping delay by ship mode | Sorted by count descending |
| `4_Segment` | Avg profit margin by customer segment | Sorted by margin descending |
| `5_Problem_Orders` | Cancelled/Returned/Refunded/Failed orders by region | All non-completed order types |
| `6_Monthly_Trend` | Monthly sales trend | Sorted chronologically |

All sales pivots (Sheets 1, 2, 4) filter to Completed orders with Paid status only.


## Key Business Insights

- **South region** generates the highest completed sales and profit, followed by West and East.
- **Home Office** segment has the highest average profit margin (30.1%), marginally ahead of Consumer (29.9%).
- **Same Day** shipping has the lowest order volume, while Standard Class is most commonly used.
- **103 records** carry an `invalid` flag primarily due to ship-before-order date anomalies and negative discounts. These should be investigated at source before inclusion in financial reporting.
- **Refunded and Failed payment** records represent a significant proportion of non-completed orders and are tracked separately to support returns and risk analysis.

## Assumptions & Limitations

- Slash-format dates (e.g. `08/31/2024`) treated as MM/DD/YYYY may be incorrect for a small subset if the source system used DD/MM.
- Conflicting order_ids flagged but not auto-resolved but require manual business review.
- "Refunded" orders identified via `payment_status` column (no Refunded value exists in `order_status` in this dataset).
- Novel text misspellings not covered by the normalisation mapping will not be caught.


## Screenshots

| File | Contents |
|------|----------|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with all calculated columns visible |
| `screenshots/pivot_summary_1.png` | Sales & profit by region pivot |
| `screenshots/pivot_summary_2.png` | Monthly sales trend pivot |