# Used_cars-EDA
# Used Car Listings — Exploratory Data Analysis (EDA)

This repository contains an exploratory data analysis (EDA) of the `used_car_listings.csv` dataset (4,269 rows, 13 columns) using Python, Pandas, Matplotlib, and Seaborn.

## Dataset Overview
- **Source:** `used_car_listings.csv` (Project files)
- **Size:** 4,269 listings across 13 features (`listing_id`, `make`, `body_type`, `fuel`, `transmission`, `year`, `km_driven`, `owners`, `city`, `seller_type`, `engine_cc`, `mileage_kmpl`, `price_lakh`)
- **Missing Values:** `owners` (67), `engine_cc` (44), and `mileage_kmpl` (200)

## What's Inside
- `EDA.ipynb` — Full Jupyter Notebook containing:
  - Data loading, column descriptions, and data types (`df.info()`)
  - Summary statistics (`df.describe(include='all')`) and value counts
  - 6 visualizations: box plot, histogram, bar chart, correlation heatmap, scatter plot, and pairplot
  - Insights and questions for further analysis

## Key Insights
1. **Price varies strongly by body type:** Hatchbacks are the most affordable segment (median ~2.5 lakh), followed by Sedans (~4 lakh), MUVs (~5.3 lakh), and SUVs (~6 lakh).
2. **Right-skewed price distribution:** Most cars are priced between 1 and 5 lakh (peaking around 2–3 lakh), with a long tail of higher-priced listings—making the median (3.41 lakh) more representative than the mean (4.99 lakh).
3. **Market composition:** Hatchbacks dominate the dataset with 1,820 listings, while MUVs have the fewest.
4. **Strong feature relationship:** `year` and `km_driven` have a strong negative correlation (`-0.61`), meaning newer cars generally have lower odometer readings.
5. **Data quality issues flagged:** Extreme outliers exist in `price_lakh` (min `0.0`, max `1450.0`) and `km_driven` (max `1,500,000`), along with 25 duplicate `listing_id` values and 11 unique `fuel` categories that require cleaning before modeling.

## Questions for Further Analysis
1. Which characteristics of a used car are most strongly associated with its asking price once outliers are cleaned?
2. Are all 13 columns useful for predicting price in a machine learning model (e.g., should identifier columns like `listing_id` be dropped)?
3. What is the best strategy to handle the missing values in `owners` (67), `engine_cc` (44), and `mileage_kmpl` (200)—imputing with the mode/median or dropping rows?

## How to Run
1. Clone this repository or download `EDA.ipynb` and `used_car_listings.csv`.
2. Ensure Python 3 is installed with `pandas`, `matplotlib`, and `seaborn`:
   ```bash
   pip install pandas matplotlib seaborn jupyter
