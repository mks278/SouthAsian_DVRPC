# Where Is the South Asian Community Growing?
## Population change and cultural amenities in the Greater Philadelphia region

**Maitri Shah** | 595 Command-Line GIS | Fall 2026

---

### Introduction
This project looks at where the South Asian community has grown in the 9-county Delaware Valley Regional Planning Commission (DVRPC) region (Bucks, Chester, Delaware, Montgomery, and Philadelphia counties in Pennsylvania; Burlington, Camden, Gloucester, and Mercer counties in New Jersey) over the past decade, and how accessible culturally relevant amenities are from those growth areas.

**Research questions**
- Where has the South Asian population grown between 2010–14 and 2020–24?
- How do Indian and South Asian grocery stores and places of worship line up with where the community lives?

---

### Map 1: South Asian share of the population by census tract, 2010–14 to 2020–24

![South Asian share of population by census tract in three periods, and change over the decade](static_map1_south_asian_growth.png)

The region's South Asian population grew from about 114,500 (2010–14) to 155,700 (2015–19) and 175,100 (2020–24), an increase of about 53%. Growth is concentrated in a few suburban clusters, led by West Windsor and Plainsboro in Mercer County, NJ, with a second cluster in central Chester County, PA, and newer growth in parts of Montgomery and Burlington counties. 

---

### Map 2: Cultural amenities

![Indian and South Asian grocery stores and Hindu, Sikh, and Jain places of worship over the 2020–24 South Asian population](static_map2_cultural_amenities.png)

Grocery stores and temples are concentrated in the Montgomery County and Chester County growth areas and around Philadelphia. Mercer County has the highest South Asian share in the region, but relatively few amenities sit inside its highest-share tracts. Burlington, Gloucester, and most of Bucks County have few amenities.

---

### Interactive map
The two areas where the South Asian share grew most (tracts gaining 5 or more percentage points, grouped within 1 mile, plus a 1-mile edge) are mapped below: **West Windsor–Plainsboro** (27 tracts, Mercer County) and the **Downingtown–King of Prussia corridor** (44 tracts, Chester and Montgomery counties).

Each tract is coloured by two things at once: its **% South Asian** (2020–24) and a **neighborhood suitability score** (0–100). Dark purple tracts are high on both; blue tracts are well served but have few South Asian residents so far; red tracts have many South Asian residents but lower access to amenities. Hover over a tract for all its values, and use the layer menu (top right) to switch layers.

### West Windsor–Plainsboro
<iframe src="map_west_windsor.html" width="100%" height="600" style="border:none;"></iframe>

[Open full screen](map_west_windsor.html)

### Downingtown–King of Prussia corridor
<iframe src="map_chester_corridor.html" width="100%" height="600" style="border:none;"></iframe>

[Open full screen](map_chester_corridor.html)

**How the suitability score was built:** each tract was scored 0–1 on six measures, which were then combined with weights.
- Public schools (25%): share of the tract within 0.5 mi of a public school
- South Asian grocery stores (25%): distance to the nearest store
- Rail stations (15%): distance to the nearest station
- Public parks (15%): share of the tract within 0.25 mi of a park
- Hindu, Sikh and Jain places of worship (10%): distance to the nearest one
- Median home value (10%): higher counts as better, as a proxy for neighborhood quality; capped at the 95th percentile in the score

Classes for both variables are tertiles of the 71 tracts, so "low" and "high" are relative to these two areas.

---

### Data and methods

#### Map 1: South Asian Population
**Sources:**
- [American Community Survey 5-Year estimates](https://www.census.gov/data/developers/data-sets/acs-5year.html), U.S. Census Bureau for 2010-14, 2015-19, and 2020-24. Tables used B02006 & B02015 (South Asian groups) and B01003 (total population).
- [Tract and county boundaries](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html) and [county subdivisions](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) (U.S. Census Bureau, shapefiles)
- [CARTO](https://carto.com/basemaps) for basemap

**Data Processing:**
- Combined the South Asian groups together, joined the tables to tracts by GEOID, converted the 2010-2014 data to 2020 tract boundaries using area overlay, and labeled the towns that had the largest increase using spatial join. The change is shown in percentage points and not percentage increase.

**Data Quality:**
- 90% of the tracts had a CV of 40 or more. So, I have only hatched those where the share of the South Asian population is more than 2%. 

#### Map 2: Cultural Amenities
**Sources:**
- South Asian Grocery Stores and Places of Worship were compiled from [Overture Maps](https://overturemaps.org/) and [OpenStreetMap](https://www.openstreetmap.org/).
- Map 1 is used for the 2020-2024 share of the South Asian Population 
- [CARTO](https://carto.com/basemaps) for basemap

**Data Processing:**
- Used keyword search to identify places within the DVRPC region and merged the places found by both sources within 200m.
- Manually reviewed and cleaned both lists, removed duplicates, restaurants, doctors, motels, churches, and university buildings matched by the word temple.

**Data Quality:**
-  The sources overlap and may include false matches, a few places remain unverified. The keyword search returned many false matches (949 places of worship were reduced to 144, and 167 grocery stores were reduced to 45). All the mosques have been mapped, but several may cater to other religious groups beyond South Asia.
   
#### Interactive Maps: 
**Sources:**
- Map 1 is used for the 2020-2024 share of the South Asian Population, and Map 2 for places of worship and grocery stores
- [American Community Survey 5-Year estimates](https://www.census.gov/data/developers/data-sets/acs-5year.html), U.S. Census Bureau for median home value for 2020-24. Table used B25077.
- DVRPC dataset: [Passenger Rail Stations](https://catalog.dvrpc.org/dataset/passenger-rail-stations), [Passenger Rail lines](https://arcgis.dvrpc.org/portal/rest/services/transportation/passengerrail/FeatureServer/0), and [Protected Open Space](https://catalog.dvrpc.org/dataset/protected-open-space)
- [Public School Locations 2024–25](https://catalog.data.gov/dataset/public-school-locations-2024-25), National Center for Education Statistics.
- Roads from [OpenStreetMap](https://www.openstreetmap.org/) and [Geofabrik](https://download.geofabrik.de/north-america/us.html) for New Jersey and Pennsylvania, the file was combined and clipped to the DVRPC region.
- [CARTO](https://carto.com/basemaps) for basemap

**Data Processing:**
- For the study areas, tracts that gained a 5-percentage-point increase or more were grouped. I added a one-mile buffer to the identified clusters. The tracts whose centroid falls within the area were included (27 tracts in the West Windsor–Plainsboro cluster and 44 tracts in the Downingtown–King of Prussia corridor).
- The distances are measured from the center of each tract to the nearest amenity, using a nearest-neighbor spatial join.
- For walk zones around schools, a 0.5-mile buffer is used, and for parks (only public parks are considered), a 0.25-mile buffer is used. They have been overlaid on the tracts to arrive at the share of each tract within walking distance of such an amenity. 
- For the suitability score, each amenity is weighted as follows: schools and grocery stores at 25%, parks and access to transit at 15%, and places of worship and home value at 10%. Home value has been used as a proxy for neighborhood quality.
- For bivariate classes, the percentage of the South Asian population and the suitability score have been classified into three categories.

**Data Quality:**
-  Distances and walk zones are calculated based on straight-line distance, so it may overstate accessibility.
-  The DVRPC boundary has been used as a strict cutoff. So the study area along the edge of West Windsor–Plainsboro may understate accessibility to amenities.


**Use of AI tools:** I have used AI as a writing assistant to debug Python code, especially for producing the bivariate choropleth map. 
