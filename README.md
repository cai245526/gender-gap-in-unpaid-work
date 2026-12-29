# What Counts as Work?
### Gender Differences in Daily Work Time

**Chia-Ni Tsai | December 2026**

## Project Overview

My experience as a flight attendant led me to question whether recorded working hours reflect the amount of work people actually do.

This project explores how the definition of work affects our understanding of gender differences, using data from the 2025 American Time Use Survey (ATUS).

## Data and Methods

- Data source: U.S. Bureau of Labor Statistics
- Sample: 3,898 adults aged 18–64
- Full-time worker subgroup: 2,524 respondents
- Tools: Python, pandas, NumPy, and Matplotlib
- Methods: Weighted descriptive statistics, replicate weights, and approximate 95% confidence intervals

## Key Findings

Among adults aged 18–64:

- Men spent about 51 more minutes per day on paid work (95% CI: 31.4 to 69.8).
- Women spent about 68 more minutes per day on unpaid work (95% CI: 56.5 to 79.7).
- When household and caregiving activities were included, women spent an estimated 17 more minutes per day on total work (95% CI: −0.2 to 35.1), but the difference was not statistically significant.

These findings illustrate how measurement definitions can influence research conclusions.

## Project Files

- [Research Report (PDF)](What_Counts_as_Work.pdf)
- [Python Analysis Notebook](gender_gap_in_unpaid_work_github.ipynb)

## Reproducibility

The notebook includes data preparation, variable construction, statistical analysis, visualizations, and limitations.

The original data files are available from the [Bureau of Labor Statistics](https://www.bls.gov/tus/data/datafiles-2025.htm).

This project was completed as a guided Python learning exercise with AI assistance in learning the code, checking results, and organizing the notebook.

My household activity estimates (2.00 hours overall, 1.58 for men, and 2.40 for women) closely match the [published BLS figures](https://www.bls.gov/charts/american-time-use/activity-by-hldh.htm) (1.99, 1.58, and 2.38 hours, respectively), with differences of at most 0.02 hours per day based on the rounded figures.
