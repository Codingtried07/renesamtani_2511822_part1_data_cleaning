# Data Cleaning Log

## 1. Issues Found

| # | Issue | Count | Column(s) Affected |
|---|-------|-------|--------------------|
| 1 | Exact duplicate rows | 20 | All columns |
| 2 | Duplicate order_id with conflicting data | 63 | order_id |
| 3 | Missing region values | 26 | region |
| 4 | Missing ship_mode values | 22 | ship_mode |
| 5 | Missing discount values | 26 | discount |
| 6 | Negative discount values | 16 | discount |
| 7 | Mixed date formats (5+ formats) | All rows | order_date, ship_date |
| 8 | Ship date before order date | 22 | order_date, ship_date |
| 9 | Text case inconsistencies | Multiple | segment, region, category, ship_mode, order_status, payment_status |
| 10 | Extra/double spaces in text | Multiple | segment, ship_mode, category, customer_name |
| 11 | Sales vs calculated_sales mismatches | Varies | sales, calculated_sales |


## 2. Cleaning Actions Performed

### Text Standardisation
- Applied strip + collapse whitespace (equivalent to Excel TRIM + SUBSTITUTE) across all text columns: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`
- Converted all text to Title Case (equivalent to Excel PROPER) to resolve case variants such as `"SMALL BUSINESS"`, `"consumer"`, `"STANDARD CLASS"`
- Resolved double-space variants (e.g. `"Small  Business"` → `"Small Business"`, `"Standard  Class"` → `"Standard Class"`)
- Applied explicit value mapping to confirm canonical forms post-PROPER (e.g. `"Same Day"`, `"First Class"`)

### Duplicate Removal
- Identified 20 exact duplicate rows (all 21 columns identical) - removed, keeping first occurrence
- Identified 63 records sharing an `order_id` with differing field values - kept first occurrence, flagged for review

### Missing Values
- `region`: 26 blanks filled as `"Unknown"` and flagged in `data_quality_flag`
- `ship_mode`: 22 blanks filled as `"Unknown"` and flagged in `data_quality_flag`
- `discount`: 26 blanks - treated as 0 where `quantity`, `unit_price`, and `cost` are all present; otherwise left as NaN

### Date Cleaning
- Parsed `order_date` and `ship_date` from 5+ mixed formats:
  - `YYYY-MM-DD` (ISO)
  - `DD-MM-YYYY` (hyphen)
  - `DD Mon YYYY` (e.g. `21 Jul 2024`)
  - `MM/DD/YYYY` (slash, US-style)
- All valid dates standardised to `YYYY-MM-DD`
- Unambiguous formats matched first; slash format defaulted to MM/DD/YYYY (dayfirst=False)
- 22 rows identified with ship_date < order_date - flagged as `invalid`

### Discount Cleaning
- Created `cleaned_discount` column
- 16 negative discount values → `cleaned_discount = INVALID`, flagged
- Missing discount (where all other sales fields valid) → `cleaned_discount = 0`
- All valid discounts copied as-is

### Calculated Columns
- `calculated_sales` = quantity × unit_price × (1 − cleaned_discount)
- `calculated_profit` = calculated_sales − cost
- `profit_margin` = calculated_profit / calculated_sales
- `shipping_delay_days` = ship_date − order_date
- `order_month` = MONTH(order_date)
- `order_year` = YEAR(order_date)
- `data_quality_flag` = clean / warning / invalid


## 3. Business Rules Applied

| Rule | Action Taken |
|------|-------------|
| Missing region | Filled as "Unknown", flagged as warning |
| Missing ship_mode | Filled as "Unknown", flagged as warning |
| Missing discount (valid row) | Treated as 0 |
| Negative discount | cleaned_discount = INVALID, flagged as invalid |
| Discount > 100% | None found in dataset |
| Ship date before order date | Flagged as invalid |
| Cancelled / Returned orders | Excluded from completed sales pivots |
| Failed / Refunded payment orders | Excluded from completed sales pivots; summarised separately in pivot Sheet 5 |
| Refunded orders | Summarised separately in pivot_summary Sheet 5 (by region) |


## 4. Assumptions Made

1. Slash-format dates (e.g. `08/31/2024`) are treated as MM/DD/YYYY - consistent with US-style system exports common in retail order management tools.
2. The first occurrence of an exact duplicate is the authoritative record.
3. Conflicting order_ids are not auto-merged - flagged for human review only.
4. A discount of 0 is a valid business case (no discount applied).
5. "Refunded" orders are identified via `payment_status = Refunded` (not `order_status`, which does not contain a Refunded value in this dataset).
6. "Failed" payment orders are treated the same as Refunded for exclusion from sales summaries.
7. `profit_margin` is left as NaN where `calculated_sales = 0` to avoid division by zero.

## 5. Records Removed

| Reason | Count |
|--------|-------|
| Exact duplicate rows | 20 |
| Any other reason | 0 |
| Final cleaned row count | 912 |

## 6. Records Flagged

| Flag | Count | Reason |
|------|-------|--------|
| clean | 770 | No issues detected |
| warning | 39 | Missing region or ship_mode (filled as Unknown) |
| invalid | 103 | Negative discount OR ship date before order date |


## 7. Limitations

- Slash-format date ambiguity: MM/DD vs DD/MM cannot be resolved programmatically with 100% certainty without knowing the source system locale. The MM/DD assumption may be incorrect for a small number of records.
- Text normalisation only handles known variants, novel misspellings in future data will not be caught.
- Conflicting order_ids require manual business investigation to determine the correct record, this cleaning process does not resolve them.
- `profit` column from the raw data was not used in calculations, calculated_profit was derived independently from cost and calculated_sales. Any discrepancy between the two reflects source data issues.
- No external reference data (e.g. postcode lookup) was used to validate state/city/region combinations.