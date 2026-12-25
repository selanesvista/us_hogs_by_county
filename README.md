# US Reported Hogs and Pigs by County, 2022

![US reported hogs by county](us_hogs_by_county.png)

## What this shows
These are all hogs and pigs inventory as of Dec 31, 2022. US counties with a reported hog count fall into 1 of 6 bins represented by a color scale.  These bins range from 0-1k, 1k-10k, 10k-100k, 100k-500k, 500k-1M, and 1M-1.9M. These hog counts are as reported from 2022 in the USDA NASS data.  

## What it doesn't show
Hog counts cannot show housing or confinement, including crate use.  County totals are about 89% of the hog count reported at the state level.  Counties in gray are either suppressed by the USDA or have no data.  Alaska, Hawaii, and US territories not shown.  

## Data
| Data | Source | Year |
|---|---|---|
|2022 Census of Agriculture |https://quickstats.nass.usda.gov |2022|
|cartographic boundary files, 1:500k|https://www2.census.gov|2021|

## Data notes
- Filter used: `short_desc` = “HOGS - INVENTORY”, `domain_desc` = “TOTAL”
- Withheld (D) counties: 515 of 2890
- County figures cover about 89% of the state totals
- Join key: STATEFP = state_fips_code + COUNTYFP = county_code
- Why 2021 boundaries: USDA hog data using the prior county boundaries, the census county border data from 2021 for Connecticut aligns with the county borders in the USDA hog data. 

## How it was built
Built with matplotlib.colors - BoundaryNorm for creating bins,
matplotlib.pyplot,pandas,geopandas.
Albers Equal Area (EPSG:5070)


## Run it
-us_hog_count_by_county.ipynb  
-(NASS key stored in Colab Secrets as `NASS_KEY`)

## Files
-us_hog_count_by_county.ipynb
-us_hogs_by_county.png
-us_hogs_by_county_ig.png

---
Made by Dana Leota · [LinkedIn](https://www.linkedin.com/in/dana-leota-fl)
