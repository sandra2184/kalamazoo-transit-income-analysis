# Data Sources

This project uses public datasets downloaded by the notebook at runtime.

1. Kalamazoo Metro Transit (KMetro) GTFS feed
   - https://trackmybus.kmetro.org/InfoPoint/GTFS-Zip.ashx
   - Used for transit stops and route information.

2. U.S. Census Bureau 2024 TIGER/Line Census Tracts
   - https://www2.census.gov/geo/tiger/TIGER2024/TRACT/tl_2024_26_tract.zip
   - Filtered to Kalamazoo County, Michigan (county FIPS 077).

3. U.S. Census Bureau 2024 ACS 5-year Detailed Tables
   - B19013: Median household income
   - B01003: Total population
   - https://www.census.gov/programs-surveys/acs

The notebook downloads and processes these data so that the analysis is reproducible without storing large raw datasets in the repository.
