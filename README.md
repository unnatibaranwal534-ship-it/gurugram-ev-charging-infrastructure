# Gurugram | EV Charging Infrastructure Assessment & Spatial Gap Analysis

An interactive Web GIS project developed to assess the spatial distribution and accessibility of EV charging infrastructure across Gurugram, Haryana, and identify potential locations for future charging infrastructure development.

## Dashboard Preview

![Gurugram EV Dashboard](ev-dashboard-overview.png)

## Project Overview

The project integrates EV charging station records with residential, commercial, parking and electrical infrastructure datasets to explore spatial accessibility and potential infrastructure gaps.

A Leaflet-based interactive Web GIS dashboard enables users to explore existing charging stations, ward-level characteristics, infrastructure distribution and shortlisted candidate locations.

## Objectives

- Examine the spatial distribution of existing EV charging stations.
- Assess proximity and accessibility to existing charging infrastructure.
- Explore ward-level residential and commercial activity patterns.
- Identify potential infrastructure gaps.
- Shortlist candidate locations for further investigation.
- Develop an interactive Web GIS dashboard for spatial exploration.

## Data Sources

| Dataset | Source |
|---|---|
| EV charging stations | Haryana EV Charging Registry |
| Residential and commercial facilities | OpenStreetMap |
| Parking facilities | OpenStreetMap |
| Transformers and substations | OpenStreetMap |
| Ward boundaries | Administrative GIS data |
| Electricity distribution context | DHBVN |

## Methodology

1. Data collection and preprocessing using Python.
2. Spatial data extraction and integration using GeoPandas and Pyrosm.
3. Ward-level infrastructure aggregation and density calculations.
4. Exploratory K-Means clustering to identify urban activity profiles.
5. Spatial proximity analysis of parking facilities and existing EV stations.
6. Preliminary candidate-site screening using spatial criteria.
7. Interactive Web GIS dashboard development using Leaflet.js.

## Key Results

- **166** EV charging registry records within Gurugram district.
- **28** ward polygons used for ward-level analysis.
- **99** mapped parking features within the ward study area.
- **9** preliminary candidate locations shortlisted.
- **5** priority candidate sites.
- **4** secondary candidate sites.

Candidate locations are preliminary screening outputs and require field verification, parking-access assessment and electrical feasibility evaluation before implementation.

## Dashboard Features

- Interactive ward boundaries and infrastructure layers.
- Existing EV charging station visualisation.
- Priority and secondary candidate site mapping.
- Search functionality for candidate IDs EV-01 to EV-09.
- Ward-level information panels.
- Infrastructure summary charts.
- Esri World Street Map and Satellite Imagery basemaps.

## Technologies Used

**Programming and Analysis:** Python, Pandas, NumPy, GeoPandas, Pyrosm, Scikit-learn

**Web GIS:** Leaflet.js, HTML, CSS, JavaScript, GeoJSON

**Mapping:** Esri World Street Map and Esri World Imagery

**Development Environment:** Jupyter Notebook, Visual Studio Code

## Limitations

- EV registry records do not necessarily represent currently operational stations.
- OpenStreetMap features may be incomplete or outdated.
- Proximity distances are straight-line distances, not road-network travel distances.
- Candidate locations are not confirmed installation sites.
- Electrical infrastructure proximity does not establish available grid capacity.
- K-Means clusters represent exploratory urban activity profiles, not predicted EV demand.

## Project Status

Interactive Web GIS dashboard developed. Further validation and refinement are ongoing.

---

**Developed as part of MSc Geoinformatics**

TERI School of Advanced Studies, New Delhi
