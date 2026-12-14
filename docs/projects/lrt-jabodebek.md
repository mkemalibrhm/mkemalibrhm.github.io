# LRT Jabodebek and Residential Land Prices in South Jakarta

![Map of LRT stations, 1 km catchment zones, and points of interest in South Jakarta](../assets/images/lrt-tod-map.png)

## Overview

I studied how the Jabodebek LRT relates to residential land prices along the Dukuh Atas to Cawang corridor in South Jakarta. I used 97 landed houses within 1 km of the stations, a hedonic price model, and MGWR. It matters because it gives early evidence on whether the LRT already adds value to nearby land, which is a basic question for transit-oriented development (TOD) and land value capture (LVC) policy.

**Study Area:** South Jakarta, within 1 km of the Dukuh Atas to Cawang LRT stations  
**Duration:** 2024 – 2025  
**Role:** Solo project (master's thesis, University of Indonesia)  
**Status:** Completed

---

## Methods & Tools

**Data Sources**

- Residential property listings: landed houses (rumah tapak) from Lamudi.co.id, collected daily from 4 to 24 March 2025. This gave more than 3,500 listings.
- Points of interest: coordinates of hospitals, high schools, universities, urban parks, and malls, collected manually through Google Maps searches. The CBD point represents the Sudirman, Thamrin, Kuningan, and Gatot Subroto areas.
- LRT stations: coordinates of each station from Dukuh Atas to Cawang, recorded from Google Maps.
- Administrative boundaries: shapefile of South Jakarta and its subdistricts from Ina-Geoportal.

**Processing Steps**

1. Collected the daily listings with the Web Scraper Chrome extension.
2. Cleaned the data in Excel and Google Sheets: merged the daily files, removed duplicates, and checked outliers. Then kept the 97 houses within 1 km of the LRT stations.
3. Calculated the straight-line (Euclidean) distance from each house to the nearest station and facility in QGIS. The distance to the CBD was calculated in ArcGIS.
4. Ran a hedonic price model (OLS) in IBM SPSS Statistics to find which attributes are significantly related to land price.
5. Ran MGWR with the QGIS plugin to see how these effects change across space. Because of the small sample, each variable was run on its own (univariate).
6. Mapped the results in QGIS and turned them into a land value capture priority score for each station area.

**Tools Used**

| Tool | Purpose |
|------|---------|
| Web Scraper (Chrome extension) | Collecting daily property listings |
| Excel / Google Sheets | Merging daily files, removing duplicates, checking outliers |
| Google Maps | Collecting coordinates of stations and points of interest |
| QGIS | Distance calculation, MGWR plugin, and mapping |
| ArcGIS | Distance to the CBD |
| IBM SPSS Statistics 26 | Hedonic price model (OLS) |

---

## Key Findings

- Proximity to the CBD had the strongest link with land price. Houses within 1 km of the CBD area had land prices about Rp33.9 million/m² higher on average (p = 0.001).
- Houses near favored high schools had land prices about Rp18.4 million/m² higher (p < 0.001).
- Each extra 1 m² of building area was linked to a land price about Rp29 thousand/m² higher (p < 0.001).
- Distance to LRT stations was not significant (p = 0.102) in the early operational phase. The market does not yet show a clear price premium for being close to a station. Possible reasons are that the LRT is still new, access from housing to the stations is not yet comfortable, and areas like Setiabudi and Dukuh Atas were already expensive before the LRT.
- MGWR showed that these effects are strongest around Dukuh Atas and Setiabudi and weaker toward Cikoko and Cawang. From this pattern I built a land value capture priority score: Dukuh Atas and Setiabudi (high), Rasuna Said and Kuningan (medium), Pancoran, Cikoko, and Ciliwung (low).

*Note: the OLS model uses 97 houses and has an adjusted R² of 0.503. The results show associations, not cause and effect. Prices are asking prices from listings, and distances are straight-line distances.*

---

## Links

[Read the Paper](https://doi.org/10.14716/ijtech.v17i1.8024){ .md-button }