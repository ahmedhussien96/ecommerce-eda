# 📊 EDA: E-Commerce Sales Dashboard

## Project Overview
End-to-end exploratory data analysis on a real UK-based e-commerce dataset covering transactions from December 2010 to December 2011. The goal was to clean messy data, extract meaningful business insights, and communicate findings through visualizations and SQL analytics.

This is **Project 1 of 10** in a 4-month Data Analysis & Machine Learning roadmap.

---

## 🛠️ Tools & Technologies
- **Python** — core analysis language
- **Pandas** — data manipulation and cleaning
- **Seaborn / Matplotlib** — data visualization
- **SQLite + SQLAlchemy** — SQL analytics layer
- **Power BI** — interactive business dashboard
- **Jupyter Lab** — development environment

---

## 📁 Project Structure
```
ecommerce-eda/
├── data/
│   ├── data.csv                  ← raw dataset
│   └── cleaned_data.csv          ← cleaned dataset
├── notebooks/
│   └── 01_eda.ipynb              ← full analysis notebook
├── powerbi/
│   └── dashboard.pbix            ← Power BI dashboard
└── README.md
```

---

## 📥 Dataset
- **Source:** [Kaggle — E-Commerce Data by Carrie1](https://www.kaggle.com/datasets/carrie1/ecommerce-data)
- **Description:** Transactional data from a UK-based online retail store selling gift items. Many customers are wholesalers.
- **Size:** 541,909 rows × 8 columns (raw)
- **Period:** December 2010 — December 2011

### Columns
| Column | Description |
|---|---|
| InvoiceNo | Order ID — prefixed with 'C' if cancelled |
| StockCode | Unique product code |
| Description | Product name |
| Quantity | Units per transaction — negative if cancelled |
| InvoiceDate | Date and time of order |
| UnitPrice | Price per unit in British pounds (£) |
| CustomerID | Unique customer ID — blank for guest checkouts |
| Country | Customer's country |

---

## 🧹 Data Cleaning

### What was done and why:

**1. Dropped duplicate datetime columns**
During initial exploration, two columns with typos (`IncoiceDate`, `InvcoiceDate`) were found — created accidentally during datetime conversion. Both were dropped using `df.drop(columns=[...])`.

**2. Dropped rows with null CustomerID**
Rows without a CustomerID cannot be attributed to any customer, making them useless for customer-level analysis (RFM, CLV). Removed using `df.dropna(subset=['CustomerID'])`.

**3. Removed cancelled orders**
InvoiceNo values starting with 'C' represent cancellations/refunds, not real sales. Including them would distort revenue figures. Removed using `df[~df['InvoiceNo'].astype(str).str.startswith('C')]`.

**4. Removed rows with Quantity <= 0 or UnitPrice <= 0**
Zero or negative values represent data entry errors or system adjustments — not real transactions. Removed using conditional filtering.

**5. Parsed InvoiceDate as datetime**
The column was stored as plain text. Converting to datetime using `pd.to_datetime()` enabled all time-based analysis (monthly grouping, recency calculation).

**6. Created TotalPrice column**
The dataset had no revenue column. Created `TotalPrice = Quantity × UnitPrice` to calculate per-row revenue.

### Before vs After Cleaning:
| | Rows |
|---|---|
| Raw dataset | 541,909 |
| After cleaning | 397,884 |
| Removed | 144,025 |

### Non-product entries
The following entries were identified as operational/admin entries, not real products, and excluded from **product-level analysis only**. They are retained in the full dataset for overall revenue calculations:

| Entry | Type | Excluded Revenue |
|---|---|---|
| POSTAGE | Shipping fee | included in £143,760 total |
| Manual | System adjustment | included in £143,760 total |
| Bank Charges | Bank fee | included in £143,760 total |
| DOTCOM POSTAGE | Shipping fee | included in £143,760 total |
| PACKING CHARGE | Packaging fee | included in £143,760 total |

**Total excluded from product analysis: £143,760**

---

## 🔍 Exploratory Data Analysis

### Chart 1 — Monthly Revenue Over Time
**Question:** How is revenue trending over time?

**Finding:** Revenue is heavily seasonal with a strong Q4 spike. The business generates steady revenue of £450k–£680k per month from January to August, then accelerates sharply in September through November driven by Christmas shopping. December 2011 appears low due to incomplete data (only covers the first 9 days of the month).

---

### Chart 2 — Top 10 Products by Revenue
**Question:** Which products drive the most revenue?

**Analytical decision:** Non-product entries (POSTAGE, Manual, Bank Charges etc.) were excluded from this chart as they are operational entries, not purchasable products. Their combined revenue of £143,760 was documented separately.

**Finding:** Revenue is concentrated in the top 2 products — PAPER CRAFT, LITTLE BIRDIE (£168,469) and REGENCY CAKESTAND 3 TIER (£142,592) — which together generate £310k. The store is heavily oriented toward home décor and gift items. There is a significant drop in revenue after the top 3 products.

---

### Chart 3 — Top 10 Countries by Revenue (Excluding UK)
**Question:** Which international markets generate the most revenue?

**Analytical decision:** The UK was excluded from this chart because as the store's home market it dominates all other countries by orders of magnitude — including it would make all other countries invisible on the chart. The UK is retained in all revenue calculations.

**Finding:** Netherlands (£285,446) and EIRE/Ireland (£265,545) are the top international markets, likely driven by wholesale relationships. Strong European presence overall — Germany and France are #3 and #4. Australia (£138,521) is a surprisingly strong non-European market. There is a significant gap between the top 5 and the remaining countries.

---

### Chart 4 — Distribution of Order Values
**Question:** What does a typical order look like?

**Analytical decision:** The chart was capped at £2,000 to show where 95% of orders sit. The full range extends to £168,469 but including extreme outliers would compress the chart and hide the distribution shape.

**Finding:** Order values are right-skewed — the majority of orders fall between £100–£400 with a median of £303. The mean (£480) is significantly higher than the median, confirming that a small number of large wholesale orders pull the average up. The long tail extending to £168k confirms the presence of wholesale customers placing bulk orders.

---

### Chart 5 — RFM Customer Segmentation
**Question:** Who are the most valuable customers and how do they behave?

**What is RFM?**
- **R (Recency):** How recently did the customer buy? Lower = better
- **F (Frequency):** How many orders have they placed? Higher = better
- **M (Monetary):** How much have they spent in total? Higher = better

**Finding:** The customer base falls into distinct segments visible in the scatter plot. The vast majority of customers cluster in the bottom-left — low frequency, low monetary value, but mostly green (recent). A small group of high-frequency, high-monetary, green customers are clearly wholesale accounts driving disproportionate revenue. Yellow and red dots (high recency = haven't bought recently) are concentrated among low-value customers — these are churned customers requiring re-engagement campaigns.

---

## 🗄️ SQL Analysis

All queries were run on a SQLite database loaded from the cleaned dataset using SQLAlchemy.

### Query 1 — Monthly Revenue
```sql
SELECT 
    Month,
    ROUND(SUM(TotalPrice), 2) AS Monthly_Revenue
FROM orders
GROUP BY Month
ORDER BY Month
```
**Purpose:** Confirm monthly revenue figures match pandas analysis and establish SQL baseline.

---

### Query 2 — Top 10 Customers by Revenue
```sql
SELECT 
    CustomerID,
    ROUND(SUM(TotalPrice), 2) AS Total_Spent,
    COUNT(DISTINCT InvoiceNo) AS Total_Orders
FROM orders
GROUP BY CustomerID
ORDER BY Total_Spent DESC
LIMIT 10
```
**Purpose:** Identify highest-value customers combining total spend and order frequency.

**Finding:** Top customer (14646) spent £280,206 across 73 orders. These top 10 customers represent a disproportionate share of total revenue — confirming the wholesale-heavy nature of the business.

---

### Query 3 — Top 5 Products per Country (Window Function)
```sql
SELECT Country, Description, Revenue, Rank
FROM (
    SELECT 
        Country,
        Description,
        ROUND(SUM(TotalPrice), 2) AS Revenue,
        RANK() OVER (PARTITION BY Country ORDER BY SUM(TotalPrice) DESC) AS Rank
    FROM orders
    GROUP BY Country, Description
)
WHERE Rank <= 5
ORDER BY Country, Rank
```
**Purpose:** Use a window function with RANK() and PARTITION BY to find the top 5 products within each country independently.

**Finding:** Product preferences vary significantly by country. Australia favors home décor (Rabbit Night Light, Cake Tins). Non-product entries still appear in some countries — a WHERE clause filter would be added in a production environment.

---

### Query 4 — Customer Lifetime Value
```sql
SELECT 
    CustomerID,
    ROUND(SUM(TotalPrice), 2) AS Total_Revenue,
    COUNT(DISTINCT InvoiceNo) AS Total_Orders,
    ROUND(AVG(TotalPrice), 2) AS Avg_Order_Value,
    ROUND(
        JULIANDAY(MAX(InvoiceDate)) - JULIANDAY(MIN(InvoiceDate))
    ) AS Customer_Lifespan_Days
FROM orders
GROUP BY CustomerID
ORDER BY Total_Revenue DESC
LIMIT 10
```
**Purpose:** Go beyond simple revenue ranking to understand customer behavior patterns — combining spend, frequency, average order value, and how long they've been a customer. Answers 3 key business questions:
- Who are the truly loyal long-term customers?
- Who spends a lot but is actually a new customer?
- Which customers are worth investing in for retention?

**Finding:** Customer behavior falls into 3 distinct patterns:
- **Bulk buyers** (e.g. 16446): 2 orders worth £168k — high value, low frequency
- **Loyal frequent buyers** (e.g. 14911): 201 orders at £25 avg — high engagement, low per-order value
- **One-time whales** (e.g. 12346): single £77k order, never returned — high risk, needs re-engagement

---

### Query 5 — Running Total Revenue (Window Function)
```sql
SELECT 
    Month,
    ROUND(SUM(TotalPrice), 2) AS Monthly_Revenue,
    ROUND(SUM(SUM(TotalPrice)) OVER (ORDER BY Month), 2) AS Running_Total
FROM orders
GROUP BY Month
ORDER BY Month
```
**Purpose:** Use a cumulative window function to show revenue building over time — a common business reporting metric for tracking progress toward annual targets.

**Finding:** Total business revenue across the dataset = **£8,911,407**. Revenue crossed the £4M milestone by June 2011. The Q4 acceleration is stark — September through November alone contributed £2.75M, representing 30% of total annual revenue in just 3 months.

---

## 💡 Key Business Insights Summary

| # | Insight |
|---|---|
| 1 | Revenue is heavily seasonal — strong Q4 spike (Sep-Nov) driven by Christmas shopping |
| 2 | Top 2 products (Paper Craft & Regency Cakestand) generate £310k combined |
| 3 | Netherlands and EIRE are top international markets, likely wholesale-driven |
| 4 | Order values are right-skewed — median £303, mean £480, long tail to £168k |
| 5 | Customer base heavily concentrated in low-frequency segment with a small high-value wholesale group |
| 6 | Top customer spent £280,206 — top 10 customers represent disproportionate revenue share |
| 7 | Product preferences vary significantly by country |
| 8 | Three distinct customer archetypes: bulk buyers, loyal frequent buyers, one-time whales |
| 9 | Total annual revenue = £8,911,407 with 30% generated in Q4 alone |

---

## 📊 Power BI Dashboard

**[View Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNzhiMzQ2MTQtYWM2Yi00MzAwLWJmZDMtM2Y3YjBhODhlNTlhIiwidCI6IjIzZGI2ZTA2LTA1YzQtNDg5ZC1iMTM2LWNiYTk0YThlNmYzNiIsImMiOjh9)**

**Pages:**
- **Overview** — KPI cards (Total Revenue, Orders, Customers, Avg Order Value) + Monthly revenue line chart + Date slicer
- **Products** — Top 10 products bar chart + Country slicer
- **Customers** — Top 10 countries bar chart + Top customers table + World revenue map

---

## 🚀 How to Run
```bash
# Clone the repo
git clone https://github.com/yourusername/ecommerce-eda

# Install dependencies
pip install pandas numpy seaborn matplotlib sqlalchemy jupyterlab openpyxl

# Launch Jupyter
cd ecommerce-eda
jupyter lab
```

Then open `notebooks/01_eda.ipynb` and run all cells top to bottom.

---

## 👤 Author
Ahmed Hussien — Data Analysis & ML Roadmap, Project 1 of 10
