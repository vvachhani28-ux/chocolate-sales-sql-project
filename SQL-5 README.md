# Awesome Chocolates Sales Analysis — SQL Project

A SQL project analyzing sales data for **Awesome Chocolates**, a fictional chocolate manufacturer selling multiple products across global regions through a team of salespeople. The project progresses through Easy, Intermediate, and Hard difficulty tiers, covering everything from basic filtering to multi-table joins, subqueries, and conditional aggregation.

## 📌 About

This project works with a relational database, `awesome chocolates`, containing sales transactions, salesperson details, product information, and geographic regions. It answers 21 business questions of increasing complexity, exploring sales performance by product, region, salesperson, and time period.

## 🗂️ Database Schema

The database consists of four tables:

| Table | Key Columns | Description |
|---|---|---|
| `geo` | `GeoID` (PK), `Geo`, `Region` | Countries and the broader region they belong to (e.g. India → APAC) |
| `people` | `SPID` (PK), `Salesperson`, `Team`, `Location` | Salespeople, their sales team, and office location |
| `products` | `PID` (PK), `Product`, `Category`, `Size`, `Cost_per_box` | The chocolate product catalog |
| `sales` | `SPID`, `GeoID`, `PID`, `SaleDate`, `Amount`, `Customers`, `Boxes` | One row per sale/shipment — links a salesperson, region, and product to a transaction |

**Key relationships:**
- `sales.SPID → people.SPID`
- `sales.GeoID → geo.GeoID`
- `sales.PID → products.PID`

**Reference data:**
- 6 geographies across 4 regions: APAC (India, New Zealand, Australia), Americas (USA, Canada), Europe (UK)
- 33 salespeople across 3 teams (Yummies, Delish, Jucies) and 4 office locations (Hyderabad, Wellington, Seattle, Paris)
- 22 products across 3 categories (Bars, Bites, Other) and 2 sizes (Large, Small)

## 🛠️ Tools Used

- **MySQL** — schema import and querying
- **Jupyter Notebook** — documenting queries and answers across three difficulty levels
- Core techniques: filtering (`WHERE`, `LIKE`, `BETWEEN`, `IN`), calculated columns, multi-table `JOIN`s, `GROUP BY` aggregation, subqueries, `CASE WHEN`, and date functions (`YEAR()`, `MONTH()`, `WEEKDAY()`)

## ❓ Business Questions Answered

### 🟢 Easy
1. Select all columns from the sales table.
2. Show only SaleDate, Amount, and Customers.
3–4. Add a calculated column for Amount ÷ Boxes, aliased as "Amount per box".
5–6. Filter sales where Amount > 10,000, sorted descending.
7. Filter sales in geography G1, sorted by product and amount descending.
8–9. Filter sales with Amount > 10,000 in 2022.
10. Filter sales where Boxes is between 0 and 50.
11. Filter salespeople on the Delish or Jucies teams.
12. Filter salespeople whose name starts with "B".

### 🟡 Intermediate
13. Shipments with Amount > 2,000 and Boxes < 100.
14. Shipment count per salesperson in January 2022.
15. Which sells more boxes — Milk Bars or Eclairs?
16. Which sold more boxes in the first 7 days of February 2022 — Milk Bars or Eclairs?
17. Shipments with under 100 customers and under 100 boxes — and which fell on a Wednesday?

### 🔴 Hard
18. Which salespeople had at least one shipment in the first 7 days of January 2022?
19. Which salespeople had **no** shipments in that same window?
20. How many times did a single shipment exceed 1,000 boxes, broken down by month?
21. India vs. Australia — who buys more chocolate boxes on a monthly basis?

## 🔍 Approach

1. **Schema import** — loaded the 4-table `awesome chocolates` database from the provided SQL dump.
2. **Easy tier** — basic `SELECT`, column aliasing, calculated columns, and single/multi-condition `WHERE` filtering.
3. **Intermediate tier** — joining `sales` to `people` and `products` to bring in human-readable names, combined with `GROUP BY` aggregation and date-range filtering.
4. **Hard tier** — `NOT IN` subqueries to find salespeople with zero activity in a date window, `GROUP BY` on extracted date parts (`YEAR()`, `MONTH()`) for monthly trend reporting, and conditional aggregation with `CASE WHEN` to split one metric into per-country columns.

## 📁 Project Structure

```
├── 5-chocolates-data.sql                     # Full SQL dump: schema + seed data for all 4 tables
├── 5-choclate-sales-sql-project.ipynb        # Notebook documenting all 21 questions & queries
├── README.md                                 # Project overview (this file)
└── Project_Report.docx                       # Detailed write-up of every topic covered
```

## 🚀 How to Run

1. Import the full schema and data directly:
   ```sql
   SOURCE 5-chocolates-data.sql;
   ```
   This creates the `awesome chocolates` database and populates all four tables.
2. Run the queries from the notebook in order — Intermediate and Hard tier queries build on the joins introduced earlier.

> **Note:** A few queries in the original notebook use curly "smart quotes" (`'`, `'`) instead of straight SQL quotes, which MySQL will reject as written — these need to be replaced with standard `'` characters before running. The project report calls out each affected query and shows the corrected version.

## 📊 Key Insights

- Sales performance can be sliced by product, region, salesperson, and team, enabling comparisons like Milk Bars vs. Eclairs box volume.
- Some salespeople had zero shipments in the first week of January 2022, identified via a `NOT IN` subquery — useful for spotting inactive reps.
- Large shipments (over 1,000 boxes) can be tracked monthly to spot demand spikes.
- Regional demand (e.g. India vs. Australia) can be compared month-over-month using conditional `SUM(CASE WHEN ...)` aggregation.

## 📄 License

This project is for educational purposes, based on the "Awesome Chocolates" sample dataset commonly used for SQL and BI practice.
