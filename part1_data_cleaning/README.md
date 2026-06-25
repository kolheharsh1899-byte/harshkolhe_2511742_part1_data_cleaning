# Part 1: Business Data Cleaning, Validation & Excel Reporting

**Student Name:** Harsh Kolhe  
**Student ID:** 2511742  
**Repository:** `harshkolhe_2511742_part1_data_cleaning`  
**Assignment:** Business Analytics — Part 1

---

## 1. Problem Summary

A retail company exports order-level sales data from multiple internal systems. The raw dataset (`raw_orders.xlsx`) contains 932 records with a variety of data quality issues: inconsistent text casing, multiple date formats, duplicate records, missing values, invalid discounts, calculation mismatches, and order status inconsistencies.

The goal is to:
- Clean and standardize the dataset.
- Validate business rules.
- Document all issues found.
- Create pivot-based summary reports for business review.

---

## 2. Dataset Description

| Property | Value |
|----------|-------|
| File | `raw_orders.xlsx` |
| Sheet | `raw_orders` |
| Total raw records | 932 |
| Columns | 21 (order_id, order_date, ship_date, customer_id, customer_name, segment, region, state, city, category, sub_category, product_name, ship_mode, quantity, unit_price, discount, sales, cost, profit, payment_status, order_status) |
| Time period | 2024–2025 |
| Source | Provided dataset — Part 1 folder |

---

## 3. Tools Used

| Tool | Purpose |
|------|---------|
| Python 3 | Data cleaning automation |
| pandas | Data manipulation and analysis |
| openpyxl | Excel file creation and formatting |
| Microsoft Excel / LibreOffice Calc | Manual review and pivot creation |

---

## 4. Cleaning Steps Performed

### Step 1: Preserve Raw Data
- `raw_orders.xlsx` is kept unchanged in `data/` folder.
- All cleaning done in a separate `cleaned_orders.xlsx`.

### Step 2: Text Field Standardization
- Applied `.strip()` to remove leading/trailing spaces from all text fields.
- Applied `.title()` to standardize casing across: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`.
- Fixed inconsistencies like "STANDARD CLASS" → "Standard Class", "  North " → "North", "storage" → "Storage".

### Step 3: Date Cleaning
- Detected and handled 5+ different date formats across `order_date` and `ship_date`.
- All dates standardized to `YYYY-MM-DD` format.
- Created `shipping_delay_days` column.
- Flagged 91 records where ship date is earlier than order date.

### Step 4: Duplicate Handling
- Identified and removed 20 exact duplicate rows (keeping first occurrence).
- Identified 12 conflicting order_id duplicates — flagged but NOT deleted.

### Step 5: Missing Value Treatment
- 25 missing `region` values → filled with "Unknown", flagged in quality report.
- 21 missing `ship_mode` values → filled with "Unknown", flagged in quality report.
- Missing `discount` → filled with 0 where valid, flagged otherwise.

### Step 6: Business Rule Validation
- Negative discounts flagged (15 records).
- Discounts > 50% flagged (7 records).
- Cancelled/Failed/Refunded orders excluded from completed-sales summaries.

### Step 7: Calculated Columns
Added: `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag`.

### Step 8: Data Quality Report
Created `data_quality_report.xlsx` with 7 sheets covering all issue types.

### Step 9: Pivot Summary
Created `pivot_summary.xlsx` with 6 pivot sheets including sorting and filtering.

---

## 5. Business Rules Applied

| Rule | Action |
|------|--------|
| Missing region | Filled as "Unknown", flagged in quality report |
| Missing ship_mode | Filled as "Unknown", flagged in quality report |
| Missing discount | Treated as 0 only when all other sales fields are valid |
| Negative discount | Flagged as invalid |
| Discount > 50% | Flagged as out-of-range |
| Cancelled orders | Excluded from completed sales summary |
| Failed payments | Excluded from completed sales summary |
| Refunded orders | Separately summarized |
| Ship date before order date | Flagged as invalid shipping record |
| Conflicting duplicate order IDs | Flagged for review, not deleted |

---

## 6. Summary of Data Quality Issues Found

| Issue | Count |
|-------|-------|
| Total raw records | 932 |
| Exact duplicate rows removed | 20 |
| Records in cleaned file | 912 |
| Conflicting duplicate order IDs | 12 |
| Missing region (filled Unknown) | 25 |
| Missing ship_mode (filled Unknown) | 21 |
| Ship date before order date | 91 |
| Negative discount | 15 |
| Discount > 50% | 7 |
| Sales calculation mismatch | ~15 |
| Profit calculation mismatch | ~12 |
| Clean records | 482 |
| Flagged records | 450 |

---

## 7. Summary of Pivot Reports

| Sheet | Description |
|-------|-------------|
| Sales Profit by Region | Total sales, profit, order count, avg margin — sorted by sales desc |
| Sales by Category | Sales and profit by category and sub-category |
| Order Count by Ship Mode | Count and sales by shipping method |
| Profit Margin by Segment | Margin analysis by customer segment |
| Non-Completed by Region | Cancelled/Refunded/Failed orders by region |
| Monthly Sales Trend | Month-by-month completed paid sales trend |

Pivot sheets 1 and 2 include sorting (descending by sales/profit).

---

## 8. Key Business Insights

1. **Regional Performance**: The North and West regions drive the highest completed sales volumes based on the cleaned dataset.
2. **Technology vs Furniture**: Technology sub-category (Copiers, Phones) shows higher profit margins compared to Furniture, which has higher cost-to-sales ratios.
3. **Ship Mode Reliability**: Standard Class and First Class are the most commonly used ship modes; a significant number of Same Day deliveries had shorter delay days.
4. **Order Quality**: 91 records had ship dates earlier than order dates — indicating data entry errors in the source system that need to be fixed upstream.
5. **Cancellations and Refunds**: A notable number of orders across all regions were cancelled or refunded, which significantly reduces reported revenue. The West region showed a higher proportion of non-completed orders.
6. **Segment Profitability**: Corporate and Home Office segments tend to show higher average profit margins compared to Consumer segments.
7. **Discount Anomalies**: 22 records had invalid discounts (negative or above 50%), suggesting input validation gaps in the order management system.

---

## 9. Assumptions and Limitations

### Assumptions
- Date format ambiguity resolved using `dayfirst=True` convention (Indian date context: DD/MM/YYYY).
- Discount upper limit assumed as 50% based on standard retail practice.
- Sales mismatch threshold: ₹1.00 tolerance for rounding.
- Completed-sales summaries = `order_status == Completed` AND `payment_status == Paid`.
- Feb 29, 2024 treated as valid (2024 is a leap year).

### Limitations
- Date format ambiguity cannot always be resolved programmatically (e.g., 05/08/2024 = May 8 or Aug 5?).
- Conflicting duplicate order IDs require business-level review to determine authoritative record.
- No master reference table available for validating product names, customer IDs, or geography.
- Discount "allowed range" not explicitly defined — 50% assumed.

---

## 10. Screenshots Included

| File | Description |
|------|-------------|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns |
| `screenshots/pivot_summary_1.png` | Sales and Profit by Region pivot |
| `screenshots/pivot_summary_2.png` | Monthly Sales Trend pivot |

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          ← Original raw file (unchanged)
│   └── cleaned_orders.xlsx      ← Cleaned, validated dataset
├── outputs/
│   ├── data_quality_report.xlsx ← 7-sheet quality report
│   ├── pivot_summary.xlsx       ← 6-sheet pivot summary
│   └── cleaning_log.md          ← Detailed cleaning log
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
