# NYC Property Sales – Exploratory Data Analysis

Final project in Lab in Data Analysis (62010), Braude College of Engineering.

Students: Dean Baranes, Shon Azulay

## Dataset
NYC Property Sales from [Kaggle](https://www.kaggle.com/datasets/new-york-city/nyc-property-sales), published by the
NYC Department of Finance (Rolling Sales). The file has 84,548 rows and 22 columns and covers property sales in New York City
from September 2016 to August 2017, including borough, neighborhood, building class, size, year built, sale price and sale date.

### External data (merged by ZIP code)
- **IRS Statistics of Income – Individual Income Tax Statistics by ZIP Code, tax year 2016**
  (https://www.irs.gov/pub/irs-soi/16zpallnoagi.csv): number of tax returns and total income, used for the average income per tax return.
- **U.S. Census Bureau – 2017 Gazetteer file for ZIP Code Tabulation Areas**
  (https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2017_Gazetteer/2017_Gaz_zcta_national.zip): the location of each ZIP code,
  used for the distance to Midtown Manhattan.

The repository keeps only the New York State rows of both files (`data/external/`). 54,145 of the 55,073 market sales matched.

## Research Questions
General questions (notebook sections 5–7):
1. What really sets the price of a property: location, size, type or age?
2. How large are the price gaps between boroughs and between neighborhoods?
3. Do the number of sales and the prices change during the year?
4. Do newer buildings sell for more?

Specific questions (notebook section 8):

5. Does the gap between boroughs remain when we compare the same type of property?
6. Which matters more for the price: the borough or the neighborhood?
7. Is a coop always cheaper than a condo, in every borough?
8. Do bigger homes cost less per square foot, and is it the same in every borough?
9. Do mixed-use buildings sell for less per sq ft than residential buildings?
10. Prices rose during the year. How much of the rise is real, and how much comes from selling more expensive properties?
11. Did prices rise in every borough?
12. What changes in the summer: the number of sales, the type of properties sold, or the prices?
13. Does building age matter once we look inside each borough and property type?
14. What happened to the price of properties that were sold twice within the year?
15. How often does a property change its building class after a sale?
16. Where are non-market transfers most common?
17. How much of the price differences does each factor explain: neighborhood, property type, borough, age or month of sale?
18. Why do so few homes sell for just over $1 million?
19. Does the same home cost more in some boroughs? (comparing properties of the same type, size and age, with the Bronx as the base)
20. What goes together with higher prices: the income of the area or its distance from Midtown Manhattan?

## Repository Structure
```
.
├── nyc_property_sales_eda.ipynb     # analysis notebook (with outputs)
├── data/
│   ├── nyc-rolling-sales.csv        # original dataset from Kaggle
│   ├── nyc_sales_clean.csv          # cleaned market sales, created by the notebook
│   └── external/                    # IRS income and Census ZIP locations (New York rows)
├── figures/                         # plots saved by the notebook
├── submission/                      # submission document and presentation slides
└── README.md
```

## How to Run
```
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
jupyter notebook nyc_property_sales_eda.ipynb
```

## Main Findings
1. The gap between the boroughs is not explained by the type, size or age of the properties. Manhattan's median price is
   2.4 times the Bronx, and comparing the same property type the gap even grows to 5.1 times. For the same type, size and age,
   Brooklyn still costs 1.8 times the Bronx per sq ft and Queens 1.5 times.
2. Homes cost more closer to Midtown and in ZIP codes where people earn more (external IRS and Census data). Across the city,
   apartment prices go down with the distance from Midtown (Spearman −0.78). Inside a borough they go up with the average income
   of the ZIP code (0.76 for Manhattan apartments, 0.80 and 0.84 for homes in Brooklyn and the Bronx).
3. The neighborhood and the property type together explain about 62% of the differences in prices. The neighborhood
   alone (35%) explains more than the borough (21%), and the month of sale almost nothing (0.4%).
4. The $1 million wall: 726 homes were sold for $990K–$999,999 and only 24 for $1M–$1,009,999. The 1% mansion tax starts
   at $1M for homes. Commercial and rental buildings, which do not pay it, show no such drop.
5. The median price went up by 13% between the first and last three months. Inside the same neighborhood and property
   type it went up by about 7%, so about half of the increase is real and half comes from selling more expensive properties.
6. Building age has no overall effect (0.01), because older buildings sold for more in Brooklyn and for less in Queens
   and Staten Island.
7. Bigger homes cost less per sq ft in all four boroughs checked, from −25% in Brooklyn to −58% in the Bronx.

## Use of AI
We used Claude Code as an assistant for parts of the code and documentation. We reviewed and ran all of the work ourselves.
