# Analysis of Park Cleaning and Inspection Data from 2025

In this repository, I have merged [Daily Task cleaning records](https://data.cityofnewyork.us/City-Government/Daily-Tasks-Park-Cleaning-Records/kwte-dppd/about_data), [Parks Condition Scores](https://github.com/sidneyslon38/nyc_parks_condition_scraper), and [2020 Census data](https://www.census.gov/) with total population for each census tract, to understand if there is a correlation between cleaning and inspection results for New York City parks, and higher or lower population density near parks.

Due to the size of the data files required to run this analysis, find all data files in this [Google Drive folder](https://drive.google.com/drive/folders/1zL--3Tq25xFGTQfq8PrOSQOVpeoRCPH7?usp=sharing). Download them, and drag them into an empy "data" folder, nested under "NYC Parks Dept Cleaning Schedule Analysis".

## Methodology

The purpose of this analysis was to determine if there is a trend between population density in New York City, and park conditions. The analysis also looked at the efforts of the Parks Department cleaning crews. 

All of the data analyzed here is publicly available.

The key to this analysis was merging multiple datasets. Daily Task records are extremely long, so first, I matched each "gispropnum" to it's specific park name. Then, I filtered down to only one row per park. Since each row in the Daily Task records is a specific visit, with the number of crew members and hours spent, I gathered averages for each park name across the dataset. 

From there, I merged the filtered park dataset to my census tracts. I used GeoPandas to create a spatial merge, with weighted averages. This means that every census tract polygon that intersected with a park property polygon was included. Weights were based on how much a census tract overlapped. A half-mile buffer around each park polygon was created, to consider the immediately surrounding neighborhood's income. 

## Results

Ultimately, population density and park conditions held a weak statistical correlation. 

This was a valuable conclusion for my reporting, as many sources have told me anecdotally that denser neighborhoods (and parks with more visitors) have worse park conditions. This is only true some of the time, according to the data.

When breaking the population numbers into quintiles, I noticed that the relationship between condition scores and population was most noticeable for low density neighborhoods (areas with the least number of residents). These parks had higher average condition scores. However, the lowest average condition scores fell within the middle range (about 40k residents), and then rose slightly as the population density grew higher.

This analysis also showed that the Parks Department attempts to visit most parks equally, despite funding shortages.

On a borough-wide level, the data revealed that while most of the city is treated about the same by the Parks Department, overall number of staff and hours spent are fairly low. In 2026, no park got, on average, more than 2 hours of cleaning, and most recieved no more than three crew members at a time. 

## Outputs

I exported the final list of park data, with all cleaning data, inspection data, condition scores, and census population data, into the Output folder of this repository. Each row is a different park.

## AI Disclosure

Claude Code was used to help me understand the GeoPandas steps. I would not have known how to conduct a spatial merge without the advice of Claude Code for this analysis. However, it was only used as a learning tool, and for each line of code it recommended, I had it walk me through the steps so that I understand how everything is working. The Jupyter notebook is also heavily annotated, explaining each step, and all code is checked and rewritten by a human.