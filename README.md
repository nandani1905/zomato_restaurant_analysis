# Zomato Restaurant Analysis

Exploratory data analysis of 9,551 restaurants across 15 countries using the Zomato dataset from Kaggle.

Tools: Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## Objective
To understand where restaurants are concentrated, which cuisines are most common, and which factors influence customer ratings.

## Dataset
- zomato.csv: restaurant details (name, city, cuisines, cost, rating, votes, table booking, online delivery)
- Country-Code.xlsx: maps country codes to country names

## Data Cleaning
- Merged the restaurant data with country codes to get country names.
- Filled missing values in Cuisines with "Unknown".
- Out of 9,551 restaurants, 7,403 have a rating. The 2,148 restaurants with a rating of 0 (Not rated) were excluded from rating analysis.
- Split multi-cuisine entries (e.g. "North Indian, Chinese") to count each cuisine separately.

## Key Insights
- India accounts for about 91% of all restaurants, so the dataset is heavily India-centric.
- New Delhi, Gurgaon and Noida have the most restaurants among Indian cities.
- North Indian, Chinese and Fast Food are the most common cuisines.
- Restaurants with table booking have a higher average rating (3.59 vs 3.41).
- Online delivery does not improve ratings (3.38 with delivery vs 3.47 without).
- Ratings increase with price range, from 3.24 in range 1 to 3.89 in range 4.
- Votes and ratings have a moderate positive correlation (0.41).

## Project Files
- restaurant_project.ipynb: full analysis with charts and insights
- zomato.csv, Country-Code.xlsx: dataset

## How to Run
1. Download the dataset from Kaggle and place both files in the same folder as the notebook.
2. Install the libraries:
  
   pip install pandas matplotlib seaborn openpyxl
   
3. Open restaurant_project.ipynb in Jupyter Notebook and run all cells.

## Author
Nandani Kumari
