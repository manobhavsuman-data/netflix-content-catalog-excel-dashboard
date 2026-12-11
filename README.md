# Netflix Content Catalog & Strategy Dashboard (Excel)

An interactive executive dashboard analyzing **8,801** Netflix movies and TV shows to uncover catalog growth trends, content mix shifts, dominant production hubs, and audience maturity ratings.

![Netflix Dashboard Preview](dashboard_preview.png)

## Key Insights & Findings
* **Movie-Heavy Catalog:** Movies account for **69.6%** (6,127 titles) of the catalog compared to **30.4%** (2,674 titles) for TV Shows.
* **Rapid Expansion & Peak (2016–2019):** Catalog additions accelerated sharply starting in 2016 and peaked in **2019** before moderating in 2020–2021.
* **Core Content Formats:** Movies average **99.9 minutes** in runtime, while TV Shows average **1.8 seasons**, highlighting a strong focus on limited series and short-run originals.
* **Top Genres & Ratings:** **Dramas** (1,599) and **Comedies** (1,207) lead catalog volume, with **TV-MA** and **TV-14** representing the largest maturity segments.

## Data Cleaning & Excel Methodology
* **Data Wrangling & Feature Engineering:** Engineered 6 helper columns (`Clean_Date`, `Year_Added`, `Primary_Country`, `Primary_Genre`, `Movie_Mins`, `TV_Seasons`) using `IFERROR`, `DATEVALUE`, `LEFT`, `FIND`, `SUBSTITUTE`, and `VALUE` to standardize dates, extract primary regions/genres, and resolve parsing anomalies.
* **PivotTable Modeling & KPI Architecture:** Built multi-dimensional PivotTables for catalog trends, top-10 rankings, and rating distributions, paired with direct `AVERAGE` and `ROUND` KPI summary cards.
* **Executive Dashboard Design:** Designed a cohesive Netflix-branded (`#E50914` & `#221F1F`) single-screen layout combining KPI cards, donut/line trend visuals, and ranked bar charts.
