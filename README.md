# Maritime Traffic and Environmental Dynamics in Southwest Greenland

**Geomatics Case Study | Maritime GIS · Spatial Statistics · Arctic Environment**

## Project Overview

This project investigates the spatial and temporal organization of maritime traffic along the southwestern coast of Greenland, with attention to fishing activity, maritime connectivity and marine environmental conditions.

The study is situated within the broader context of Arctic environmental change, fisheries, mineral resource development and the evolving strategic importance of Greenland.

The project combines Geographic Information Systems (GIS), Automatic Identification System (AIS) observations, marine environmental datasets and statistical modelling to explore the relationship between maritime activities and their geographical environment.

## Research Objectives

- Characterize the composition and spatial organization of maritime traffic.
- Investigate temporal variations in vessel presence and activity.
- Examine the spatial relationship between fishing vessels and established fishing zones.
- Explore regional and international port connectivity.
- Investigate associations between fishing-vessel occurrence and marine environmental conditions.
- Interpret maritime activity within the broader economic and environmental context of Southwest Greenland.

## Study Area

![Study area – Southwest Greenland](figures/study_area.png)

*Figure 1. Geographical extent of the study area.*



The primary study area extends along the southwestern coast of Greenland, approximately from the Arctic Circle to Cape Farewell.

The port connectivity component adopts a broader geographical scope to examine connections between Greenlandic and international ports.

## Data Sources

| Dataset | Source | Analytical purpose |
|---|---|---|
| AIS vessel observations | MarineTraffic / Kpler | Maritime traffic and vessel presence analysis |
| Sea-ice concentration | Copernicus Marine Service | Sea-ice edge identification and proximity analysis |
| Bathymetry | GEBCO | Seafloor depth characterization |
| Bottom-water potential temperature | Copernicus Marine Service | Marine environmental characterization |
| Fisheries catch statistics | Northwest Atlantic Fisheries Organization (NAFO) | Contextual comparison with reported fishing activity |

## Methodology

![Study area – Southwest Greenland](figures/greenland-methodology.png)


### Part I — Maritime Traffic and Spatial Organization

The first component focuses on the spatial and temporal characterization of maritime activities using AIS observations and GIS-based analytical methods.

The workflow includes:

- Cleaning, standardization and integration of AIS records.
- Coordinate transformation to a polar stereographic projection (EPSG:3413).
- Spatial filtering and port-buffer analysis.
- Exploratory spatial-density mapping.
- Spatial aggregation using a 30-km hexagonal grid.
- Temporal aggregation into fortnightly observation periods.
- Deduplication of vessel observations to distinguish unique vessel presence from repeated AIS records.
- Spatial intersection with fishing-zone polygons.
- Analysis of vessel categories, flag states and vessel–port associations.
- Cartographic visualization of spatial and temporal patterns.

Particular attention was paid to the distinction between AIS observation density, unique vessel presence and actual vessel movements, considering the limitations of temporally sampled AIS data.

### Part II — Environmental Factors Associated with Fishing-Vessel Occurrence

The second component extends the maritime analysis through the integration of three marine environmental variables:

- Distance from the 15% sea-ice concentration edge.
- Bathymetric depth.
- Modelled bottom-water potential temperature.

Environmental variables were summarized within a common spatial and temporal analytical framework.

Binomial logistic regression was used to investigate associations between fishing-vessel occurrence and environmental conditions while accounting for temporal variation.

The statistical workflow includes:

- Environmental variable extraction and spatial integration.
- Construction of a grid-by-time analytical panel.
- Exploratory descriptive statistics.
- Univariate and multivariable logistic regression.
- Assessment of alternative model specifications.
- Cluster-robust standard errors to account for repeated observations within spatial units.
- Interpretation of adjusted odds ratios and confidence intervals.

The analytical approach distinguishes statistical associations from causal relationships and considers the limitations of AIS observations as indicators of fishing activity.

![Study area – Southwest Greenland](figures/sea_ice_dynamics.png)

*Figure 2. Sea-ice edge dynamics along Southwest Greenland for three selected fortnights between March and June 2026. Sea-ice concentration is classified using a 15% threshold, corresponding to the ice-edge definition adopted in the environmental analysis. The maps are derived independently of AIS observations and illustrate the environmental preprocessing methodology.*


![Study area – Southwest Greenland](figures/bathymetry.png)

*Figure 5. Bathymetry along Southwest Greenland.*



![Study area - Southwest Greenland](figures/bottom_temp_dynamics.png)

*Figure 6. Fortnightly median bottom-water potential temperature along Southwest Greenland for three selected periods between March and June 2026.*


The maps above illustrate the marine environmental datasets used in the analysis, including sea-ice concentration, bathymetry and modelled bottom-water potential temperature.

Environmental conditions are presented independently of AIS observations. These illustrations provide geographical and environmental context for the methodology without disclosing maritime traffic data or AIS-derived analytical results.

Data sources: Copernicus Marine Service and GEBCO

## Tools and Technologies

- **QGIS:** Spatial processing, vector and raster analysis, spatial joins, grid construction and cartographic visualization.
- **Python:** Data preparation, statistical analysis and visualization.
- **pandas / GeoPandas:** Tabular and geospatial data manipulation.
- **statsmodels:** Statistical modelling and inference.
- **Matplotlib:** Scientific visualization.
- **Google Colab:** Exploratory computational environment.

## Analytical Scope and Outcomes

The project demonstrates how maritime observations and marine environmental datasets can be integrated within a common GIS framework to investigate Arctic maritime dynamics.

The completed study includes thematic cartography, spatial-temporal analysis, fisheries comparisons, port connectivity analysis and multivariable environmental modelling.

The methodology is relevant to marine spatial planning, fisheries monitoring, maritime intelligence and environmental assessment.

## Methodological Limitations

- Temporally sampled AIS observations do not represent continuous vessel trajectories.
- Recorded vessel presence does not necessarily indicate active fishing.
- AIS observations cannot directly identify catch composition.
- Environmental associations do not establish causality.
- Statistical interpretation must consider sampling limitations and repeated spatial observations.

## Data Licensing and Availability

AIS observations used in this project were obtained from MarineTraffic / Kpler and are subject to commercial data licensing and redistribution restrictions.

This public repository therefore presents only the project objectives, analytical methodology, technical approach and independently sourced illustrative material.

The original AIS dataset, AIS-derived maps, statistical results, computational notebooks and complete analytical reports are not publicly distributed.

The full project is retained privately. Any further disclosure is subject to applicable data licensing conditions and permissions.

## Project Context

Academic geomatics project combining applied GIS, maritime spatial analysis, environmental data integration and statistical modelling.
