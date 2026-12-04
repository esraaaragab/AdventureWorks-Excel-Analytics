## 🚴 AdventureWorks | Global Sales & Performance Analytics

An end-to-end Data Analysis and Business Intelligence system built using **Advanced Microsoft Excel**, **Power Query**, and **Power Pivot**. This solution analyzes enterprise sales trends, customer demographics, and regional product distribution for AdventureWorks.

**Data:** Microsoft's AdventureWorks sample database (public sample data, not a real company's records).

The same dataset is included in the [AdventureWorks-PowerBI-Analytics](https://github.com/esraaaragab/AdventureWorks-PowerBI-Analytics) repository.

---

## 📌 Executive Dashboards

### 1. Sales & Revenue Growth Performance
Evaluates revenue, profit margins, monthly trendlines, and top-performing products.
- **Total Revenue:** $24.9M
- **Total Profit:** $10.5M
- **Total Orders:** 12,405
- **Return Rate:** 4.43%

<img width="1920" height="1040" alt="AdventureWorks Excel: Sales Dashboard" src="https://github.com/user-attachments/assets/374a49fb-240b-4a0f-9a8d-4be72d900e80" />

*Sales Dashboard: KPI cards, the revenue growth timeline, sales by category, the year-over-year category comparison, and the Top 10 products table.*

### 2. Customer Performance & Behavioral Analytics
Tracks customer purchasing patterns across demographics, income brackets, and parental status.
- **Total Customers:** 8,892
- **Active Customers:** 8,527
- **Average Order Value (AOV):** $1,008.9

<img width="1920" height="1040" alt="AdventureWorks Excel: Customer dashboard" src="https://github.com/user-attachments/assets/72813266-e4ce-4564-ac3b-7ffb23c0360d" />

*Customer dashboard: revenue by age group, income group, home ownership and parental status, plus the Top 10 customers by revenue.*

### 3. Product Distribution & Regional Territory Analytics
Analyzes sales distribution by product category, color variations, and country performance.
- **Total Products:** 293
- **Quantity Sold:** 84,174
- **Quantity Returned:** 1,828

<img width="1920" height="1040" alt="AdventureWorks Excel: Product and territory dashboard" src="https://github.com/user-attachments/assets/93123dd6-c6a5-4b0f-8d5f-f985300aefd8" />

*Product and territory dashboard: quantity sold and returned by product size and color, revenue by product line, and the country table. Its grand total row ($24,914,567 revenue, $10,457,715 profit, 84,174 units sold, 1,828 returned) is where the headline figures above come from.*

---

## 🛠️ Key Analytical Features

- **Data Transformation & Modeling (ETL):** Cleaned, transformed, and merged raw multi-table relational data using **Power Query**.
- **Data Modeling (Power Pivot):** Constructed a robust **Snowflake / Star Schema** data model to connect Sales, Customers, Products, and Territory dimensions.
- **DAX & Calculated Metrics:** Built custom KPI measures for Profit Margin, YoY/MoM Growth, Average Order Value, and Return Rates.
- **Interactive UI & Dynamic Filtering:** Integrated timeline slicers, multi-field category filters, dynamic Pivot Tables, and visual heatmaps for dynamic decision-making.

---

## 🔄 Business Intelligence Workflow

```text
Raw Transactional & Customer Data
       ↓
Data Cleaning & Transformation (Power Query)
       ↓
Relational Data Modeling (Power Pivot & Snowflake Schema)
       ↓
DAX Measures & KPI Metric Calculations
       ↓
Interactive Executive Dashboard Architecture (Excel)
```
