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

## Forecasting E-Commerce Sales to Improve Inventory Planning *(in progress)*

*OM 621 Advanced Visual Analytics · Group project · Fall 2026*

Using the Online Retail II dataset (over 1 million order lines from a UK-based online giftware retailer, December 2009 to December 2011), our group is building weekly sales forecasts so the retailer's inventory manager can plan stock ahead of the seasonal peak. I cleaned the data in Python (removing duplicates, separating returns, removing cancelled outlier orders and non-product codes such as postage and fees), explored the sales patterns with plotnine charts, and exported the cleaned tables for a Power BI dashboard.

**Findings so far:**
- Revenue follows a repeating yearly cycle: flat from January to August, then rising to a November peak at almost three times the quietest months.
- The UK makes up about 85% of revenue, but all five largest markets share the autumn peak.
- Only 2.8% of units sold are returned, but a few products are far above that, including a top-10 product with about 30% of its units returned. Forecasts are therefore based on net demand.
- The first forecast (same week last year) was off by about 18% per week on average, but came within 2% of the actual total for the year. Growth-adjusted and seasonal forecasts are in progress.

### Skills applied

- Python (pandas, plotnine)
- Data cleaning of transactional data
- Exploratory data visualization
- Time series forecasting and forecast accuracy (MAE, MAPE)
- Power BI

---

## Which Food-Safety Violations Occur Together? Association Rules on Chicago Food Inspections

*OM 652 Business Data Mining · Group project · Fall 2026*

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

## Transportation Cost Estimation and Forecasting

*OM 621 Advanced Visual Analytics · Assignments 1 and 2 · Fall 2026*

Forma Life Sciences, a pharmaceutical manufacturer, receives transportation invoices weeks or months after shipments happen, which makes budgeting difficult. In the first assignment I planned how to communicate the problem to the Director of Supply Chain: the audience, the key message, the data needed, a 3-minute story and a storyboard of the visuals. In the second assignment I explored a dataset of **208,799 shipments** in Python and refined each chart step by step (ordering, highlighting, faceting, transparency, log scales and boxplots).

**Key findings:**
- Invoices arrive on average 20.6 days after shipment (median 12 days), but delays range from 1 day to 120 days.
- **Transportation mode** is the main factor behind both invoice delay and invoice amount. Region has almost no effect, and the differences between sites come from their mix of container shipments.
- Monthly invoice totals rise from January to November and drop in December every year, and some modes are growing much faster than others.

### Skills applied

- Data storytelling and storyboarding
- Python (pandas, plotnine)
- Visualization refinement (decluttering, highlighting, faceting)
- Time series aggregation
- Exploratory data analysis

---

## OM 620 Assignments: Data Cleaning and Safety Stock

*OM 620 Tools and Technologies for Business Analytics · Fall 2026*

Cleaned a raw dataset of 760,460 transactions in Python and used it to calculate safety stock for 360 SKUs at 75%, 90% and 95% service levels, then compared the normal formula with a non-parametric (empirical quantile) method. [View the project page here](/om620-assignments/)

### Skills applied

- Python (pandas, numpy, scipy)
- Data cleaning and preparation
- Inventory analytics
- Jupyter Notebooks

---

## SwiftShip: Service and Cost Decisions for a Delivery Operation

*OM 651 Customer and Process Analytics · Assignments 2–4 · Fall 2026*

A series of assignments analyzing the same delivery company from three angles:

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

*OM 651 Customer and Process Analytics · Assignment 1 (team of two) · Fall 2026*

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
