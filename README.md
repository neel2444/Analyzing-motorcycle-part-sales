# 🏍️ Analyzing Motorcycle Parts Sales — Revenue Optimization

## Project Overview
A complete SQL analytics project on 1,000 motorcycle parts sales transactions
across 3 warehouses (Central, North, West). The goal: understand which
warehouses, products, and client types drive the most revenue — and where
the business is losing ground.

**Tool:** MySQL / SQLite  
**Dataset:** 1,000 transactions · June–August 2021  
**Author:** Neel Shah | [LinkedIn](https://linkedin.com/in/neel-shah-654a1b27b)

---

## 📊 Dataset
| Column | Description |
|--------|-------------|
| date | Transaction date |
| warehouse | Central, North, or West |
| client_type | Retail or Wholesale |
| product_line | 6 product categories |
| quantity | Units ordered |
| unit_price | Price per unit ($) |
| total | Transaction value ($) |
| payment | Credit card, Cash, or Transfer |

---

## 🔍 Key Findings

| Finding | Insight |
|---------|---------|
| 🏭 Central dominates | 49.1% of revenue ($142K) from 480 orders |
| 👔 Wholesale > Retail | Wholesale = 22% of orders but **55% of revenue** |
| 💵 Avg order gap | Wholesale avg $709 vs Retail avg $167 — **4.25× higher** |
| 📉 West is losing share | Revenue share dropped from 18.8% → 12.9% (Jun–Aug) |
| ⭐ Engine = hidden gem | Only 61 orders but $60 avg unit price — highest margin |
| 📈 August paradox | Fewest orders but highest avg value ($330 vs $264 in June) |
| 🔗 Transfer = Wholesale | 225 transfer payments match exactly 225 wholesale orders |

---

## 🗃️ SQL Skills Demonstrated
```sql
-- Example: CTE + Window Function (Monthly warehouse share)
WITH monthly_warehouse AS (
  SELECT MONTHNAME(date) AS month_name,
         MONTH(date)     AS month_num,
         warehouse,
         ROUND(SUM(total), 2) AS revenue
  FROM sales
  GROUP BY MONTHNAME(date), MONTH(date), warehouse
),
monthly_total AS (
  SELECT MONTH(date) AS month_num,
         ROUND(SUM(total), 2) AS month_total
  FROM sales GROUP BY MONTH(date)
)
SELECT mw.month_name, mw.warehouse, mw.revenue,
       ROUND(mw.revenue * 100.0 / mt.month_total, 2) AS warehouse_pct
FROM monthly_warehouse mw
JOIN monthly_total mt ON mw.month_num = mt.month_num
ORDER BY mw.month_num, mw.revenue DESC;
```

**Full list:** SELECT · WHERE · GROUP BY · ORDER BY · HAVING · SUM() ·
AVG() · COUNT() · MIN() · MAX() · ROUND() · CASE WHEN · Subqueries ·
CTEs (WITH) · JOIN · RANK() OVER · ROW_NUMBER() · NTILE() ·
PARTITION BY · DATE functions (MONTH, MONTHNAME, WEEK) · LIKE ·
UPPER() · CONCAT() · BETWEEN · IN · DISTINCT · CREATE VIEW

---

## 📊 Presentation
9-slide Deloitte-style PPTX covering:
- Business Snapshot (KPI cards with SQL shown)
- Warehouse Performance (bar chart + findings)
- Product Line Analysis (volume vs value table)
- Wholesale vs Retail + Payment method breakdown
- Monthly Trends + CASE WHEN order tiers
- CTEs + Window Functions (RANK results)
- Subquery + JOIN enrichment
- Executive Summary (5 business recommendations)

---

## 💼 Business Recommendations
1. **Fix West warehouse wholesale outreach** — share dropped 6 points in 3 months
2. **Promote Engine parts** — $60 avg price, highest margin. Double volume = double revenue
3. **Protect wholesale accounts** — 4.25× higher value than retail per order
4. **Reduce low-value orders** — 30% of orders generate 67% of revenue
5. **Build on August momentum** — avg order value grew 25% by end of campaign

---

## 📁 Files in This Repository
 motorcycle_sales_SQL.sql          # 14 SQL queries with full comments
├── motorcycle_sales_presentation.pptx # 9-slide presentation
└── README.md
---

## 🚀 How to Run
**SQL:** Create the `sales` table using the schema in Section 1 of the
`.sql` file. Load `sales_data.csv` using the LOAD DATA command (update
path to your file location). Run queries from top to bottom — each section
is self-contained with expected results in the comments.

