---
layout: single
title: "OM 621 – Transportation Cost Estimation and Forecasting"
permalink: /om621-assignments/
author_profile: true
toc: true
toc_label: "Contents"
---

This repository holds my assignments for **OM 621: Advanced Visual Analytics**, part of my MS in Business Analytics at California State University San Marcos. All three assignments work on one business problem for **Forma Life Sciences**, a pharmaceutical contract development and manufacturing organization (CDMO) in Irvine, California: transportation invoices arrive weeks or months after shipments happen, so the company does not know its real transportation costs in time to budget for them.

| Assignment | Focus | Tools | Main output |
|---|---|---|---|
| **1 – Communication strategy** | Audience, key message, data needs, 3-minute story and storyboard | Planning and storytelling | [Report (PDF)](https://github.com/dea2001-andrea/OM621-assignments/blob/main/docs/Assignment_1_OM621.pdf) and [storyboard](https://github.com/dea2001-andrea/OM621-assignments/blob/main/docs/storyboard.png) |
| **2 – Exploratory visual analysis** | Invoice delays, cost drivers and seasonality in 208,799 shipment records | Python (`pandas`, `plotnine`) | [Notebook](https://github.com/dea2001-andrea/OM621-assignments/blob/main/notebook/assignment_2.ipynb) and [plots](https://github.com/dea2001-andrea/OM621-assignments/tree/main/plots) |
| **3 – Power BI dashboard** | Interactive cost overview, delay analysis and monthly forecast by mode | Power BI | [Dashboard file (.pbix)](https://github.com/dea2001-andrea/OM621-assignments/blob/main/pbi/Assignment3.pbix) |

The code, data, Power BI file and full report are in the [OM621-assignments repository](https://github.com/dea2001-andrea/OM621-assignments) on GitHub.

---

## Executive summary

**The problem.** Forma ships about 5,800 shipments a month, but each carrier invoice can arrive anywhere from 1 day to 4 months later. At any point in time, the costs in the financial records are lower than the costs Forma has already incurred. This "visibility gap" makes budgeting, cost allocation and early warning about unexpected spending difficult.

**How it was approached.** The work followed the plan set out in Assignment 1: first decide *who* needs the answer (the Director of Supply Chain) and *what* they need to see, then explore the data to find what drives the gap, and finally put the results into an interactive dashboard that the Director could use every month.

1. **Story first (Assignment 1).** A 3-minute story and a storyboard defined the message: *Forma already focuses on reliable supply, and transportation cost visibility can make the financial side of the supply chain more reliable too.*
2. **Explore and refine in Python (Assignment 2).** Every question started with a basic chart, which was then refined step by step (ordering, highlighting, faceting, transparency, log scales, aggregation) until the chart answered the question at a glance.
3. **Make it interactive in Power BI (Assignment 3).** The findings were turned into a three-page dashboard with filters for year, site, division and mode, and a built-in forecast of monthly cost.

**What was found.**

- **Transportation mode drives both the delay and the cost.** Container shipments make up about **84% of all spend** and take the longest to be invoiced (median of 31 days for full container load and 60 days for less than container load). Parcel invoices arrive after 1 day.
- **Region and site matter much less.** Invoice delays are the same in all three regions (median of 12 days). Sites that look slower simply ship more by container.
- **Spend is seasonal and growing, but volume is not.** Every year, monthly spend rises from January to November and drops in December, while the number of shipments stays at about 5,800 a month. Total spend grew from about **$716M (2022) to $890M (2023) to $1.06B (2024)**, driven by a few modes.

**Recommendation.** Transportation cost should be **estimated by mode**, using each mode's trend, seasonal pattern and typical invoice delay. Recent months should be adjusted for invoices that have not arrived yet, especially for container shipments.

### From a raw chart to a clear message

The same data, before and after refinement. The basic line chart of all 208,799 invoices (left) shows almost nothing. Aggregating by month and splitting by mode (right) shows the seasonal pattern and which modes are growing.

| Before | After |
|---|---|
| ![Basic line chart of every invoice](/assets/img/om621/before/q5_invoices_basic.png) | ![Monthly invoice total by mode](/assets/img/om621/q5_monthly_invoices_by_mode.png) |

### Why the gap exists: invoice delay by mode

![Invoice delay by transportation mode](/assets/img/om621/q4_delay_by_mode.png)

### Power BI dashboard demo

<!-- SCREENSHOT/GIF: record a short screen capture of the dashboard (switching pages and using the slicers) and save it as assets/img/om621/dashboard_demo.gif (and in the repo as pbi/screenshots/). If you prefer a still image, save a screenshot of the Overview page as dashboard_demo.png and change the file name below. -->
![Power BI dashboard demo](/assets/img/om621/dashboard_demo.gif)

The dashboard lets the Director filter by year, site, division and mode, see total cost and average delay by site, and view a 10-month forecast of monthly cost for each mode. See [Assignment 3](#assignment-3--power-bi-dashboard) for each page.

---

## Dataset

The Assignment 2 dataset has **208,799 shipment records from January 2022 to December 2024** and 8 columns:

| Column | Description |
|---|---|
| `site` | Manufacturing site code (5 sites, for example US77) |
| `mode` | Transportation mode (9 modes, for example truck load, full container load, parcel air) |
| `division` | Business division |
| `region` | Destination region: AMER, APAC or EMEA |
| `destination` | Destination city |
| `shipping_date` | Date the shipment left |
| `invoice_date` | Date the carrier invoice was received |
| `usda_invoice_amount` | Invoice amount in US dollars |

Some values are missing: site (8,250 rows, 4.0%), mode (642 rows, 0.3%) and division (22,956 rows, 11.0%). The original file was provided as a PDF and converted to CSV before the analysis (see the note at the end of the notebook).

---

## Assignment 1 – Communication strategy

**Goal:** Plan how to communicate the transportation cost problem to Forma's leadership before doing any analysis.

### Who, what and how

- **Who:** The **Director of Supply Chain**, who oversees the movement of raw materials, packaging and finished products and works with carriers, procurement and finance. As an outside consultant, the relationship is advisory: the Director knows the transportation process better, so the goal is to turn existing data into clearer information for decisions. Finance, Operations and Procurement are a secondary audience.
- **What:** Get the Director's support for a **transportation cost forecasting and monitoring process**. Costs would be estimated as soon as a shipment happens, then compared with the real invoice when it arrives, so the estimates can be improved over time. The process should answer: *How much transportation cost has been incurred, what portion is estimated, and what is driving that cost?*
- **How:** A live presentation with simple visuals that move from the problem to the solution: what has been invoiced, what is still missing, what the estimated cost is, what drives it, and where attention should go.

### Data needs

Shipment-level data that connects each shipment to its final invoice: shipment and invoice dates, invoice delay, invoiced and quoted cost, carrier, origin, destination, mode, service level, distance, weight, volume, client, project and similar fields. The most important relationship to understand is how shipment characteristics relate to the final cost, so the same pattern can be used to estimate costs for shipments that have not been invoiced yet.

### The 3-minute story

> Transportation costs are difficult to manage when shipments occur before the invoices are received. By the time an invoice is recorded, the shipment may have occurred weeks or months earlier. This creates a visibility gap between the transportation costs Forma has already incurred and the costs reflected in financial records. This gap affects budget accuracy, cost allocation, and the ability to identify unexpected spending while there is still time to respond.
>
> A forecasting model could help solve this problem by estimating transportation costs as soon as shipments happen. The model could use past shipment data to look at factors such as the carrier, transportation type, origin, destination, weight, volume, service level, and shipment type. These factors would then be used to estimate the cost of a new shipment before the final invoice arrives.
>
> Before full application of the model, it should be tested on past shipments to see the difference between the estimate and the actual invoice amount. Any large differences need to be looked into and used to improve the model before implementation. Once the estimates are accurate enough, the process could become a part of the transportation and budgeting workflow.
>
> This gives a more accurate view of transportation spending, which supports Forma's focus on supply reliability. Reliable supply does not only mean keeping manufacturing running. It also depends on having accurate and timely information for business decisions. Better visibility of transportation costs would enable Supply Chain and Finance to make evidence-based plans and respond faster when costs change.
>
> **Big idea:** *Forma already focuses on reliable supply. Transportation cost visibility can make the financial side of the supply chain more reliable too.*

### Storyboard

The storyboard plans the presentation as a sequence of sticky notes, from the context (yellow), through the problem and the data (pink and blue), to the solution and its impact (green).

![Assignment 1 storyboard](/assets/img/om621/storyboard.png)

| Stage | Notes | Message |
|---|---|---|
| **Context** | Supply reliability, Visibility, Incomplete picture | Reliability also depends on timely cost information. Late invoices mean recorded invoices do not match real transportation costs, which creates **hidden costs**. |
| **Problem and data** | Affected, Data, Cost drivers | Budgeting, planning and cost allocation are affected. Past shipments should be matched to final invoices to find the cost drivers (carrier, route, project, client, service level). |
| **Solution** | Prediction, Visualize, Testing | Predict costs from historical data and the identified drivers, present the data and predictions, and compare predictions with real invoices to adjust the model. |
| **Result** | Impact, Real reliability | Better budgeting, earlier warnings and more accurate cost allocation. Better cost prediction supports dependable supply. |

### Planned visuals and success criteria

The presentation was planned around three charts: a **line chart of invoiced vs. actual monthly cost** to show the gap, **column charts of the top cost drivers** by month, and a **clustered column chart comparing forecast and actual invoices** to show the model's accuracy. Success was defined as one question: *Can Forma estimate most of its transportation spending before invoices arrive, and are those estimates close enough to the final invoices to support real budgeting decisions?*

The full report is in [docs/Assignment_1_OM621.pdf](https://github.com/dea2001-andrea/OM621-assignments/blob/main/docs/Assignment_1_OM621.pdf).

---

## Assignment 2 – Exploratory visual analysis in Python

**Goal:** Explore the shipment data with `plotnine` (the Python version of ggplot) to find what drives invoice delay and cost, and look for patterns that could support forecasting. Each chart was built in two stages: a basic version, followed by a refined version that answers the question clearly.

### Q1 – Does the data match the Assignment 1 data needs?

Only partly. The data has dates, site, mode, region, destination, division and invoice amount, but it does **not** have shipment ID, carrier, weight, volume, distance, service level, client or project, which Assignment 1 listed as likely cost drivers. Other challenges were missing values, dates stored as text and a very skewed invoice amount. Missing values were kept as "Unknown" when a question only counted rows, and removed only when that column was the grouping variable.

### Q2 – Where do shipments come from, and how are they shipped?

| Basic chart | Refined chart |
|---|---|
| ![Basic site chart](/assets/img/om621/before/q2a_site_tasks_basic.png) | ![Transportation tasks by site](/assets/img/om621/q2a_site_tasks.png) |

- **US77** is the busiest site with 113,989 of the 208,799 shipments (about 55%).
- Splitting by region does not change the answer: every site has almost the same regional mix (about 49% AMER, 26% APAC and 25% EMEA).
- **Less than truck load** (41,413) and **full truck load** (41,175) are the most used modes.

Refinements: bars ordered by count, a gray-plus-accent layer to highlight the answer, a title that states the finding, and a clustered chart and small multiples instead of a stacked bar chart.

![Tasks by site and region](/assets/img/om621/q2b_site_tasks_by_region.png)
![Tasks by mode](/assets/img/om621/q2c_mode_tasks.png)

### Q3 – How long are the invoice delays, and do they depend on region, site or cost?

A new `delay` column was created by subtracting the shipping date from the invoice date. The **average delay is 20.6 days** and the **median is 12 days**. Half of all invoices arrive between 5 and 27 days after shipment, and the longest delay is 120 days.

![Delay by region](/assets/img/om621/q3a_delay_region_histogram.png)
![Delay by site](/assets/img/om621/q3a_delay_site_histogram.png)

- **Region:** the delay distributions are almost identical (median of 12 days in AMER, APAC and EMEA).
- **Site:** CH22, NL6F and TH2E have longer delays (about 27 days on average vs. about 19 at US62 and US77), but they also ship about twice as much by container, so this is most likely a mode effect.
- **Delay vs. invoice amount:** longer delays go with larger invoices. The basic scatterplot of 208,799 points was an unreadable black area, so transparency, a log scale and a trend line were added.

| Basic chart | Refined chart |
|---|---|
| ![Basic scatterplot](/assets/img/om621/before/q3b_delay_vs_amount_basic.png) | ![Delay vs. invoice amount](/assets/img/om621/q3b_delay_vs_amount.png) |

### Q4 – Delay by transportation mode

| Basic chart | Refined chart |
|---|---|
| ![Overlapping histograms by mode](/assets/img/om621/before/q4_delay_by_mode_basic.png) | ![Delay by mode boxplot](/assets/img/om621/q4_delay_by_mode.png) |

A **boxplot** was chosen because it puts all nine distributions on one shared axis, which overlapping or faceted histograms could not do. The modes are ordered by median delay and the container modes are highlighted.

- Median delay: **1 day** for parcel, **4–8 days** for air, **11–18 days** for truck, **31 days** for full container load and **60 days** for less than container load (up to 120 days).
- Mode explains the delay much better than region or site. Container shipments are both the slowest to be invoiced and the most expensive, which explains the relationship between delay and amount found in Q3.

### Q5 – Invoice time series

The basic line chart of every invoice (shown in the executive summary) was too crowded to read. The data was aggregated to **monthly totals** with `groupby` and `pd.Grouper`, then split into one panel per mode with free y-axes so the trend of every mode is visible.

- **Seasonality is shared by all modes:** monthly spend rises from January to November and drops in December, every year.
- **Volume is stable:** 5,383–5,992 shipments a month, so the changes come from the amount per shipment, not the number of shipments.
- **The trend differs by mode:** less than container load, expedited air, less than truck load and parcel air grow by about a third a year, while full container load, standard air, parcel ground and "other" are flat.
- Total spend grew from about **$716M to $890M to $1.06B** between 2022 and 2024.

**Implication for forecasting:** forecast **by mode**, not in total, using each mode's trend and seasonal pattern. Recent months look artificially low because container invoices have not arrived yet, so they should be adjusted by each mode's delay before comparing them with earlier months.

### Limitations

The dataset covers only three years and does not include weight, distance, carrier or shipment ID, which limits how precisely costs can be estimated. The next step would be to request these fields and confirm with the Director of Supply Chain why spend per shipment resets in December.

---

## Assignment 3 – Power BI dashboard

**Goal:** Turn the analysis into an interactive dashboard that the Director of Supply Chain could use to monitor transportation cost and delay. The data model connects the 2022–2024 transportation data with lookup tables for sites (city) and divisions (division name).

### Page 1 – Overview

<!-- SCREENSHOT: Overview page of the dashboard (full page) → save as assets/img/om621/overview.png here, and as pbi/screenshots/overview.png in the OM621 repo -->
![Overview page](/assets/img/om621/overview.png)

- KPI cards for **total cost** and **average delay**, by site
- **Top 10 destinations by cost**, with total cost and average delay
- **Transportation cost by mode and region** (clustered bar chart)
- Year filter and a button to the data definitions page

### Page 2 – Delay Analysis

<!-- SCREENSHOT: Delay Analysis page of the dashboard (full page) → save as assets/img/om621/delay_analysis.png here, and as pbi/screenshots/delay_analysis.png in the OM621 repo -->
![Delay Analysis page](/assets/img/om621/delay_analysis.png)

- **Delay distribution by transportation mode**, using delay bins
- **Average delay by mode**
- A table with the average delay and standard deviation of delay for each mode
- Filters for site, year and division

### Page 3 – Forecasting by Mode

<!-- SCREENSHOT: Forecasting by Mode page with the forecast visible (full page) → save as assets/img/om621/forecasting.png here, and as pbi/screenshots/forecasting.png in the OM621 repo -->
![Forecasting by Mode page](/assets/img/om621/forecasting.png)

- **Monthly total cost** as a line chart, with Power BI's built-in **forecast for the next 10 months**, a **95% confidence interval** and a **12-month seasonal pattern**
- Filters for division, site and mode, so a forecast can be made **for each mode**, as recommended in Assignment 2

### Page 4 – Data, Terms and Definitions

<!-- TODO: describe what this page shows (data sources, definitions of delay, total cost, modes...). -->
A reference page for the data sources and the terms used in the dashboard, reached with the button on the Overview and Delay Analysis pages.

---

## Skills applied

- Data storytelling: audience analysis, 3-minute story, storyboarding
- Python (`pandas`, `numpy`, `plotnine`)
- Visualization refinement: ordering, highlighting, faceting, transparency, log scales and aggregation
- Exploratory data analysis and time series aggregation
- Power BI: data model, measures, KPI cards, slicers, page navigation and forecasting
- Git and GitHub

## References

- Forma Life Sciences. *About*. Retrieved September 24, 2026, from https://formalifesciences.com/about/
- Forma Life Sciences. *Commercial Manufacturing*. Retrieved September 24, 2026, from https://formalifesciences.com/commercial-manufacturing/
- SAP. *Freight Cost Estimate*. Retrieved September 25, 2026, from https://help.sap.com/docs/SAP_ERP/8a10bc7f4f3c4d64a22c819907ca1e57/2a93c95360267214e10000000a174cb4.html
- OpenAI. (2026). ChatGPT [Large language model], used only to convert the Assignment 2 dataset from PDF to CSV (see Appendix A of the notebook).

## Author

**Andrea Stanić** – MS in Business Analytics student, CSUSM  
E-portfolio: [dea2001-andrea.github.io](https://dea2001-andrea.github.io)
