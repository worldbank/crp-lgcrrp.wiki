
## Demographics

--------

### Population Growth

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Cities Database | Population count | People | Oxford Economics | 2022 | 2000-2040 | Global | City-level |
| City Population        | Population count | People | [Thomas Brinkhoff](http://www.citypopulation.de) | On-going | 1970-2024 | Global | Administration-level |

**Methodology**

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

**What is it?** 

Population density measures the number of people that live within a designated area of measurement using most recent census data. Population density helps identify areas that may be urban cores, suburban areas, and underpopulated regions. 

**Why use it?** 

Population density often has extensive resource allocation and urban growth implications. Areas of high population density often denote a need for robust infrastructure, public service distribution, and transportation planning, among others. Moreover, higher population density enables governments to deliver essential services at a lower cost per capita. Locating areas of increased population density can allow policy makers and planners to make informed choices about zoning, urban expansion, and areas of commercial or residential development.  

Moreover, areas of increased population density expose more people to local hazards. With more local governments concentrating on resilience planning, population density can indicate areas with greater risk of environmental stress and vulnerability due to higher concentrations of people. 

**How is this made?** 

Population counts are taken from updated census information and aggregated into a consistent unit of measurement. In this map, it is estimated population numbers per 10,000 m^2 grid cell. Knowing general distribution patterns of people is critical for service delivery, impact assessments, and intervention plans. 

**How should we interpret it?** 

High population density will often indicate economic centers and highly urbanized residential neighborhoods while lower population density indicates more suburban residential and underdeveloped regions. However, given the data's resolution and lack of intimate knowledge of specific neighborhood dynamics, population density provides a high-level overview of population trends in a region. 

**Source data citation**

_Bondarenko, Maksym, David Kerr, Alessandro Sorichetta, and Andrew Tatem. 2020. “Census/Projection-Disaggregated Gridded Population Datasets for 189 Countries in 2020 Using Built-Settlement Growth Model (BSGM) Outputs.” University of Southampton. https://doi.org/10.5258/SOTON/WP00684._

--------

### Population Distribution By Age And Sex (Chart Only)

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| WorldPop | Population count, by age and sex | People | [WorldPop](https://www.worldpop.org/) | NA | 2000-2020 | Global | 100m |

**Methodology**

This column chart classifies the city's population according to age group, forming the basis of population projections. Populations vary significantly in their proportions of young and old people, with growing populations generally appearing younger, and declining or slowly growing populations generally appearing older.

Reproductive age is defined as 15–49. Working age is defined as 15–64.

**Source data citation**

_Bondarenko, Maksym, David Kerr, Alessandro Sorichetta, and Andrew Tatem. 2020. “Census/Projection-Disaggregated Gridded Population Datasets for 189 Countries in 2020 Using Built-Settlement Growth Model (BSGM) Outputs.” University of Southampton. https://doi.org/10.5258/SOTON/WP00684._

--------

### Relative Wealth

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Relative Wealth Index | --- | --- | [Data for Good at Meta](https://data.humdata.org/dataset/relative-wealth-index) | 2021 | 2021 | 93 low and middle-income countries | 2400m |

**What is it?** 

Relative wealth is a micro-estimate of wealth and poverty relative to the whole country that covers the populated surface at a 2.4 km^2 resolution. The data has been generated for nearly 100 low and middle income (LIMC) countries globally. 

**Why use it?** 

Relative wealth is an effective way to identify wealth disparity in a region to amplify resource allocation and targeted interventions, such as public investments, housing projects, and job creation programs. It can also help ensure the equitable development of infrastructure and services like schools, healthcare facilities, and public amenities, and help better ensure that regardless of economic status, access to quality essential services in healthy environments is not inhibited. It can also better inform zoning policy, such that in a lower income region, mixed-use development may help promote economic diversity and overall improved access to jobs, education, and retail services. 

**How is this made?** 

The dataset was developed by Meta. It leveraged ground truth measurements of household wealth collected from face-to-face surveys by the United States Agency for International Development from 66,819 villages in 56 LMIC’s. This ground truth data is linked to other non-traditional data sources, such as satellite imagery, cellular network data, topographic maps, and privacy protected connectivity data. The data is processed to develop quantitative features per each village to be used in various computational algorithms, which then are used to train a supervised machine learning model that predicts the relative wealth of each populated grid cell on the planet, even those without ground truth data. 

**How should we interpret it?** 

Areas with positive values have overall greater wealth in comparison to the rest of the country, whereas negative values have overall lesser wealth in comparison to the rest of the country. While this map can provide general spatial trends of wealth and poverty, it is important to note the algorithm is proprietary, and a lot of factors affect network connectivity and data usage thus it can be useful for observing wealth patterns within an area but may not be useful for cross-comparison among different regions. 

**Source data citation**
_Chi, Guanghua, Han Fang, Sourav Chatterjee, and Joshua E. Blumenstock. 2022. “Microestimates of Wealth for All Low- and Middle-Income Countries.” Proceedings of the National Academy of Sciences 119 (3): e2113658119. https://doi.org/10.1073/pnas.2113658119._

----------------

## Economic Activity

--------

### Economic Hotspots

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Visible Infrared Imaging Rediometer Suite (VIIRS) Stray Light Corrected Nighttime Day/Night Band Composites Version 1 | --- | --- | [NASA Earthdata](https://earthdata.nasa.gov/earth-observation-data/near-real-time/download-nrt-data/viirs-nrt) | NA | 2013-NRT | Global | 750m |

**What is it?** 

Economic activity is a measure of the monthly average radiance from nighttime lights. Nighttime lights are often a common proxy for economic activity because greater artificial light means more commercial activity.  

**Why use it?** 

Nighttime light radiance is correlated with economic activity in urban areas such as commercial activity, urbanization, and industrial activity. 

Nighttime lights data is available globally from the Visible Infrared Imaging Radiometer Suite (VIIRS). VIIRS captures this data at 01:30 local time, meaning it is consistent and reliable, and the continuous monitoring of economic activity over large areas can supplement regions with scarce economic activity data 

While most global economic indicator data is available at a national level, nighttime lights can be disaggregated to smaller spatial resolutions which is great for city/neighborhood contexts rather than analyzing at a national level 

Nighttime lights are particularly useful in measuring economic activity in informal economies which is often not captured in traditional economic activity data 

Also signifies changes in infrastructure development and urbanization which denote urban growth and economic development 

**How is this made?** 

VIIRS observations are made crossing the equator at around 01:30 local time. The data is collected, geolocated, and calibrated, thus creating a daily value of nanowatts per square centimeter per steradian. The daily values are aggregated into an average monthly value, and the values reflected on the map are the average of every month between 2014 and 2022. 

**How should we interpret it?** 

Areas of higher nighttime light emission should be seen as indicators of high economic activity; however, it is a proxy of economic activity rather than a true measure of it. Other caveats include that certain types of economic activity may have higher rates of nighttime emission than others (e.g., A daytime market vs. A gas station). Other economic activities, such as airports or industrial centers, may have high rates of nighttime light emission but may not necessarily be the centers of economic activity.

**Source data citation**
_Mills, Stephen, Stephanie Weiss, and Calvin Liang. 2013. “VIIRS Day/Night Band (DNB) Stray Light Characterization and Correction.” In Earth Observing Systems XVIII, 8866:549–66. SPIE. https://doi.org/10.1117/12.2023107._

--------

### Economic Change

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Visible Infrared Imaging Rediometer Suite (VIIRS) Stray Light Corrected Nighttime Day/Night Band Composites Version 1 | --- | --- | [NASA Earthdata](https://earthdata.nasa.gov/earth-observation-data/near-real-time/download-nrt-data/viirs-nrt) | NA | 2013-NRT | Global | 750m |

**What is it?** 

Economic change also leverages VIIRS nighttime lights data but analyzes the rate of change in nighttime radiance. Whereas economic activity looks at the monthly average of nighttime lights emission, economic change looks at the monthly temporal changes of average emission. Positive values represent an increase in nighttime lights emission and by proxy, economic activity, whereas negative values represent a decrease in nighttime lights emission and economic activity. 

**Why use it?** 

Similarly to economic activity, economic change data introduces a temporal dimension by analyzing shifts in nighttime lights over time to reveal patterns of economic transformation in an urban region. This approach allows for the identification of trends, such as growth, decline, or redistribution of economic activity, by observing how the intensity and distribution of nighttime lights evolve.  

**How is this made?** 

The data is processed and extracted in the same way as the economic activity data but is re-interpreted to look at temporal changes between months on nighttime lights emissions. 

**How should we interpret it?** 

Areas with positive values have experienced an increase in nighttime lights, which may denote an increase in economic activity, whereas negative values have experienced a decrease in nighttime lights, which may denote a decrease in economic activity. However, it is important to note that the same caveats as economic activity apply here as well, and that values closer to 0 (whether positive or negative) may not be significant indicators of economic change in a region. 

**Source data citation**
_Mills, Stephen, Stephanie Weiss, and Calvin Liang. 2013. “VIIRS Day/Night Band (DNB) Stray Light Characterization and Correction.” In Earth Observing Systems XVIII, 8866:549–66. SPIE. https://doi.org/10.1117/12.2023107._

----------------

## Built Form

--------

### WSF

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| World Settlement Footprint Evolution | --- | --- | [German Aerospace Center](https://download.geoservice.dlr.de/WSF_EVO/files/) | 2021 | 1985-2015 | Global | 30m |

**What is it?** 

Built-up area is a map of the location and extent of urbanized land. The map denotes in what year the area became urbanized.  

**Why use it?** 

Understanding the location of urbanized areas has several implications for the provision of public services and infrastructure, transportation networks, and resilience planning. Also understanding when the land was urbanized contextualizes the age of buildings and infrastructure in a region, which can have implications for the health and resilience of the built environment.  

Regarding Bangladesh, there has been rapid urbanization over the last 50 years that has caused increased rates of sprawl and informal settlements. Unplanned neighborhoods in peri-urban areas have suffered from congestion, narrow roadways, public health hazards, and inadequate drainage and sanitation infrastructure. Moreover, discrepancies in older versus newer settlements (in addition to informal settlements) can provide a variety of challenges in infrastructure demands. 

**How is this made?** 

The World Settlement Footprint developed the WSF Evolution data set to look at urban change between 1985 to 2015. Because existing global layers provide limited time steps and poor quality, WSF developed an iterative approach using past settlement extents using Landsat data, available from 1985 at a 30-meter resolution. Using various measures and spectral indices, WSF iteratively generated settlement and non-settlement training settlements to create a machine learning model to predict when settlements expanded. 

**How should we interpret it?** 

The map displays when land was urbanized in 5-year ranges, which provides insight as to the spatial-temporal patterns of urban change. However, there are gaps in the data. WSF does not account for areas that went from urbanized to non-urbanized (this is a much rarer phenomenon). Land that was already urbanized prior to 1985 is also not accounted for, and there can be drastic differences between settlements developed in 1980 versus much earlier development. Areas can also be redeveloped which may affect the overall accuracy of the temporal measure of urbanization.  

**Source data citation**
_Marconcini, Mattia, Annekatrin Metz- Marconcini, Thomas Esch, and Noel Gorelick. 2021. “Understanding Current Trends in Global Urbanisation - The World Settlement Footprint Suite.” GI_Forum 2021, Volume 9, (June): 33–38. https://doi.org/10.1553/giscience2021_01_s33._

--------

### Built-up Density

**Methodology**

This map shows the imperviousness percentage of the city’s surfaces, as measured by satellite imagery. Less pervious surfaces absorb less water. This measure is a useful proxy for the density of buildings in a built-up area: impervious surfaces are typically paved structures such as roads, parking lots, airports, etc., that are covered by water-resistant material like asphalt, concrete, or rooftops. 

Separate from population density, built-up density can indicate where more interactivity between people is likely to take place. In general, benefits of built-up density can include greater economic activity, higher energy efficiency, and more room for nearby open spaces. 

**Source data citation**

[WSF]???

--------

### Land Cover

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| ESA WorldCover | --- | --- | [European Space Agency](https://esa-worldcover.org/en) | 2020 | 2020, 2021 | Global | 10m |

**What is it?** 

Land cover data refers to the land surface cover including vegetation, urban infrastructure, water, bare soil, among other types.  

**Why use it?** 

Identifying land cover types provides a greater understanding of how land is utilized (both how much land is used for a specific class and where that land cover is concentrated). Understanding land cover helps can help inform sustainable areas for development, balance between urban growth with environmental conservation, reduction of deforestation, habitat loss, and flood risk, and climate change adaptation. This also is integral for zoning and land use planning to ensure efficient and organized uses for land and maximize social and economic benefits of residential, commercial, industrial, agricultural, and conservation areas. 

In Bangladesh: 

Rapid urban growth has led to an increase in urbanized land and urban sprawl into peri-urban and rural communities.  

Increased demand of food has required a greater need for agricultural land, causing natural areas to be converted to agricultural fields, and the intensification of agriculture can transform land cover types 

Overall increases in aquaculture too, especially in coastal areas 

**How is this made?** 

The European Space Agency developed the first global land cover product for the years 2020 and 2021 at a very fine resolution of 10 meters, developed and validated based on Sentinel-1 and Sentinel-2 data. The data is organized into 11 broad land cover classes, aligned with the UN FAO’s Land Cover Classification system and the framework is aligned with the ESA’s WorldCover project. 

**How should we interpret it?** 

Mapping land cover is effective to look at the spatial distributions of land uses. Urbanized land may slightly differ from the WSF urbanized land due to the data coming from different sources. 

**Source data citation**
_Zanaga, Daniele, Ruben Van De Kerchove, Wanda De Keersmaecker, Niels Souverijns, Carsten Brockmann, Ralf Quast, Jan Wevers, et al. 2021. “ESA WorldCover 10 m 2021 V200.” Zenodo. https://doi.org/10.5281/zenodo.5571936._

--------

### Road Network Orientation (Chart Only)

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

**Methodology**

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

**Methodology**

Intersection density is a measure of network compactness, conveying information about street connectivity. The amount and types of intersections in a road network help determine how a local community functions and the character of the streets themselves. In a good street network, most streets should connect at both ends. A high level of connectivity provides an efficient platform for dispersing traffic, facilitating route choice, and creating more comfortable conditions for people who travel by foot, bike, or transit.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Schools

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

**Methodology**

Using a proximity analysis along the existing road network, this map identifies the areas that are most- and least-accessible to schools. The analysis includes all facilities classified in OpenStreetMap as a school, kindergarten, college or university. Note that there may be more schools that are not included in OpenStreetMap.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Health Facilities 

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| OpenStreetMap | --- | --- | [OpenStreetMap](https://www.openstreetmap.org/) | NA | NA | Global | NA |

**Methodology**

Using a proximity analysis along the existing road network, this map identifies the areas that are most- and least-accessible to schools. The analysis includes all facilities classified in OpenStreetMap as a health amenity, clinic, or hospital. Note that there may be more health facilities that are not included in OpenStreetMap.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

## Climate Conditions

--------

### Solar

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Solar Atlas | --- | --- | [Solargis,World Bank](https://globalsolaratlas.info/map) | 2017 | NA | Global | 1km |
**What is it?** 

Solar availability is the measure of solar power potential in a theoretical 1 kWp photovoltaic (PV) system. Photovoltaics (PV) is the most widely applied and versatile technology for solar power. The availability of solar energy depends on site conditions. This map displays an indicative estimate of daily specific yield, that is, how much energy a hypothetical PV system would produce for per unit of capacity (kWh/kWp). Values above 4.5 are considered excellent availability, while values between 3.5 and 4.5 are moderate. 

**Why use it?** 

PV offers a unique opportunity to achieve long-term energy sustainability goals. Determining parts of a city that may be optimal for PV can optimize renewable energy integration, support energy resilience, amplify economic growth and job creation, and maximize land use for energy creation efficiently.  

**How is this made?** 

The data used in this map is derived from the "Global Solar Atlas 2.0," a free online tool developed and maintained by Solargis s.r.o. for the World Bank Group. The tool leverages Solargis data and is funded by the Energy Sector Management Assistance Program (ESMAP). 

Note that The Global Solar Atlas provides a preliminary assessment of photovoltaic (PV) power potential for selected locations, based on generalized theoretical conditions. The analysis assumes an optimal tilt angle for PV modules and 100% system availability, without accounting for potential downtimes. 

**How should we interpret it?** 

Within a city, variations in solar availability are typically minimal, with daily yields differing only slightly—for example, 4.5 kWh/kWp in one area versus 4.3 kWh/kWp in another. Because these differences are so small, PV siting decisions should consider other factors not reflected in solar availability maps, such as shading from nearby structures, roof orientation, and ease of access for maintenance. These practical considerations often outweigh the minor variations in solar yield, meaning that the map alone should not be the primary basis for choosing solar panel locations. 

Additionally, solar availability varies throughout the year due to changes in cloud cover, making it crucial to assess how consistent solar energy production can be across different months. Solar systems are more sustainable when availability is relatively stable year-round, with a high-to-low availability ratio below 2:1, as this ensures that the system operates efficiently most of the time. This consistency is a key factor in determining the overall effectiveness and sustainability of solar energy installations.

**Source data citation**
_“Global Solar Atlas.” n.d. https://globalsolaratlas.info/._

_Data obtained from the “Global Solar Atlas 2.0, a free, web-based application is developed and operated by the company Solargis s.r.o. on behalf of the World Bank Group, utilizing Solargis data, with funding provided by the Energy Sector Management Assistance Program (ESMAP). For additional information: https://globalsolaratlas.info_

--------

### Air Quality

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global (GL) Annual PM2.5 Grids from MODIS, MISR and SeaWiFS Aerosol Optical Depth (AOD), v4.03 (1998 – 2019) | --- | --- | [NASA SEDAC,Columbia U CIESIN](https://sedac.ciesin.columbia.edu/data/set/sdei-global-annual-gwr-pm2-5-modis-misr-seawifs-aod-v4-gl-03) | 2022 | 1998-2019 | Global | 1km |

**What is it?** 

Air quality measures the concentration of pollutants in the air that can harm human health and the environment. In this map, it measures the ground level fine particulate matter (PM) PM2.5 particles in 2019, measured as micrograms per cubic meter. According to the WHO and the United States EPA standards, PM2.5 concentrations should not exceed between 5 µg/m^3^ or 12 µg/m^3^. 

PM2.5 particles are those with a diameter of 2.5 micrometers or smaller which pose significant concern because their small size allows them to penetrate deep into the lungs or bloodstream. PM2.5 particles are commonly found in vehicle emissions, industrial activities, wildfires, and other sources of combustion. Other types of particulate matter, like PM10, include coarser particles like pollen, unpaved road dust, or sea salt. 

**Why use it?** 

Understanding concentration of air quality concerns in an urbanized region can influence the need for public health and environmental remediation efforts in specific neighborhoods. Monitoring air quality is crucial to promoting livability in urbanized regions. Particularly in Bangladesh: 

Bangladesh is the world’s most polluted country, and PM2.5 particulates shortens the average Bangladeshi resident’s life by almost 7 years. 

All 165 million Bangladeshi residents are exposed to an annual average PM 2.5 pollution level that exceeds both the WHO guideline and Bangladesh’s national standard of 15 µg/m³. 

Since 1998, PM2.5 pollution has increased by 63 percent. 

Particulate pollution is the second greatest threat to human health in Bangladesh, behind cardiovascular diseases. 

**How is this made?** 

Annual measures of air quality are done by MODIS, MISR, and SeaWiFS. The air quality is measured annually using satellite-retrieved aerosol optical depth (AOD) and accounts for daily air quality readings. Using geographically weighted regression to account for variations of data such as seasonality, the data is aggregated to a resolution of 1 km to give an annual measure of µg/m³ for the year 2019. 

**How should we interpret it?** 

The map displays the 1 km grid cells in measurements of µg/m³. As the Bangladesh national standard is 15 µg/m³, areas that exceed this number may require various air quality interventions. 

**Source data citation**
_Center For International Earth Science Information Network-CIESIN-Columbia University. 2022. “Global Annual PM2.5 Grids from MODIS, MISR and SeaWiFS Aerosol Optical Depth (AOD), 1998-2019, V4.GL.03.” Palisades, NY: NASA Socioeconomic Data and Applications Center (SEDAC). https://doi.org/10.7927/FX80-4N39._

--------

### Summer LST

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| USGS Landsat 9 Level 2, Collection 2, Tier 1 | --- | --- | [USGS](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature) | NA | 2021-Present | Global | 30m |

**What is it?** 

Summer land surface temperature (LST) refers to the temperature of the Earth's surface as measured during the summer months. Unlike air temperature, which is typically measured at about 1.5 to 2 meters above the ground, LST represents the actual temperature of the land or ground surface itself, including surfaces like soil, vegetation, and urban infrastructure. 

**Why use it?** 

Temperatures in an area are affected by many factors, such as land cover, elevation, slope, and proximity to water. Higher temperatures can generate or exacerbate negative effects related to health, social equity, and economic productivity. Typically, cities demonstrate higher temperatures than vegetated areas: construction materials, such as concrete, absorb more solar radiation; less vegetation results in less evapotranspiration; and more vehicle usage and mechanical cooling generate more heat. 

Note that it measures surface temperature rather than ambient temperature, which can differ by several degrees. Surface temperature is primarily useful for identifying hotter and cooler areas within a specific geography. 

**How is this made?** 

Data on land surface temperature is taken from June through September in 2014 to 2023 and the average value was extracted for every grid cell at a resolution of 30 meters. The product is generated from Landsat collection 2 Level 1 thermal infrared bands. 

**How should we interpret it?** 

LST is a great way to measure the impacts of human thermal comfort and heat stress. While LST is a good indicator of surface heat, it does not necessarily indicate other factors like humidity, wind, or direct sunlight. Moreover, LST may often get mistaken for measuring urban heat island effect, but it does not since urban heat island measures nighttime heat retention. However, it can give a general overview of hotter and cooler areas within a specific geography. 
**Source data citation**
_Earth Resources Observation And Science (EROS) Center. 2013. “Collection-2 Landsat 8-9 OLI (Operational Land Imager) and TIRS (Thermal Infrared Sensor) Level-2 Science Products.” U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6._

--------

### Vegetation

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Sentinel-2, Normalized Difference Vegetation Index (NDVI) | --- | --- | [European Space Agency](https://scihub.copernicus.eu/dhus/#/home) | 2020 | NA | Global | 10-20m |

**Methodology**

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

**Methodology**

Loss of forest areas and wetlands in urban catchments contributes to a reduction in green land cover. As soils are then more likely to be saturated with water, more precipitation runs off, increasing the risk of flash flooding. Halting the loss and degradation of natural systems and promoting their restoration can therefore be critical.

1 arcsecond resolution. Trees are defined as vegetation taller than 5 meters.

**Bullet notes**

- There's some method constraint about years of data differing for forest cover and deforestation. Investigate

**Source data citation**
_Hansen, M. C., P. V. Potapov, R. Moore, M. Hancher, S. A. Turubanova, A. Tyukavina, D. Thau, et al. 2013. “High-Resolution Global Maps of 21st-Century Forest Cover Change.” Science 342 (6160): 850–53. https://doi.org/10.1126/science.1244693._

## Risk Identification

--------

### Flood Events

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Active Archive of Large Flood Events | --- | --- | [Dartmouth Flood Observatory](http://floodobservatory.colorado.edu/Archives/index.html) | NA | 1985-Present | Global | NA |

**Methodology**

These events are recorded in the Dartmouth Flood Observatory’s Global Active Archive. The archive may not include all significant flood events. The death and displacement figures reflect the deaths and displacements for the entire flood extent, which may include areas greater than the city’s extent.

See Data Notes for more information on the archive and its severity classifications.'

**Source data citation**
_Brakenridge, G.R. n.d. “Global Active Archive of Large Flood Events.” Dartmouth Flood Observatory, University of Colorado. https://floodobservatory.colorado.edu/Archives/index.html._

--------

### Flooding Infrastructure Fluvial

| Dataset                             | Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
| ----------------------------------- | ----------- | ----- | ------ | ------------ | ------------- | -------- | ---------- |
| Fathom-Global 2.0 Flood Hazard Data | ---         | ---   | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 2019         | NA            | Global   | 90m        |
| OpenStreetMap                       | ---         | ---   | [OpenStreetMap](https://www.openstreetmap.org/) | NA    | NA            | Global   | NA         |

**Methodology**

Fluvial, or riverine flooding, occurs when excessive rainfall over an extended period of time causes a river to exceed its capacity. The damage from a river flood can be widespread as the overflow affects smaller rivers downstream, often causing dams and dikes to break and swamp nearby areas.

The infrastructure assets shown here are provided by OpenStreetMap. There may be other roads, health facilities, schools, fire stations and police stations that are not cataloged by OpenStreetMap.

See Data Notes for more on the Fathom dataset.

OpenStreetMap data may not include all facilities.

**Source data citation**

_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Flooding Infrastructure Pluvial

| Dataset                             | Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
| ----------------------------------- | ----------- | ----- | ------ | ------------ | ------------- | -------- | ---------- |
| Fathom-Global 2.0 Flood Hazard Data | ---         | ---   | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 2019         | NA            | Global   | 90m        |
| OpenStreetMap                       | ---         | ---   | [OpenStreetMap](https://www.openstreetmap.org/) | NA    | NA            | Global   | NA         |

**Methodology**

Pluvial, or surface water flooding, is caused when heavy rainfall creates a flood event independent of an overflowing water body. It can occur in any urban area — even higher elevation areas that lie above coastal and river floodplains.

The infrastructure assets shown here are provided by OpenStreetMap. There may be other roads, health facilities, schools, fire stations and police stations that are not cataloged by OpenStreetMap.

See Data Notes for more on the Fathom dataset.

OpenStreetMap data may not include all facilities.

**Source data citation**

_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Flooding Infrastructure Pluvial

Coastal flooding occurs when water inundates or covers normally dry coastal land as a result of high or rising tides or storm surges. Due to the effects of climate change (e.g. sea level rise and an increase in extreme weather events), damage due to coastal flooding has intensified.
The infrastructure assets shown here are provided by OpenStreetMap. There may be other roads, health facilities, schools, fire stations and police stations that are not cataloged by OpenStreetMap.

Map data from OpenStreetMap and Fathom, “Flood Hazard: Global 2.0”. See Data Notes for more on the Fathom dataset.

OpenStreetMap data may not include all facilities.

--------

### Flooding Infrastructure Combined

| Dataset                             | Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
| ----------------------------------- | ----------- | ----- | ------ | ------------ | ------------- | -------- | ---------- |
| Fathom-Global 2.0 Flood Hazard Data | ---         | ---   | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 2019         | NA            | Global   | 90m        |
| OpenStreetMap                       | ---         | ---   | [OpenStreetMap](https://www.openstreetmap.org/) | NA    | NA            | Global   | NA         |

**Methodology**

​Many urban areas experience both fluvial and pluvial floods; places near rivers are preferred settlement areas, and a predominantly sealed urban surface prevents water infiltration, facilitating surface inundation. This problem is exacerbated in cities with insufficient or non-existent sewer systems.

The infrastructure assets shown here are provided by OpenStreetMap. There may be other roads, health facilities, schools, fire stations and police stations that are not cataloged by OpenStreetMap.

See Data Notes for more on the Fathom dataset.

OpenStreetMap data may not include all facilities.

**Source data citation**

_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Flooding Built-up Fluvial

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Fathom-Global 2.0 Flood Hazard Data | --- | --- | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 2019 | NA | Global | 90m |
| World Settlement Footprint Evolution | --- | --- | [German Aerospace Center](https://download.geoservice.dlr.de/WSF_EVO/files/) | 2021 | 1985-2015 | Global | 30m |

**Methodology**

​The placement of assets in low-lying urban areas close to rivers has significantly intensified cities’ sensitivity to river floods.

footnote: Map data from DLR, 2015, and Fathom. See Data Notes for more on the Fathom 

**Source data citation**
_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_Marconcini, Mattia, Annekatrin Metz- Marconcini, Thomas Esch, and Noel Gorelick. 2021. “Understanding Current Trends in Global Urbanisation - The World Settlement Footprint Suite.” GI_Forum 2021, Volume 9, (June): 33–38. https://doi.org/10.1553/giscience2021_01_s33._

--------

### Flooding Built-up Pluvial

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Fathom-Global 2.0 Flood Hazard Data | --- | --- | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 2019 | NA | Global | 90m |
| World Settlement Footprint Evolution | --- | --- | [German Aerospace Center](https://download.geoservice.dlr.de/WSF_EVO/files/) | 2021 | 1985-2015 | Global | 30m |

**Methodology**

Tarmacked and paved surfaces, which limit water infiltration and increase the speed and amount of water running off the ground, lead to rainwater flooding in urban areas. This phenomenon is exacerbated by the alteration of natural drainage routes, resulting in reduced urban capacity for excess water.

footnote: Map data from DLR, 2015, and Fathom. See Data Notes for more on the Fathom dataset.

**Source data citation**
_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_Marconcini, Mattia, Annekatrin Metz- Marconcini, Thomas Esch, and Noel Gorelick. 2021. “Understanding Current Trends in Global Urbanisation - The World Settlement Footprint Suite.” GI_Forum 2021, Volume 9, (June): 33–38. https://doi.org/10.1553/giscience2021_01_s33._

--------

### Flooding Built-up Coastal

Coastal flooding is becoming more common in cities due to climate change and other human-related environmental impacts, such as land subsidence and sea level rise.

Map data from DLR, 2015, and Fathom. See Data Notes for more on the Fathom dataset.

--------

### Flooding Built-up Combined

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Fathom-Global 2.0 Flood Hazard Data | --- | --- | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 2019 | NA | Global | 90m |
| World Settlement Footprint Evolution | --- | --- | [German Aerospace Center](https://download.geoservice.dlr.de/WSF_EVO/files/) | 2021 | 1985-2015 | Global | 30m |

**Methodology**

Intense rainfall in urban areas can generate both pluvial flooding due to the limited capacity of drainage systems, as well as fluvial flooding caused by deluges from river channels. The concurrence of pluvial, fluvial and coastal flooding often aggravates the damage potential they individually produce.

**Source data citation**
_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_Marconcini, Mattia, Annekatrin Metz- Marconcini, Thomas Esch, and Noel Gorelick. 2021. “Understanding Current Trends in Global Urbanisation - The World Settlement Footprint Suite.” GI_Forum 2021, Volume 9, (June): 33–38. https://doi.org/10.1553/giscience2021_01_s33._

--------

### Flooding Population Fluvial

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Fathom-Global 2.0 Flood Hazard Data | --- | --- | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 
| WorldPop | --- | --- | [WorldPop](https://www.worldpop.org/) | NA | 2000-2020 | Global | 100m |

**Methodology**

Human settlements along streams and river basins are highly vulnerable to the flow of water. People are particularly sensitive to flooding in cases where population density is high, zoning regulations are absent or not enforced, flood controls are weak, and emergency response infrastructure and early warning systems are lacking.

See Data Notes for more on the Fathom dataset.

**Source data citation**
_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_Bondarenko, Maksym, David Kerr, Alessandro Sorichetta, and Andrew Tatem. 2020. “Census/Projection-Disaggregated Gridded Population Datasets for 189 Countries in 2020 Using Built-Settlement Growth Model (BSGM) Outputs.” University of Southampton. https://doi.org/10.5258/SOTON/WP00684._

--------

### Flooding Population Pluvial

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Fathom-Global 2.0 Flood Hazard Data | --- | --- | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 
| WorldPop | --- | --- | [WorldPop](https://www.worldpop.org/) | NA | 2000-2020 | Global | 100m |

**Methodology**

One consequence of increased population density in cities is an increase in impermeable surfaces, which leads to an increase in storm-water runoff.

See Data Notes for more on the Fathom dataset.

**Source data citation**

_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_Bondarenko, Maksym, David Kerr, Alessandro Sorichetta, and Andrew Tatem. 2020. “Census/Projection-Disaggregated Gridded Population Datasets for 189 Countries in 2020 Using Built-Settlement Growth Model (BSGM) Outputs.” University of Southampton. https://doi.org/10.5258/SOTON/WP00684._

--------

### Flooding Population Coastal

Coastal flooding significantly impacts coastal communities by causing displacement, property damage, and economic loss, disrupting daily life and local economies. Additionally, it exacerbates health risks, undermines infrastructure, and leads to biodiversity loss and ecosystem damage, further intensifying long-term social and environmental challenges.

Map data from WorldPop and Fathom. See Data Notes for more on the Fathom dataset.

--------

### Flooding Population Combined

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Fathom-Global 2.0 Flood Hazard Data | --- | --- | [Fathom](https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/) | 
| WorldPop | --- | --- | [WorldPop](https://www.worldpop.org/) | NA | 2000-2020 | Global | 100m |

**Methodology**

When populations are exposed, vulnerable, dense, and ill-prepared, the effects of climate change on them are exacerbated along with the increased intensity and frequency of harmful flood events.

See Data Notes for more on the Fathom dataset.

**Source data citation**
_“Fathom-Global 2.0 Flood Hazard Data.” n.d. Fathom. https://www.fathom.global/product/flood-hazard-data-maps/fathom-global/._

_Bondarenko, Maksym, David Kerr, Alessandro Sorichetta, and Andrew Tatem. 2020. “Census/Projection-Disaggregated Gridded Population Datasets for 189 Countries in 2020 Using Built-Settlement Growth Model (BSGM) Outputs.” University of Southampton. https://doi.org/10.5258/SOTON/WP00684._

--------

### Sea Level Rise

**Methodology**

In urban settings along coastlines, rising seas often exacerbate flooding, shoreline erosion, and hazards from storms. Higher sea levels mean that storm events, such as tsunamis, can be even more devastating as the baseline sea level is already higher. Climate change has been accelerating a rise in global sea levels, leading to ocean intrusion on land and aggravated coastal flood risk.

SSP2-4.5 and SSP5-8.5 are each projected scenarios of climate change. SSP2-4.5 represents a future of intermediate greenhouse gas emissions, and an estimated 2.7°C increase in global temperatures by the end of the century. SSP5-8.5 represents a future of high greenhouse gas emissions, and an estimated 4.4°C increase in global temperatures. SSP stands for Shared Socio-economic Pathway, and is used by IPCC reports to differentiate possible futures.

**Source data citation**

[Climate Central] This is changing to Fathom

--------

### Coastal Erosion

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Long-term Shoreline Changes (1984-2016) | --- | --- | [NA](https://aqua-monitor.appspot.com/?datasets=shoreline) | 2018 | 1984-2016 | Global | 500m |

**Methodology**

Coastal erosion refers to the loss or displacement of land along coastlines, owing to the action of waves, currents, tides, wind, or other forces, including human intervention. Abrupt changes in weather, sea level, salinity, or tides can result in the loss of vegetation that protects against erosive action. Erosion can be slowed by hard and soft infrastructure interventions, though in severe cases, it may require retreat.

Positive change in coastline is accretion, while negative change is erosion.

**Source data citation**

_Luijendijk, Arjen, Gerben Hagenaars, Roshanka Ranasinghe, Fedor Baart, Gennadii Donchyts, and Stefan Aarninkhof. 2018. “The State of the World’s Beaches.” Scientific Reports 8 (1): 6641. https://doi.org/10.1038/s41598-018-24630-6._

--------

### Elevation

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Forest And Buildings removed Copernicus DEM | Elevation | Meters above sea level | [Fathom](https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn) | 2023 | NA | Global | 30m |

**What is it?** 

Elevation is a measure of how many meters above sea level an area is. Elevation informs an area's vulnerability to many natural disasters. 

**Why use it?** 

The height at which infrastructure, resources, and communities sit relative to normal water levels and tides, flood waters, and storm surges and waves informs their exposure. Elevation information is critical for communities to anticipate the impacts of disasters and to prepare resilient and cost-effective response and redevelopment strategies. 

Much of Bangladesh is a low-lying delta with elevations ranging from just a few meters above sea level to below sea level in some areas. This makes it extremely vulnerable to flooding, especially during monsoon season. 

The country is prone to severe cyclones and storm surges, exacerbated by its low elevation. These events can cause disruption to services and destroy critical infrastructure. 

Many urban communities lie on the coast, which can be only a few meters above sea level or even below sea level, exposing highly dense populations to major climactic threats. 

Riverbank erosion and sediment deposition are common problems in Bangladesh. The elevation of land can change rapidly due to sediment buildup or erosion, which can undermine infrastructure and lead to the loss of valuable land. 

**How is this made?** 

Elevation data comes from Fathom's FABDEM module as well as local terrain data, creating a blended digital terrain model. The combination of FABDEM data with available LiDAR data, Fathom has elevation coverage of the entire globe at a 30-meter resolution (with finer resolution in areas with more enhanced existing data). The data is provided as meters above sea level, which is then further categorized into various increments of 160-180 meters. 

**How should we interpret it?** 

Elevation data has critical implications for resilience planning, disaster management and resource allocation. Low-lying areas closer to sea level, especially coastal areas, should be further analyzed to see the resilience of the infrastructure, withstanding disaster intervention programs, and other adaptive strategies to circumvent risks associated with flooding. 

**Source data citation**
_“FABDEM.” n.d. Fathom. https://www.fathom.global/product/fabdem/._

--------

### Slope

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Forest And Buildings removed Copernicus DEM | --- | --- | [Fathom](https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn) | 2023 | NA | Global | 30m |

**What is it?** 

Slope refers to the percentage change in elevation over a certain distance. In hilly or mountainous areas, floods can occur within minutes after heavy rains, while in flat areas, floodwaters can remain for days. 

**Why use it?** 

Considering the slope of land is important in reducing construction costs, extending services and public facilities, minimizing the risks of hazards like flooding and landslides, and mitigating the impacts of development on natural resources. 

In Bangladesh, the lack of changing slope and the majority of the land cover being low-lying poses significant risks related to flooding, drainage and water management, agriculture, and infrastructure design. Without natural drainage slopes, water accumulation can increase flood risks. This can also lead to disparate impacts on drainage and irrigation on agricultural lands, causing issues such as waterlogging and salinization, which may impact crop yield outputs. Moreover, there are current capacity constraints on existing infrastructure 

**How is this made?** 

Leverages same data suite and methods as Elevation 

**How should we interpret it?** 

Similarly to elevation, slope has significant implications toward management of resilience and infrastructure in a region. Areas with small slopes risk more prolonged and intense flooding events, slower water flow and poor drainage, widespread erosion, and sediment disposition. Areas with large slopes risk rapid erosion and impediment of infrastructural and built environment development. Moreover, high slopes can diminish transit and general accessibility of a region. 

**Source data citation**
_“FABDEM.” n.d. Fathom. https://www.fathom.global/product/fabdem/._

--------

### Landslides

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Landslide Model | --- | --- | [NASA Goddard](https://gpm.nasa.gov/applications/global-landslide-model) | 2020 | NA | Global | 1km |

**Methodology**

This indicator refers to the likelihood that a landslide will occur in a particular area based on local terrain conditions. It shows the degree to which a terrain can be affected by slope movements, i.e., an estimate of “where” landslides are likely to occur. Susceptibility does not, however, consider the temporal probability of failure (i.e., when or how frequently landslides occur), nor the magnitude of the expected landslide (i.e., how large or destructive the failure will be). ​

This map combines satellite observations of rainfall with an assessment of the underlying susceptibility of the terrain. Steep slopes are the most important factor in a landscape’s susceptibility to landslides. Others include deforestation, presence of roads, strength of the bedrock and soils, and location of fault lines.

**Source data citation**
_Stanley, Thomas, and Dalia B. Kirschbaum. 2017. “A Heuristic Approach to Global Landslide Susceptibility Mapping.” Natural Hazards 87 (1): 145–64. https://doi.org/10.1007/s11069-017-2757-y._

--------

### Earthquake Events

**Methodology**

**Source data citation**

National Geophysical Data Center / World Data Service (NGDC/WDS): NCEI/WDS Global Significant Earthquake Database. NOAA National Centers for Environmental Information. DOI:10.7289/V5TD9V7K

Note that the cited damage level is for the earthquake overall, not necessarily in the city of interest. The database defines damage levels by monetary cost: limited, < $1 million; moderate, $1–5 million; severe, $5–24 million; extreme, $25+ million.

--------

### Liquefaction

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global liquefaction susceptibility map | --- | --- | [NA](https://zenodo.org/record/2583746) | 2019 | NA | Global | 1km |

**Methodology**

While all of the city has the same likelihood of seismic activity, areas within a city will typically have differing levels of vulnerability, due to factors such as soil and building construction. Liquefaction is a phenomenon where loosely packed or waterlogged sediments, particularly beneath buildings and under structures, lose their strength in response to strong ground shaking. Liquefaction in the event of an earthquake can cause increased damages.

This map calculates the likelihood of liquefaction using a combination of indicators such as peak ground velocity, precipitation and others. Each level determines a threshold of confidence regarding the probability of liquefaction in the particular pixel area.

footnote: Map data from Zorn & Koks, 2019.

**Bullet notes**
- Note that liquefaction susceptibility can be high while the likelihood of seismic activity is low. Liquefaction susceptibility is the susceptibility in the case of a =n earthquake.

**Source data citation**
_Zorn, Conrad, and Elco Koks. 2019. “Global Liquefaction Susceptibility Map.” Zenodo. https://doi.org/10.5281/ZENODO.2583746._

--------

### Seismic Hazard

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Earthquake Model (GEM) Seismic Hazard Map | --- | --- | [Global Earthquake Model](https://maps.openquake.org/map/global-seismic-hazard-map/) | 2023 | NA | Global | 1km? |

*Note that we are now using the 2023 version as opposed to the 2018 version so we need to update the resolution and maybe other aspects*

**Methodology**

This map depicts the geographic distribution of the Peak Ground Acceleration (PGA) with a 10% probability of being exceeded in 50 years, computed for reference rock conditions (shear wave velocity of 760-800 m/s). Seismic risk in cities has increased mainly due to urbanization, poor land-use planning and construction, inadequate infrastructure and services, and environmental degradation. Urban risk predictions and expected losses from major earthquakes in the future justify proactive risk mitigation activities.

These data and map are derived from the Global Earthquake Model, which provides information on probabilistic earthquake risk; at its scale, it does not address the vulnerability to earthquakes of individual structures or sub-regions. An earthquake with moderate damage potential can cause structural damage to unreinforced masonry buildings and the movement of wood-frame houses. See https://web.archive.org/web/20120306024658/http://quake.abag.ca.gov/shaking/mmi/plaintext/ for more.

**Source data citation**
_Pagani, Marco, Julio García-Pelaez, Robin Gee, Kendra Johnson, Valerio Poggi, Michele Simionato, Richard Styron, et al. 2018. “GEM Global Seismic Hazard Map v.2023.1.” https://doi.org/10.13117/GEM-GLOBAL-SEISMIC-HAZARD-MAP-2018.1._

--------

### Seismic Risk

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Earthquake Model (GEM) Seismic Risk Map | --- | --- | [Global Earthquake Model](https://maps.openquake.org/map/global-seismic-risk-map/) | 2023 | NA | Global | Hexagonal grid of 0.30 x 0.34 decimal degrees (approximately 1,000 km2 at the equator) |

**Methodology**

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

**Methodology**

This layer visualizes an approximation of road network criticality. It highlights segments within a road network that, if blocked due to flooding or other hazards, would cause a high degree of disruption to travel across the city. Segments in red are the most critical for the overall connectivity of the city.

Note that cities vary substantially in their probability of disruption due to failure of a small number of road segments; for example, when a street network follows a grid pattern or has many alternative routes between destinations, the risk of disruption owing to the failure of key road segments is lower. In contrast, other cities have particular road segments whose failure would affect a large proportion of journeys across the city.

Map data from OpenStreetMap.

Criticality is measured by calculating *betweenness* for each segment. Betweenness for a segment is calculated by mapping the shortest path from each intersection to every other intersection, and then taking the percentage of all trips that use that segment.

**Source data citation**
_“OpenStreetMap.” n.d. OpenStreetMap. https://www.openstreetmap.org/._

--------

### Burnable

**Methodology**
This layer visualizes the burnability factor of each land cover classification, based on assigning a binned weighting factor to represent burnability of each land classification. As per Four Twenty Seven’s research and Gannon and Steinberg’s (2021) research, global trends in historical wildfire  intensity and occurrence of wildfire in each land cover classification is converted into a single burnability factor. 

footnote: © ESA Land Cover CCI 2020/ Gannon et.al 2021

**Source data citation**
[???]

--------

### Drought

**Methodology**

The Normalized Difference Moisture Index (NDMI) detects moisture content in vegetation, and is an indicator of water stress in crops. It is also used to identify vegetation in dry areas with an increased risk of combustion. This map computes NDMI over the June to September 2014-2023

NDMI measures soil moisture from a range of -1 to 1. Negative values indicates water stress, and positive values may indicate water-logging.

The stresses introduced by low soil moisture are borne by agricultural crops and biodiversity. Increased depletion of soil moisture also leads to a  higher risk of wildfire.

footnote: © ESA Land Cover CCI 2020 / Contains modified Copernicus Sentinel data (2020) processed by ESA WorldCover consortium / Gannon et al 2021

**Source data citation**
[???]

--------

### Burnt Area

**Methodology**

Map data from Zorn & Koks, 2019. ???

**Source data citation**
[???]

--------

### FWI

| Dataset |  Measurement | Units | Source | Release Year | Years of Data | Coverage | Resolution |
|---------|---------|---------|---------|---------|---------|---------|---------|
| Global Fire WEather Database | Fire Weather Index | - | NASA | 2015 | 1990-Present | Global | 0.5° latitude by 2/3° longitude |

**What is this?**

The Fire Weather Index (FWI) measures the potential for wildfire in an area at a given time, by combining measures of moisture, built-up area, and ignition spread. Areas with a higher index have a higher potential for wildfire, though the specific relationship between FWI and fire danger is highly localized; therefore values representing high fire potential must be determined locally.

**Why use it?**

Around the world, wildfires are becoming increasingly frequent and devastating due to climatic and anthropogenic drivers. Increased temperature resulting from climate change may lead to an increase in wildfire frequency and total burned area, and fire frequencies under expected conditions by 2050 are projected to increase by approximately 27% globally compared to 2000 levels.

In Bangladesh, trends like shifting cultivation (“slash and burn”) and grazing are contributing to wildfires, which not only jeopardize nearby cities by killing lives and causing pollution, but also destroy valuable forests. Understanding the FWI trends can help cities prepare for fire seasons by raising awareness on fire prevention methods and implementing emergency response systems.

footnote: Farukh, Murad A., Md A. Islam, and Hiroshi Hayasaka. 2023. “Wildland Fires in the Subtropical Hill Forests of Southeastern Bangladesh.” Atmosphere 14 (1): 97. https://doi.org/10.3390/atmos14010097.

**How is this made?**

The FWI originated from the Canadian Forest Fire Weather Index System, and our data source, the Global Fire WEather Database (GFWED), built upon this System to create a global FWI dataset. The FWI System includes three fire behavior indices that reflect the behavior of a fire if it were to start. The Initial Spread Index (ISI) represents the ability of a fire to spread immediately after ignition, with values greater than 15 considered extreme. The Buildup Index (BUI) represents the total fuel available to a fire, with values greater than 90 considered extreme. The Fire Weather Index (FWI) combines the ISI and BUI to provide an overall rating of fireline intensity in a reference fuel type and level terrain, with values greater than 30 considered extreme.

When we evaluate wildfire risk, we should be concerned about extreme values, instead of the average, because extreme values are what would trigger fires. Therefore, in the graph, the monthly FWI values are the 95th percentile of all the daily FWI values of that month. This way, the extreme values of each month are captured, and we can see which months have the highest potential for wildfire events.

footnote: Field, R. D., A. C. Spessa, N. A. Aziz, A. Camia, A. Cantin, R. Carr, W. J. de Groot, et al. 2015. “Development of a Global Fire Weather Database.” Natural Hazards and Earth System Sciences 15 (6): 1407–23. https://doi.org/10.5194/nhess-15-1407-2015.

**How should we interpret it?**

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

**What is this?**

The lightning flash rate density here refers to the mean annual flash rate density, which is the total lightning flashes per year per square kilometer. It comes from a NASA dataset called the LIS 0.1 Degree Very High Resolution Gridded Lightning Full Climatology (VHRFC) dataset, which measures the distribution and variability of total lightning occurring in the Earth's tropical and subtropical regions.

footnote: “LIS 0.1 DEGREE VERY HIGH RESOLUTION GRIDDED LIGHTNING FULL CLIMATOLOGY (VHRFC) V1.” n.d. NASA. https://cmr.earthdata.nasa.gov/search/concepts/C1979883245-GHRC_DAAC.html.

**Why use it?**

- This information can be used for severe storm detection and analysis, which can help cities prepare for and prevent potential lightning damages.
- The Khasi Hills, on the border between India and Bangladesh, is one of the lightning hotspots in Asia.
- UN data shows that Bangladesh loses 300 lives per year due to lightning strikes, a figure that is starkly higher compared to that of the United States, with less than 20 deaths per year.
- Deaths caused by lightning are rising in Bangladesh, and extreme weather caused by climate change is to blame for the increase in fatalities.

footnote: Albrecht, Rachel I., Steven J. Goodman, Dennis E. Buechler, Richard J. Blakeslee, and Hugh J. Christian. 2016. “Where Are the Lightning Hotspots on Earth?,” November. https://doi.org/10.1175/BAMS-D-14-00193.1.
footnote: “Bangladesh: Climate Change Is Increasing Lightning Deaths.” 2024. PreventionWeb. January 26, 2024. https://www.preventionweb.net/news/climate-change-increasing-lightning-deaths-bangladesh.

**How is this made?**

- The lightning flash measurements are taken by the Lightning Imaging Sensor (LIS) instrument on board the NASA Tropical Rainfall Measuring Mission (TRMM) launched in November 1997. It is designed to detect lightning from space during both day and night with storm-scale resolution. The LIS was powered off and the TRMM mission ended data collection on 8 April 2015, terminating a mission lasting a total of 17+ years.
- TRMM started its descending path to decommissioning in 2014 with several instrument outages during the period, which the dataset authors expect could introduce uncertainties on the lightning data. Therefore, 2014 and 2015 data were not included in the dataset.

footnote: Albrecht, Rachel I., Steven J. Goodman, Dennis E. Buechler, Richard J. Blakeslee, and Hugh J. Christian. 2016. “Where Are the Lightning Hotspots on Earth?,” November. https://doi.org/10.1175/BAMS-D-14-00193.1.

**How should we interpret it?**

The number of lightning flashes is only one factor in the fatalities caused by lightnings. The majority of victims of lightning are farmers, who are vulnerable to the elements as they work the fields through the rainy monsoon months in the spring and summer. Therefore, higher lightning flash rate density does not necessarily mean higher fatality rates. The vulnerability of the local population—especially outdoor workers during monsoons—plays a big part as well.

footnote: Vaidyanathan, Rajini. 2023. “Bangladesh Sees Dramatic Rise in Lightning Deaths Linked to Climate Change.” BBC, December 31, 2023. https://www.bbc.com/news/world-asia-67779223.

--------

## Climate Projections Overview

**What is this, and how is this made?**

Climate projection models are tools that scientists use to predict how the Earth's climate might change in the future. These models simulate the interactions between the atmosphere, oceans, land, and ice, taking into account factors like greenhouse gas emissions and natural climate processes. By running these models under different scenarios, scientists can estimate potential changes in temperature, precipitation, sea level, and other climate-related factors over time. This helps us understand and prepare for future climate conditions.

Because the climate is very complex, different models might emphasize various aspects of the climate system or use slightly different assumptions, so by combining them into a multi-model ensemble, scientists can average out individual biases and gain a more robust and reliable prediction of future climate changes. This approach also helps identify where models agree or disagree, improving confidence in the results.

The climate projections in this analysis are directly adapted from the Climate Change Knowledge Portal (CCKP), which computes a range of climate indicators using median values of multi-model ensembles derived from the sixth phase of the Coupled Model Intercomparison Project (CMIP6). Up to 31 CMIP6 models are used in the CCKP-CMIP6 collection. CCKP defines the 20-year window of 1995-2014 as the reference period, and any future projections are compared against the climate condition during this reference period, so that we can gauge the magnitude of climatic changes. The future period used in this analysis is 2024-2100.

Moreover, SSP scenarios, or Shared Socioeconomic Pathways, are a set of narratives that describe different possible futures based on varying levels of social, economic, and environmental development. These scenarios are used in climate modeling to explore how different societal choices might impact greenhouse gas emissions and, consequently, climate change. 

To disentangle the deep uncertainties embedded in climate models and to effectively inform decision-making on adaptation strategies, this analysis presents climate projections for X Shared Socioeconomic Pathways (SSPs): [TBD], each with its corresponding levels of designated Radiative Forcing (W/m2) by 2100 (radiative forcing is a measure of how much the Earth's energy balance is changed by factors like greenhouse gases, aerosols, or changes in solar energy).

**Why use it?**

Bangladesh is particularly vulnerable to climate change due to its low-lying geography, dense population, and reliance on agriculture. The country faces increased risks of severe flooding, stronger cyclones, rising sea levels, and more intense heatwaves. These changes threaten homes, crops, and livelihoods, especially in coastal and rural areas. Climate change also exacerbates existing challenges like poverty and food security, making it crucial for Bangladesh to prepare and adapt to these growing threats.

The climate projections can help predict future risks like flooding, heatwaves, and sea-level rise. By understanding these potential changes, cities can make better decisions to protect communities, infrastructure, and livelihoods, ensuring a safer and more resilient future for the residents.

**How should we interpret it?**

Climate model projections are valuable tools for understanding how climate change could impact cities, but they come with some caveats. These models are based on assumptions and scenarios that may not perfectly predict the future, so there's some uncertainty in the results. They also operate on large scales, so local factors unique to a city might not be fully captured. To help overcome some of the limitations, we include more detailed versions of the climate projection graphs that paint a fuller picture of the full range of model predictions, so that cities have a more comprehensive understanding of the potential hazards they might confront in the upcoming decades. Whenever possible, the climate projections should be used alongside other local data and expert advice when planning for climate impacts.

This analysis focuses on indicators related to temperature and precipitation to gain a rough understanding of possible changes in future heat, flood, and cold spell hazards. The following part explains each indicator in greater detail.

footnote: CCKP Metadata.

--------

### Mean temperature and maximum of daily max-temperature

**What is this?**

Mean temperature refers the average mean temperature over a year. The daily max-temperature refers to the maximum single day maximum temperature over a year.

**Why use it?**

Temperature increases of up to 1.5 degrees could lead to a variety of consequences with regards to health, productivity, and natural hazards. For urban residents, higher temperatures could mean more incidents of heat-related illnesses, such as heat exhaustion, heat stroke, cardiovascular and kidney diseases, and even death. Rising temperatures could also worsen air pollution by increasing ground-level ozone smog, which is created when pollution from cars, factories, and other sources reacts to sunlight and heat. Furthermore, warmer temperatures could be linked to projected precipitation increase because the Clausius-Clapeyron-Relationship dictates that for every 1ºC of increased air temperature, that air’s potential to carry moisture increases by 7%. Thus, the warmer the air, the more moisture it “can” carry, and therefore if rain were to form, much more water could be tapped into. 

Importantly, mean temperature statistics do not necessarily capture seasonal differences or extreme scenarios. The rise in summer temperatures could exceed the projected average increase, exacerbating or prolonging severe weather conditions that pose a significant threat to people’s lives and livelihoods.

### Hot days and tropical nights

**What is this?**

The radial bar chart indicating the hot day/tropical night risk category of each month. The risk classes are: 0 - no condition met, 1 - 30°C days and 20°C nights, 2 - 35°C days and 23°C nights, 3 - 40°C days and 26°C nights, and 4 - 45°C days and 29°C nights.

**Why use it?**

More frequent hot days can lead to heat stress, increased health risks, and higher energy demand for cooling. Understanding future trends helps cities plan for heatwaves and protect vulnerable populations.

An increase in tropical nights (nights that remain uncomfortably warm) can disrupt sleep and exacerbate health issues. It can also strain energy resources as people use more cooling at night.

### Warm Spell Duration Index

**What is this?**

Warm Spell Duration Index (WSDI) is the total number of days in a year that are part of a heatwave of 6 days or longer, when the daily maximum temperature is higher than in 90% of days in the reference period 1995-2014.

**Why use it?**

WSDI is an important measure of heatwaves, an increasingly common phenomenon in Bangladesh and around the world. Heatwaves not only pose a direct threat to urban areas by harming residents and industries, especially vulnerable populations, but also jeopardize people’s basic needs by undermining agricultural productivity and water supply in more rural areas, resulting in ripple effects like accelerating migration to urban areas and intensifying resource shortage.

### Cold Spell Duration Index

**What is this?**

Cold Spell Duration Index (CSDI) is the total number of days in a year that are part of a cold spell of 6 days or longer, when the daily minimum temperature is lower than in 90% of days in the reference period 1995-2014.

**Why use it?**

Longer cold spells can increase the risk of cold-related illnesses and mortality, especially for vulnerable populations like the elderly and those with pre-existing health conditions. Cold spells can also lead to infrastructure issues, damage crops, and affect food supply and livelihoods.

### Days with precipitation >20mm and >50mm

**What is this?**

These indicators refer to the average count of days in a year with at least 20mm and 50mm of precipitation.

**Why use it?**

The threshold for heavy precipitation can vary depending on local conditions and the specific impacts being assessed, but 50 millimeters is generally a good benchmark for significant rainfall events that can lead to flooding and other impacts in Bangladesh. As climate impacts are often convoluted and non-linear, it is difficult to speculate the reasons or driving forces behind the projection results. More detailed or localized assessments and modeling would be needed to understand, for example, the reason why precipitation increases in one scenario and decreases in another.

### Annual precipitation amount during wettest days

**What is this?**

This indicator refers to the annual sum of precipitation when the daily precipitation rate exceeds the local 95th percentile of daily precipitation intensity. In other words, it is the total precipitation amount on the 5% wettest days of a year.

**Why use it?**

Bangladesh has been significantly affected by extreme precipitation, leading to frequent and severe flooding, particularly during the monsoon season. However, it is important to understand not just the fact that precipitation patterns could change due to climate change, but also how much they might change, so that cities can design adaptive strategies at the right scale.

Moreover, although weather patterns are becoming more erratic globally, the local climate impacts can be less straightforward. Therefore, extreme precipitation projections can play a crucial role in assessing future risks on the city level.

### Change in annual exceedance probability of largest 5-day cumulative precipitation

**What is this?**

Extreme precipitation events are often characterized by return periods: for example, an event with a 20-year return period has a 5% probability of occurring in any given year. In simple terms, this indicator describes how much more likely an extreme precipitation event of a certain return is expected to occur in the future. For instance, if a 50-year rainfall event today is projected to become a 25-year event in 2100, the change in annual exceedance probability is 2, because it will be twice as likely to occur.

**Why use it?**

When it comes to precipitation impacts, the extreme events often cause much more harm than the aggregate precipitation amount. In Bangladesh, in particular, extreme rainfalls during monsoon seasons frequently displace communities, strain infrastructure, and exacerbate existing vulnerabilities in the population. As climate change make extreme events more likely to occur in certain places, it is critical to update the expectation for these “rare” events and prepare early warning systems and emergency responses adequately.
