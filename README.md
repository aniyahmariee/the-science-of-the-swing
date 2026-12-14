# The Science of the Swing ⚾

## Project Overview
This project explores the relationship between average bat speed and average exit velocity in baseball using Python and statistical analysis.

The goal was to investigate how bat speed relates to batted-ball performance and evaluate how well bat speed alone explains variations in exit velocity.

## Research Question
How strongly is average bat speed associated with average exit velocity?

## Dataset
- 195 matched observations
- Average bat speed
- Average exit velocity

## Data Source

Data for this project was based on MLB Statcast and bat-tracking statistics from Baseball Savant.

The analysis focused on 2025 MLB regular-season player-level averages for bat speed and exit velocity. Datasets were matched using MLB player IDs to create 195 observations for analysis.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy
- Statistical analysis and linear regression

## Methodology
1. Data cleaning and preparation
2. Merging bat speed and exit velocity datasets
3. Exploratory data analysis
4. Pearson correlation analysis
5. Simple linear regression
6. Model evaluation using R², RMSE, and MAE
7. Residual analysis

## Key Findings
- Pearson correlation: 0.583
- R²: 0.34
- RMSE: 1.875 mph
- MAE: 1.417 mph

The analysis revealed a moderate positive relationship between average bat speed and average exit velocity. Bat speed explained approximately 34% of the variation in exit velocity.

## Conclusion
Bat speed is an important factor in understanding hitting performance, but it does not explain exit velocity on its own. Additional variables likely contribute to batted-ball outcomes.

This project demonstrates the application of Python and statistical methods to baseball performance analytics.

## Project Files
- `science_of_the_swing.ipynb` — Jupyter Notebook containing the analysis.
