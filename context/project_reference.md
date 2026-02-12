# Guide: Universal List Rental Fulfillment (System5)

This guide provides a standardized framework for executing list rental projects. It abstracts client-specific details into a modular system for AI-driven SQL generation and validation.

---

## 1. Project Initialization & Variables
Before generating SQL, identify the following project-specific parameters:
* **`{{list_code}}`**: The 4-character client identifier (e.g., `m71d`). 
* **`{{list_suffix}}`**: All core tables use the suffix `_c00{{list_code}}`.
* **`{{output_table}}`**: The target table name in the `orderoutput` schema.
* **`{{recency_lockout}}`**: Months to exclude recent donors (e.g., 6).
* **`{{selection_window}}`**: Months to look back for donor activity (e.g., 24).

---

## 2. Table Mapping
Core data is stored in the following System5 tables:
* **Master File (`dmigpls.mf1name_c00{{list_code}}`)**: Contains donor IDs (`acount`), address info, and status flags.
* **Transaction File (`dmigpls.funddnrp_c00{{list_code}}`)**: Contains gift history, dates (`dnrdte`), and amounts (`"dnr$"`).
* **Field Library (`dmilibr.fundfldhp_c00{{list_code}}`)**: Contains definitions for custom fields and attributes.

---

## 3. Mandatory Suppression Logic
Standard list rental requires the following exclusions unless otherwise specified:

* **The "DHR" Rule**: Always suppress donors marked as **D** (Deceased), **H** (Do Not Mail), or **R** (Do Not Rent) in the `flags` column.
* **Flag Handling**: Use `NOT LIKE` with NULL safety (e.g., `(flags NOT LIKE '%D%' OR flags IS NULL)`) to check the 40-character bitmap.
* **Recency Lockout**: Exclude donors with a gift date (`dnrdte`) greater than or equal to the calculated lockout threshold.
* **Geography**: Trim and exclude specific states like 'AK' or 'HI' as required.

---

## 4. SQL Implementation Standards
To ensure compatibility with the System5 PostgreSQL environment, follow these rules:

* **Quoted Identifiers**: The gift amount column must be double-quoted: `"dnr$"`.
* **Date Comparison**: Compute date thresholds as integers in `YYYYMMDD` format (e.g., `20240315`) to match the `dnrdte` column type.
* **Subquery Safety**: Always include `WHERE dnrid IS NOT NULL` inside `NOT IN` clauses to prevent null-related logic failures.
* **Data Cleaning**: Apply `TRIM()` to all name, address, and state columns in the final selection to remove database padding.

---

## 5. Standard Fulfillment Workflow

1.  **Calculate Thresholds**: Use a CTE to define the `lockout_date` and `window_start` date using `CURRENT_DATE` and `INTERVAL`.
2.  **Define Eligible Pool**: Apply flag and geographic suppressions to the Master File.
3.  **Apply Lockouts**: Identify donors in the Transaction File within the lockout period and exclude them from the eligible pool.
4.  **Select Customers**: Filter for donors meeting specific gift count and cumulative amount criteria within the selection window.
5.  **Create Output**: Save the results to `orderoutput.{{output_table}}`.
6.  **Update Orders**: Record the `actual_quantity` and set status to `completed` in `public.orders`.

---