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

## Data Sources

Data was collected from [Baseball Savant](https://baseballsavant.mlb.com/), MLB's Statcast data platform.

Two datasets were downloaded for the 2025 MLB season:

- **Bat Speed:** [2025 Bat Tracking Leaderboard](https://baseballsavant.mlb.com/leaderboard/bat-tracking?type=batter&year=2025&csv=true)
- **Exit Velocity:** [2025 Statcast Batter Leaderboard](https://baseballsavant.mlb.com/leaderboard/statcast?type=batter&year=2025&position=&team=&min=1&csv=true)

The datasets were matched using MLB player IDs, resulting in 195 matched observations for analysis.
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
