# Boulder Weather Analysis (1976–2025)

## Project Overview

For this project, I wanted to examine how the weather in Boulder, Colorado, has changed over the past 50 years. I was particularly interested in how temperatures have changed, whether extremely hot and cold days have become more or less common, and how annual snowfall has changed over time.

The main purpose of this project was to demonstrate my ability to use SQL to clean, transform, and analyze a large dataset. I also wanted to incorporate Python and Excel to visualize my findings and allow others to explore the data.

## Data Source

I obtained my dataset from the [Colorado Climate Center](https://climate.colostate.edu/data_access_new.html). The dataset contains daily weather observations in Boulder, including:

- Daily high temperature
- Daily low temperature
- Precipitation
- Snowfall

I chose to analyze the years 1976 through 2025 because this gave me five complete ten-year periods to compare. I excluded 2026 from my analysis because it was an incomplete year.

## Research Questions

1. How has the average monthly temperature changed over time?
2. How has the frequency of extremely hot and cold temperatures changed over time?
3. How has annual snowfall changed over time?

## Tools Used

- **SQL and SQLite:** Data cleaning, transformation, and analysis.
- **Python and Pandas:** Importing data, executing SQL queries, and exporting data.
- **Matplotlib:** Creating visualizations of my findings.
- **Microsoft Excel:** Creating PivotTables, charts, and a dashboard.
- **Jupyter Notebook:** Conducting and documenting my analysis.

## Data Cleaning and Preparation

Before beginning my analysis, I needed to clean the dataset and make sure the data was in a format that I could work with.

One of the main issues with the dataset was the presence of missing observations and trace amounts of precipitation and snowfall. I used SQL to convert missing observations to NULL values and trace amounts to zero while creating separate columns to identify trace observations.

I also created additional columns for the year, month, decade, average daily temperature, daily temperature range, and whether a day was considered extremely hot or cold.

Once the data was cleaned and transformed, I was able to begin answering my research questions.

## Research Question 1: Average Monthly Temperature

For my first research question, I wanted to see how average monthly temperatures have changed across the five decades.

When comparing the first and last decades, I found that nine of the twelve months experienced an increase in average temperature. November, January, and September experienced the largest increases, while February experienced the largest decrease.

This was interesting because although most months experienced an increase in temperature, this was not the case for every month.

![Monthly Temperature Change](visualizations/monthly_temp_change.png)

I also created a line chart to compare the average monthly temperatures across all five decades. This visualization provides additional context by showing how seasonal temperature patterns have remained relatively consistent despite changes in average temperatures.

![Average Monthly Temperature by Decade](visualizations/monthly_temp_decades.png)

## Research Question 2: Extreme Temperature Frequency

For my second research question, I wanted to determine whether extremely hot and cold temperatures have become more or less common over time.

For this analysis, I defined an extremely hot day as a day with a high temperature of at least 95°F and an extremely cold day as a day with a low temperature of 0°F or below.

Rather than only comparing the number of extremely hot and cold days, I also calculated their frequency as a percentage of valid observations. I did this because some decades had more missing observations than others.

I found that extremely hot days became more common between the first and last decades, while extremely cold days became less common. However, the frequency of extremely cold days fluctuated throughout the five decades.

![Extreme Temperature Frequency](visualizations/extreme_temp_frequency.png)

## Research Question 3: Annual Snowfall

For my final research question, I wanted to see how annual snowfall has changed over time.

One of the main concerns I had when conducting this analysis was how missing observations could affect annual snowfall totals. Because of this, I decided to exclude years with less than 90% snowfall data completeness when comparing average annual snowfall.

I found that average annual snowfall was higher in the last decade than it was in the first decade. However, there was not a consistent increase or decrease across all five decades.

![Average Annual Snowfall by Decade](visualizations/annual_snowfall_decades.png)

I also wanted to examine snowfall on a yearly basis because comparing decade averages does
