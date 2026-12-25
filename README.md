# Banking Data Analysis — Power BI Dashboards

An interactive business intelligence project built with **Microsoft Power BI** to analyze credit card operations, customer behavior, transaction trends, and fraud patterns across **500 cards**, **5,674 customers**, and **10K transactions** totaling **247.587M** in withdrawals.

## Project Workflow

1. **Data Cleaning & Transformation**: Prepared and structured raw banking records using **Power Query** to ensure data consistency and accuracy.
2. **Data Modeling**: Built relational table connections and calculated measures to power cross-filtering across all dashboard pages.
3. **Interactive Visualization**: Designed four cohesive, navigable dashboard views with dynamic slicers, KPI cards, and a "Clear all slicers" reset control.

## Dashboards Included

* **Card Analysis Overview**
  * Tracks **500 total cards** and **126M** in total credit limits across card tiers (*Premium*, *Gold*, *Platinum*).
  * Compares card distribution, customer usage, credit limits (led by *Premium* at **107M**), and total withdrawals by card type (**101M** Premium, **91M** Gold, **55M** Platinum).
  * Includes card-type slicing and quick navigation buttons.

* **Customer Analysis Dashboard**
  * Profiles **5,674 customers** segmented across *Diamond* (**44.48%**), *Gold* (**32.41%**), and *Platinum* (**23.11%**) tiers.
  * Analyzes customer counts and total withdrawals by age group, and highlights the **top 10 customers** by withdrawal volume.
  * Supports interactive filtering by customer segment and age.

* **Fraud Analysis Dashboard**
  * Monitors **109 flagged fraud transactions** representing **2.922M** in fraudulent withdrawals.
  * Breaks down fraud volume and amounts by customer segment (highest in *Diamond* at **49.54%** / **1.600M**), transaction segment, age, and monthly trends (peaking in September).
  * Lists top fraudulent transactions by `Transaction_ID` with segment and group slicers.

* **Transactions Analysis Dashboard**
  * Summarizes **10K transactions** and **247.587M** in total withdrawals across customer and transaction segments.
  * Visualizes monthly seasonality for both transaction counts and withdrawal values, alongside segment-level comparisons.
  * Equipped with slicers for customer segments, age, transaction segments, and customer groups.

## Tools Used

* **Microsoft Power BI Desktop** (DAX, Data Modeling, Interactive Reporting)
* **Power Query** (ETL, Data Cleaning & Transformation)
