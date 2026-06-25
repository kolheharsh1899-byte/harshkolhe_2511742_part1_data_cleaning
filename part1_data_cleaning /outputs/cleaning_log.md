# Data Cleaning Log — Part 1: Business Data Cleaning, Validation & Excel Reporting

**Student Name:** Harsh Kolhe  
**Student ID:** 2511742  
**Date:** June 2025  
**Dataset:** raw_orders.xlsx (Retail Company Order-Level Sales Data)

---

## 1. Issues Found

### 1.1 Text Field Issues
| Field | Issue | Count |
|-------|-------|-------|
| region | Extra leading/trailing spaces (e.g., "  North ") | ~15 records |
| region | Missing values (blank) | 25 records |
| segment | Trailing spaces (e.g., "Corporate ") | ~8 records |
| ship_mode | Inconsistent case (e.g., "STANDARD CLASS", "FIRST CLASS") | ~12 records |
| payment_status | Trailing spaces (e.g., "Paid ") | ~5 records |
| sub_category | Lowercase inconsistency (e.g., "storage" instead of "Storage") | ~3 records |
| ship_mode | Missing values (blank) | 21 records |
| order_status | Mixed casing | ~6 records |

### 1.2 Date Issues
| Issue | Count |
|-------|-------|
| Multiple date formats (DD/MM/YYYY, MM/DD/YYYY, YYYY-MM-DD, DD-MM-YYYY, DD Mon YYYY) | 932 records |
| Ship date earlier than order date | 91 records |
| Feb 29 2024 (leap year — valid) ship date noted | 1 record |

### 1.3 Duplicate Issues
| Issue | Count |
|-------|-------|
| Exact duplicate rows (identical across all columns) | 20 rows |
| Records after removing exact duplicates | 912 records |
| Conflicting duplicate order_id (same ID, different data) | 12 order IDs |

### 1.4 Discount Issues
| Issue | Count |
|-------|-------|
| Negative discount values | 15 records |
| Discount above 50% (high/unusual range) | 7 records |
| Missing discount (blank) | ~8 records |

### 1.5 Sales / Profit Mismatch
- Some records showed sales values that did not match `quantity × unit_price × (1 - discount)` by more than ₹1.
- Some records showed profit values that did not match `sales - cost` by more than ₹1.
- These were flagged in `sales_mismatch_flag` and `profit_mismatch_flag` columns.

### 1.6 Order Status Issues
- Records with `order_status = Cancelled` and `payment_status = Failed` or `Refunded` must NOT contribute to completed sales summaries.
- Refunded orders must be separately summarized.

---

## 2. Cleaning Actions Performed

### 2.1 Text Cleaning
- Applied `.strip()` to all text fields to remove leading and trailing spaces.
- Applied `.title()` to standardize casing (e.g., "STANDARD CLASS" → "Standard Class").
- Standardized field-by-field: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`.

### 2.2 Date Cleaning
- Identified 5+ different date formats across `order_date` and `ship_date` columns.
- Built a multi-format parser to detect and convert all formats to `YYYY-MM-DD` standard.
- Created `shipping_delay_days` = `ship_date` − `order_date` (in days) where both dates are valid.
- Flagged ship-before-order records in `date_issue` column.

### 2.3 Duplicate Handling
- Identified 20 exact duplicate rows using full-row comparison.
- Removed exact duplicates keeping the first occurrence.
- Identified 12 conflicting order_id duplicates (same order_id, different values) — flagged with `dup_flag = "Conflicting Duplicate - Flagged"`.
- Conflicting duplicates were NOT silently deleted; they are visible in `cleaned_orders.xlsx` with the flag.

### 2.4 Missing Values
- `region`: 25 missing values → filled with "Unknown" and flagged.
- `ship_mode`: 21 missing values → filled with "Unknown" and flagged.
- `discount`: missing values → filled with 0 where all other sales fields (quantity, unit_price, sales, cost, profit) were valid; flagged otherwise.

### 2.5 Discount Validation
- 15 records with negative discount → flagged as "Invalid: Negative Discount".
- 7 records with discount > 50% → flagged as "Invalid: Discount Above Allowed Range (>50%)".

### 2.6 Calculated Columns Added
| Column | Formula |
|--------|---------|
| `calculated_sales` | `quantity × unit_price × (1 − discount)` |
| `calculated_profit` | `sales − cost` |
| `profit_margin` | `(profit / sales) × 100` |
| `shipping_delay_days` | `ship_date − order_date` (days) |
| `order_month` | Extracted from `order_date` (YYYY-MM) |
| `order_year` | Extracted from `order_date` (4-digit year) |
| `data_quality_flag` | "Clean" or "Flagged" based on all checks |

---

## 3. Business Rules Applied

| Rule Area | Rule Applied |
|-----------|-------------|
| Missing region | Filled as "Unknown" and flagged in quality report |
| Missing ship_mode | Filled as "Unknown" and flagged in quality report |
| Missing discount | Treated as 0 only if all other sales fields are valid |
| Negative discount | Flagged as "Invalid: Negative Discount" |
| Discount > 50% | Flagged as "Invalid: Discount Above Allowed Range" |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Separately summarized in pivot report (Sheet 5) |
| Ship date before order date | Flagged as invalid shipping record |
| Conflicting duplicates | Flagged with `dup_flag`, NOT silently deleted |
| Raw file | `raw_orders.xlsx` preserved unchanged in `data/` folder |

---

## 4. Assumptions Made

1. **Date format ambiguity**: Where a date like `05/08/2024` could be May 8 or August 5, the `dayfirst=True` convention was applied for Indian regional context where DD/MM/YYYY is common.
2. **Discount threshold**: Discounts above 50% were flagged as unusual based on standard retail practice. The exact upper bound was not specified in the problem, so 50% was used as the threshold.
3. **Sales mismatch threshold**: A tolerance of ₹1.00 was used to flag calculation mismatches, accounting for rounding differences.
4. **Profit mismatch**: Calculated as `sales − cost`. Differences > ₹1 were flagged.
5. **Conflicting duplicates**: Records sharing an `order_id` but differing in other fields were flagged, not removed. The business must decide which record is authoritative.
6. **Feb 29, 2024**: Treated as valid (2024 is a leap year).
7. **Completed-sales summaries** include only records where `order_status = Completed` AND `payment_status = Paid`.

---

## 5. Records Removed

| Action | Count |
|--------|-------|
| Exact duplicate rows removed | 20 |
| Total records in cleaned file | 912 |

No conflicting duplicate records were silently deleted. They remain in the cleaned file with a clear flag.

---

## 6. Records Flagged

| Flag Type | Count |
|-----------|-------|
| Conflicting duplicate order IDs | ~24 records (12 pairs) |
| Negative discount | 15 |
| Discount above allowed range | 7 |
| Ship date before order date | 91 |
| Missing region (filled as Unknown) | 25 |
| Missing ship_mode (filled as Unknown) | 21 |
| Sales calculation mismatch | ~15 |
| Profit calculation mismatch | ~12 |
| Cancelled / Returned / Failed / Refunded status | ~200+ |

---

## 7. Limitations of Cleaning Process

1. **Date ambiguity**: Some dates like `07/08/2024` are ambiguous (July 8 vs August 7). The `dayfirst=True` heuristic was applied but may not be 100% accurate for all records.
2. **Discount threshold**: The "allowed range" for discounts was assumed to be 0–50%. The actual business policy was not provided.
3. **Conflicting duplicates**: The correct record among conflicting duplicates cannot be determined without business context. Both records are flagged for manual review.
4. **Multi-format dates**: Five or more date formats were detected. If additional formats exist in the data, they may not have been parsed correctly and would appear as missing.
5. **Currency rounding**: All monetary values were rounded to 2 decimal places. Minor rounding differences from the source system are possible.
6. **No external reference data**: Product names, customer IDs, and geography fields could not be validated against a master reference table.
