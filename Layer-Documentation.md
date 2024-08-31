
## Demographics

--------

### Population Growth

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Cities Database | Population count | People | Oxford Economics | 2022 | 2000-2040 | Global | City-level |
| City Population        | Population count | People | [Thomas Brinkhoff](http://www.citypopulation.de) | On-going | 1970-2024 | Global | Administration-level |

#### Methodology

Population figures are typically used as a denominator for many indicators, and are a measure of demand for services. The line chart above summarizes the city's population change according to census and other public data. High growth of urban populations, caused by rates of natural increase (more births than deaths) in urban areas, migration from rural to urban areas, and the transformation of rural settlements into urban places, puts pressure on cities to meet the new demand.

**Source data citation**
[Oxford Citation]

Thomas Brinkhoff: City Population, http://www.citypopulation.de (or the URL of the specific page)

--------

### Population Density

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Cities Database | Population count | People | Oxford Economics | 2022 | 2000-2040 | Global | City-level |
| City Population        | Population count | People | [Thomas Brinkhoff](http://www.citypopulation.de) | On-going | 1970-2024 | Global | Administration-level |
| WorldPop | Population density | People per 10,000 square meters | [WorldPop](https://www.worldpop.org/) | NA | 2000-2020 | Global | 100 meters |

#### Methodology

Density is calculated using the most recent census population recorded and the official land area occupied by the city, and is an important measure of how cities function. Higher population density enables governments to more easily deliver essential infrastructure and services in urban areas at relatively low cost per capita. However, such benefits do not materialize automatically or inevitably. Whether a city's population dynamics pose challenges or offer opportunities typically depends on the policies in play.

Populations and areas are from CityPopulation.de. Note that the extents used by CityPopulation.de may differ from the AOIs used by the City Scans.

This map estimates population numbers per 10,000 m^2^ grid cell. It provides a more consistent representation of population distributions across different landscapes than administrative unit counts. Knowing where people are is critical for impact assessments and intervention plans, especially those focused on service delivery, food security, climate change, network systems and natural disasters.

#### Bullet notes
- Add in that denser areas also mean more people are exposed to any local hazards
- There may also be instances where density makes services harder to administer?
- Because of how the WorldPop data uses census counts to "correct" population density, sometimes there are stark lines where density changes within a city. Often these are the result of the aggregation process and don't mean that density is way higher on one side of the line than the other (We should include the "correction" method in the methodoloy/"how is this made?" and then include the comment about the stark line in the "how to interpret / limitations section)

**Source data citation**

_Bondarenko, Maksym, David Kerr, Alessandro Sorichetta, and Andrew Tatem. 2020. “Census/Projection-Disaggregated Gridded Population Datasets for 189 Countries in 2020 Using Built-Settlement Growth Model (BSGM) Outputs.” University of Southampton. https://doi.org/10.5258/SOTON/WP00684._

--------

### Population Distribution By Age And Sex (Chart Only)

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| WorldPop | Population count, by age and sex | People | [WorldPop](https://www.worldpop.org/) | NA | 2000-2020 | Global | 100m |

#### Methodology

This column chart classifies the city's population according to age group, forming the basis of population projections. Populations vary significantly in their proportions of young and old people, with growing populations generally appearing younger, and declining or slowly growing populations generally appearing older.

Reproductive age is defined as 15–49. Working age is defined as 15–64.

**Source data citation**

_Bondarenko, Maksym, David Kerr, Alessandro Sorichetta, and Andrew Tatem. 2020. “Census/Projection-Disaggregated Gridded Population Datasets for 189 Countries in 2020 Using Built-Settlement Growth Model (BSGM) Outputs.” University of Southampton. https://doi.org/10.5258/SOTON/WP00684._

--------

### Relative Wealth

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Relative Wealth Index | --- | --- | [Data for Good at Meta](https://data.humdata.org/dataset/relative-wealth-index) | 2021 | 2021 | 93 low and middle-income countries | 2400m |

#### Methodology

This map shows micro-estimates of wealth and poverty relative to the whole country that cover the populated surface at a 2.4 km^2^ resolution. Many critical policy decisions, from strategic investments to the allocation of humanitarian aid, rely on data about the geographic distribution of wealth and poverty.

#### Bullet notes
- This comes from Meta
- It uses network data and cellular device movement (verify)
- Algorithm is proprietary
- A lot of factors affect network connectivity and data usage so it's important to recognize this is a _relative_ wealth index: it can be useful for observing wealth patterns within an area, but isn't necessarily as useful for comparing between places (similar to land surface temperature); this is maybe more blurry within a single country but probably still applies
- (So far we have been showing numbers for RWI but I am switching to showing a "less wealthy" → "more wealthy" spectrum
- Investigate: what does Meta do about commercial areas? I imagine data connectivity is higher in these areas, but that doesn't mean people living there are wealthier. Basically: are the higher wealth areas the areas where higher wealth people live or where they spend time?

**Source data citation**
_Chi, Guanghua, Han Fang, Sourav Chatterjee, and Joshua E. Blumenstock. 2022. “Microestimates of Wealth for All Low- and Middle-Income Countries.” Proceedings of the National Academy of Sciences 119 (3): e2113658119. https://doi.org/10.1073/pnas.2113658119._

----------------

## Economic Activity

--------

### Economic Hotspots

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Visible Infrared Imaging Rediometer Suite (VIIRS) Stray Light Corrected Nighttime Day/Night Band Composites Version 1 | --- | --- | [NASA Earthdata](https://earthdata.nasa.gov/earth-observation-data/near-real-time/download-nrt-data/viirs-nrt) | NA | 2013-NRT | Global | 750m |

#### Methodology

This map measures the total emissions of nighttime lights from the monthly average of radiance for 2014 through 2022. Nighttime light radiance is a common proxy for economic activity: where there is more artificial light, there is generally more commercial activity. VIIRS observations are made fairly late at night, as its satellites cross the equator at around 1:30 local time; thus, the observed lights are typically street lights and nights which are left lit all night long. The correlation of nighttime light and economic activity is strongest for urban areas; it is less relevant in agricultural areas and areas with very low population density.

### Bullet notes
- Emphasize that this is a proxy
- Certain types of economic activity have a much greater nighttime radiance than others: e.g., a bustling daytime market will show very little activity whereas an all night gas station on a city's peripheral highway will show lots of activity (but that doesn't mean its an economic center)
- Airports typically show lots of radiance. On one hand, an active airport *is* a place of a certain kind of economic activity, but it likely isn't the commercial district of a city
- It's important then to remember that this is showing nighttime lights and not actual economic activity (BN: it might actually be good to just call this layert nighttime lights)
- There are other interpretations of nighttime lights: why would a place be lit at night? It could be lit because it is a shopping district that people visit at night, but it could also be becaue there are lots of security lights (which I believe is actually why it's associated with economic activity). Security lights could mean a wealthier residential neighborhood or a train yard
- I don't believe there is any additional calculation done to the nighttime lights to narrow them to economic activity
- Maybe an exercise would be to talk through what nighttime lights could actually be showing
- What time does VIIRS pass over Bangladesh? Is it 1:30ish globally?

**Source data citation**
_Mills, Stephen, Stephanie Weiss, and Calvin Liang. 2013. “VIIRS Day/Night Band (DNB) Stray Light Characterization and Correction.” In Earth Observing Systems XVIII, 8866:549–66. SPIE. https://doi.org/10.1117/12.2023107._

--------

### Economic Change

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Visible Infrared Imaging Rediometer Suite (VIIRS) Stray Light Corrected Nighttime Day/Night Band Composites Version 1 | --- | --- | [NASA Earthdata](https://earthdata.nasa.gov/earth-observation-data/near-real-time/download-nrt-data/viirs-nrt) | NA | 2013-NRT | Global | 750m |

#### Methodology

The map illustrates monthly temporal changes from 2014 to 2022 in the emission of nighttime lights, indicating changes in economic activity. Positive values represent an increase in the intensity of nighttime light emission and, by proxy, economic activity, while negative values represent a decrease in the intensity of nighttime light emission, and economic activity.

### Bullet notes
- Just the derivative of economic activity over time
- All of the above about activity applies here as well

**Source data citation**
_Mills, Stephen, Stephanie Weiss, and Calvin Liang. 2013. “VIIRS Day/Night Band (DNB) Stray Light Characterization and Correction.” In Earth Observing Systems XVIII, 8866:549–66. SPIE. https://doi.org/10.1117/12.2023107._

----------------

## Built Form

--------

### WSF

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| World Settlement Footprint Evolution | --- | --- | [German Aerospace Center](https://download.geoservice.dlr.de/WSF_EVO/files/) | 2021 | 1985-2015 | Global | 30m |

#### Methodology

### Bullet notes
- Can we got to 2019 now?
- Talk about the various reasons for expansion?
- Talk about possibiltiy of increased exposure?
- Talk about need for new services
- The problems and benefits that arise from newer and older settlements
- Acknowledge that we don't have data for before 1985 and there's a big difference between 1980 and 1580 development
- Places can be redeveloped

**Source data citation**
_Marconcini, Mattia, Annekatrin Metz- Marconcini, Thomas Esch, and Noel Gorelick. 2021. “Understanding Current Trends in Global Urbanisation - The World Settlement Footprint Suite.” GI_Forum 2021, Volume 9, (June): 33–38. https://doi.org/10.1553/giscience2021_01_s33._

--------

### Built-up Density

#### Methodology

This map shows the imperviousness percentage of the city’s surfaces, as measured by satellite imagery. Less pervious surfaces absorb less water. This measure is a useful proxy for the density of buildings in a built-up area: impervious surfaces are typically paved structures such as roads, parking lots, airports, etc., that are covered by water-resistant material like asphalt, concrete, or rooftops. 

Separate from population density, built-up density can indicate where more interactivity between people is likely to take place. In general, benefits of built-up density can include greater economic activity, higher energy efficiency, and more room for nearby open spaces. 

**Source data citation**

[WSF]???

--------

### Land Cover

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| ESA WorldCover | --- | --- | [European Space Agency](https://esa-worldcover.org/en) | 2020 | 2020, 2021 | Global | 10m |

#### Methodology

Land cover refers to the ground surface cover, including vegetation, urban infrastructure, water, and bare soil, among other classifications. Identifying land cover type helps to understand land utilization and inform planning policies and programs.

### Bullet notes
- Maybe acknowledge that the source of this is different from WSF so the built-up areas might slightly differ

**Source data citation**
_Zanaga, Daniele, Ruben Van De Kerchove, Wanda De Keersmaecker, Niels Souverijns, Carsten Brockmann, Ralf Quast, Jan Wevers, et al. 2021. “ESA WorldCover 10 m 2021 V200.” Zenodo. https://doi.org/10.5281/zenodo.5571936._

--------

### Road Network Orientation (Chart Only)

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

#### Methodology

This layer visualizes the geometric orientation of a city’s streets, specifically the proportion of streets that point east, west, north, south, or to any point around a compass. Street edge bearings can help illuminate the history of urban design, transportation planning, and morphology; evaluate existing transportation patterns and configurations; and explore new planning proposals and alternatives. 

Cities built since the 1900s with grid-based urban planning exhibit a clear “compass rose” pattern (the majority of street bearings point in a narrow band of N-S degrees, and another narrow band of E-W degrees, e.g. Manhattan). The connectedness of a grid supports route choice, convenience, walkability, and in turn the human dynamics of social mixing, activity, and encounter.

Cities with a highly organic urban form, and limited top-down planning, exhibit a heterogeneous set of edge bearings, equally spread across all corners of the compass (e.g. Kigali), generating a circular distribution. In other cases, partial areas within a highly planned city coexist alongside organic patterns for the remaining city, creating a hybrid pattern.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Intersections 

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

#### Methodology

Intersection density is a measure of network compactness, conveying information about street connectivity. The amount and types of intersections in a road network help determine how a local community functions and the character of the streets themselves. In a good street network, most streets should connect at both ends. A high level of connectivity provides an efficient platform for dispersing traffic, facilitating route choice, and creating more comfortable conditions for people who travel by foot, bike, or transit.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Schools

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

#### Methodology

Using a proximity analysis along the existing road network, this map identifies the areas that are most- and least-accessible to schools. The analysis includes all facilities classified in OpenStreetMap as a school, kindergarten, college or university. Note that there may be more schools that are not included in OpenStreetMap.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Health Facilities 

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

#### Methodology

Using a proximity analysis along the existing road network, this map identifies the areas that are most- and least-accessible to schools. The analysis includes all facilities classified in OpenStreetMap as a health amenity, clinic, or hospital. Note that there may be more health facilities that are not included in OpenStreetMap.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

## Climate Conditions

--------

### Solar

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Solar Atlas | --- | --- | [Solargis,World Bank](https://globalsolaratlas.info/map) | 2017 | NA | Global | 1km |

#### Methodology

Solar electricity offers a unique opportunity to achieve long-term energy sustainability goals. Photovoltaics (PV) is the most widely applied and versatile technology for solar power. The availability of solar energy depends on site conditions. This map displays an indicative estimate of daily specific yield, that is, how much energy a hypothetical PV system would produce for per unit of capacity (kWh/kWp). Values above 4.5  are considered excellent availability, while values between 3.5 and 4.5 are moderate.

Map data obtained from the “Global Solar Atlas 2.0, a free, web-based application is developed and operated by the company Solargis s.r.o. on behalf of the World Bank Group, utilizing Solargis data, with funding provided by the Energy Sector Management Assistance Program (ESMAP). For additional information: https://globalsolaratlas.info
The [Global Solar Atlas](https://globalsolaratlas.info) uses generalized theoretical settings for a quick assessment of PV power potential for a selected site. An optimum tilt angle of PV modules and 100% availability (no shutdowns due to failure) are assumed.

### Bullet notes
- Verify years
- For interpretation: typically the differences within a city don't differ by very much. There are many reasons to factor into PV siting which are not included in this chart (such as?). The places with more availabiltiy in a city might have 4.5 kWh/kWp daily and the places with less have 4.3 kWh/kWp and it might make sense to site solar panels in the latter for other reasons
- All of this is to say, typically you're not making location choices based on this map
- We need to also include method for the graph:
  - Solar availability differs by time of year, as there is more and less cloud cover in different months
  - Typically solar energy is more sustainable when the solar availability is more similar year round (a ratio of high:low below 2:1 is good) as it means that most of the capacity can be used most months

**Source data citation**
_“Global Solar Atlas.” n.d. https://globalsolaratlas.info/._

_Data obtained from the “Global Solar Atlas 2.0, a free, web-based application is developed and operated by the company Solargis s.r.o. on behalf of the World Bank Group, utilizing Solargis data, with funding provided by the Energy Sector Management Assistance Program (ESMAP). For additional information: https://globalsolaratlas.info_

--------

### Air Quality

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global (GL) Annual PM2.5 Grids from MODIS, MISR and SeaWiFS Aerosol Optical Depth (AOD), v4.03 (1998 – 2019) | --- | --- | [NASA SEDAC,Columbia U CIESIN](https://sedac.ciesin.columbia.edu/data/set/sdei-global-annual-gwr-pm2-5-modis-misr-seawifs-aod-v4-gl-03) | 2022 | 1998-2019 | Global | 1km |

#### Methodology

The concentration of particulate matter (PM) is a key indicator of air quality since it is the most common air pollutant affecting short and long-term health. This map displays the average annual concentration (µg per m3) of ground-level fine particulate matter of 2.5 micrometers or smaller (PM2.5). 

PM2.5 particles are of greater concern than PM10 particles because their small size allows them to travel deeper into the cardiopulmonary system. According to the WHO and the United States EPA standards, PM2.5 concentrations should not exceed between 5 µg/m^3^ or 12 µg/m^3^, respectively. Higher concentrations of particulate matter may also reduce the availability of solar energy.

PM2.5 Grids are derived using annual data from 1998-2019 represent near-surface concentrations.

### Bullet notes
- Is this really 1998 to 2019?
- Maybe acknowledge other size particulate matter
- Name types of things that are and are not 2.5 µm or smaller (does this include exhaust, wildfire smoke, etc.)
- Define PM10 – is this 2.5–10 µm particles?
- Maybe also note that while the WHO standard is 5 µg/m^3^ many cities have much much higher. But we also don't want places to feel like they don't need to do anything if there at ~20 µg.m^3^
- Acknowledge seasonality? Is this an average of all months?
- What can be done about this?
- What kinds of places have higher and lower? Typically coastal has lower because of wind. Do valleys have worse?
- How does this relate to LST?

**Source data citation**
_Center For International Earth Science Information Network-CIESIN-Columbia University. 2022. “Global Annual PM2.5 Grids from MODIS, MISR and SeaWiFS Aerosol Optical Depth (AOD), 1998-2019, V4.GL.03.” Palisades, NY: NASA Socioeconomic Data and Applications Center (SEDAC). https://doi.org/10.7927/FX80-4N39._

--------

### Summer LST

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| USGS Landsat 9 Level 2, Collection 2, Tier 1 | --- | --- | [USGS](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature) | NA | 2021-Present | Global | 30m |

#### Methodology

Temperatures in an area are affected by many factors, such as land cover, elevation, slope, and proximity to water. Higher temperatures can generate or exacerbate negative effects related to health, social equity, and economic productivity. Typically, cities demonstrate higher temperatures than vegetated areas: construction materials, such as concrete, absorb more solar radiation; less vegetation results in less evapotranspiration; and more vehicle usage and mechanical cooling generate more heat.

This map shows average surface temperatures from June through September, 2014–2023, at a 30-meter resolution. Note that it measures surface temperature rather than ambient temperature, which can differ by several degrees. Surface temperature is primarily useful for identifying hotter and cooler areas within a specific geography.

### Bullet notes
- Verify years, verify months
- How this differs from air temp (it's in the write up above but maybe expand on)
- We often use this to write about urban heat island effect, but apparently that needs to be measured at night (because the urban heat island effect is about nighttime heat retention). So, when is this measured? and acknowledge that it's only partially useful for discussing urban heat islands

**Source data citation**
_Earth Resources Observation And Science (EROS) Center. 2013. “Collection-2 Landsat 8-9 OLI (Operational Land Imager) and TIRS (Thermal Infrared Sensor) Level-2 Science Products.” U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6._

--------

### Vegetation

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Sentinel-2, Normalized Difference Vegetation Index (NDVI) | --- | --- | [European Space Agency](https://scihub.copernicus.eu/dhus/#/home) | 2020 | NA | Global | 10-20m |

#### Methodology

This map displays the Normalized Difference Vegetation Index, which ranges between -1 and 1, with higher numbers indicating a higher density of green vegetation. Values of less than 0.1 typically indicate water, rock, and otherwise barren land; values of 0.1 to 0.3 are associated with shrubs and grassland; 0.3 to 0.5 corresponds to moderate vegetation; and values of more than 0.5 correspond to dense vegetation such as forests or mature crops.
Vegetation and green spaces in cities are associated with health benefits and the mitigation of environmental risks. More green space in a city can reduce temperatures and the urban heat island effect, lessen air pollution, and absorb floodwaters. Green spaces can also serve important civic, social, and quality of life functions.

NDVI-based measures do not account for the proximity and spatial arrangement of green spaces within areal units. They also do not address the vertical dimension and density of green urban buildup.

**Source data citation**
[NDVI Citation]

--------

### Forest

--------

### Global Forest Change

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Hansen et al., Global Forest Change | --- | --- | [U of Maryland](https://glad.earthengine.app/view/global-forest-change) | NA | 2000-2021 | Global | 1 arcsecond |

#### Methodology

Loss of forest areas and wetlands in urban catchments contributes to a reduction in green land cover. As soils are then more likely to be saturated with water, more precipitation runs off, increasing the risk of flash flooding. Halting the loss and degradation of natural systems and promoting their restoration can therefore be critical.

1 arcsecond resolution. Trees are defined as vegetation taller than 5 meters.

### Bullet notes

- There's some method constraint about years of data differing for forest cover and deforestation. Investigate

**Source data citation**
_Hansen, M. C., P. V. Potapov, R. Moore, M. Hancher, S. A. Turubanova, A. Tyukavina, D. Thau, et al. 2013. “High-Resolution Global Maps of 21st-Century Forest Cover Change.” Science 342 (6160): 850–53. https://doi.org/10.1126/science.1244693._

## Risk Identification

--------

### Flood Events

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Active Archive of Large Flood Events | --- | --- | [Dartmouth Flood Observatory](http://floodobservatory.colorado.edu/Archives/index.html) | NA | 1985-Present | Global | NA |

#### Methodology

These events are recorded in the Dartmouth Flood Observatory’s Global Active Archive. The archive may not include all significant flood events. The death and displacement figures reflect the deaths and displacements for the entire flood extent, which may include areas greater than the city’s extent.

See Data Notes for more information on the archive and its severity classifications.'

**Source data citation**
_Brakenridge, G.R. n.d. “Global Active Archive of Large Flood Events.” Dartmouth Flood Observatory, University of Colorado. https://floodobservatory.colorado.edu/Archives/index.html._

--------

### Flooding

| Dataset  | Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
| -------- | ----------- | ----- | ------ | ------------ | ------------- | -------- | ---------- |
| Fathom-Global 3.0 Flood Hazard Data | --- | --- | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 2022 | NA | Global | 1 arc second (30 m) |

- Q:Why 15 cm
- Q: Defended or undefended?
- 30 m

### What is this?

There are 12 total maps for flooding. These consist of maps for the three main types of urban flooding (fluvial, pluvial and coastal), as well as their combination; each of these flood types is laid over layers for population density, built-up area expansion, and urban services (such as schools and health facilities) to show the areas and assets exposed to flooding.

There are three main types of urban flooding:
1. **Fluvial** or **riverine** flooding is floodwater from a watercourse, such as a river or canal. When the watercourse doesn't have capacity for the high levels of water flowing through it, the water overflows into surrounding areas. This overflow may occur because the water level is higher than the banks of the watercourse, or the high flow rate might break through an embankment. Often fluvial flooding is caused by instense rainfall or snowmelt upstream, though it can also be caused by other upstream factors, such as dam releases. Because fluvial flooding originates upstream, it can happen even when an area is not experiencing extreme precipitation, or even when it's dry.

2. **Pluvial** or **rainwater** flooding is floodwater that has not yet, or cannot, reach a watercourse. It is independent of an overflowing water body and it can occur in any urban area — even higher elevation areas that lie above and far from coastal and river floodplains. Pluvial flooding consists of both surface water and flash flooding, which both typically come from extreme rainfall.[^Zurich] **Surface water flooding** happens when the rainwater overwhelms an area's drainage system, (whether natural or constructed) so that it cannot absorb and move the floodwater. This flooding can occur slowly, as it may take time for the drainage system to fill. Though slow, it can be very destructive, especially as the water may sit for a long time. **Flash floods**, as the name indicates, are much faster. The water comes so quickly that it may flood an area even while the drainage system still has capacity – the water just hasn't had time to reach it. These floods are often due to torrential rains in the nearby area and are aggravated by water funneling in from local places with higher elevation. Pluvial flooding of both types is worsened by more impermeable surfaces, such as concrete, which can limit water infiltration and increase the speed and amount of water running off the ground.

[^Zurich]: https://www.zurich.com/knowledge/topics/flood-and-water-damage/three-common-types-of-flood 

3. **Coastal** flooding occurs when sea water inundates or covers normally dry coastal land. Often coastal flooding happens when severe winds correspond with high tides, blowing the tidal waters landward in a storm surge. Coastal flooding can also occur, though, when tides are lower with greater winds, with tsunamis and no wind, and simply due to rising sea levels which push tides above historic levels. Due to the effects of climate change (e.g. sea level rise and an increase in extreme weather events), damage due to coastal flooding has intensified.

These maps also include the **combined** flood zones for these three flood types. The area of combined flooding is relevant not only for understanding the total extent of places exposed to any kind of flooding, but also because the three flood types are not always distinct: instead, they can compound, such as when a coastal storm surge raises the sea level, reducing the drainage system's capacity to absorb surface water. Similarly, a regional precipitation event very well might cause rivers to overflow and also flood the area with surface water. The concurrence of pluvial, fluvial and coastal flooding often aggravates the damage potential they individually produce.

For more information on the [population](#population-density), [built-up area](#built-up-area), and TK infrastructure underlays, see their individual sections.

### Why use it?

All three types of flooding are very pertinent to cities. First, the mere density of urban areas means that more people and more assets are exposed should a hazard occur. Second, cities frequently sit in more flood prone areas. Human settlements are very often situated near rivers for, among other things, increased water access, land fertility and mobility. While very helpful for many reasons, this location near water also increases exposure to fluvial flooding. Similarly, settlements near the sea face exposure to coastal flooding. Some common forms of built-up development have also made, and make, urban areas more flood prone. The pavement of urban areas and the use of impermeable materials, such as TK traditional asphalt and concrete, seal the ground and prevent rainwater from draining. In addition, urban areas often reroute or alter natural water ways and drainage routes.

Flooding can have devastating effect on a place and its people, through injury, destruction and disruption. It can cause

- immediate harm to people, as the floodwater's depth and velocity can cause death and injury;
- damage to buildings and other assets, such as homes, schools, bridges, markets, agricultural crops, businesses, industrial facilities and cultural sites;
- disruption of social and economic life, as it restricts movement and access and causes power outages;
- environmental damage, as the flooding causes and carries leaks of pollutants; and
- displacement, as people leave their homes to avoid all of these harms.

By knowing where flooding is most likely to occur (as well as its likely particular causes and its origins), cities are more able to decrease both exposure and vulnerability. This knowledge can guide urban development and the siting of new projects away from exposed areas, and inform where flood mitigation projects should be focused.

A variety of responses are possible, including both structural and non-structural interventions. Structural interventions include "blue" infrastructure, like retention poinds, bioswales, water squares, underground storage and floodplain extension; "green" infrastructure, like mangroves, salt marshes and green roofs; and "grey" infrastructure, like dikes, canals, pump stations, storm surge barriers, flood walls and sea walls. Non-structural interventions include warning systems, emergency institutions, and changes to building codes. A spatial understanding of a city's flood exposure can direct a city's efforts on where to build flood infrastructure, where not to build non-flood projects, and how to spatially adapt non-structural interventions.

The overlay with **population density** indicates which areas of expected flooding would likely affect the most people. It also indicates the kinds of preparedness and coordination different areas may require during a flood disaster. Areas with greater population density may likely require greater resource allocation and longer evacuation times.

Within a city's boundaries, not at land is developed. The overlay with **built-up area** shows how the flood zone intersects with where buildings are. This juxtaposition is helpful for multiple reasons. First, it indicates different types of exposure. Flooding in built-up areas and non-built-up areas can both be problematic, but the kind of impact will differ as the former would damage buildings while the second may destroy crops (TK more). Second, as stated previously, urban areas often comprise impervious surfaces, a map of built-up area shows how pluvial flooding may be increased in developed zones. Third, the map of built-up area shows the physical expansion of the city in recent decades. It may indicate how urban factors such as land price [TK rents], zoning, TK etc are guiding the city toward or away from flood zones. Knowing whether newer or older construction is more common in flood zones can also indicate the likely types of construction in the flood zones, and how flood resilient they likely are.

The **social infrastructure** underlay maps where hospitals, schools, fire stations and police stations are located, and is especially helpful for understanding a city's disaster response. These services are obviously important to a city's functioning and so it is important to know their exposure. Even moreso, however, each of these services and facilities are central in the immediate aftermath of a disaster. Flooding can cause serious injury, and so access to hospitals and health clinics is imperative. If these facilities are themselves exposed to flooding, they are less able to meet the needs of flooding's victims elsewhere in the city. Similarly, fire and police services are often first responders in the wake of a crisis: if they are exposed to flooding, they are less able to respond. Finally, while the educational aspect of schools may be less pertinent during and immediately after a flood event, schools are often larger public buildings which can house displaced peoples. (TK investigate)

### How is this made?

The global flood map begins with a high resolution global map of elevation: water flows downhill and fills basins, so it's important to know where the downhills and basins are. This elevation map uses the Copernicus Digital Elevation Model, but then removes surface objects like buildings and forests. This terrain model, though, does not include river depths – it shows rivers' water surfaces not the river beds. Water channel depth, then, needs to be derived by by estimating water flow through the channel and calculating the necessary depth of each cross section for that flow. Onto this adapted terrain model, the flood model then layers on hydrodynamic models simulating how water moves across terrain during extreme riverflow and rainfall events, and hydrological models simulating how water moves across water systems. Finally, the frequency and magnitude of extreme precipitation events (as well as how they are expected to change with climate change) are factored in. The resulting model has a critical success index (ratio of total observed events and predicted events that were both true events and predicted) of 0.75.

To read more about Fathom's methodology, read about their "method stack" [here](https://www.fathom.global/product-stack/). Each step in the process includes research articles which go further in depth.

### How should I interpret it?

These maps show the 15-cm flood zones with 1-in-10, 1-in-100 and 1-in-1000 year return periods. That is, they show the areas that are expected to flood to a depth of at least 15 centimeters at least once in a 10-year, 100-year or 1,000 year span. It is important to note, though, that due to the effects of climate change, with its change in precipitation levels and increase in extreme events, the expected frequency of flooding is changing. In general, flooding is expected to become more frequent and more severe. 

--------

### Sea Level Rise

#### Methodology

In urban settings along coastlines, rising seas often exacerbate flooding, shoreline erosion, and hazards from storms. Higher sea levels mean that storm events, such as tsunamis, can be even more devastating as the baseline sea level is already higher. Climate change has been accelerating a rise in global sea levels, leading to ocean intrusion on land and aggravated coastal flood risk.

SSP2-4.5 and SSP5-8.5 are each projected scenarios of climate change. SSP2-4.5 represents a future of intermediate greenhouse gas emissions, and an estimated 2.7°C increase in global temperatures by the end of the century. SSP5-8.5 represents a future of high greenhouse gas emissions, and an estimated 4.4°C increase in global temperatures. SSP stands for Shared Socio-economic Pathway, and is used by IPCC reports to differentiate possible futures.

**Source data citation**

[Climate Central] This is changing to Fathom

--------

### Coastal Erosion

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Long-term Shoreline Changes (1984-2016) | --- | --- | [NA](https://aqua-monitor.appspot.com/?datasets=shoreline) | 2018 | 1984-2016 | Global | 500m |

#### Methodology

Coastal erosion refers to the loss or displacement of land along coastlines, owing to the action of waves, currents, tides, wind, or other forces, including human intervention. Abrupt changes in weather, sea level, salinity, or tides can result in the loss of vegetation that protects against erosive action. Erosion can be slowed by hard and soft infrastructure interventions, though in severe cases, it may require retreat.

Positive change in coastline is accretion, while negative change is erosion.

**Source data citation**

_Luijendijk, Arjen, Gerben Hagenaars, Roshanka Ranasinghe, Fedor Baart, Gennadii Donchyts, and Stefan Aarninkhof. 2018. “The State of the World’s Beaches.” Scientific Reports 8 (1): 6641. https://doi.org/10.1038/s41598-018-24630-6._

--------

### Elevation

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Forest And Buildings removed Copernicus DEM | Elevation | Meters above sea level | [Fathom](https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn) | 2023 | NA | Global | 30m |

#### Methodology

Elevation informs an area's vulnerability to many natural disasters. The height at which infrastructure, resources, and communities sit relative to normal water levels and tides, flood waters, and storm surges and waves informs their exposure. Elevation information is critical for communities to anticipate the impacts of disasters and to prepare resilient and cost-effective response and redevelopment strategies.

### Bullet notes
- Are we using FABDEM or USGS EROS?

**Source data citation**
_“FABDEM.” n.d. Fathom. https://www.fathom.global/product/fabdem/._

--------

### Slope

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Forest And Buildings removed Copernicus DEM | --- | --- | [Fathom](https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn) | 2023 | NA | Global | 30m |

#### Methodology

Slope refers to the percentage change in elevation over a certain distance. In hilly or mountainous areas, floods can occur within minutes after heavy rains, while in flat areas, floodwaters can remain for days. Considering the slope of land is important in reducing construction costs, extending services and public facilities, minimizing the risks of hazards like flooding and landslides, and mitigating the impacts of development on natural resources.

- Maybe also add in ease of access and transit

**Source data citation**
_“FABDEM.” n.d. Fathom. https://www.fathom.global/product/fabdem/._

--------

### Landslides

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Landslide Model | --- | --- | [NASA Goddard](https://gpm.nasa.gov/applications/global-landslide-model) | 2020 | NA | Global | 1km |

#### Methodology

This indicator refers to the likelihood that a landslide will occur in a particular area based on local terrain conditions. It shows the degree to which a terrain can be affected by slope movements, i.e., an estimate of “where” landslides are likely to occur. Susceptibility does not, however, consider the temporal probability of failure (i.e., when or how frequently landslides occur), nor the magnitude of the expected landslide (i.e., how large or destructive the failure will be). ​

This map combines satellite observations of rainfall with an assessment of the underlying susceptibility of the terrain. Steep slopes are the most important factor in a landscape’s susceptibility to landslides. Others include deforestation, presence of roads, strength of the bedrock and soils, and location of fault lines.

**Source data citation**
_Stanley, Thomas, and Dalia B. Kirschbaum. 2017. “A Heuristic Approach to Global Landslide Susceptibility Mapping.” Natural Hazards 87 (1): 145–64. https://doi.org/10.1007/s11069-017-2757-y._

--------

### Earthquake Events

#### Methodology

**Source data citation**

National Geophysical Data Center / World Data Service (NGDC/WDS): NCEI/WDS Global Significant Earthquake Database. NOAA National Centers for Environmental Information. DOI:10.7289/V5TD9V7K

Note that the cited damage level is for the earthquake overall, not necessarily in the city of interest. The database defines damage levels by monetary cost: limited, < $1 million; moderate, $1–5 million; severe, $5–24 million; extreme, $25+ million.

--------

### Liquefaction

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global liquefaction susceptibility map | --- | --- | [NA](https://zenodo.org/record/2583746) | 2019 | NA | Global | 1.2 km |


### What is this?

One of the ways earthquakes can cause damage is through temporarily converting the ground into a liquid-like phase, in a process called **soil liquefaction**. Strong vibrations or increased water pressure in water-satured sediment allow the formerly stable and static soil particles to move around and behave like a fluid. Essentially, the added energy is sufficient to convert the solid ground into a pseudo-liquid. When the ground begins acting like a liquid, it loses strength and can no longer support weight, such as buildings or bridges. Without solid foundations, the structures can collapse. The liquified earth is also able to flow down even gentle slopes, causing landslides. This map shows which parts of the city are most susceptible to soil liquefaction, and therefore which areas are more vulnerable to liquefaction-based damage should an earthquake occur.

Liquefaction is typically discussed in relation to earthquakes, but non-seismic loads can also increase pore water pressure to the point of triggering liquefaction. Examples of non-seismic triggers include the failures of dams and mine tailings impoundments. [^Kramer]

[^Kramer]: Kramer, Steven Lawrence. 1985. ["Liquefaction of Sands Due to Non-seismic Loading (Landslide, Triaxial, Compiance, Montana)"](https://www.proquest.com/openview/bd9efecaff7df535c0654c9f582ed1ff/1)

### Why use it?

While all of a city has the same likelihood of seismic activity (given the geographic scale of earthquakes), not all areas will have the same susceptibility to liquefaction, and therefore different risks of liquefaction-based damage in the event of an earthquake. Factors such as softer soil, greater slope, and worse drainage can heighten the risk of liquefaction and the damage it can cause. Understanding which areas are more susceptible can inform response measures.

The three general ways to reduce an area's liquefaction risk are to avoid susceptible areas, strengthen structures, and strengthen the soil. The most basic response is to decrease exposure by avoiding construction and inhabitance in liquefaction-prone areas: keep people and assets to areas that will handle earthquake activity better. It is not always possible to avoid susceptible areas, especially when they are already inhabited. In this case, it is important to engineer structures, and specifically their foundations, to be more liquefaction resistant. The most fundamental response to liquefaction susceptibility is mitigation by way of strengthening the soil. Soil conditions can be imporved by various methods, including drainage, soil densification and sediment replacement.[^UW]

[^UW]: Johansson, Jörgen. 2000. [Soil Liquefaction](https://depts.washington.edu/liquefy/html/how/how1.html). University of Washington.

### How is this made?

This liquefaction susceptibility map is generated by a geospatial regression model for designed for global application by [Zhu et al.](https://doi.org/10.1785/0120160198). (The team actually developed two models: a coastal model and inland model. The liquefaction susceptiblity map combines these two models, using the coastal model for regions within 20 kilometers of the sea, and the inland model for everywhere else.) The probability model was trained on the observed liquefaction of 27 earthquake events in 6 countries, including events where no liquefaction was observed, and uses proxies for soil density, soil saturation and earthquake loading as explanatory variables. As a proxy for earthquake loading the model uses peak ground velocity (PGV, the maximum ground velocity recorded during a particular seismic event), and as a proxy for soil density, the a slope-derived time-averaged shear wave velocity $V_{S30}$. $V_{S30}$ is the speed at which a shear wave (a seismic wave travelling perpendicular to the direction of propagation, and also known as a secondary or S-wave) travels from the surface to a depth of 30 meters. This variable, which is often used to quantify soil conditions, requires on the ground measurement. The model, therefore, approximates the variable using slope. For soil saturation, the model uses a number of variables: the coastal model uses precipitation, distance to water bodies, and, for the inland model, the water table depth.

As trained, the model is a liquefaction probability model. It predicts how likely liquefaction is in an area *given the empirical characteristics of an observed earthquake*. While this prediction is useful for validating the model's performance, it is not useful for understanding which areas are susceptible to future liquefaction. To convert the probability model into a susceptibility model, the PGV variable (which describes the seismic activity of a particular earthquake) is simply removed from the trained model. The resulting values not individually meaningful in an absolute sense, but they can be classed to show which areas have less and greater susceptibility. In this map, the values are classed as very low, low, moderate, high and very high.

### How should I interpret it?

This map shows areas' *susceptibility* to liquefaction rather than their *probability* of liquefaction. Whereas probability quantifies how likely an event is to occur in a certain time period (e.g., *in the next 10 years* or *during this window*), susceptibility measures how likely an event is to occur given a triggering event. One way this difference is often described is that probability includes a temporal dimension while susceptibility does not and is limited to the inherent characteristics of a place. This difference can be seen in the construction of the liquefaction susceptibility model: the model was first developed with the PGV of historical earthquakes – that is, they included a trigger event; to make it a susceptibility model that applied beyond those specific events, the PGV was removed, leaving more or less unchanging characteristics, soil density and soil saturation.

Because the likelihood of a triggering earthquake is excluded, it is important to understand that liquefaction susceptiblity may be high in areas where the probability of seismic activity is low. Similarly, areas with low liquefaction susceptibility may have high probabilities of earthquakes and could experience significant seismic damage in other ways. It is helpful, then, to view liquefaction susceptibility maps in conjunction with maps of seismic hazard.

It is also important, when using these specific liquefaction maps, to remember that they were developed using globally available data. The tradeoff of this choice, which made susceptibility maps available to far more areas, is that the maps take into account less site-specific data than an on the ground assessment would. For example, the time-averaged shear wave velocity $V_{S30}$, which is used to quanitify soil density, is calculated using slope rather than *in situ* testing. This means that areas sharing similar slope characteristics but having different compositions (sand, rock, etc.) have the same alleged soil density in this model. While the model performs quite well, on the ground analysis could give a more localized picture of susceptiblity. Similarly, the resolution of the model is quite low, at a 1.2-kilometer grid size. Liquefaction susceptibility may vary significantly within these grid cells, depending on the composition of the soil.

**Source data citation**
_Zorn, Conrad, and Elco Koks. 2019. “Global Liquefaction Susceptibility Map.” Zenodo. https://doi.org/10.5281/ZENODO.2583746._

--------

### Seismic Hazard

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Earthquake Model (GEM) Seismic Hazard Map | --- | --- | [Global Earthquake Model](https://maps.openquake.org/map/global-seismic-hazard-map/) | 2023 | NA | Global | 1km? |

*Note that we are now using the 2023 version as opposed to the 2018 version so we need to update the resolution and maybe other aspects*

#### Methodology

This map depicts the geographic distribution of the Peak Ground Acceleration (PGA) with a 10% probability of being exceeded in 50 years, computed for reference rock conditions (shear wave velocity of 760-800 m/s). Seismic risk in cities has increased mainly due to urbanization, poor land-use planning and construction, inadequate infrastructure and services, and environmental degradation. Urban risk predictions and expected losses from major earthquakes in the future justify proactive risk mitigation activities.

These data and map are derived from the Global Earthquake Model, which provides information on probabilistic earthquake risk; at its scale, it does not address the vulnerability to earthquakes of individual structures or sub-regions. An earthquake with moderate damage potential can cause structural damage to unreinforced masonry buildings and the movement of wood-frame houses. See https://web.archive.org/web/20120306024658/http://quake.abag.ca.gov/shaking/mmi/plaintext/ for more.

**Source data citation**
_Pagani, Marco, Julio García-Pelaez, Robin Gee, Kendra Johnson, Valerio Poggi, Michele Simionato, Richard Styron, et al. 2018. “GEM Global Seismic Hazard Map v.2023.1.” https://doi.org/10.13117/GEM-GLOBAL-SEISMIC-HAZARD-MAP-2018.1._

--------

### Seismic Risk

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Earthquake Model (GEM) Seismic Risk Map | --- | --- | [Global Earthquake Model](https://maps.openquake.org/map/global-seismic-risk-map/) | 2023 | NA | Global | Hexagonal grid of 0.30 x 0.34 decimal degrees (approximately 1,000 km2 at the equator) |

#### Methodology

This map indicates the geographic distribution of average annual loss (AAL) of built-up area due to ground shaking in the residential, commercial, and industrial building stock, considering contents, structural, and non-structural components. It does not consider the effects of tsunamis, liquefaction, landslides, and fires following earthquakes. The loss estimates are from direct physical damage to buildings due to shaking, and thus damage to infrastructure or indirect losses due to business interruption are not included. Seismic risk in cities has increased mainly due to urbanization, poor land-use planning and construction, inadequate infrastructure and services, and environmental degradation. Urban risk predictions and expected losses from major earthquakes in the future justify proactive risk mitigation activities.

Map data from Silva et al, 2023, Global Earthquake Model (GEM) Seismic Hazard Map and Seismic Risk Map, V2023.1.

These data and map are derived from the Global Earthquake Model, which provides information on probabilistic earthquake risk; at its scale, it does not address the vulnerability to earthquakes of individual structures or sub-regions. An earthquake with moderate damage potential can cause structural damage to unreinforced masonry buildings and the movement of wood-frame houses. See https://web.archive.org/web/20120306024658/http://quake.abag.ca.gov/shaking/mmi/plaintext/ for more.

**Source data citation** (Chicagoify)
_V Silva, D Amo-Oduro, A Calderon, J Dabbeek, V Despotaki, L Martins, A Rao, M Simionato, D Viganò, C Yepes, A Acevedo, N Horspool, H Crowley, K Jaiswal, M Journeay, M Pittore (2018). Global Earthquake Model (GEM) Seismic Risk Map (version 2018.1). DOI: 10.13117/GEM-GLOBAL-SEISMIC-RISK-MAP-2018.1_

--------

### Road Network Criticality

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

### What is this?

Some roads are more important than others to an area's road network. They connect more parts of the city, are used by more people on more trips, and cause larger problems when obstructed. This map shows an approximation of how important, or critical, each road segment (the length between two intersections) is to the overall network. Higher percentages indicate higher importance.

### Why use it?

Roads are crucial for the movement of people and goods throughout, and in and out of, a city. Knowing which parts of a road network are most critical is helpful for understanding where a city's mobility is most vulnerable, as well as where non-disaster interventions could be targeted.

The criticality map highlights segments within a road network that, if blocked due to flooding or other hazards, would cause a high degree of disruption to travel across the city. The obstruction of a non-critical street may only annoy people who live nearby, while the obstruction of a more critical highway could broadly disrupt economic and social life in the city, slow emergency services during a crisis, and even prevent evacuation. 

By knowing which segments are most critical, a city can work towards making the road network more resilient. This effort may involve elevating particular segments to lift them above the flood zone, repaving them with more permeable materials, reconstructing the soil sediment underneath, or adding green infrastructure such as bioswales alongside or erosion-preventing vegetation. The resilience effort could also redesign the road network more broadly, by adding network alternative routes and guiding traffic through less hazard-exposed areas.

The criticality map can also inform interventions less related to disaster preparedness but still very important. For example, a critical road may be a strong candidate for a bus rapid transit route or other public transit. Alternatively, it may be wise to put transit routes near but not along these most critical segments in order to not trap them in congestion. Locations along critical roads may also be good sites for public facilities, as these locations are closer to more parts of the city along the road network. (It is important to note, however, that by placing these facilities along critical segments, the city would be making the segments even more critical.) Finally, roads can also be obstructed by non-disaster events, such as major construction. An awareness of the most critical segments could inform the city of the possible transport and congestion impact a major construction project could have.

This layer visualizes an approximation of road network criticality. It highlights segments within a road network that, if blocked due to flooding or other hazards, would cause a high degree of disruption to travel across the city. Segments in red are the most critical for the overall connectivity of the city.

### How is this made?

Criticality here is measured by calculating *betweenness* for each segment. Betweenness for a segment is calculated by first mapping the shortest path from each intersection to every other intersection. Once all intersections have been connected to all other intersections, the total number of trips is counted, as well as the number of trips that use each road segment in the network.[^criticality_caveat] Each segment's betweenness score is the percentage of total trips that use that segment.

The road networks used in this analysis come from OpenStreetMaps. The analysis only includes primary and secondary roadtypes.

[^criticality_caveat]: Depending on the city size, the model may only use a sample of intersections, rather than all the intersections in the city. The resulting betweenness scores are shown to be similar.

### How should I interpret it?

Question: does GOST acknowledge highways or road type? What secondary roads are included?

Cities vary substantially in their distributions of criticality, and therefore in their probabilities of network disruption due to the failure of a small number of road segments. For example, when a street network follows a grid pattern or has many alternative routes between destinations, the risk of disruption owing to the failure of key road segments is lower. In contrast, other cities have particular road segments whose failure would affect a large proportion of journeys across the city.

The user of this road criticality assessment should bear in mind a number of caveats. For computational reasons, this analysis treats all primary and secondary roads equivalently (TK verify), as well as all intersections equivalently. This simplification does not necessarily reflect reality. Some intersections are near the homes and workplaces of hundreds of people, while others are near the homes and workplaces of very few. Many more people will be initiating trips from the former than from the latter. Similarly, road segments differ in quality, with some being designed for greater traffic and greater speeds (e.g., a highway coursing through a city, or arterial roads running parallel to other streets in a grid). In addition, not everyone takes the shortest route: for many reasons, including congestion, road quality, familiarity, beauty, and comfort, people may take less direct routes. These more indirect routes will in some instances diffuse the network's criticality, while in other instances concentrate it.


**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Burnable

#### Methodology
This layer visualizes the burnability factor of each land cover classification, based on assigning a binned weighting factor to represent burnability of each land classification. As per Four Twenty Seven’s research and Gannon and Steinberg’s (2021) research, global trends in historical wildfire  intensity and occurrence of wildfire in each land cover classification is converted into a single burnability factor. 

footnote: © ESA Land Cover CCI 2020/ Gannon et.al 2021

**Source data citation**
[???]

--------

### Drought

#### Methodology

The Normalized Difference Moisture Index (NDMI) detects moisture content in vegetation, and is an indicator of water stress in crops. It is also used to identify vegetation in dry areas with an increased risk of combustion. This map computes NDMI over the June to September 2014-2023

NDMI measures soil moisture from a range of -1 to 1. Negative values indicates water stress, and positive values may indicate water-logging.

The stresses introduced by low soil moisture are borne by agricultural crops and biodiversity. Increased depletion of soil moisture also leads to a  higher risk of wildfire.

footnote: © ESA Land Cover CCI 2020 / Contains modified Copernicus Sentinel data (2020) processed by ESA WorldCover consortium / Gannon et al 2021

**Source data citation**
[???]

--------

### Burnt Area

#### Methodology

Map data from Zorn & Koks, 2019. ???

**Source data citation**
[???]

--------

### FWI

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Fire WEather Database | Fire Weather Index | - | NASA | 2015 | 1990-Present | Global | 0.5° latitude by 2/3° longitude |

#### What is this?

The Fire Weather Index (FWI) measures the potential for wildfire in an area at a given time, by combining measures of moisture, built-up area, and ignition spread. Areas with a higher index have a higher potential for wildfire, though the specific relationship between FWI and fire danger is highly localized; therefore values representing high fire potential must be determined locally.

#### Why use it?

Around the world, wildfires are becoming increasingly frequent and devastating due to climatic and anthropogenic drivers. Increased temperature resulting from climate change may lead to an increase in wildfire frequency and total burned area, and fire frequencies under expected conditions by 2050 are projected to increase by approximately 27% globally compared to 2000 levels.

In Bangladesh, trends like shifting cultivation (“slash and burn”) and grazing are contributing to wildfires, which not only jeopardize nearby cities by killing lives and causing pollution, but also destroy valuable forests. Understanding the FWI trends can help cities prepare for fire seasons by raising awareness on fire prevention methods and implementing emergency response systems.

footnote: Farukh, Murad A., Md A. Islam, and Hiroshi Hayasaka. 2023. “Wildland Fires in the Subtropical Hill Forests of Southeastern Bangladesh.” Atmosphere 14 (1): 97. https://doi.org/10.3390/atmos14010097.

#### How is this made?

The FWI originated from the Canadian Forest Fire Weather Index System, and our data source, the Global Fire WEather Database (GFWED), built upon this System to create a global FWI dataset. The FWI System includes three fire behavior indices that reflect the behavior of a fire if it were to start. The Initial Spread Index (ISI) represents the ability of a fire to spread immediately after ignition, with values greater than 15 considered extreme. The Buildup Index (BUI) represents the total fuel available to a fire, with values greater than 90 considered extreme. The Fire Weather Index (FWI) combines the ISI and BUI to provide an overall rating of fireline intensity in a reference fuel type and level terrain, with values greater than 30 considered extreme.

When we evaluate wildfire risk, we should be concerned about extreme values, instead of the average, because extreme values are what would trigger fires. Therefore, in the graph, the monthly FWI values are the 95th percentile of all the daily FWI values of that month. This way, the extreme values of each month are captured, and we can see which months have the highest potential for wildfire events.

footnote: Field, R. D., A. C. Spessa, N. A. Aziz, A. Camia, A. Cantin, R. Carr, W. J. de Groot, et al. 2015. “Development of a Global Fire Weather Database.” Natural Hazards and Earth System Sciences 15 (6): 1407–23. https://doi.org/10.5194/nhess-15-1407-2015.

#### How should we interpret it?

FWI values must be compared locally: months with higher FWI values represent periods when wildfire risks are relatively high. However, there are a few caveats when interpreting FWI:

- The FWI only relies on meteorological variables and therefore only captures the risk of wildfire from an atmospheric perspective.
- It does not include three important factors of wildfire risk and spread including: (1) vegetation/fuel availability, (2) ignition (natural or human-caused), and (3) fire suppression and management. As a result, not all extreme fire weather days will result in a wildfire.

footnote: https://climatedataguide.ucar.edu/climate-data/canadian-forest-fire-weather-index-fwi.

**Source data citation**
Field, R. D., A. C. Spessa, N. A. Aziz, A. Camia, A. Cantin, R. Carr, W. J. de Groot, et al. 2015. “Development of a Global Fire Weather Database.” Natural Hazards and Earth System Sciences 15 (6): 1407–23. https://doi.org/10.5194/nhess-15-1407-2015.

--------

### Lightning flash rate density

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| TRMM LIS Very High Resolution Climatology (VHRC) | Flash Rate Density | fl km<sup>–2</sup> yr<sup>–1</sup> | NASA | 2016 | 1998-2013 | Global | 0.1° (approx. 11km at the equator) |

#### What is this?

The lightning flash rate density here refers to the mean annual flash rate density, which is the total lightning flashes per year per square kilometer. It comes from a NASA dataset called the LIS 0.1 Degree Very High Resolution Gridded Lightning Full Climatology (VHRFC) dataset, which measures the distribution and variability of total lightning occurring in the Earth's tropical and subtropical regions.

footnote: “LIS 0.1 DEGREE VERY HIGH RESOLUTION GRIDDED LIGHTNING FULL CLIMATOLOGY (VHRFC) V1.” n.d. NASA. https://cmr.earthdata.nasa.gov/search/concepts/C1979883245-GHRC_DAAC.html.

#### Why use it?

- This information can be used for severe storm detection and analysis, which can help cities prepare for and prevent potential lightning damages.
- The Khasi Hills, on the border between India and Bangladesh, is one of the lightning hotspots in Asia.
- UN data shows that Bangladesh loses 300 lives per year due to lightning strikes, a figure that is starkly higher compared to that of the United States, with less than 20 deaths per year.
- Deaths caused by lightning are rising in Bangladesh, and extreme weather caused by climate change is to blame for the increase in fatalities.

footnote: Albrecht, Rachel I., Steven J. Goodman, Dennis E. Buechler, Richard J. Blakeslee, and Hugh J. Christian. 2016. “Where Are the Lightning Hotspots on Earth?,” November. https://doi.org/10.1175/BAMS-D-14-00193.1.
footnote: “Bangladesh: Climate Change Is Increasing Lightning Deaths.” 2024. PreventionWeb. January 26, 2024. https://www.preventionweb.net/news/climate-change-increasing-lightning-deaths-bangladesh.

#### How is this made?

- The lightning flash measurements are taken by the Lightning Imaging Sensor (LIS) instrument on board the NASA Tropical Rainfall Measuring Mission (TRMM) launched in November 1997. It is designed to detect lightning from space during both day and night with storm-scale resolution. The LIS was powered off and the TRMM mission ended data collection on 8 April 2015, terminating a mission lasting a total of 17+ years.
- TRMM started its descending path to decommissioning in 2014 with several instrument outages during the period, which the dataset authors expect could introduce uncertainties on the lightning data. Therefore, 2014 and 2015 data were not included in the dataset.

footnote: Albrecht, Rachel I., Steven J. Goodman, Dennis E. Buechler, Richard J. Blakeslee, and Hugh J. Christian. 2016. “Where Are the Lightning Hotspots on Earth?,” November. https://doi.org/10.1175/BAMS-D-14-00193.1.

#### How should we interpret it?

The number of lightning flashes is only one factor in the fatalities caused by lightnings. The majority of victims of lightning are farmers, who are vulnerable to the elements as they work the fields through the rainy monsoon months in the spring and summer. Therefore, higher lightning flash rate density does not necessarily mean higher fatality rates. The vulnerability of the local population—especially outdoor workers during monsoons—plays a big part as well.

footnote: Vaidyanathan, Rajini. 2023. “Bangladesh Sees Dramatic Rise in Lightning Deaths Linked to Climate Change.” BBC, December 31, 2023. https://www.bbc.com/news/world-asia-67779223.

--------

### Climate Projections Overview

##### What is this, and how is this made?

Climate projection models are tools that scientists use to predict how the Earth's climate might change in the future. These models simulate the interactions between the atmosphere, oceans, land, and ice, taking into account factors like greenhouse gas emissions and natural climate processes. By running these models under different scenarios, scientists can estimate potential changes in temperature, precipitation, sea level, and other climate-related factors over time. This helps us understand and prepare for future climate conditions.

Because the climate is very complex, different models might emphasize various aspects of the climate system or use slightly different assumptions, so by combining them into a multi-model ensemble, scientists can average out individual biases and gain a more robust and reliable prediction of future climate changes. This approach also helps identify where models agree or disagree, improving confidence in the results.

The climate projections in this analysis are directly adapted from the Climate Change Knowledge Portal (CCKP), which computes a range of climate indicators using median values of multi-model ensembles derived from the sixth phase of the Coupled Model Intercomparison Project (CMIP6). Up to 31 CMIP6 models are used in the CCKP-CMIP6 collection. CCKP defines the 20-year window of 1995-2014 as the reference period, and any future projections are compared against the climate condition during this reference period, so that we can gauge the magnitude of climatic changes. The future period used in this analysis is 2024-2100.

Moreover, SSP scenarios, or Shared Socioeconomic Pathways, are a set of narratives that describe different possible futures based on varying levels of social, economic, and environmental development. These scenarios are used in climate modeling to explore how different societal choices might impact greenhouse gas emissions and, consequently, climate change. 

To disentangle the deep uncertainties embedded in climate models and to effectively inform decision-making on adaptation strategies, this analysis presents climate projections for X Shared Socioeconomic Pathways (SSPs): [TBD], each with its corresponding levels of designated Radiative Forcing (W/m2) by 2100 (radiative forcing is a measure of how much the Earth's energy balance is changed by factors like greenhouse gases, aerosols, or changes in solar energy).

##### Why use it?

Bangladesh is particularly vulnerable to climate change due to its low-lying geography, dense population, and reliance on agriculture. The country faces increased risks of severe flooding, stronger cyclones, rising sea levels, and more intense heatwaves. These changes threaten homes, crops, and livelihoods, especially in coastal and rural areas. Climate change also exacerbates existing challenges like poverty and food security, making it crucial for Bangladesh to prepare and adapt to these growing threats.

The climate projections can help predict future risks like flooding, heatwaves, and sea-level rise. By understanding these potential changes, cities can make better decisions to protect communities, infrastructure, and livelihoods, ensuring a safer and more resilient future for the residents.

##### How should we interpret it?

Climate model projections are valuable tools for understanding how climate change could impact cities, but they come with some caveats. These models are based on assumptions and scenarios that may not perfectly predict the future, so there's some uncertainty in the results. They also operate on large scales, so local factors unique to a city might not be fully captured. To help overcome some of the limitations, we include more detailed versions of the climate projection graphs that paint a fuller picture of the full range of model predictions, so that cities have a more comprehensive understanding of the potential hazards they might confront in the upcoming decades. Whenever possible, the climate projections should be used alongside other local data and expert advice when planning for climate impacts.

This analysis focuses on indicators related to temperature and precipitation to gain a rough understanding of possible changes in future heat, flood, and cold spell hazards. The following part explains each indicator in greater detail.

footnote: CCKP Metadata.

#### Mean temperature and maximum of daily max-temperature

##### What is this?

Mean temperature refers the average mean temperature over a year. The daily max-temperature refers to the maximum single day maximum temperature over a year.

##### Why use it?

Temperature increases of up to 1.5 degrees could lead to a variety of consequences with regards to health, productivity, and natural hazards. For urban residents, higher temperatures could mean more incidents of heat-related illnesses, such as heat exhaustion, heat stroke, cardiovascular and kidney diseases, and even death. Rising temperatures could also worsen air pollution by increasing ground-level ozone smog, which is created when pollution from cars, factories, and other sources reacts to sunlight and heat. Furthermore, warmer temperatures could be linked to projected precipitation increase because the Clausius-Clapeyron-Relationship dictates that for every 1ºC of increased air temperature, that air’s potential to carry moisture increases by 7%. Thus, the warmer the air, the more moisture it “can” carry, and therefore if rain were to form, much more water could be tapped into. 

Importantly, mean temperature statistics do not necessarily capture seasonal differences or extreme scenarios. The rise in summer temperatures could exceed the projected average increase, exacerbating or prolonging severe weather conditions that pose a significant threat to people’s lives and livelihoods.

#### Hot days and tropical nights

##### What is this?

The radial bar chart indicating the hot day/tropical night risk category of each month. The risk classes are: 0 - no condition met, 1 - 30°C days and 20°C nights, 2 - 35°C days and 23°C nights, 3 - 40°C days and 26°C nights, and 4 - 45°C days and 29°C nights.

##### Why use it?

More frequent hot days can lead to heat stress, increased health risks, and higher energy demand for cooling. Understanding future trends helps cities plan for heatwaves and protect vulnerable populations.

An increase in tropical nights (nights that remain uncomfortably warm) can disrupt sleep and exacerbate health issues. It can also strain energy resources as people use more cooling at night.

#### Warm Spell Duration Index

##### What is this?

Warm Spell Duration Index (WSDI) is the total number of days in a year that are part of a heatwave of 6 days or longer, when the daily maximum temperature is higher than in 90% of days in the reference period 1995-2014.

##### Why use it?

WSDI is an important measure of heatwaves, an increasingly common phenomenon in Bangladesh and around the world. Heatwaves not only pose a direct threat to urban areas by harming residents and industries, especially vulnerable populations, but also jeopardize people’s basic needs by undermining agricultural productivity and water supply in more rural areas, resulting in ripple effects like accelerating migration to urban areas and intensifying resource shortage.

#### Cold Spell Duration Index

##### What is this?

Cold Spell Duration Index (CSDI) is the total number of days in a year that are part of a cold spell of 6 days or longer, when the daily minimum temperature is lower than in 90% of days in the reference period 1995-2014.

##### Why use it?

Longer cold spells can increase the risk of cold-related illnesses and mortality, especially for vulnerable populations like the elderly and those with pre-existing health conditions. Cold spells can also lead to infrastructure issues, damage crops, and affect food supply and livelihoods.

#### Days with precipitation >20mm and >50mm

##### What is this?

These indicators refer to the average count of days in a year with at least 20mm and 50mm of precipitation.

##### Why use it?

The threshold for heavy precipitation can vary depending on local conditions and the specific impacts being assessed, but 50 millimeters is generally a good benchmark for significant rainfall events that can lead to flooding and other impacts in Bangladesh. As climate impacts are often convoluted and non-linear, it is difficult to speculate the reasons or driving forces behind the projection results. More detailed or localized assessments and modeling would be needed to understand, for example, the reason why precipitation increases in one scenario and decreases in another.

#### Annual precipitation amount during wettest days

##### What is this?

This indicator refers to the annual sum of precipitation when the daily precipitation rate exceeds the local 95th percentile of daily precipitation intensity. In other words, it is the total precipitation amount on the 5% wettest days of a year.

##### Why use it?

Bangladesh has been significantly affected by extreme precipitation, leading to frequent and severe flooding, particularly during the monsoon season. However, it is important to understand not just the fact that precipitation patterns could change due to climate change, but also how much they might change, so that cities can design adaptive strategies at the right scale.

Moreover, although weather patterns are becoming more erratic globally, the local climate impacts can be less straightforward. Therefore, extreme precipitation projections can play a crucial role in assessing future risks on the city level.

#### Change in annual exceedance probability of largest 5-day cumulative precipitation

##### What is this?

Extreme precipitation events are often characterized by return periods: for example, an event with a 20-year return period has a 5% probability of occurring in any given year. In simple terms, this indicator describes how much more likely an extreme precipitation event of a certain return is expected to occur in the future. For instance, if a 50-year rainfall event today is projected to become a 25-year event in 2100, the change in annual exceedance probability is 2, because it will be twice as likely to occur.

##### Why use it?

When it comes to precipitation impacts, the extreme events often cause much more harm than the aggregate precipitation amount. In Bangladesh, in particular, extreme rainfalls during monsoon seasons frequently displace communities, strain infrastructure, and exacerbate existing vulnerabilities in the population. As climate change make extreme events more likely to occur in certain places, it is critical to update the expectation for these “rare” events and prepare early warning systems and emergency responses adequately.
