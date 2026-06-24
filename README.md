# Part 1: Business Data Cleaning, Validation & Excel Reporting

## 1. Problem Summary

A retail company exported order-level sales data from multiple internal systems. The raw dataset contained inconsistencies including mixed date formats, duplicate records, missing values, invalid discounts, text casing errors, and order status anomalies. The goal was to produce a clean, validated, analysis-ready dataset along with summary reports for business review.

---

## 2. Dataset Description

| Attribute | Detail |
|-----------|--------|
| File | raw_orders.xlsx |
| Original rows | 932 |
| Columns | 21 |
| Key fields | order_id, order_date, ship_date, customer_name, segment, region, category, sub_category, ship_mode, quantity, unit_price, discount, sales, cost, profit, payment_status, order_status |

---

## 3. Tools Used

- **Microsoft Excel** — data inspection, pivot tables, output reports
- **Python (pandas, openpyxl, dateutil)** — data cleaning, validation, calculated columns, report generation
- **Markdown** — cleaning log documentation

---

## 4. Cleaning Steps Performed

1. **Preserved raw data** — `raw_orders.xlsx` kept unchanged in `data/`
2. **Cleaned text fields** — stripped extra spaces, standardized casing, resolved variant spellings across segment, region, category, sub_category, ship_mode, payment_status, order_status
3. **Standardized dates** — converted all mixed date formats to YYYY-MM-DD; created `shipping_delay_days` column
4. **Removed exact duplicates** — 20 exact duplicate rows removed
5. **Flagged conflicting records** — 24 rows with duplicate order_ids but conflicting data flagged for review
6. **Cleaned discounts** — converted % strings to decimals; flagged negative and out-of-range values; treated 18 missing discounts as 0
7. **Filled missing fields** — 26 missing region and 22 missing ship_mode values filled as "Unknown" per business rules
8. **Created calculated columns** — 8 new columns added (see below)
9. **Added data quality flags** — every record classified as CLEAN or WARNING

---

## 5. Business Rules Applied

| Rule | Action |
|------|--------|
| Missing region / ship_mode | Filled as "Unknown" |
| Missing discount | Treated as 0 where other fields valid |
| Negative or >100% discount | Flagged INVALID; excluded from calculations |
| Cancelled orders | Excluded from completed sales summary |
| Failed payment orders | Excluded from completed sales summary |
| Returned orders | Separately summarized |
| Ship date < order date | Flagged as invalid shipping record |

---

## 6. Summary of Data Quality Issues Found

| Issue | Count |
|-------|-------|
| Exact duplicate rows removed | 20 |
| Conflicting order_id rows flagged | 24 |
| Missing region (filled) | 26 |
| Missing ship_mode (filled) | 22 |
| Missing discount (treated as 0) | 18 |
| Negative discount (flagged) | 15 |
| Ship date before order date | 94 |
| Cancelled orders | 145 |
| Returned orders | 163 |
| Failed payment orders | 69 |
| Sales calculation mismatches | 57 |

---

## 7. Summary of Final Pivot Reports (`pivot_summary.xlsx`)

| Sheet | Contents |
|-------|----------|
| Sales by Region | Total sales and profit by region — sorted by sales descending |
| Sales by Category | Sales and profit by category and sub-category |
| Orders by Ship Mode | Order count and sales by ship mode — sorted by count descending |
| Margin by Segment | Profit margin % by customer segment — sorted descending |
| Issues by Region | Cancelled, returned, and failed orders by region |
| Monthly Sales Trend | Month-wise sales and profit trend (completed orders only) |

---

## 8. Key Business Insights

- The **North** region generates the highest completed sales revenue
- **Furniture** is the top-selling category by revenue, though **Office Supplies** has higher order volume
- **Standard Class** is the most commonly used shipping mode
- **Returned and cancelled orders** represent a significant proportion (~33%) of all records — warranting a dedicated review
- 94 records show ship date before order date — these likely reflect data entry errors in the source system
- **Corporate** segment shows the highest profit margin among all customer segments

---

## 9. Assumptions and Limitations

**Assumptions:**
- Valid discount range: 0 to 1.0 (0%–100%)
- Missing discounts treated as 0 where other fields are populated
- For ambiguous dates, MM/DD/YYYY assumed for slash-delimited formats
- Completed sales = order_status is "Completed" AND payment_status is not "Failed"

**Limitations:**
- 12 order_ids have conflicting records that cannot be resolved without business input
- 57 records show sales values differing from the recalculated figure — possible undocumented fees or rounding
- "Unknown" region/ship_mode values are placeholders pending source system recovery

---

## 10. Screenshots

| File | Contents |
|------|----------|
| screenshots/raw_data_preview.png | Raw dataset before any cleaning |
| screenshots/cleaned_data_preview.png | Cleaned dataset with all calculated columns |
| screenshots/pivot_summary_1.png | Sales and profit by region pivot |
| screenshots/pivot_summary_2.png | Monthly sales trend pivot |

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
