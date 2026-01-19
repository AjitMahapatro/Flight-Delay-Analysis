## Project Description

An interactive Power BI dashboard analyzing 6.1 million flight records to identify operational bottlenecks, evaluate airline performance, and diagnose root causes of delays using AI-driven decomposition.

---

# Flight Delay Analysis Dashboard

## Overview
![Flight Delay Analysis Dashboard](Flight Delay %20Analysis.png)

This repository contains a comprehensive data visualization project focused on the aviation industry. The dashboard provides a high-level overview of flight operations while allowing for granular "drill-down" analysis into specific carriers, regions, and timeframes.

## Key Features

* **Operational KPIs:** Tracking Total Flights (6M), Cancelled Flights (90K), and Ground Efficiency metrics.
* **Hub Analysis:** Comparative visualization of Departure vs. Arrival delay volumes for top airports including ORD, ATL, and DFW.
* **AI-Driven Root Cause:** Utilizing a Decomposition Tree to isolate bottlenecks based on Airline, Origin Airport, and Day of Week.
* **Correlation Analysis:** Scatter plots identifying the relationship between airline delays and punctuality trends.
* **Airline Benchmarking:** Stacked bar charts ranking carriers (WN, UA, DL, AA, etc.) by total delay minutes.
* **Dynamic Filtering:** Slicers for Carrier Analysis, Operational Period (Month), and Regional Selection.

## Tech Stack

* **Tool:** Power BI Desktop
* **Features Used:** DAX (Data Analysis Expressions), AI Decomposition Tree, Power Query, Interactive Slicers.
* **Data Domain:** Aviation / Logistics / Supply Chain.

## Dashboard Preview

## Insights

1. **Top Delay Hubs:** Chicago O'Hare (ORD) and Atlanta (ATL) represent the highest volume of both departure and arrival delays.
2. **Carrier Performance:** Southwest (WN) and United (UA) show significantly higher total delay volumes compared to smaller regional carriers.
3. **Ground Efficiency:** The global ground efficiency score of 16.07 serves as a benchmark for evaluating monthly operational improvements.
