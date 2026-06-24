# Cleaning Log — Part 1: Business Data Cleaning, Validation & Excel Reporting

## Dataset
- **File:** raw_orders.xlsx  
- **Original row count:** 932  
- **Columns:** 21  

---

## 1. Issues Found

| # | Issue | Count |
|---|-------|-------|
| 1 | Exact duplicate rows | 20 |
| 2 | Conflicting order_id records (same ID, different data) | 24 rows (12 unique IDs) |
| 3 | Missing region values | 26 |
| 4 | Missing ship_mode values | 22 |
| 5 | Missing discount values | 18 |
| 6 | Negative discount values | 15 |
| 7 | Discount entered as % string (e.g. "70%", "85%") | 2 |
| 8 | Multiple inconsistent date formats (DD/MM/YYYY, YYYY-MM-DD, DD Mon YYYY, DD-MM-YYYY) | All rows |
| 9 | Ship date earlier than order date | 94 |
| 10 | Inconsistent text casing and extra spaces across all categorical fields | Multiple |
| 11 | Sales/profit mismatch vs. calculated values | 57 |
| 12 | Cancelled orders included in raw dataset | 145 |
| 13 | Returned orders in raw dataset | 163 |
| 14 | Failed payment orders in raw dataset | 69 |

---

## 2. Cleaning Actions Performed

### Text Fields
- Applied `.strip()` and collapsed multiple internal spaces to single space across all text fields
- Standardized casing to Title Case for: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`
- Built canonical mapping dictionaries to resolve variant spellings (e.g. "SMALL BUSINESS", "Small  Business", "small business" → "Small Business")
- Resolved sub-category variants (e.g. "COPIERS", "copiers" → "Copiers"; "machines" → "Machines")

### Date Fields
- Parsed all date values in `order_date` and `ship_date` using Python's `dateutil.parser` to handle mixed formats
- Standardized all dates to ISO format: **YYYY-MM-DD**
- Created new column `shipping_delay_days` = ship_date − order_date
- Flagged records where `shipping_delay_days < 0` as invalid shipping records

### Duplicates
- Identified and removed 20 exact duplicate rows (kept first occurrence)
- Identified 24 rows with duplicate `order_id` but conflicting data — these were **NOT deleted** and are flagged as `REVIEW: Duplicate order_id with conflicting data`

### Discount
- Converted percentage-string values ("70%", "85%") to decimal equivalents (0.70, 0.85)
- Flagged all negative discount values as `INVALID: Negative discount` — excluded from `calculated_sales`
- Treated 18 missing discount values as 0 (where all other sales fields were valid)

### Missing Values
- Filled 26 missing `region` values with `"Unknown"` per business rule
- Filled 22 missing `ship_mode` values with `"Unknown"` per business rule

---

## 3. Business Rules Applied

| Rule Area | Action |
|-----------|--------|
| Missing `region` | Filled as "Unknown"; flagged in quality report |
| Missing `ship_mode` | Filled as "Unknown"; flagged in quality report |
| Missing `discount` | Treated as 0 where all other sales fields valid |
| Negative discount | Flagged as INVALID; excluded from calculated_sales |
| Discount above allowed range | Flagged as INVALID; excluded from calculated_sales |
| Cancelled orders | Excluded from completed sales summary in pivot reports |
| Failed payments | Excluded from completed sales summary in pivot reports |
| Refunded/Returned orders | Separately summarized in pivot_summary.xlsx (Sheet: Issues by Region) |
| Ship date before order date | Flagged as invalid shipping record in data_quality_flag |

---

## 4. Assumptions Made

1. **Discount range:** Valid discount range assumed to be 0 to 1.0 (i.e., 0% to 100%). Any value outside this range treated as invalid.
2. **Missing discount:** Treated as 0 only when `quantity`, `unit_price`, `sales`, and `cost` fields are all populated and valid.
3. **Duplicate handling:** For exact duplicates, the first occurrence is retained. For conflicting order_ids, no record is deleted — all are flagged for business review.
4. **Date parsing:** Where dates are ambiguous (e.g., "06/08/2024" could be June 8 or August 6), `dateutil.parser` defaults were applied. Assumed MM/DD/YYYY for US-style slash formats.
5. **Calculated sales formula:** `calculated_sales = quantity × unit_price × (1 − cleaned_discount)`. For records with invalid discounts, this is set to null.
6. **Completed sales definition:** Only records with `order_status = Completed` AND `payment_status ≠ Failed` are included in sales pivot summaries.

---

## 5. Records Removed

| Reason | Count |
|--------|-------|
| Exact duplicate rows | 20 |
| **Total removed** | **20** |

Records with conflicting order_ids, invalid discounts, invalid dates, or problematic order statuses were **retained but flagged** — not deleted.

---

## 6. Records Flagged

| Flag Type | Count |
|-----------|-------|
| Conflicting duplicate order_id | 24 |
| Invalid (negative) discount | 15 |
| Ship date before order date | 94 |
| Cancelled orders | 145 |
| Returned orders | 163 |
| Failed payment orders | 69 |
| Missing region/ship_mode filled | 48 |

All flags are visible in the `data_quality_flag`, `duplicate_flag`, and `discount_flag` columns of `cleaned_orders.xlsx`.

---

## 7. Limitations of the Cleaning Process

1. **Date ambiguity:** Mixed date formats with no consistent locale indicator mean some dates could be misinterpreted (e.g., "06/08/2024" = June 8 or August 6). Manual verification is recommended for edge cases.
2. **Conflicting order_ids:** 12 order IDs appear with different sales figures or statuses. The correct record cannot be determined programmatically — business team review is required.
3. **Ship-before-order anomalies:** 94 records show ship date preceding order date. These may reflect data entry errors or system timezone issues — root cause not determinable from data alone.
4. **Calculated vs. raw sales mismatch:** 57 records show a difference >₹1 between the raw `sales` column and `calculated_sales`. The raw values may include taxes or fees not visible in the dataset.
5. **Region/ship_mode "Unknown":** Filled values are placeholders. Actual geographic data should be recovered from the source system if possible.
