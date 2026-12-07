# Analysis of Park Cleanliness Data from 2026

In this repository, I have merged [Daily Task cleaning records](https://data.cityofnewyork.us/City-Government/Daily-Tasks-Park-Cleaning-Records/kwte-dppd/about_data), [Parks Condition Scores](https://github.com/sidneyslon38/nyc_parks_condition_scraper), and [2020 Census data](https://www.census.gov/) with total population for each census tract, to understand if there is a correlation between cleaning and inspection results for New York City parks, and higher or lower population density near parks.

Due to the size of the data files required to run this analysis, find all data files in this [Google Drive folder](https://drive.google.com/drive/folders/1zL--3Tq25xFGTQfq8PrOSQOVpeoRCPH7?usp=sharing). Download them, and drag them into an empy "data" folder, nested under "NYC Parks Dept Cleaning Schedule Analysis".

## Methodology

The purpose of this analysis was to determine if there is a trend between population density in New York City, and park conditions. The analysis also looked at the efforts of the Parks Department cleaning crews. 

All of the data analyzed here is publicly available. Parks Department Daily Task records were filtered to only include those completed in 2026.

The key to this analysis was merging multiple datasets. Daily Task records are extremely long, so first, I matched each "gispropnum" to it's specific park name. Then, I filtered down to only one row per park. Since each row in the Daily Task records is a specific visit, with the number of crew members and hours spent, I gathered averages for each park name across the dataset. 

From there, I merged the filtered park dataset to my census tracts. I used GeoPandas to create a spatial merge, with weighted averages. This means that every census tract polygon that intersected with a park property polygon was included. Weights were based on how much a census tract overlapped. A half-mile buffer around each park polygon was created, to consider the immediately surrounding neighborhood's population density. 

The final list of parks included over 1,300 properties, and were filtered to exclude Parks Department buildings, or recreation centers. The TYPECATEGORY list included: Community Park, Neighborhood Park, Jointly Operated Playground, Playground, Triangle/Plaza, Flagship Park, Recreational Field/Courts, and Nature Area. An earlier version of this analysis excluded playgrounds and street plazas, however this inadvertently excluded neighborhoods with less access to large green spaces. To be more equitable and inclusive with the analysis, I re-included playgrounds and street plazas. 

## Results

Ultimately, population density and park conditions held a weak statistical correlation. 

This was a valuable conclusion for my reporting, as many sources have told me anecdotally that denser neighborhoods (and parks with more visitors) have worse park conditions. This is only true some of the time, according to the data.

When breaking the population numbers into quintiles, I noticed that the relationship between condition scores and population was most noticeable for low density neighborhoods (areas with the least number of residents). These parks had higher average condition scores. However, the lowest average condition scores fell within the middle range (about 40k residents), and then rose slightly as the population density grew higher. This trend remained true even when excluding Manhattan, one of the more residentially dense boroughs.

This analysis also showed that the Parks Department attempts to visit most parks and neighborhoods equally, despite funding shortages. The results revealed a systems-wide staff shortage, more so than inequity due to funding cuts.

On a borough-wide level, the data revealed that the overall number of staff and hours spent cleaning parks are fairly low. In 2026, no park got, on average, more than 2 hours of cleaning per visit, and most recieved no more than three crew members at a time. Over half of the parks included received less than 30 minutes of cleaning per visit, on average, and about 76 parks received less than 100 visits during 2026. 

## Data Considerations

Because a wide range of Parks Department properties were included, the specificity of park types grew less specific. The final analysis compared a wide range of properties of vastly differing sizes, from half-acre dog parks to 1000+ acre nature areas. Additional analyses would be required in the future, to determine if park size plays a factor in cleaning efforts and condition ratings.

Another consideration to include is the fact that Parks Department Daily Task records were filtered to only include 2026 data, but this analysis was completed before January 1, 2027. This means that the analysis only looked at about 10.5 months worth of Parks Department tasks, and could not include December. It is unlikely that an additional month would vastly change the outcomes of the analysis, but an additional analysis post-2026 would be required to determine this hypothesis.

During the reporting for the article, sources shared that they felt the Parks Inspection Program (PIP) condition ratings are to be taken with a grain of salt. An additional investigation would be required to determine if the condition scores are as accurate as they city would like to claim they are. The ratings are based on a measure of 16 different factors, however the inspection program has been impacted by funding cuts, and staff numbers are lower than in previous years.

An additional analysis looking into year-over-year changes to Parks Department tasks, and condition scores, could help provide more nuance to this data.

Finally, this data analysis shows a general trend between different data sets, but does not determine any strong conclusions about why the data showed what it did. Parks with lower population density within a 1/2-mile tended to have better condition scores, however readers should be cautious not to make any strong assumptions from this result. While statistically significant, population density near parks only accounted for condition score 2.6% of the time. This data does not reveal or consider anything about socioeconomic conditions near parks by itself, the relationships between unhoused populations and city green spaces, or the outside funding or volunteer efforts that some parks receive. This analysis also does not consider the impacts of other forms of damage to green spaces, like illegal cutting of trees, damaging of facilities or benches, or weather factors like excess snow, rain, or other forms of flooding.

## Outputs

I exported the final list of park data, with all cleaning data, inspection data, condition scores, and census population data, into the Output folder of this repository. Each row is a different park.

## AI Disclosure

Claude Code was used to help me understand the GeoPandas steps. I would not have known how to conduct a spatial merge without the advice of Claude Code for this analysis. However, it was only used as a learning tool, and for each line of code it recommended, I had it walk me through the steps so that I understand how everything is working. The Jupyter notebook is also heavily annotated, explaining each step, and all code is checked and rewritten by a human.