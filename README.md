# NBA Stats ETL & Analysis

This repository contains **ETL and analysis notebooks** for NBA player statistics, based on the dataset [Player Totals](https://www.kaggle.com/datasets/sumitrodatta/nba-aba-baa-stats). It includes data cleaning, aggregation, and visualizations to explore points, assists, games played, and seasonal trends.

## Notebooks Overview

1. **Player Totals Analysis**  
   - Aggregate total points per player  
   - Histogram of total points  

2. **Team Points Analysis**  
   - Aggregate total points per team  
   - Top 20 teams visualization  
   - Bar chart and dual-axis chart (points vs games)  

3. **Seasonal Points Analysis**  
   - Average points per player by season  
   - Line chart of seasonal averages  
   - Pie chart of top scoring seasons  

4. **Top Players PPG x APG**  
   - Aggregate total points and assists per player  
   - Compute Points Per Game (PPG) and Assists Per Game (APG)  
   - Dual-axis chart for PPG and APG  

5. **Games vs Points Scatter**  
   - Scatter plot of games played vs total points for seasons ≥ 2000  
   - Exported cleaned and transformed dataset  

## Features

- Robust **data cleaning and transformation**  
- Aggregation using **group by**  
- Various visualizations: **line, bar, pie, histogram, scatter, dual-axis**  
- Exported CSVs for processed datasets and top players/teams  

## Getting Started

1. Clone the repository:  
   ```bash
   git clone <repo-url>
   
Install dependencies:
pip install pandas matplotlib numpy

Open the notebooks in Jupyter or VS Code.

Dataset
Source: NBA Stats (Kaggle)
File used: Player Totals.csv
