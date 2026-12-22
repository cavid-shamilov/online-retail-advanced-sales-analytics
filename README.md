# retail-advanced-sales-analytics

## 1. Project Overview

This project analyzes Walmart retail sales data using SQL Server, with the goal of exploring sales performance, seasonality, forecasting, holiday effects, markdown impact, and store and department performance.

The dataset contains weekly sales information from 45 Walmart stores, covering the period from February 2010 to November 2012.

**Dataset:** [Walmart Retail Data Analytics – Kaggle](https://www.kaggle.com/datasets/manjeetsingh/retaildataset)

**Database:** `Walmart_Sales_Analytics`

**Tools:** SQL Server, SQL Server Management Studio (SSMS)

## 2. Dataset Structure

The project dataset consists of three CSV files:

| Table | Description |
|---|---|
| `features` | Store-level information, including temperature, fuel prices, markdowns, CPI, unemployment, and holiday indicators. |
| `sales` | Weekly sales records for individual stores and departments. |
| `stores` | Store-level information, including store type and size. |

*The `stores` table is pending data preparation.*

## 3. Data Preparation — Features Table

### Initial Import
- Imported all columns as `NVARCHAR(100)`.
- Total records: **8,190**.
- Created a backup table: `dbo.features_backup`.

### Data Cleaning
- Converted `Store` to `INT`.
- Converted `Date` to `DATE` using `TRY_CONVERT` with style `103` (DD/MM/YYYY).
- Converted `Temperature`, `Fuel_Price`, `MarkDown1`–`MarkDown5`, `CPI`, and `Unemployment` to `FLOAT`.
- Converted `IsHoliday` to `BIT`.
- Replaced `'NA'` values in `MarkDown1`–`MarkDown5`, `CPI`, and `Unemployment` with `NULL`.
- Successfully converted all 8,190 date values.
- No duplicate `(Store, Date)` combinations were found.

### Final Data Validation
- Total records: **8,190**
- Holiday records (`IsHoliday = 1`): **585**
- Non-holiday records (`IsHoliday = 0`): **7,605**
- `Store` and `Date` are NOT NULL.
- Created composite primary key: `PK_features (Store, Date)`.

## 4. Data Preparation — Sales Table

### Initial Import
- Imported all columns as `NVARCHAR(100)`.
- Total records: **421,570**.
- Created a backup table: `dbo.sales_backup`.

### Data Cleaning
- Converted `Store` and `Dept` to `INT`.
- Converted `Date` to `DATE` using style `103` (DD/MM/YYYY).
- Converted `Weekly_Sales` to `FLOAT`.
- Converted `IsHoliday` to `BIT`.
- Successfully converted all 421,570 date values.
- No invalid values were found in the initial type-conversion checks.
- No duplicate `(Store, Dept, Date)` combinations were found.

### Sales Data Quality Checks

| Check | Result |
|---|---:|
| Total records | 421,570 |
| Unique stores | 45 |
| Unique departments | 81 |
| Negative sales records | 1,285 |
| Zero sales records | 73 |
| Positive sales records | 420,212 |
| Missing values in initial audit | 0 |

**Negative and Zero Sales Investigation**

Negative sales values were retained after investigation rather than automatically deleted. They appeared across multiple stores, departments, and dates.

Zero-sales records were also retained because they may represent legitimate periods with no recorded sales.

### Weekly Sales Profile

| Metric | Value |
|---|---:|
| Minimum Weekly Sales | -4,988.94 |
| Maximum Weekly Sales | 693,099.36 |
| Average Weekly Sales | 15,981.26 |
| Total Weekly Sales | 6,737,218,987.11 |

### Final Data Validation
- Created composite primary key: `PK_sales (Store, Dept, Date)`.
- All columns are NOT NULL.
- Verified that all sales records have matching store/date records in `features`.

## 5. Relationships and Referential Integrity

Created a foreign key between `sales` and `features`:

`FK_sales_features`

**Relationship:**

`dbo.sales (Store, Date)` → `dbo.features (Store, Date)`

This relationship ensures that every sales record references an existing store/date combination in the features table.

### Relationship Validation

| Validation | Result |
|---|---:|
| Total sales records checked | 421,570 |
| Sales records without matching features | 0 |
| IsHoliday mismatches | 0 |

Both relationship coverage and holiday consistency checks passed successfully.

## 6. Current Progress

- [x] Import and clean `features`
- [x] Validate `features`
- [x] Create `features` primary key
- [x] Import and clean `sales`
- [x] Validate `sales`
- [x] Create `sales` primary key
- [x] Create foreign key between `sales` and `features`
- [x] Validate relationship coverage
- [x] Validate `IsHoliday` consistency
- [ ] Import and clean `stores`
- [ ] Final database-wide validation
- [ ] Exploratory Data Analysis (EDA)
- [ ] Sales performance analysis
- [ ] Seasonality analysis
- [ ] Forecasting
- [ ] Holiday and markdown impact analysis
- [ ] Store and department performance analysis
- [ ] Business insights and recommendations



