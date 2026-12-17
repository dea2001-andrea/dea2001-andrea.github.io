---
layout: single
title: "Projects"
permalink: /projects/
author_profile: true
toc: true
toc_label: "Projects"
---

# Business Analytics Projects

This page highlights selected projects and analytical work completed during my **MS in Business Analytics at California State University San Marcos**.

---

## Forecasting E-Commerce Sales to Improve Inventory Planning

*OM 621 Advanced Visual Analytics · Final project (group of four) · Fall 2026*

An online giftware retailer sells almost twice as many units a week in the autumn as in the rest of the year, so stock must be ordered before the peak starts. Using the Online Retail II dataset (1,067,371 order lines, December 2009 to December 2011), our group forecast weekly demand so the inventory manager knows **how much to order, when, and for which products**. We cleaned the data in Python, explored the sales patterns with plotnine, tested four forecasting methods, and presented the results in a slide deck and a Power BI planning dashboard.

**What we did:**
- **Cleaning:** removed duplicates, cancelled outlier orders and non-product codes, kept returns in a separate table, and grouped products by stock code so renamed products are counted once.
- **Exploration:** demand is flat from January to August and peaks in November in every market. The UK brings about 85% of revenue, 786 of 1,008 products sold fewer units in 2011 than in 2010, and returns are 2.8% overall but 20% or more for 56 products. Forecasts were therefore based on **net demand** (sales minus returns).
- **Forecasting:** four methods were trained on data up to August 2011 and tested on the September–November 2011 peak. A **seasonal index** forecast was the most accurate (10.7% weekly error in net units), compared with 16–17% for copying last year's weeks and 35% for an automated AutoARIMA model, which had too little history to learn the yearly pattern.
- **2012 plan:** the forecast expects about 1.93 million units from September to November 2012 (about 168,000 a week in November). We recommended ordering by August, planning for **about 2.04 million units** (a 6% buffer for the underestimate seen in testing, roughly £3.8M in net revenue), and adjusting orders by product type: regular reorders for steady sellers, extra safety stock for variable ones, and lower orders for declining and high-return products.
- **Power BI dashboard:** an inventory planning page (forecast vs. actual net units, 2012 peak forecast and plan, products to review), plus pages for sales and seasonality, products and returns with drill-through to each product, markets, and forecast evaluation.

### Skills applied

- Python (pandas, plotnine, StatsForecast)
- Data cleaning of transactional data
- Time series forecasting (seasonal naive, growth-adjusted, seasonal index, AutoARIMA) and accuracy (MAE, MAPE)
- Data storytelling and presentation design
- Power BI (data model, DAX measures, drill-through, slicers)
- Inventory planning recommendations

---

## Which Customers Need Which Offer? Customer Segmentation with Clustering

*OM 652 Business Data Mining · Final project (group of two) · Fall 2026*

A UK online giftware retailer sells to everyone from one-time buyers to wholesale accounts, and its marketing manager has a limited budget for account management, loyalty terms, second-order offers and win-back offers. We built a table of **5,334 UK customers** from the Online Retail II dataset with six features (recency, frequency, total spend, average order value, product variety and tenure), capped outliers, standardized the features, and compared **hierarchical clustering** and **K-means**.

**Key findings:**
- Six hierarchies (Euclidean and Manhattan distance, single, complete and average linkage) showed that linkage matters more than distance. Single linkage chained almost all customers into one group, so we chose Manhattan complete linkage for its usable four-group cut.
- K-means with k = 4 found **Top accounts** (981 customers, 72.2% of spend), **Mid-value repeat buyers** (1,385, 15.7%), **Recent low-spend buyers** (1,401, 6.5%) and **Lapsed buyers** (1,567, 5.6%). Random, manual and K-means++ starts moved at most 3 customers.
- Sensitivity tests (different seeds, scaling, outlier handling and features) showed that K-means is much more stable than the hierarchy, but the split between Top and Mid-value customers depends on how outliers are handled.
- We recommended K-means for action, with the hierarchy as a check, and proposed four offers to test against control groups: an account manager for 913 active Top accounts, loyalty terms for 1,100 Mid-value repeat buyers, a second-order offer for 619 one-order buyers and a low-cost win-back offer for 1,920 lapsed or inactive customers.

### Skills applied

- Data mining (hierarchical clustering, K-means, elbow method, cophenetic correlation)
- Python (pandas, SciPy, scikit-learn, matplotlib, seaborn)
- Feature engineering (RFM-based customer table)
- Outlier capping and feature scaling
- Sensitivity analysis
- Marketing recommendations

---

## Refund Process Analysis and Improvement

*OM 651 Customer and Process Analytics · Final project (team of two) · Fall 2026*

An online retailer of home accessories promises to issue refunds within five days of receiving a returned item, but customers reported slow refunds and repeated requests for information. We defined the process, mapped how it works today, measured its performance in Power BI and recommended one improvement.

**What we did:**
- **Process mapping:** a SIPOC and an as-is swimlane (Lucidchart) across Customer, Customer Service, Warehouse and Finance, with the decision points, rework loops and waiting points.
- **Power BI dashboard** of 150 completed refunds: average refund time of **3.50 days**, **79.3%** of refunds within the five-day target and **22.7%** of returns needing rework.
- **Findings:** inspection discrepancies roughly double Warehouse time (5.29 vs. 2.38 days), only 23.5% of rework cases meet the target (vs. 95.7% of the others), and incorrect-item returns have the longest refund time and the most discrepancies.
- **Recommendation:** a response rule for inspection discrepancies owned by Customer Service (a decision within four working hours, escalation after one day), monitored weekly with a trigger when compliance falls below 80% two weeks in a row.

### Skills applied

- Process mapping (SIPOC, swimlane diagrams)
- KPI design and customer requirements
- Power BI dashboard design
- Root-cause thinking (pattern vs. cause)
- Process improvement recommendations

---

## Which Food-Safety Violations Occur Together? Association Rules on Chicago Food Inspections

*OM 652 Business Data Mining · Group project (group of 2) · Fall 2026*

We used association rule mining on the City of Chicago Food Inspections data to find which violations are cited together, which combinations go with failed inspections, and which rules a manager could act on. After cleaning and filtering, the transaction table had **58,607 inspections and 240 items** (64 violation types plus the result, risk level, inspection type and facility type). We ran the Apriori algorithm in Python (mlxtend), tested how the results change with different support and confidence thresholds, and compared 12 groups of inspections.

**Key findings:**
- Pests (violation 38) are the clearest link to a failed inspection: inspections where they are cited fail 61.5% of the time, compared with 27.5% overall.
- Pests together with warewashing problems fail 87% of the time, which supports a targeted training module for the city.
- The main violation patterns are the same across risk levels, inspection types and facility types.
- We built three decision scenarios (city training, a restaurant self-check and a school kitchen self-audit), each ranking rules by a different measure: lift, confidence and leverage.

### Skills applied

- Data mining (association rules, Apriori)
- Python (pandas, mlxtend, matplotlib)
- Data cleaning and transaction table design
- Support, confidence, lift, leverage and conviction
- Sensitivity analysis
- Business recommendations

---

## Transportation Cost Estimation and Forecasting

*OM 621 Advanced Visual Analytics · Fall 2026*

Forma Life Sciences, a pharmaceutical manufacturer, receives transportation invoices weeks or months after shipments happen, so its financial records never show the full cost already incurred. The project moved from planning the message, to exploring the data, to an interactive tool. [View the project page here](/om621-assignments/)

**What I did:**
- **Communication strategy:** defined the audience (the Director of Supply Chain), the key message and the data needed, and wrote a 3-minute story and storyboard proposing a cost forecasting and monitoring process.
- **Exploratory analysis:** explored **208,799 shipments** (2022–2024) in Python with plotnine, refining each chart step by step from a basic version to one that answers the question at a glance.
- **Power BI dashboard:** KPI cards for total cost and average delay by site, the top 10 destinations, cost by mode and region, delay distribution by mode, and a monthly cost forecast for the next 10 months with a 95% confidence interval and filters for division, site and mode.

**Key findings:**
- **Transportation mode** drives both invoice delay and cost: container shipments are about 84% of spend and take a median of 31–60 days to be invoiced, while parcel invoices arrive after 1 day.
- Region has no effect on delay, and the differences between sites come from their mix of container shipments.
- Monthly spend rises from January to November and drops in December every year, while shipment volume stays flat at about 5,800 a month. Total spend grew from about $716M (2022) to $1.06B (2024), so costs should be forecast by mode.

### Skills applied

- Data storytelling and storyboarding
- Python (pandas, plotnine)
- Visualization refinement (ordering, highlighting, faceting, transparency, log scales)
- Power BI dashboards and forecasting
- Exploratory data analysis and time series aggregation

---

## Safety Stock Calculation

*OM 620 Tools and Technologies for Business Analytics · Group assignment (group of 4) · Fall 2026*

Calculated how much safety stock each product needs, in two parts. [View the project page here](/safety-stock-calculation/)

- **From raw CSV data (Python):** starting from 760,460 transactions, the data was cleaned (lead time outliers, sign errors and missing values), the 360 finished-good, make-to-stock SKUs were selected, and safety stock was calculated at 75%, 90% and 95% service levels with **z × σ × √L**. At 95%, safety stock ranges from about 35 to 347 units. A non-parametric (empirical quantile) method showed that the normal formula overestimates safety stock for the largest SKUs.
- **From a SQL database (SQLite and Python):** the inventory data was stored in a SQLite database with five tables. SQL queries were written to join three years of transactions (`LEFT JOIN`, `UNION ALL`) to the SKU table and to calculate production lead times from dates (`julianday()`), and run from Python with `sqlite3` and `pd.read_sql_query()`. The SKU table listed 508 SKUs in 1,249 rows, so the join repeated transactions (1.93 million rows for 500,589 orders), and each order had to be kept once before calculating demand. Safety stock for **507 SKUs** at 80%, 90% and 95% used a formula that also accounts for lead time variability, **z × √(L × σD² + D × σL²)**, with daily demand that includes days without orders. At 95%, the median safety stock is about 109 units, but the largest is about 2,121 units.

### Skills applied

- Python (pandas, numpy, scipy, sqlite3)
- SQL (SQLite: joins, `UNION ALL`, `CAST`, date functions)
- Data cleaning and preparation, including duplicates created by joins
- Inventory analytics (safety stock with demand and lead time variability)
- Jupyter Notebooks

---

## Getting Guests into Their Rooms on Time: Pacific Cove Resort

*OM 651 Customer and Process Analytics · Midterm project (team of two) · Fall 2026*

A customer and process analysis of room readiness at a fictional coastal resort. Because real resort records were not available, we generated a realistic simulated dataset in Python (150 survey responses and 448 guest arrivals) and analyzed it in Excel. All results are hypothetical.

**What we did:**
- **Voice of the customer:** a Kano analysis of six arrival features showed that "room ready by the 4:00 PM check-in" is a Must requirement with the highest dissatisfaction risk.
- **Customer KPI:** we defined a Room-Ready-on-Arrival Rate with a simulated baseline of 92.4% and set a SMART target of 96%, with a guest survey guardrail.
- **Decision model:** an influence diagram and Excel model of housekeeping capacity showed that adding two housekeepers raises the expected KPI from 94.0% to 97.4%, at about $63 more per day.
- **Sensitivity analysis:** a two-way data table of housekeepers and daily departures showed when the recommendation changes, which led us to recommend a base of 16 housekeepers adjusted to the next day's departures, tested in a pilot.

### Skills applied

- Kano analysis (voice of the customer)
- KPI design and SMART targets
- Influence diagrams and decision modeling in Excel
- Sensitivity analysis
- Python (data simulation)

---

## SwiftShip: Service and Cost Decisions for a Delivery Operation

*OM 651 Customer and Process Analytics · Fall 2026*

The same delivery company analyzed from three angles:

- **Decision model (Excel and Solver):** built an influence diagram and an Excel model linking staffing and premium-carrier share to capacity, on-time delivery and daily cost. Solver found the lowest-cost option that meets both requirements (93% on-time delivery and a capacity of 1,500 orders per day): 25 staff and about 87.5% premium-carrier share, at about $8,190 per day.
- **Power BI dashboard:** designed a customer reliability dashboard with DAX measures, KPI cards, trend charts and target reference lines. It showed that on-time delivery improved from 78.9% to 94.7% over eight weeks, but mostly because delivery promises got longer (from 2.5 to 3.5 days), so we recommended bringing promises back to 3 days or less.
- **SIPOC (team exercise):** mapped a delivery claims process from customer submission to resolution, and identified the timestamps needed to measure how much of the process is waiting rather than actual work.

### Skills applied

- Influence diagrams and Excel decision models
- Optimization with Excel Solver
- Two-way sensitivity analysis
- Power BI dashboard design and DAX measures
- Process mapping (SIPOC)

---

## Quality Improvement and Defect Analysis: Northstar Packaging

*OM 651 Customer and Process Analytics · Team of two · Fall 2026*

Northstar Packaging had rising defects and a $100,000 improvement budget. We analyzed 240 process observations in Excel to find the likely sources of defects before deciding where to invest.

- Established the baseline: a 15.8% defect rate, with a few dates that suggest special-cause variation.
- Compared defect rates by supplier, machine, shift, operator and inspection mode, then **stratified** the data before blaming any one factor. The night shift looked worse at first, but stratification showed this was partly because of which suppliers it used.
- Identified Supplier C (20% defect rate) and material defects as the strongest lead, while noting that the data shows association, not cause.
- Built a $95,000 portfolio focused on prevention: Supplier C certification, setup error-proofing and enhanced final inspection.

### Skills applied

- Descriptive analytics in Excel
- Stratification and root-cause investigation
- Process variation
- Decision-making under a budget constraint
- Business recommendations

---

## Creating GitHub Pages E-portfolio

Created and customized a portfolio using the GitHub Pages minimal mistakes theme. [View the full project documentation here](/github-portfolio-guide/)

### Skills applied

- Python coding
- Git and GitHub application
- Markdown
- Jekyll themes
