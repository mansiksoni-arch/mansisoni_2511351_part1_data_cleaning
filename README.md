# Sales Orders Data Cleaning Project

## Problem Summary
The raw dataset `cleaned_orders.xlsx` contains 932 sales order records with significant data quality issues including inconsistent text casing, mixed date formats, missing values, duplicate records, invalid discounts, and shipping logic violations. This project standardizes, validates, and enriches the dataset to support reliable business reporting.

---

## Dataset Description
| Property | Value |
|----------|-------|
| File | cleaned_orders.xlsx |
| Raw Records | 932 |
| Columns | 21 (original) → 31 (after cleaning) |
| Domain | Indian retail sales orders |
| Key Fields | order_id, order/ship dates, customer info, product info, pricing, payment/order status |

---

## Tools Used
- **Python 3** (pandas, numpy, openpyxl, re, datetime)
- **openpyxl** for Excel formatting and multi-sheet workbook creation
- **pandas** for data manipulation, parsing, and aggregation

---

## Cleaning Steps Performed

### 1. Text Standardization (Task 2)
- Stripped all leading/trailing whitespace (equivalent to Excel TRIM)
- Collapsed double/multiple internal spaces
- Applied canonical case normalization via mapping dictionaries for: segment, region, category, sub_category, ship_mode, payment_status, order_status
- Removed unwanted special characters with regex

### 2. Date Cleaning & Validation (Task 3)
- Parsed 7+ inconsistent date formats into consistent `dd/mm/yyyy`
- Created `shipping_delay_days = ship_date - order_date`
- Flagged: missing dates, invalid text dates, ship-before-order records

### 3. Duplicate Handling (Task 4)
- Identified and removed 20 exact duplicate rows
- Identified 12 order_ids with conflicting data → flagged, not deleted
- Documented in `data_quality_report.xlsx` → Duplicate Summary sheet

### 4. Business Rules (Task 5)
- Missing region/ship_mode → filled with "Unknown", flagged
- Missing discount → set to 0 if sales fields valid
- Negative and >100% discounts → flagged as invalid
- Cancelled/Failed orders excluded from completed sales
- Returned orders summarized separately

### 5. Calculated Columns (Task 6)
| Column | Formula |
|--------|---------|
| cleaned_discount | Standardized decimal discount |
| calculated_sales | quantity × unit_price × (1 − cleaned_discount) |
| calculated_profit | calculated_sales − cost |
| profit_margin | calculated_profit / calculated_sales |
| shipping_delay_days | ship_date − order_date (days) |
| order_month | Month extracted from order_date |
| order_year | Year extracted from order_date |
| data_quality_flag | CLEAN / WARNING / INVALID |

---

## Business Rules Applied

| Rule | Action |
|------|--------|
| Missing region | Filled "Unknown" + flagged |
| Missing ship_mode | Filled "Unknown" + flagged |
| Missing discount | 0 if sales fields valid |
| Negative discount | Flagged INVALID |
| Discount > 100% | Flagged INVALID |
| Cancelled orders | Excluded from sales summary |
| Failed payments | Excluded from sales summary |
| Refunded orders | Separate summary |
| Ship before order | Flagged INVALID |

---

## Summary of Data Quality Issues Found

| Issue | Count |
|-------|-------|
| Exact duplicate rows | 20 |
| Conflicting duplicate order IDs | 12 |
| Missing region | 25 |
| Missing ship_mode | 21 |
| Missing discount | 18 |
| Negative discount | 15 |
| Ship date before order date | 22 |
| CLEAN records | 795 (87.2%) |
| WARNING records | 59 |
| INVALID records | 58 |

---

## Summary of Final Pivot Reports (`pivot_summary.xlsx`)

| Sheet | Description |
|-------|-------------|
| Sales by Region | Total sales, profit, order count — sorted by sales descending |
| Sales by Category | Sales & profit by category + sub-category — sorted by sales descending |
| Orders by Ship Mode | Order count and total sales by shipping method |
| Profit Margin by Segment | Average profit margin % by customer segment |
| Bad Orders by Region | Returned/Cancelled/Failed order counts by region |
| Monthly Sales Trend | Month-over-month sales and profit for Completed+Paid orders |
| Refunded Orders Summary | Sales and profit for returned orders by region |

---

## Key Business Insights

1. **Data Quality**: 87.2% of records are CLEAN after processing; 6.4% are INVALID and need review.
2. **Duplicates**: 20 exact duplicate rows and 12 conflicting order_id pairs were found — suggesting upstream data pipeline issues.
3. **Shipping Anomalies**: 22 records have ship dates before order dates, indicating data entry errors.
4. **Discount Issues**: 15 records have negative discounts (likely data entry errors or charge-backs).
5. **Regional Coverage**: 25 orders have no region assigned — potentially from new territories or data entry omissions.
6. **Order Outcomes**: A substantial portion of orders are Returned (164) or Cancelled (143) out of 912 total — worth investigating root causes.

---

## Assumptions and Limitations

- Date format `MM/DD/YYYY` assumed where ambiguous (US convention)
- Conflicting duplicate records not auto-resolved — flagged for manual review
- Discount range 0–100% assumed valid; business-specific thresholds not enforced
- Product names not canonicalized beyond basic trimming
- No geographic validation of state/city combinations

---

## Screenshots

| Screenshot | Description |
|-----------|-------------|
| `screenshots/raw_data_preview.png` | First rows of raw dataset before any cleaning |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns |
| `screenshots/pivot_summary_1.png` | Sales & Profit by Region pivot |
| `screenshots/pivot_summary_2.png` | Sales & Profit by Category pivot |

---

## Output Files

| File | Description |
|------|-------------|
| `cleaned_orders.xlsx` | Fully cleaned dataset with 31 columns |
| `data_quality_report.xlsx` | 7-sheet quality report |
| `pivot_summary.xlsx` | 7-sheet pivot summary report |
| `cleaning_log.md` | Detailed cleaning decisions and flags |
| `README.md` | This file |
