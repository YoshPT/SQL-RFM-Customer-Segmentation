# 👥 Customer Segmentation using RFM Analysis (SQL & Tableau)

> **A SQL and Tableau project demonstrating data extraction, transformation, and customer behavior analysis using the RFM (Recency, Frequency, Monetary) model, with a dashboard that turns the segments into business actions.**

![SQL](https://img.shields.io/badge/SQL-MySQL%208.0%2B-4479A1?logo=mysql&logoColor=white)
![Dashboard](https://img.shields.io/badge/Dashboard-Tableau-E97627?logo=tableau&logoColor=white)
![Model](https://img.shields.io/badge/Model-RFM%20Analysis-blueviolet)
![Data](https://img.shields.io/badge/Data-Kaggle%20(public)-20BEFF?logo=kaggle&logoColor=white)
![Scope](https://img.shields.io/badge/Dataset-2,000%20transactions%20%7C%20812%20customers-green)

---

## 📑 Table of Contents

- [Project Objective](#-project-objective)
- [Background](#-background)
- [Data Source](#-data-source)
- [Technical Skills Demonstrated](#-technical-skills-demonstrated)
- [Project Structure & Workflow](#-project-structure--workflow)
- [Dashboard (Tableau)](#-dashboard-tableau)
- [Key Business Insights](#-key-business-insights)
- [Limitations & Future Improvements](#-limitations--future-improvements)
- [How to Run the Code](#-how-to-run-the-code)

---

## 🎯 Project Objective

To segment customers based on their purchasing behavior. This allows the marketing and sales teams to tailor targeted campaigns, optimize retention strategies, and maximize overall revenue.

---

## 📖 Background

With a minor in Marketing, I've built brand marketing plans and STP (Segmentation, Targeting, Positioning) analyses as academic coursework. This project applies the same segmentation idea to a raw retail transaction dataset, using SQL to clean the data and build behavioral segments through RFM analysis, then Tableau to present the results as a one-page dashboard.

---

## 📦 Data Source

The dataset used in this project is publicly available on Kaggle. It contains transactional records including customer IDs, purchase dates, product categories, regions, and transaction amounts.

| Item | Details |
|---|---|
| **Source** | [raw_rfm_sales_transactions_(V2).csv](https://www.kaggle.com/datasets/charmmyaeaung/raw-sales-dataset-for-rfm-customer-segmentation?select=raw_rfm_sales_transactions_%28V2%29.csv) |
| **Size** | 2,000 transactions from 812 customers, covering Jan–Dec 2025 |

---

## 🧰 Technical Skills Demonstrated

| Area | Details |
|---|---|
| **Database Management** | Schema Design, Raw-to-Clean Staging Layer, Views |
| **Data Wrangling** | Type Casting, String Manipulation, Date Standardization, Data Validation |
| **SQL** | Window Functions (`CUME_DIST`, `SUM() OVER`), Common Table Expressions (CTEs), Subqueries |
| **Business Intelligence** | Data Aggregation, Customer Segmentation |
| **Data Visualization** | Tableau dashboard design: KPI cards, segment bar charts, log-scale scatter plot, ranked win-back list |

---

## 📂 Project Structure & Workflow

```
01_schema_and_setup.sql               →  Data cleaning & preprocessing
02_rfm_analysis_and_insights.sql      →  RFM modeling & insights
RFM_Customer_Segmentation.twb        →  Tableau dashboard
RFM_Customer_Segmentation.png         →  Dashboard preview image
```

### 📄 `01_schema_and_setup.sql` (Data Cleaning & Preprocessing)

| Step | What was done |
|---|---|
| **Staging layer** | Kept `Customer_DB` as the raw layer (loaded as-is from CSV) and built a separate `Customer_Clean` staging table, so raw data is never modified. |
| **Type conversion** | Converted string columns to proper types (`Quantity` → `INT`, `PPU`/`Amount` → `DECIMAL(12,2)`) and standardized `DD-MM-YYYY` strings into native `DATE`. |
| **Validation** | Row counts match the raw table (2,000), no invalid quantities or amounts, and `Amount = Quantity × PPU` on every row. |

### 📄 `02_rfm_analysis_and_insights.sql` (RFM Modeling & Insights)

Calculated RFM metrics using **CTEs** inside a view (`vw_customer_segmentation`) and assigned scores from 1 to 5:

| Metric | Definition | Scoring method |
|---|---|---|
| **Recency (R)** | Days since the last purchase, measured from the latest date in the data | `CUME_DIST()`, reversed scoring (5 is best) |
| **Frequency (F)** | Number of distinct transactions | **Fixed thresholds** (1, 2, 3, 4, 5+ purchases) instead of percentiles, because many customers bought only once (292 of 812) |
| **Monetary (M)** | Total amount spent | `CUME_DIST()` (5 is the highest spend) |

Customers were categorized into strategic groups based on their RFM scores:

| Segment | Description | Actionable Strategy |
| :--- | :--- | :--- |
| **Champions** | Bought very recently, buy often, and spend a lot (R = 5, F ≥ 4, M ≥ 4). | Reward them, offer early access to new products. |
| **Loyal Customers** | Bought fairly recently, purchase regularly, and spend good money (R = 3–4, F ≥ 4, M ≥ 4). | Upsell higher-value products, ask for reviews. |
| **New Customers** | Bought recently but only once so far (R ≥ 4, F = 1). | Provide onboarding support, offer 2nd-purchase discounts. |
| **At Risk** | Purchased several times with decent spend but haven't returned lately (R ≤ 2, F ≥ 3, M ≥ 3). | Send personalized "We miss you" win-back offers. |
| **Lost / Hibernating** | Haven't purchased recently and bought rarely (R ≤ 2, F ≤ 2). | Do not spend high marketing budget here; try low-cost email for past high spenders. |
| **Regular Customers** | All remaining customers not matched above (e.g., mid-recency R = 3, repeat buyers with F = 2–3 and R ≥ 4, or frequent buyers with lower spend). | Nurture with standard promotions to move them up. |

---

## 📊 Dashboard (Tableau)

A one-page Tableau dashboard built from the segmentation output (`rfm_segments.csv`, exported from the `vw_customer_segmentation` view). It shows how big each segment is, how much revenue it brings, and which At Risk accounts to contact first.

![RFM Customer Segmentation dashboard](RFM_Customer_Segmentation.png)

**Live version:** [View on Tableau Public](https://public.tableau.com/views/RFMCustomerSegmentation_17952664681280/RFMCustomerSegmentation)

| Panel | What it shows |
|---|---|
| **KPI cards** | 812 customers, 59.85B total revenue, 69.8% of revenue from Champions + Loyal, and 4.69B of revenue sitting in the At Risk segment |
| **Customers vs. revenue by segment** | Each segment's share of customers next to its share of revenue, to show how concentrated the value is |
| **Spend vs. recency** | One dot per customer: x = days since last order, y = total spend (log scale), dot size = number of orders, color = segment |
| **Top 10 at-risk accounts to win back** | At Risk customers ranked by total spend, with days since last order and order count, as a call list for sales |
| **Key findings** | Three plain-language takeaways for the business |

Segment share of customers vs. revenue:

| Segment | % of customers | % of revenue |
|---|---|---|
| Loyal Customers | 8.6% | 45.2% |
| Champions | 6.4% | 24.6% |
| Regular Customers | 37.7% | 14.8% |
| At Risk | 7.4% | 7.8% |
| Lost / Hibernating | 32.6% | 6.4% |
| New Customers | 7.3% | 1.2% |

Reading notes:

- **Units:** M = million and B = billion, in the dataset's currency units (the currency is not specified).
- **Log scale:** the spend axis in the scatter plot is logarithmic, so vertical distances are not proportional to differences in spend.
- **Coverage:** the dashboard covers revenue concentration and insight 1. Insights 2–4 are in the SQL output only.

---

## 💡 Key Business Insights

> [!IMPORTANT]
> **Champions and Loyal customers make up just 15.0% of customers (122) but generate 69.8% of revenue.**
>
> At the other end, Regular and Lost / Hibernating customers make up ~70% of customers but only ~21% of revenue.

Segmentation then answers four business questions:

| # | Question | Finding | Recommended Action |
|---|----------|---------|--------------------|
| 1 | Who should sales contact first? | 60 At Risk customers (7.4%) hold 4.69B (7.8% of revenue), and the top 3 accounts make up ~54% of that amount | Start personal outreach with Customer-180, Customer-074, and Customer-663 |
| 2 | What do Champions buy? | Electronics drives 68.2% of Champions' revenue and Furniture 29.7%, while Office Supplies is 20.1% of their orders but only 2.1% of revenue | Test Office Supplies as an add-on bundle |
| 3 | Where do more customers stop returning? | The Lost / Hibernating share is higher in Taunggyi (40.3%, 50 of 124), Naypyitaw (39.7%, 60 of 151), and Bago (37.4%, 49 of 131) than in Mandalay (26.8%, 53 of 198) and Yangon (25.5%, 53 of 208) | Investigate why. This is a pattern to check, not a proven cause |
| 4 | Do Champions spend more per order? | Champions' average order value is ~4.1x that of Regular customers (51.1M vs. 12.4M) | Test bundles and upsells on Regular customers, and reward Champions with perks rather than blanket discounts |

---

## 🚧 Limitations & Future Improvements

### Limitations

- **Small, single-year practice dataset:** Results demonstrate the method rather than serve as business conclusions.
- **Revenue, not profit:** The data has no cost or margin, so segment value is based on sales amount only.
- **Rules not validated:** Segment rules haven't been tested against real outcomes. An A/B test of the win-back campaign is a natural next step.
- **"Lost" is a proxy for churn:** Low recency and frequency suggest, but do not confirm, that a customer has left.

### Future improvements

- Add region and product-category views (insights 2 and 3) and filters to the dashboard.
- Split "Regular Customers" into finer segments (e.g., Potential Loyalists, Need Attention).
- Estimate customer lifetime value using profit data.

---

## 🚀 How to Run the Code

1. **Clone** this repository to your local machine. Requires **MySQL 8.0+** (CTEs and window functions).
2. **One-time setup:** open `01_schema_and_setup.sql` and run section 0 (`CREATE DATABASE` and `CREATE TABLE Customer_DB`) first.
3. **Import the data:** import `raw_rfm_sales_transactions_(V2).csv` into `Customer_DB` and confirm 2,000 rows.
4. **Build the clean table:** run the rest of `01_schema_and_setup.sql` to build `Customer_Clean` and validate it. The raw table is never modified.
5. **Run the analysis:** run `02_rfm_analysis_and_insights.sql` to build the RFM view and see the business insights.
6. **View the dashboard:** open `RFM_Customer_Segmentation.twb` in Tableau Public or Tableau Desktop (if Tableau asks for the data file, select `rfm_segments.csv`), or see the [live version](https://public.tableau.com/views/RFMCustomerSegmentation_17952664681280/RFMCustomerSegmentation). To rebuild it, export the `vw_customer_segmentation` view to `rfm_segments.csv` and connect Tableau to that file.

---
*Created by Poomrat Thanapasee | Connect with me on [LinkedIn](https://www.linkedin.com/in/poomrat-thanapasee-6a99443b3/)*
