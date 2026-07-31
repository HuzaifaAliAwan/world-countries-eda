# World Countries: EDA (Population, Area, GDP)

## Overview
Exploratory Data Analysis of 240 countries using data from RapidAPI. Uncovers interesting patterns in country codes, land area, and economic data.

## Key Findings
- **Shared Country Codes**: Some countries share calling codes (e.g., Canada & US both use code 1)
- **Duplicate Area Values**: Anguilla & Montserrat both have 102 km² land area
- **Data Distribution**: All three metrics (population, area, GDP) are highly right-skewed

## Dataset
- **Source**: RapidAPI (Advance Caller API)
- **Records**: 240 countries
- **Features**: Country name, calling code, ISO codes, population, area (km²), GDP (USD)

## Analysis Performed
- **Univariate Analysis**: Skewness detection, log transformation, distributions
- **Bivariate Analysis**: Scatter plots (population vs area, population vs GDP, area vs GDP)
- **Automated Profiling**: Full statistical report (report.html)

## Visualizations
- Histograms & distplots (before & after log transformation)
- Boxplots for outlier detection
- Scatter matrices for relationships

## Files
- `eda_analysis.ipynb` - Clean analysis notebook (for readers)
- `get_data_from_api.ipynb` - Data gathering, Data cleaning & preparation notebook
- `country_codes_population_gdp_dataset.csv` - Final dataset (240 rows)
- `report.html` - Automated pandas profiling report

## Next Steps
- Correlation analysis with heatmap
- Outlier handling & impact analysis
- Clustering countries by similarity
- Join with additional indicators (HDI, region, continent)
