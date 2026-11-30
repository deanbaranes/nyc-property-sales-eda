# NYC Property Sales – Exploratory Data Analysis

Final project in Lab in Data Analysis (62010), Braude College of Engineering.

Students: Dean Baranes, Shon Azulay

## Dataset
NYC Property Sales from [Kaggle](https://www.kaggle.com/datasets/new-york-city/nyc-property-sales), published by the
NYC Department of Finance (Rolling Sales). The file has 84,548 rows and 22 columns and covers property sales in New York City
from September 2016 to August 2017, including borough, neighborhood, building class, size, year built, sale price and sale date.

## Research Questions
General questions (notebook sections 5–7):
1. Which factors explain the price of a property: location, size, type or age?
2. How different are prices and price per sq ft across boroughs and neighborhoods?
3. Is there seasonality or a trend in the number of sales and in prices?
4. Are newer buildings sold at higher prices than older ones?

Specific questions (notebook section 8):

5. Does the gap between boroughs remain when we compare the same property type?
6. Which explains more of the price: the borough or the neighborhood?
7. Is the price gap between coops and condos the same in every borough?
8. Does an extra square foot add the same amount to the price in every borough?
9. Are mixed-use buildings cheaper or more expensive per sq ft than residential buildings?
10. Did prices really go up during the year, or were more expensive properties sold toward the end?
11. Is the price increase similar in all boroughs?
12. What changes in the summer: the number of sales, the type of properties sold, or the prices?
13. Is there an effect of building age inside each borough and property type?
14. How many properties were sold twice during the year, and how did the price change?
15. How often does the building class change after a sale?
16. In which property types and neighborhoods are non-market transfers most common?

## Repository Structure
```
.
├── nyc_property_sales_eda.ipynb     # analysis notebook (with outputs)
├── data/
│   ├── nyc-rolling-sales.csv        # original dataset from Kaggle
│   ├── nyc_sales_clean.csv          # cleaned market sales, created by the notebook
│   └── nyc_zip_areas.geojson        # NYC ZIP code areas (NYC Open Data), used for the map
├── figures/                         # plots saved by the notebook, including map_interactive.html
├── submission/                      # submission document and presentation slides
└── README.md
```

## How to Run
```
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
jupyter notebook nyc_property_sales_eda.ipynb
```

## Main Findings
1. Location has the strongest effect on price. The median price in Manhattan ($999K) is 2.4 times the Bronx ($418K),
   and the neighborhood explains more of the price than the borough (35% vs. 21%).
2. Larger homes cost more, but less per sq ft. Building age has no overall effect, because older buildings sold for more
   in Brooklyn and for less in Queens and Staten Island.
3. The median price went up by 13% between the first and last three months. About a third of this comes from a change
   in the type of properties sold.
4. About 30% of the records are not market sales, and the boroughs record them differently ($0 or no price).
5. A coop costs about half of a condo, except in the Bronx.

## Use of AI
We used Claude Code as an assistant for parts of the code and documentation. We reviewed and ran all of the work ourselves.
