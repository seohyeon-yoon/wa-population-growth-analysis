# Washington State Population Growth Analysis

County-level analysis of slowing population growth in Washington State (2010–2023), using American Community Survey data to identify which socioeconomic factors most influence population change.

**Research Question:** Which factors — housing, immigration, employment, income, age, or fertility — most explain the deceleration of Washington State's population growth?

---

## Key Findings

- Population growth slowed significantly after 2020 across most Washington counties
- **Employment** and **immigration** show the strongest consistent correlations with growth over time
- **Age 65+ share** is negatively associated with growth — counties with older populations grow more slowly
- **Housing vacancy** reflects economic decline rather than available capacity
- Fertility trends in Washington **contrast national patterns**: birth counts spiked post-2020 in several counties, suggesting fertility alone does not explain the state-level slowdown
- K-means clustering separates counties into distinct groups by socioeconomic profile, with urban counties (King, Pierce, Snohomish) clearly differentiated from rural ones

---

## Data

Six cross-sectional ACS datasets from the U.S. Census Bureau (data.census.gov), one per year:

| File | Year | Source |
|---|---|---|
| `data/2010_Estimate_Cleaned.csv` | 2010 | ACS 5-Year Estimates |
| `data/2015_Estimate_Cleaned.csv` | 2015 | ACS 5-Year Estimates |
| `data/2020_Estimate_Cleaned.csv` | 2020 | ACS 5-Year Estimates |
| `data/2021_Estimate_Cleaned.csv` | 2021 | ACS 5-Year Estimates |
| `data/2022_Estimate_Cleaned.csv` | 2022 | ACS 5-Year Estimates |
| `data/2023_Estimate_Cleaned.csv` | 2023 | ACS 5-Year Estimates |

Each file contains county-level estimates for Washington State across social, economic, and housing characteristics (fertility, immigration, income, employment, race, age, housing occupancy/vacancy, tenure).

**Pre-processing:** Raw ACS data had estimates and percentages in alternating rows per county. Excel pre-processing consolidated each county to a single row of estimate values. R then joined the six year-files on county and computed derived variables.

---

## Methods

### Data Exploration (`analysis/01_data_exploration.Rmd`)
- Built a county-year panel dataset from six CSVs
- Computed year-over-year population growth rates and derived shares (foreign-born %, vacancy rate, age 65+ share)
- Scatterplots of growth vs key variables with state-average reference lines
- Correlation heatmaps for variable-delta vs population-delta across five time periods
- Fertility trend analysis by county

### Modeling & Interactive Explorer (`analysis/02_modeling_and_explorer.Rmd`)
- **Regression:** Linear model with standardized predictors; coefficients quantify each variable's independent effect on 2010–2023 cumulative growth
- **K-means clustering:** Silhouette-based k selection; counties grouped by socioeconomic profile; visualized via PCA projection and dendrogram
- **Forecasting:** Linear trend extrapolation of county growth rates, 5-year horizon
- **Shiny app:** Interactive explorer with county/year filters, variable scatter plots, reactive k-means clustering, and data table

---

## Project Structure

```
wa-population-growth-analysis/
├── analysis/
│   ├── 01_data_exploration.Rmd       ← EDA, visualizations, correlation analysis
│   └── 02_modeling_and_explorer.Rmd  ← Regression, clustering, forecasting, Shiny app
├── data/
│   ├── 2010_Estimate_Cleaned.csv
│   ├── 2015_Estimate_Cleaned.csv
│   ├── 2020_Estimate_Cleaned.csv
│   ├── 2021_Estimate_Cleaned.csv
│   ├── 2022_Estimate_Cleaned.csv
│   └── 2023_Estimate_Cleaned.csv
├── report/
│   └── data_exploration_report.docx
└── README.md
```

---

## Requirements

```r
install.packages(c(
  "tidyverse", "janitor", "cluster", "ggrepel",
  "patchwork", "broom", "scales", "DT", "shiny"
))
```

**Run order:**
1. `analysis/01_data_exploration.Rmd` — knit to HTML or PDF
2. `analysis/02_modeling_and_explorer.Rmd` — run as Shiny document (`rmarkdown::run()`)

---

## Context

Team project for DATA 422 (Applied Data Analysis Methods) at Washington State University, Fall 2025.

**Team 9:** Al-Adawi, Fassler, Yoon

**References:**
- Hamilton, B. E., et al. (2020). *National Vital Statistics Reports* — Births: Provisional Data for 2019. CDC.
- Johnson, K. M., & Lichter, D. T. (2020). Immigration and the Changing U.S. Population. *Population and Development Review.*
- Washington State Office of Financial Management. (2025). Population Trends.
