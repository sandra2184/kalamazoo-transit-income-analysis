# Spatial Analysis of Public Transportation Access and Income Inequality in Kalamazoo County, Michigan

## Research Question
Do lower-income and higher-income census tracts in Kalamazoo County have equal access to public transportation?

## Project Path
Spatial Data Analyst Path

## Data Sources
1. Kalamazoo Metro Transit (KMetro) GTFS schedule data
2. U.S. Census Bureau ACS 2020–2024 5-Year Estimates
3. U.S. Census Bureau 2024 TIGER/Line census tract boundaries

## Main Methods
- Load and clean GTFS transit-stop data
- Load census tract polygons
- Retrieve ACS median household income and population
- Merge socioeconomic data to tract boundaries
- Spatially join transit stops to census tracts with GeoPandas
- Calculate stop counts, stops per 1,000 residents, and stops per square mile
- Compare transit access across income quartiles
- Calculate Spearman correlation between income and transit access
- Identify lower-income / lower-access census tracts
- Create choropleth maps, overlay maps, scatter plots, and group comparisons

## How to Run
Open `Spatial_Transit_Income_Kalamazoo_Project.ipynb` in Google Colab or Jupyter Notebook and run all cells from top to bottom. Internet access is required because the notebook downloads current GTFS and Census data.

## Expected Repository Contents
- `Spatial_Transit_Income_Kalamazoo_Project.ipynb`
- `README.md`
- Output CSV files created by the notebook
- Final report PDF/DOCX
- Presentation slides

## Foundational Paper
Welch, T. F. (2013). Equity in transport: The distribution of transit access and connectivity among affordable housing units. *Transport Policy, 30*, 283–293. https://doi.org/10.1016/j.tranpol.2013.09.020
