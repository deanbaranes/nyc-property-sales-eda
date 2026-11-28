# NYC Property Sales – Exploratory Data Analysis

Final project for **Lab in Data Analysis (62010)**, Braude College of Engineering.

**Team:** Dean Baranes, Shon Azulay

## What is EDA?
**EDA (Exploratory Data Analysis)** is the first step of working with data:
getting to know the dataset – cleaning it, summarizing it and visualizing it –
to find patterns, problems and relationships before drawing conclusions.

## Dataset
- **Name:** NYC Property Sales
- **Source:** [Kaggle](https://www.kaggle.com/datasets/new-york-city/nyc-property-sales), originally published by the NYC Department of Finance (Rolling Sales)
- **Size:** 84,548 rows, 22 columns
- **Period:** September 2016 – August 2017
- **Content:** every building or apartment unit sold in New York City over 12 months, including borough, neighborhood, building class, size, year built, sale price and sale date.

## Repository Structure
```
.
├── nyc_property_sales_eda.ipynb        # main analysis notebook (with outputs)
├── data/
│   ├── nyc-rolling-sales.csv           # dataset as downloaded from Kaggle
│   ├── nyc_sales_clean.csv             # cleaned market sales (output of the notebook)
│   └── raw/                            # local backup of the original file (not in the repo)
├── figures/                            # plots saved by the notebook
└── README.md
```

## How to Run
```
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
jupyter notebook nyc_property_sales_eda.ipynb
```

## Project Steps
1. Data understanding (including hidden missing values)
2. Data cleaning and preparation (types, duplicates, missing-data patterns, KNN imputation, outliers)
3. Data transformation (feature engineering, encoding, scaling)
4. Data merging (borough lookup table with `merge()`)
5. Data exploration (statistics, distributions, correlations)
6. Data visualization (static + interactive Plotly)
7. Aggregation and grouping (`groupby`, pivot tables, crosstabs)
8. Insights and conclusion

## Key Findings
1. **Location drives price:** Manhattan's median price ($999K) is 2.4× the Bronx ($418K); for one-family homes the gap is 6.7×.
2. **Size matters, age does not:** Spearman correlation of log price with square feet is 0.50, with building age ≈ 0.
3. **Rising market:** the monthly median price rose ~17% ($600K → $700K) over the year, with a peak in activity in June.
4. **Missing data is administrative:** ~30% of records are not market sales, and boroughs record them differently ($0 vs. missing).
5. **Coops are about half the price of condos** (median $429K vs. $900K).

## AI Usage Disclosure
Claude Code (Anthropic) was used to assist with dataset selection, code drafting and documentation. All steps were reviewed and verified by the team.
