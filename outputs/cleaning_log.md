# Data Cleaning Log

## Project: Sales Orders Data Cleaning
**Dataset:** cleaned_orders.xlsx (raw input)
**Date Processed:** 2026-06-26
**Analyst:** Automated Pipeline

---

## 1. Issues Found

### Text Field Issues
- **segment**: Mixed case variants (e.g., `corporate`, `CORPORATE`, `  Corporate`), extra spaces, double spaces (`Small  Business`)
- **region**: Mixed case variants (`NORTH`, `west`, `  East`), 26 missing values
- **category**: Mixed case (`TECHNOLOGY`, `office supplies`), extra spaces (`Office  Supplies`), 14 non-standard entries
- **sub_category**: Mixed case (`COPIERS`, `storage`, `machinesа`), extra spaces
- **ship_mode**: Mixed case (`STANDARD CLASS`, `standard class`), extra spaces (`Standard  Class`), 22 missing values
- **payment_status**: Mixed case variants (`PENDING`, `failed`), minor spacing issues
- **order_status**: Mixed case variants (`COMPLETED`, `cancelled`, `  Completed`)
- **customer_name**: Minor extra spaces; some leading/trailing whitespace
- **state / city**: Minor extra spaces; mixed title casing

### Date Issues
- Multiple inconsistent formats found across order_date and ship_date:
  - `21 Jul 2024`, `08/31/2024`, `06/08/2024`, `28-11-2024`, `2024-05-24`, `20 May 2025`, `07-09-2025`
- **Ship before order date**: 22 records where ship_date < order_date
- **Missing order dates**: 0 records
- **Missing ship dates**: 0 records

### Discount Issues
- Discount stored as string percentage in some rows (e.g., `"70%"`, `"85%"`)
- **Negative discount values**: 15 records (invalid)
- **Missing discount**: 18 records
- **Discount > 100%**: 0 records

### Duplicate Issues
- **Exact duplicate rows**: 20
- **Order IDs with conflicting data**: 12 unique order_ids

### Missing Value Issues
- Region: 25 rows
- Ship mode: 21 rows
- Discount: 18 rows

---

## 2. Cleaning Actions Performed

### Text Cleaning
- Applied `strip()` to remove leading/trailing whitespace on all text fields
- Used `re.sub(r'\s+', ' ', ...)` to collapse multiple/double internal spaces
- Applied case normalization (Title Case) using canonical mapping dictionaries for:
  - `segment`, `region`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`
- Special characters removed using regex `[^\w\s\-\.,']`
- Canonical value mapping applied for category variants (e.g., `office supplies` → `Office Supplies`)

### Date Cleaning
- Parsed all date strings using multi-format parser (12 format patterns + pandas fallback)
- Standardized all dates to `dd/mm/yyyy` format in output file
- Created `order_date_parsed` and `ship_date_parsed` as datetime objects for calculations
- Created `shipping_delay_days = ship_date - order_date`

### Discount Cleaning
- Converted `"70%"` style strings to decimal (0.70)
- Missing discount set to 0.0 where all other sales fields are valid

### Duplicate Handling
- Removed 20 exact duplicate rows (kept first occurrence)
- Flagged 24 rows with conflicting order_id duplicates using `duplicate_flag = CONFLICTING_DUPLICATE`
- Did NOT silently delete conflicting duplicates

---

## 3. Business Rules Applied

| Rule | Action Taken |
|------|-------------|
| Missing `region` | Filled with "Unknown"; flagged `MISSING_REGION_FILLED` |
| Missing `ship_mode` | Filled with "Unknown"; flagged `MISSING_SHIP_MODE_FILLED` |
| Missing `discount` | Set to 0 if all other sales fields valid; flagged `MISSING_DISCOUNT_SET_ZERO` |
| Negative discount | Flagged `INVALID_NEGATIVE_DISCOUNT`; not used in `calculated_sales` |
| Discount > 100% | Flagged `INVALID_DISCOUNT_ABOVE_100PCT`; not used in `calculated_sales` |
| Cancelled orders | Excluded from completed sales summary pivot |
| Failed payment orders | Excluded from completed sales summary pivot |
| Refunded/Returned orders | Summarized in dedicated pivot sheet |
| Ship date before order date | Flagged `INVALID_SHIP_BEFORE_ORDER` in `business_rule_flag` |

---

## 4. Assumptions Made

1. **Date ambiguity**: For ambiguous dates (e.g., `06/08/2024`), `dayfirst=False` was assumed (US format MM/DD/YYYY) as a first parse attempt; multiple formats tried sequentially.
2. **Discount > 100%**: Treated as invalid. No such records were found in this dataset.
3. **Negative discounts**: Treated as data entry errors; not corrected to absolute values — flagged as invalid.
4. **Duplicate order_id logic**: Where two records share the same order_id but differ in other fields, BOTH are retained and flagged. The analyst must manually review which is authoritative.
5. **`calculated_sales`**: Computed as `quantity × unit_price × (1 − cleaned_discount)`. Invalid discounts (negative) are treated as 0 for the calculation.
6. **`calculated_profit`**: Computed as `calculated_sales − cost`.
7. **Valid completed sales**: Only records with `order_status = Completed` AND `payment_status = Paid` are included in completed sales summaries.

---

## 5. Records Removed

| Action | Count |
|--------|-------|
| Exact duplicate rows removed | 20 |
| Total records in output | 912 |

No other records were deleted. All flagged records are retained for auditability.

---

## 6. Records Flagged

| Flag | Count |
|------|-------|
| CONFLICTING_DUPLICATE | 24 |
| MISSING_REGION_FILLED | 25 |
| MISSING_SHIP_MODE_FILLED | 21 |
| MISSING_DISCOUNT_SET_ZERO | 18 |
| INVALID_NEGATIVE_DISCOUNT | 15 |
| INVALID_SHIP_BEFORE_ORDER / SHIP_BEFORE_ORDER | 22 |
| Total INVALID records | 58 |
| Total WARNING records | 59 |
| Total CLEAN records | 795 |

---

## 7. Limitations of the Cleaning Process

1. **Date format ambiguity**: Where `06/08/2024` could be June 8 or August 6, automated parsing may occasionally misinterpret. A domain expert should validate borderline cases.
2. **Conflicting duplicates unresolved**: 24 records with duplicate order_ids are flagged but not resolved — business context is needed.
3. **No address validation**: State/city combinations are not validated against a geographic database.
4. **Discount threshold**: The "allowed range" for discount is assumed to be 0–100%. Actual business-specific thresholds (e.g., max 50%) are not enforced.
5. **Product names**: Product name field was not standardized beyond basic trimming.
6. **Customer ID / segment cross-validation**: No check that a single customer_id always maps to the same segment across orders.
