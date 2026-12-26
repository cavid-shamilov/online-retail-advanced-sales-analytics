# Walmart Retail Data Analytics

## 1. Project Overview

This project focuses on analyzing Walmart retail sales data using SQL Server. The main objective is to identify sales patterns, understand store and department performance, evaluate seasonal trends, and investigate the impact of holidays and markdowns on weekly sales.

The project uses historical weekly sales data from 45 Walmart stores, covering the period from February 2010 to November 2012.

**Dataset:** [Walmart Retail Data Analytics – Kaggle](https://www.kaggle.com/datasets/manjeetsingh/retaildataset)

**Database:** `Walmart_Sales_Analytics`

**Tools:** SQL Server, SQL Server Management Studio (SSMS)

## 2. Dataset Description

The dataset consists of three CSV files:

| Table | Description | Records |
|---|---|---:|
| `sales` | Weekly sales data for individual stores and departments | 421,570 |
| `features` | Store-level external factors, including temperature, fuel prices, markdowns, CPI, unemployment, and holiday indicators | 8,190 |
| `stores` | Store-level information, including store type and size | 45 |
| **Total** | | **429,805** |

## 3. Database Schema and Relationships

The database contains three tables connected through primary and foreign keys.

### Primary Keys

| Table | Primary Key |
|---|---|
| `sales` | `Store, Dept, Date` |
| `features` | `Store, Date` |
| `stores` | `Store` |

### Foreign Keys

| Foreign Key | Referencing Table | Referenced Table |
|---|---|---|
| `FK_sales_features` | `sales (Store, Date)` | `features (Store, Date)` |
| `FK_sales_stores` | `sales (Store)` | `stores (Store)` |

Both foreign keys were successfully created and validated. SQL Server confirmed that they are enabled and trusted.

## 4. Data Preparation and Cleaning

### 4.1 Features Table

**Initial Import**
- Imported 8,190 records.
- Created a backup table: `dbo.features_backup`.
- Initial columns were imported as `NVARCHAR(100)`.

**Data Type Conversion**

| Column | Final Data Type | Allow NULL |
|---|---|---|
| `Store` | INT | No |
| `Date` | DATE | No |
| `Temperature` | FLOAT | No |
| `Fuel_Price` | FLOAT | No |
| `MarkDown1` | FLOAT | Yes |
| `MarkDown2` | FLOAT | Yes |
| `MarkDown3` | FLOAT | Yes |
| `MarkDown4` | FLOAT | Yes |
| `MarkDown5` | FLOAT | Yes |
| `CPI` | FLOAT | Yes |
| `Unemployment` | FLOAT | Yes |
| `IsHoliday` | BIT | No |

**Cleaning and Validation**
- Replaced `'NA'` values in markdown, CPI, and unemployment columns with `NULL`.
- Converted dates using `TRY_CONVERT` with style `103` (DD/MM/YYYY).
- Successfully converted all 8,190 date values.
- No duplicate `(Store, Date)` combinations were found.
- Created composite primary key: `PK_features (Store, Date)`.

**Holiday Distribution**

| IsHoliday | Records |
|---|---:|
| 0 | 7,605 |
| 1 | 585 |
| **Total** | **8,190** |

### 4.2 Sales Table

**Initial Import**
- Imported 421,570 records.
- Created a backup table: `dbo.sales_backup`.
- Initial columns were imported as `NVARCHAR(100)`.

**Data Type Conversion**

| Column | Final Data Type | Allow NULL |
|---|---|---|
| `Store` | INT | No |
| `Dept` | INT | No |
| `Date` | DATE | No |
| `Weekly_Sales` | FLOAT | No |
| `IsHoliday` | BIT | No |

**Cleaning and Validation**
- Converted `Store` and `Dept` to `INT`.
- Converted `Date` to `DATE` using style `103`.
- Successfully converted all 421,570 date values.
- Converted `Weekly_Sales` to `FLOAT`.
- Converted `IsHoliday` from TRUE/FALSE to BIT (1/0).
- No invalid values were found during the initial data type conversion checks.
- No duplicate `(Store, Dept, Date)` combinations were found.
- Created composite primary key: `PK_sales (Store, Dept, Date)`.

**Sales Data Quality Analysis**

| Metric | Result |
|---|---:|
| Total records | 421,570 |
| Unique stores | 45 |
| Unique departments | 81 |
| Negative sales records | 1,285 |
| Zero sales records | 73 |
| Positive sales records | 420,212 |

**Weekly Sales Statistics**

| Metric | Value |
|---|---:|
| Minimum | -4,988.94 |
| Maximum | 693,099.36 |
| Average | 15,981.26 |
| Total Weekly Sales | 6,737,218,987.11 |

**Negative and Zero Sales Investigation**

Negative sales records were investigated before making any cleaning decisions. They were distributed across multiple stores, departments, and dates rather than being isolated to a specific group.

Therefore, negative sales values were retained instead of being automatically deleted.

Zero-sales records were also retained because they may represent legitimate periods without recorded sales.

### 4.3 Stores Table

**Initial Import**
- Imported 45 records.
- Assigned appropriate data types during the initial import.

**Final Data Types**

| Column | Data Type | Allow NULL |
|---|---|---|
| `Store` | INT | No |
| `Type` | VARCHAR(1) | No |
| `Size` | INT | No |

**Cleaning and Validation**
- Confirmed that all 45 store IDs are unique.
- Confirmed that there are no NULL values in the three columns.
- Identified three distinct store types: A, B, and C.
- Created primary key: `PK_stores (Store)`.

**Store Type Analysis**

| Store Type | Store Count | Minimum Size | Maximum Size | Average Size |
|---|---:|---:|---:|---:|
| A | 22 | 39,690 | 219,622 | 177,247.73 |
| B | 17 | 34,875 | 140,167 | 101,190.71 |
| C | 6 | 39,690 | 42,988 | 40,541.67 |
| **Total** | **45** | | | |

**Initial Observations**
- Type A represents the largest group, with 22 stores.
- Type B stores have an average size of approximately 101,191.
- Type C stores are the smallest group, with 6 stores.
- The average size of Type A stores is approximately 4.4 times that of Type C stores.

## 5. Referential Integrity and Relationship Validation

After creating the primary and foreign keys, additional validation queries were executed.

### Sales and Features Relationship

Relationship:

`dbo.sales (Store, Date)` → `dbo.features (Store, Date)`

| Validation | Result |
|---|---:|
| Total sales records checked | 421,570 |
| Records without matching features | 0 |
| IsHoliday mismatches | 0 |

All sales records have a corresponding store/date record in the features table.

The `IsHoliday` values were also consistent between both tables.

### Sales and Stores Relationship

Relationship:

`dbo.sales (Store)` → `dbo.stores (Store)`

| Validation | Result |
|---|---:|
| Total sales records checked | 421,570 |
| Unique stores in sales | 45 |
| Matched stores | 45 |
| Unmatched sales records | 0 |

All 45 stores referenced in the sales table exist in the stores table.

## 6. Final Database Validation

The final row count verification confirmed that all three tables retained their expected record counts.

| Table | Final Records |
|---|---:|
| `features` | 8,190 |
| `sales` | 421,570 |
| `stores` | 45 |
| **Total** | **429,805** |

All primary keys and foreign keys were successfully created and validated.

## 7. Project Progress

### Completed
- [x] Dataset selection and download
- [x] Database creation
- [x] Import of all three CSV files
- [x] Data type conversion
- [x] Missing value investigation
- [x] Duplicate record checks
- [x] Negative and zero sales investigation
- [x] Primary key creation
- [x] Foreign key creation
- [x] Referential integrity validation
- [x] Holiday consistency validation
- [x] Store type analysis
- [x] Final row count verification

### Upcoming Analysis
- [ ] Exploratory Data Analysis (EDA)
- [ ] Overall sales performance analysis
- [ ] Store and department performance analysis
- [ ] Seasonality analysis
- [ ] Sales forecasting
- [ ] Target vs Actual analysis
- [ ] Variance analysis
- [ ] Holiday impact analysis
- [ ] Markdown impact analysis
- [ ] Statistical sales analysis
- [ ] Business insights and recommendations

## 8. Project Objective

The ultimate goal is to transform raw retail data into meaningful business insights that can support better sales planning, inventory management, promotional strategies, and store performance evaluation.




# SQL Business Questions

## Phase 1 — Basic Sales Analysis

**1. How many sales records are stored in the dataset?**

```sql
select count(*) as [Number of Sales Records]
from sales
```

**2. How many unique stores and departments are included in the dataset?**

```sql
select count(distinct store) as Unique_Store,
count(distinct dept) as Unique_Departmens
from sales
```

**3. What is the date range covered by the dataset?**  

```sql
select min(date) as min_date,
max(date) as max_date
from sales
```

**4. What are the total, average, minimum, and maximum weekly sales?**

```sql
select 
cast(sum(weekly_sales) as decimal(18,2)) as Total_Weekly_Sales,
min(weekly_sales) as min_weekly_sales,
max(weekly_sales) as max_weekly_sales,
cast(avg(weekly_sales)  as decimal(18,2)) as avg_weekly_sales
from sales
```

**5. What are the total sales for each store?**

```sql
select
Store,
cast(sum(Weekly_Sales) as decimal(18,2)) as Total_Sales
from sales
group by Store
order by Total_Sales desc;
```

**6. What are the total sales for each department?**

```sql
select 
dept,
cast(sum(weekly_sales) as decimal(18,2)) as Total_Weekly_Sales
from sales
group by dept
order by Total_Weekly_Sales desc
```

**7. Which are the top 10 stores with the highest total sales?**

```sql
select top 10
store,
cast(sum(weekly_sales) as decimal(18,2)) as Total_Weekly_Sales
from sales
group by store
order by Total_Weekly_Sales desc
```

**8. Which are the top 10 departments with the highest total sales?**

```sql
select top 10
dept,
cast(sum(weekly_sales) as decimal(18,2)) as Total_Weekly_Sales
from sales
group by dept
order by Total_Weekly_Sales desc
```

## Phase 2 — Store & Department Performance

**9. What is the average weekly sales amount for each store?**

```sql
WITH Store_Weekly_Sales AS
(
    SELECT
        Store,
        Date,
        SUM(Weekly_Sales) AS Weekly_Total
    FROM sales
    GROUP BY Store, Date
)
SELECT
    Store,
    CAST(AVG(Weekly_Total) AS DECIMAL(18,2)) AS Avg_Weekly_Sales
FROM Store_Weekly_Sales
GROUP BY Store
ORDER BY Avg_Weekly_Sales DESC;
```

**10. What percentage of total sales does each store contribute?**

```sql
select
store,
sum(weekly_Sales) as Store_Sales,
sum(sum(weekly_sales)) over () as Total_Sales,
cast(sum(weekly_Sales) * 100.0 / sum(sum(weekly_Sales)) over () as decimal(18, 2)) as Contribution_Pct
from sales
group by Store
order by Store_Sales desc
```

**11. What are the total sales for each store type (A, B, and C)?**

```sql
select
type,
sum(weekly_Sales) as Total_Sales
from sales as sa
inner join stores as st
on sa.store=st.store
group by type
order by Total_Sales desc
```

**12. What is the average weekly sales amount for each store type?**

```sql
WITH Store_Weekly_Sales AS
(
    SELECT
        sa.Store,
        st.Type,
        sa.Date,
        SUM(sa.Weekly_Sales) AS Weekly_Total
    FROM sales AS sa
    INNER JOIN stores AS st
        ON sa.Store = st.Store
    GROUP BY sa.Store, st.Type, sa.Date
)
SELECT
    Type,
    CAST(AVG(Weekly_Total) AS DECIMAL(18,2)) AS Avg_Weekly_Sales
FROM Store_Weekly_Sales
GROUP BY Type
ORDER BY Avg_Weekly_Sales DESC;
```

**13. Which department generates the highest sales in each store**?

```sql
with Total as(
select store,
dept,
sum(weekly_sales) as Total_Sales,
rank() over(partition by store order by sum(weekly_sales) desc) as Rank_No
from sales
group by store,dept
)

select  store,
dept,
Total_Sales,
Rank_No
from Total
where Rank_No=1
```

**14. Which department generates the lowest sales in each store?**

```sql
with Total as(
select store,
dept,
sum(weekly_sales) as Total_Sales,
rank() over(partition by store order by sum(weekly_sales) asc) as Rank_No
from sales
group by store,dept
)

select  store,
dept,
Total_Sales,
Rank_No
from Total
where Rank_No=1
```

**15. What is the sales difference between the highest-performing and lowest-performing stores?**

```sql
with Total as(
select store,
sum(weekly_sales) as Total_Sales
from sales 
group by store
)
select 
max(total_sales)-min(total_sales) as Sales_Difference
from Total
```

**16. Is there a relationship between store size and total sales?**

```sql
select sa.store,
st.size,
cast(sum(weekly_sales) as decimal(18,2)) as [Total Sales]
from sales as sa
inner join stores as st
on sa.store=st.store
group by sa.store,st.size
order by size desc
```

## Phase 3 — Time Series & Seasonality Analysis

**17. What are the total sales for each year?**

```sql
select datepart(year, date) as [Year],
cast(sum(weekly_Sales) as decimal(18,2)) as [Total Sales]
from sales 
group by datepart(year, date)
```

**18. What are the total sales for each month?**

```sql
select datename(month, date) as [Month],
cast(sum(weekly_Sales) as decimal(18,2)) as [Total Sales]
from sales 
group by month(date),
datename(month, date)
order by month(date)
```

**19. Which month has the highest sales in each year?**

```sql
with Total as(
select year(date) as [Year],
datename(month, date) as [Month],
cast(sum(weekly_sales) as decimal(18,2)) as Total_Sales,
rank() over(partition by year(DATE) order by sum(weekly_sales) desc) as Rank_No
from sales
group by year(date),datename(month, date)
)

select  Year,
Month,
Total_Sales,
Rank_No
from Total
where Rank_No=1
```

**20. How do weekly sales change over time?**

```sql
select 
date,
cast(sum(weekly_sales) as decimal(18,2)) as Total_Sales
from sales
group by date
order by date
```

**21. Which week has the highest sales for each store?**
```
WITH Weekly_Sales_By_Store AS (
SELECT
store,
[date],
CAST(SUM(weekly_sales) AS DECIMAL(18, 2)) AS Total_Sales
FROM sales
GROUP BY
store,
[date]
),
Ranked_Weeks AS (
SELECT
store,
[date],
Total_Sales,
RANK() OVER (
PARTITION BY store
ORDER BY Total_Sales DESC
) AS Rank_No
FROM Weekly_Sales_By_Store
)
SELECT
store,
[date] AS Best_Week,
Total_Sales,
Rank_No
FROM Ranked_Weeks
WHERE Rank_No = 1
ORDER BY store, [date];
```

**22. How much did weekly sales increase or decrease compared to the previous week?**

```sql
WITH Weekly_Sales AS (
SELECT
Date,
CAST(SUM(Weekly_Sales) AS DECIMAL(18,2)) AS Total_Sales
FROM sales
GROUP BY Date
),
Previous_Week AS (
SELECT
Date,
Total_Sales,
LAG(Total_Sales) OVER (ORDER BY Date) AS Previous_Week_Sales
FROM Weekly_Sales
)
SELECT
Date,
Total_Sales,
Previous_Week_Sales,
CAST(
Total_Sales - Previous_Week_Sales
AS DECIMAL(18,2)
) AS Sales_Difference
FROM Previous_Week
ORDER BY Date;
```

**23. What is the four-week moving average of sales for each store?**

```sql
WITH Moving_Average AS (
SELECT
store,
[date],
CAST(SUM(weekly_sales) AS DECIMAL(18, 2)) AS Total_Sales
FROM sales
GROUP BY
store,
[date]
)
SELECT
store,
[date],
Total_Sales,
cast(AVG(Total_Sales) OVER (PARTITION BY Store ORDER BY Date ROWS BETWEEN 3 PRECEDING AND CURRENT ROW) as decimal(18,2)) AS Average_Moving_Sales
FROM Moving_Average
```

**24. Are there recurring seasonal patterns in weekly sales throughout the year?**

```sql
select
year(date) as [Year],
datepart(week, date) as Week_No,
cast(sum(Weekly_Sales) as decimal(18,2)) as Total_Sales
from sales
group by
year(date),
datepart(week, date)
order by
[Year],
Week_No
```

## Phase 4 — Holiday & Markdown Impact Analysis

**25. What are the total sales during holiday and non-holiday weeks?**

```sql
select IsHoliday,
cast(sum(weekly_sales) as decimal(18,2))  as Total_Sales 
from sales 
group by IsHoliday
```

**26. How does average weekly sales differ between holiday and non-holiday weeks?**

```sql
WITH Weekly_Totals AS (
SELECT
[date],
IsHoliday,
SUM(weekly_sales) AS Total_Weekly_Sales
FROM sales
GROUP BY [date], IsHoliday
)
SELECT
CAST(AVG(CASE WHEN IsHoliday = 1 THEN Total_Weekly_Sales END) AS DECIMAL(18, 2)) AS Avg_Holiday_Sales,
CAST(AVG(CASE WHEN IsHoliday = 0 THEN Total_Weekly_Sales END) AS DECIMAL(18, 2)) AS Avg_Non_Holiday_Sales,
CAST(
AVG(CASE WHEN IsHoliday = 1 THEN Total_Weekly_Sales END) -
AVG(CASE WHEN IsHoliday = 0 THEN Total_Weekly_Sales END)
AS DECIMAL(18, 2)
) AS Sales_Difference
FROM Weekly_Totals;
```

**27. What percentage of each store's total sales occurs during holiday weeks?**

```sql
WITH Store_Holiday_Sales AS (
SELECT
store,
IsHoliday,
SUM(weekly_sales) AS Holiday_Or_Regular_Sales
FROM sales
GROUP BY store, IsHoliday
),
Store_Totals AS (
SELECT
store,
IsHoliday,
Holiday_Or_Regular_Sales,
SUM(Holiday_Or_Regular_Sales) OVER (PARTITION BY store) AS Total_Store_Sales
FROM Store_Holiday_Sales
)
SELECT
store,
CAST(SUM(CASE WHEN IsHoliday = 1 THEN Holiday_Or_Regular_Sales ELSE 0 END) AS DECIMAL(18, 2)) AS Holiday_Sales,
CAST(MAX(Total_Store_Sales) AS DECIMAL(18, 2)) AS Total_Store_Sales,
CAST(
SUM(CASE WHEN IsHoliday = 1 THEN Holiday_Or_Regular_Sales ELSE 0 END) * 100.0 /
NULLIF(MAX(Total_Store_Sales), 0)
AS DECIMAL(5, 2)
) AS Holiday_Pct
FROM Store_Totals
GROUP BY store
ORDER BY store
```

**28. How do sales differ between weeks with and without markdown activity?**

```sql
WITH Markdown_Weekly_Sales AS (
SELECT
s.Store,
s.Date,

CASE
WHEN
ISNULL(f.MarkDown1, 0) > 0 OR
ISNULL(f.MarkDown2, 0) > 0 OR
ISNULL(f.MarkDown3, 0) > 0 OR
ISNULL(f.MarkDown4, 0) > 0 OR
ISNULL(f.MarkDown5, 0) > 0
THEN 'Markdown Activity'
ELSE 'No Markdown Activity'
END AS Markdown_Status,

SUM(s.Weekly_Sales) AS Total_Weekly_Sales

FROM sales AS s
INNER JOIN features AS f
ON s.Store = f.Store
AND s.Date = f.Date

GROUP BY
s.Store,
s.Date,
CASE
WHEN
ISNULL(f.MarkDown1, 0) > 0 OR
ISNULL(f.MarkDown2, 0) > 0 OR
ISNULL(f.MarkDown3, 0) > 0 OR
ISNULL(f.MarkDown4, 0) > 0 OR
ISNULL(f.MarkDown5, 0) > 0
THEN 'Markdown Activity'
ELSE 'No Markdown Activity'
END
)

SELECT
Markdown_Status,
COUNT(*) AS Store_Weeks,
CAST(SUM(Total_Weekly_Sales) AS DECIMAL(18,2)) AS Total_Sales,
CAST(AVG(Total_Weekly_Sales) AS DECIMAL(18,2)) AS Avg_Weekly_Sales
FROM Markdown_Weekly_Sales
GROUP BY Markdown_Status
ORDER BY Markdown_Status;
```

**29. Which markdown variable appears to have the strongest relationship with weekly sales?**

```sql
SELECT
    s.Store,
    s.Date,

    CAST(SUM(s.Weekly_Sales) AS DECIMAL(18,2)) AS Weekly_Sales,

    f.MarkDown1,
    f.MarkDown2,
    f.MarkDown3,
    f.MarkDown4,
    f.MarkDown5

FROM sales AS s

INNER JOIN features AS f
    ON s.Store = f.Store
    AND s.Date = f.Date

GROUP BY
    s.Store,
    s.Date,
    f.MarkDown1,
    f.MarkDown2,
    f.MarkDown3,
    f.MarkDown4,
    f.MarkDown5

ORDER BY
    s.Store,
    s.Date
```

**30. How do temperature and fuel price changes relate to weekly sales?**

```sql
-- 1. Temporary table yaratmaq
SELECT
s.Store,
s.Date,

CASE
WHEN f.Temperature < 30 THEN 'Very Cold'
WHEN f.Temperature < 40 THEN 'Cold'
WHEN f.Temperature < 50 THEN 'Cool'
WHEN f.Temperature < 60 THEN 'Mild'
WHEN f.Temperature < 70 THEN 'Warm'
ELSE 'Hot'
END AS Temperature_Category,

CASE
WHEN f.Fuel_Price < 2.50 THEN 'Low'
WHEN f.Fuel_Price < 3.00 THEN 'Moderate'
WHEN f.Fuel_Price < 3.50 THEN 'High'
WHEN f.Fuel_Price < 4.00 THEN 'Very High'
ELSE 'Extremely High'
END AS Fuel_Price_Category,

SUM(s.Weekly_Sales) AS Weekly_Sales

INTO #Total

FROM sales AS s
INNER JOIN features AS f
ON s.Store = f.Store
AND s.Date = f.Date

GROUP BY
s.Store,
s.Date,
CASE
WHEN f.Temperature < 30 THEN 'Very Cold'
WHEN f.Temperature < 40 THEN 'Cold'
WHEN f.Temperature < 50 THEN 'Cool'
WHEN f.Temperature < 60 THEN 'Mild'
WHEN f.Temperature < 70 THEN 'Warm'
ELSE 'Hot'
END,
CASE
WHEN f.Fuel_Price < 2.50 THEN 'Low'
WHEN f.Fuel_Price < 3.00 THEN 'Moderate'
WHEN f.Fuel_Price < 3.50 THEN 'High'
WHEN f.Fuel_Price < 4.00 THEN 'Very High'
ELSE 'Extremely High'
END;


-- 2. Temperature Analysis
SELECT
Temperature_Category,
COUNT(*) AS Store_Week,
CAST(AVG(Weekly_Sales) AS DECIMAL(18,2)) AS Avg_Sales,
CAST(SUM(Weekly_Sales) AS DECIMAL(18,2)) AS Total_Sales
FROM #Total
GROUP BY Temperature_Category
ORDER BY MIN(
CASE Temperature_Category
WHEN 'Very Cold' THEN 1
WHEN 'Cold' THEN 2
WHEN 'Cool' THEN 3
WHEN 'Mild' THEN 4
WHEN 'Warm' THEN 5
WHEN 'Hot' THEN 6
END
);


-- 3. Fuel Price Analysis
SELECT
Fuel_Price_Category,
COUNT(*) AS Store_Week,
CAST(AVG(Weekly_Sales) AS DECIMAL(18,2)) AS Avg_Sales,
CAST(SUM(Weekly_Sales) AS DECIMAL(18,2)) AS Total_Sales
FROM #Total
GROUP BY Fuel_Price_Category
ORDER BY MIN(
CASE Fuel_Price_Category
WHEN 'Low' THEN 1
WHEN 'Moderate' THEN 2
WHEN 'High' THEN 3
WHEN 'Very High' THEN 4
WHEN 'Extremely High' THEN 5
END
);


-- 4. Temporary table silmək
DROP TABLE #Total;


```

**31. How can we investigate the relationship between CPI, unemployment, and weekly sales?**

```sql



```

## Phase 5 — Advanced Sales Analytics

32. What is the median weekly sales amount for each store?
33. How does the standard deviation of weekly sales vary across stores?
34. Which stores have the highest sales variability?
35. How can unusually high and low weekly sales values be identified?
36. What is each store's cumulative contribution to total sales?
37. Which stores account for 80% of total sales?
38. What is each department's contribution and cumulative contribution to total sales?
39. How can stores be classified into performance groups based on their sales?
40. Based on the analysis, which stores require special attention and why?

---


