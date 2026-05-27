# Brampton Recreational Facility Access Analysis

**Tools:** QGIS, Python, StatsCan 2021 Census, Census Mapper, City of Brampton Open Data  
---

## Project Overview

This project conducts a GIS-based spatial analysis of recreation facility access across the City of Brampton, showing which neighbourhoods are underserved (based on proximity to facilities and demographic need). The analysis uses 2021 Statistics Canada Census data at the Dissemination Area (DA) level overlaid with City of Brampton recreation facility locations.

The goal mirrors the analytical work performed by municipal recreation planning teams — combining facility proximity scores with population need indicators to support evidence-based planning decisions.

---

## Methodology

**Data Sources**
- City of Brampton recreation facility locations (City of Brampton Open Data Portal)
- 2021 Census DA boundary files and demographic data (Statistics Canada / Census Mapper)
- Brampton neighbourhood boundary files (City of Brampton Open Data Portal)

**Analysis Steps**
1. Loaded all City of Brampton recreation facilities as point features
2. Generated 1.5km service radius buffers around each facility, the standard municipal planning threshold for walkable access
3. Calculated DA centroids and measured distance from each centroid to the nearest recreation facility using hub line analysis
4. Joined StatsCan 2021 Census demographic data to DA polygons including population density, youth population (0-14), senior population (65+), and median household income
5. Calculated a composite NeedScore combining facility distance with demographic need indicators
6. Produced a choropleth map colouring each DA by priority score — red indicating highest need for intervention

---

## Maps and Findings

### Map 1 — Service Coverage Overview
![Service Coverage](Brampton%20Rec%20Centre%20Project/Rec%20Project/01_service_coverage.png)

This map shows all City of Brampton recreation facilities with 1.5km walkable service radius circles. DAs falling outside these circles have no facility within comfortable walking or cycling distance. The map reveals clear coverage gaps in the northern and western portions of Brampton where newer residential development has outpaced facility infrastructure investment.

---

### Map 2 — NeedScore Priority Map
![NeedScore Priority Map](Brampton%20Rec%20Centre%20Project/Rec%20Project/02_needscore_priority.png)

This is the main analytical point. Each Dissemination Area (DA) is coloured by its 'NeedScore', which is a combination of distance to nearest facility and demographic need based on youth population, senior population, and median income. Darker red indicates highest priority for recreation planning intervention. The concentration of high-priority DAs in the outer edges of the city reflects both geographic distance from existing facilities and higher proportions of youth and lower-income households who are likely to rely heavily on municipal recreation services.

---

### Map 3 — Hub Distance Analysis
![Hub Distance Analysis](Brampton%20Rec%20Centre%20Project/Rec%20Project/03_hub_distance.png)

Hub lines connect each DA centroid to its nearest recreation facility, with line length representing travel distance. This visualization makes the access a lot clearer, as DAs in the outer neighbourhoods have significantly longer hub lines than those in the central city, showing that residents in these areas face significant barriers to facility access.

---

### Map 4 — Full Combined Analysis
![Full Analysis](Brampton%20Rec%20Centre%20Project/Rec%20Project/04_full_analysis.png)

The combined view overlays all analytical layers, Including the service radius, hub lines, DA centroids, NeedScore colouring (red meaning the least supported), and facility locations. This provides a comprehensive picture of recreation access across Brampton.

---

## Key Findings

- A large number of Brampton DAs fall outside the 1.5km walkable service threshold, concentrated in newer residential developments in the north and west
- High-priority DAs tend to have above-average youth populations, meaning the residents most likely to rely on walking or cycling to access recreation are disproportionately affected by access gaps
- It's worth nothing that proximity isn't the end all be all, as a DA may have one facility within range but that facility may not offer the specific programs or amenities residents need. This gap is particularly significant for youth who want to walk or bike independently. Unlike adults with cars who can travel to alternative facilities across the city, their younger counterparts are often constrained to what is reachable on foot, bike or transit. A single nearby facility offering limited programming represents a barrier to participation for this demographic.

---

## Recommendations

1. Consider partnership with surrounding schools and community spaces in the top 3 priority DA clusters
2. Evaluate existing facility program offerings in high-proximity but high NeedScore areas to assess whether the issue is access or amenity fit
3. Create active transportation infrastructure (bike lanes, safe walking routes, etc) towards recreation facilities to reduce effective travel distance for youth

---

## Final Words

To show the real human impact of this analysis, consider residents living near Heritage Road on the southeast side of Brampton. For these residents, Cassie Campbell Community Centre is the nearest recreation facility, just under a 10 minute drive. 
That might sound reasonable, but for a youth who do not have access to a car, the same trip takes over an hour on foot and approaches two hours by transit. This is supported by real data and the struggles of Brampton youth who depend on active transportation to access municipal recreation.

Thank you for reading about my first GIS analysis project!

