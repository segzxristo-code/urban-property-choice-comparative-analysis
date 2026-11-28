## Overview
This repository presents a comparative real estate analytics study examining residential property choice behaviour in two rapidly urbanising emerging-market megacities: **Lagos, Nigeria**, and **Mumbai, India**. Using housing market datasets, statistical analysis, and interactive Power BI visualisations, the study identifies the primary socio-economic, affordability, and location drivers influencing residential property decisions.

## Key Objectives
- **Market Structure Comparison:** Contrast property pricing distributions, housing typologies, and spatial layouts across Lagos and Mumbai.
- **Affordability & Socio-Economic Drivers:** Evaluate how household income proxies, price-to-area ratios, and urban density shape buyer and renter preferences.
- **Location & Amenity Impact:** Assess the influence of neighbourhood tier, proximity to commercial hubs, and infrastructure access on property valuation.

  ## Dashboard Preview
![Lagos & Mumbai Property Choice Dashboard](dashboards/Lagos_dashboard.png)
![Lagos & Mumbai Property Choice Dashboard](dashboards/Mumbai_dashboard.png)

## Tools & Technologies
- **Programming & Analysis:** Python (`Pandas`, `NumPy`)
- **Statistical Methods:** Descriptive statistics, correlation analysis, hypothesis testing, and comparative distribution profiling
- **Business Intelligence & Visualisation:** Microsoft Power BI (custom heatmaps and interactive dashboards)
- **Data Sources:** Kaggle Housing Datasets (`lagos_data.csv` & Mumbai housing dataset)

## Repository Contents
- **`data/`**: Cleaned and structured housing datasets used for analysis.
- **`dashboards/`**: Interactive Power BI (`.pbix`) report featuring comparative KPIs, regional price heatmaps, and property-type breakdowns.
- **`docs/`**: Full academic/technical project report detailing methodology, statistical findings, and urban policy/investment implications.

## How to Use
1. **View the Report:** Open the document in `docs/` to review the complete literature context, statistical methodology, and comparative findings.
2. **Explore the Dashboard:** Download the `.pbix` file in `dashboards/` and open it in **Power BI Desktop** to interact with city-level filters, price brackets, and location metrics.
3. **Run Data Scripts:** Ensure `pandas` and `numpy` are installed (`pip install pandas numpy`) to reproduce the preprocessing and summary statistics on `data/lagos_data.csv`.
