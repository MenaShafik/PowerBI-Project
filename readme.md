# 🍫 Chocolate Sales Analytics — Full Project Documentation

> **End-to-end data pipeline and Power BI dashboard** covering **1 million orders**, **$25.5M in revenue**, across **6 countries**, **6 brands**, **100 stores**, and **50,000 customers** over the period **2023–2024**.

---

## 📋 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Dataset Summary](#2-dataset-summary)
3. [Star Schema Model](#3-star-schema-model)
4. [Table Relationships](#4-table-relationships)
5. [Data Quality Findings & Fixes](#5-data-quality-findings--fixes)
6. [Feature Engineering](#6-feature-engineering)
7. [Project Pipeline — End to End](#7-project-pipeline--end-to-end)
8. [Power BI Dashboard](#8-power-bi-dashboard)
9. [Key Business Questions Answered](#9-key-business-questions-answered)
10. [Tech Stack](#10-tech-stack)
11. [Folder Structure](#11-folder-structure)
12. [How to Run](#12-how-to-run)
13. [Team](#13-team)

---

## 1. Project Overview

This project builds a full **star-schema data model** that is cleaned, feature-engineered, and ready for interactive Power BI analysis. The central business question is:

> **Where is profit being made or lost, and why?**

The pipeline takes 5 raw CSV files, cleans and enriches them with Python, and loads them into Power BI as a validated star schema. The resulting dashboard enables analysis by time, geography, product category, brand, store type, and customer segment.

---

## 2. Dataset Summary

| Metric | Value |
|---|---|
| Total Orders | 1,000,000 |
| Total Revenue | $25,475,000 |
| Total Profit | $10,190,000 |
| Profit Margin | 40.0% (exact and consistent) |
| Customers | 50,000 |
| Products | 200 |
| Stores | 100 |
| Countries | 6 |
| Brands | 6 |
| Date Range | 2023-01-01 → 2024-12-31 |
| Calendar Days | 731 |

---

## 3. Star Schema Model

The model follows a classic **star schema**: one central fact table surrounded by four dimension tables. All relationships are **1 (dimension) : Many (fact)**.

```
         [Stores DIM]        [Products DIM]      [Customers DIM]
              |                    |                    |
              └──────────────┐     │     ┌──────────────┘
                             ▼     ▼     ▼
                         ┌─────────────────┐
                         │   Sales FACT    │  ← 1,000,000 rows
                         └────────┬────────┘
                                  │
                          [Calendar DIM]
```

---

### 💰 Sales — FACT TABLE (1,000,000 rows)

| Column | Type | Description |
|---|---|---|
| `order_id` | PK | Unique order identifier |
| `order_date` | DATE | 2023-01-01 → 2024-12-31 |
| `product_id` | FK → Products | Foreign key |
| `store_id` | FK → Stores | Foreign key |
| `customer_id` | FK → Customers | Foreign key |
| `quantity` | NUM | 1 – 5 units per order |
| `unit_price` | NUM | Price per unit |
| `discount` | NUM | 0 / 0.10 / 0.15 / 0.20 |
| `revenue` | CALC | `qty × unit_price × (1 − discount)` |
| `cost` | CALC | Cost of goods |
| `profit` | CALC | `revenue − cost` |
| `Day` ⭐ | NEW | Extracted from `order_date` |
| `Month` ⭐ | NEW | Extracted from `order_date` |

> ⭐ = Feature-engineered column added during the cleaning phase.

---

### 🍫 Products — DIMENSION TABLE (200 rows)

| Column | Type | Description |
|---|---|---|
| `product_id` | PK | Unique product identifier |
| `product_name` | TXT | Product display name |
| `brand` | TXT | 6 distinct brands |
| `category` | TXT | 5 product types |
| `weight_g` | NUM | 50 – 200 g |
| `cocoa_percent` | NUM | 50% – 90% |

---

### 🏪 Stores — DIMENSION TABLE (100 rows)

| Column | Type | Description |
|---|---|---|
| `store_id` | PK | Unique store identifier |
| `store_name` | TXT | Store display name |
| `city` | TXT | City location |
| `country` | TXT | 6 countries |
| `store_type` | TXT | Mall / Airport / Online / Retail |

---

### 👥 Customers — DIMENSION TABLE (50,000 rows)

| Column | Type | Description |
|---|---|---|
| `customer_id` | PK | Unique customer identifier |
| `age` | NUM | 18 – 70 years |
| `gender` | TXT | Male / Female (50.5% / 49.5%) |
| `join_date` | DATE | Customer join date |
| `loyalty_member` | BOOL | 0 or 1 (binary) |

---

### 📅 Calendar — DIMENSION TABLE (731 rows)

| Column | Type | Description |
|---|---|---|
| `date` | PK | 2023-01-01 → 2024-12-31 |
| `year` | NUM | 2023 or 2024 |
| `month` | NUM | 1 – 12 |
| `season` | TXT ⭐ | Winter / Spring / Summer / Autumn |
| `day_name` | TXT ⭐ | Monday – Sunday |

> ⭐ = Feature-engineered during the cleaning phase from the raw `date` column.

---

## 4. Table Relationships

| From (Dimension) | Direction | To (Fact) | Cardinality | Join Key | Notes |
|---|---|---|---|---|---|
| 📅 Calendar | → | 💰 Sales | 1 : Many | `date = order_date` | Enables time intelligence — YTD, MTD, trend analysis |
| 🍫 Products | → | 💰 Sales | 1 : Many | `product_id = product_id` | 9,764 rows (1%) had bad IDs — cleaned |
| 🏪 Stores | → | 💰 Sales | 1 : Many | `store_id = store_id` | Enables geo analysis — country, city, store type |
| 👥 Customers | → | 💰 Sales | 1 : Many | `customer_id = customer_id` | Enables segmentation by age, gender, loyalty status |

---

## 5. Data Quality Findings & Fixes

### ⚠️ Problem 1 — Orphan Product IDs in Sales

**Issue:** The Sales table contained 2 invalid `product_id` values (`P0000` and `P0201`) that don't exist in the Products dimension table. This caused broken joins and silent data loss in the Power BI model.

**Scope:** 9,764 rows — approximately 1.0% of all orders.

**Fix:**
```python
valid_ids = set(products['product_id'])
sales_clean = sales[sales['product_id'].isin(valid_ids)]

print(f"Removed rows: {len(sales) - len(sales_clean)}")
# Output: Removed rows: 9764
```

---

### 🔗 Problem 2 — Calendar Table Had Only One Column

**Issue:** The raw `calendar.csv` only contained a single `date` column. Power BI's time intelligence functions (YTD, MTD, seasonal breakdowns, day-of-week analysis) require `year`, `month`, `season`, and `day_name` — none of which were present.

**Scope:** All 731 rows needed enrichment. 4 columns engineered from scratch.

**Fix:**
```python
df['date'] = pd.to_datetime(df['date'])
df['year'] = df['date'].dt.year
df['month'] = df['date'].dt.month
df['day_name'] = df['date'].dt.day_name()

season_map = {
    12: 'Winter', 1: 'Winter', 2: 'Winter',
    3: 'Spring',  4: 'Spring', 5: 'Spring',
    6: 'Summer',  7: 'Summer', 8: 'Summer',
    9: 'Autumn', 10: 'Autumn', 11: 'Autumn'
}
df['season'] = df['month'].map(season_map)
```

---

### 📅 Problem 3 — Sales Table Missing Time-Slice Columns

**Issue:** The Sales fact table had `order_date` but no standalone `Day` or `Month` columns. Without these, building Power BI slicers and filters by day or month would require complex DAX workarounds in every measure.

**Scope:** All 1,000,000 rows in the Sales table.

**Fix:**
```python
sales['order_date'] = pd.to_datetime(sales['order_date'])
sales['Day']   = sales['order_date'].dt.day
sales['Month'] = sales['order_date'].dt.month
```

---

### ✅ Additional Quality Checks (All Passed)

| Check | Result |
|---|---|
| Revenue formula: `qty × unit_price × (1 − discount)` | ✅ 100% accurate across all 1M rows |
| Profit formula: `revenue − cost` | ✅ Verified — margin = exactly 40% globally |
| Nulls in Products table | ✅ Zero null values |
| Nulls in Stores table | ✅ Zero null values |
| Nulls in Customers table | ✅ Zero null values |
| `loyalty_member` is binary | ✅ Confirmed — values are only 0 or 1 |
| Revenue range | $2.89 – $74.90 per order |
| Profit range | $0.94 – $37.23 per order |
| Discount levels | Exactly 4: 0%, 10%, 15%, 20% |

---

## 6. Feature Engineering

### Revenue Calculation
```
revenue = quantity × unit_price × (1 − discount)
```
Verified on all 1,000,000 rows. Range: $2.89 – $74.90.

### Profit Calculation
```
profit = revenue − cost
profit_margin = profit / revenue
```
Global margin = **40.0% exact**. Consistent across all brands, countries, and store types. Range: $0.94 – $37.23.

### Calendar — Date Feature Extraction
```python
df['year']     = df['date'].dt.year        # 2023 or 2024
df['month']    = df['date'].dt.month       # 1 – 12
df['day_name'] = df['date'].dt.day_name()  # Monday – Sunday
df['season']   = df['month'].map(season_map)  # Winter/Spring/Summer/Autumn
```
Covers 2023-01-01 → 2024-12-31 · 731 calendar days.

### Sales — Day & Month Extraction
```python
sales['Day']   = sales['order_date'].dt.day    # 1 – 31
sales['Month'] = sales['order_date'].dt.month  # 1 – 12
```
Both columns appear as `Σ Day` and `Σ Month` in the Power BI Sales table schema.

---

## 7. Project Pipeline — End to End

```
📥 01 · DATA COLLECTION
   └─ 5 CSV files loaded: Sales, Products, Stores, Customers, Calendar
   └─ Loaded via pd.read_csv() in Python / Google Colab
   └─ Sales = 1M rows · Customers = 50K rows
   └─ Inspected with .head() and .info()

🔍 02 · DATA EXPLORATION (EDA)
   └─ Checked shape, dtypes, null counts per table
   └─ Verified primary keys are unique in dimension tables
   └─ Found P0000, P0201 — orphan IDs in Sales (9,764 rows)
   └─ Checked value ranges: age 18–70, cocoa 50–90%, weight 50–200g

🧹 03 · DATA CLEANING
   └─ Removed 9,764 bad product_id rows from Sales
   └─ Verified revenue formula: qty × price × (1−disc)
   └─ Verified profit formula: revenue − cost
   └─ Confirmed FK/PK integrity across all table pairs

⚙️ 04 · FEATURE ENGINEERING
   └─ Calendar: added year, month, season, day_name from date
   └─ Sales: extracted Day and Month columns from order_date
   └─ Season mapping: 12/1/2 → Winter, 3/4/5 → Spring, etc.
   └─ All new columns verified and visible in final Power BI schema

📊 05 · POWER BI DASHBOARD
   └─ Star schema built: 1 Fact + 4 Dimension tables
   └─ 4 join relationships defined (all 1:Many)
   └─ DAX measures: Revenue, Profit, Margin, Avg Order Value
   └─ Visuals: KPI cards, bar/line charts, maps, matrix, donut
```

---

## 8. Power BI Dashboard

The dashboard was built on the cleaned star schema and answers key business questions across multiple report pages.

### DAX Measures

```dax
Total Revenue = SUM(Sales[revenue])

Total Profit = SUM(Sales[profit])

Profit Margin % = DIVIDE([Total Profit], [Total Revenue])

Avg Order Value = AVERAGE(Sales[revenue])

Revenue YTD = TOTALYTD([Total Revenue], Calendar[date])

Revenue MTD = TOTALMTD([Total Revenue], Calendar[date])
```

### Dashboard Visuals

| Visual Type | What It Shows |
|---|---|
| KPI Cards | Total Revenue, Total Profit, Margin %, Order Count |
| Bar Chart | Revenue and Profit by Brand |
| Line Chart | Monthly revenue trend — 2023 vs 2024 |
| Map | Revenue by Country |
| Matrix | Product × Store Type profitability breakdown |
| Donut Chart | Revenue split by Store Type (Mall / Airport / Online / Retail) |
| Slicer | Filter by Country, Brand, Season, Year, Loyalty Status |

---

## 9. Key Business Questions Answered

- Which brand generates the highest profit margin?
- How does revenue vary by season and month across 2023–2024?
- Which store type (Mall, Airport, Online, Retail) is most profitable?
- Do loyalty members generate more revenue than non-members?
- Which countries are underperforming relative to store count?
- What is the impact of each discount tier on profit?
- Which product category has the highest cocoa percentage and does it correlate with price?

---

## 10. Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Data cleaning, feature engineering, EDA |
| Pandas | DataFrame operations and transformations |
| Google Colab | Notebook environment |
| Power BI Desktop | Star schema modelling, DAX, dashboard |
| CSV | Source data format |

---

## 11. Folder Structure

```
chocolate-sales-analytics/
│
├── data/
│   ├── raw/                    # Original unmodified CSV files
│   │   ├── sales.csv
│   │   ├── products.csv
│   │   ├── stores.csv
│   │   ├── customers.csv
│   │   └── calendar.csv
│   └── cleaned/                # Python-cleaned output files
│       ├── sales.csv
│       ├── products.csv
│       ├── stores.csv
│       ├── customers.csv
│       └── calendar.csv
│
├── notebooks/
│   └── chocolate_cleaning.ipynb   # Full Python EDA + cleaning notebook
│
├── powerbi/
│   └── chocolate_dashboard.pbix   # Power BI Desktop file
│
├── schema/
│   └── chocolate_project_schema.html   # Interactive schema reference
│
├── imgs/
│   └── *.png   # all pictures we used in the powerbi
|
├── presentation/
│   └── ChocolateSalesPresentation.pptx   # presentation about what we discused
|   └── powerbi_questions.html
|   └── powerbi_real_questions.html
└── README.md
```

---

## 12. How to Run

### Step 1 — Clone the repository
```bash
git clone https://github.com/MenaShafik/PowerBI-Project.git
cd chocolate-sales-analytics
```

### Step 2 — Install dependencies
```bash
pip install pandas
```

### Step 3 — Run the cleaning notebook
Open `notebooks/chocolate_cleaning.ipynb` in Google Colab or Jupyter and run all cells. Cleaned CSV files will be saved to `data/cleaned/`.

### Step 4 — Open in Power BI
Open `powerbi/chocolate_dashboard.pbix` in Power BI Desktop. If prompted, update the data source path to point to your local `data/cleaned/` folder and refresh.

---

## 13. Team

|     Name     |     Role      |
| Mina Shafik  | Data Engineer |
| Ahmed Mahmoud| Data Engineer |
| Hazem Khairy | Data Engineer |


Special thanks to **Eman Raslan** for her invaluable feedback and guidance throughout this project.

---

*Built with Python + Power BI · 2023–2024 Chocolate Sales Data · Star Schema · 1M Orders*