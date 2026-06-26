# Electricity Usage in Africa — Power BI Dashboard

An interactive Power BI dashboard analyzing electricity access rates across African countries and subregions from 2009 to 2023, highlighting which countries have improved the most and which are lagging behind.

## Overview

This dashboard tracks the percentage of population with access to electricity across 54+ African countries, comparing progress over four key years (2009, 2014, 2019, 2023). It breaks the data down by country and by subregion (Northern, Southern, Eastern, Western, and Middle Africa) to surface both individual country stories and broader regional trends.

## Dashboard Pages

### Page 1 — Country Overview
![Country Overview](images/dashboard-page1-country-overview.png)

- KPI cards showing Avg / Max / Min electricity access for 2009 and 2023
- Country-level comparison of 2009 vs 2023 access rates, sorted highest to lowest
- A multi-year line chart (2009 → 2023) showing each country's trajectory over time
- Interactive slicers for country name and subregion

### Page 2 — Top & Bottom Performers
![Top and Bottom Countries](images/dashboard-page2-top-bottom-countries.png)

- Top 10 and Bottom 10 countries ranked by overall progress
- 2023 snapshot of the top 10 and bottom 10 countries by access rate

### Page 3 — Regional Analysis
![Regional Analysis](images/dashboard-page3-regional-analysis.png)

- Country progress rate, ranked
- Average progress score by subregion
- Regional average electricity access, 2009 vs 2023
- Regional progress trends across all four years

## Key Insights

- **Northern Africa leads** with the highest average electricity access in both 2009 and 2023, and Algeria, Egypt, Mauritius, Morocco, Seychelles, and Tunisia all sit near 100% access by 2023.
- **Kenya, Rwanda, Eswatini, Uganda, and Lesotho** show the largest gains in progress score, reflecting significant infrastructure expansion over the period.
- **South Sudan, Burundi, Chad, Malawi, and the Central African Republic** remain the lowest-ranked countries for 2023 access, pointing to where investment gaps are most acute.
- **Southern Africa** has the highest average progress score by subregion, while **Northern Africa**, despite having the highest absolute access rate, shows the lowest *rate of change* — it started near the top, so there was less room to improve.

## Tools & Skills Used

- **Power BI Desktop** — data modeling, DAX measures, report design
- Clustered column charts, line charts, and KPI cards
- Interactive slicers (list slicer + advanced slicer) for filtering by country and subregion
- Cross-page filtering and a consistent dashboard theme

## Files in This Repo

- `ELECTRICITY_DATASET_POWERBI_PROJECT.pbix` — the full Power BI project file (open with [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads), free)
- `images/` — dashboard screenshots used in this README

## How to View

1. Download `ELECTRICITY_DATASET_POWERBI_PROJECT.pbix`
2. Open it in Power BI Desktop (free download from Microsoft)
3. Explore the interactive filters on each page

> Want a live, clickable version instead of static screenshots? This report can be published to the Power BI Service and embedded directly in a portfolio website — ask if you'd like help setting that up.
