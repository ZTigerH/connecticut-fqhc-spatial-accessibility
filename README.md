# Healthcare Facility Accessibility: Network vs. Euclidean Spatial Analysis

An **ArcGIS Pro** spatial analysis and cartographic project evaluating geographic access to Federally Qualified Health Centers (FQHCs) across Connecticut using **U.S. Census American Community Survey (ACS)** demographic data and **TIGER/Line road network** datasets.

---

## Project Overview & Methodology

Straight-line (Euclidean) buffers often overestimate real-world service coverage by ignoring street connectivity and physical barriers. Using **ArcGIS Pro**, this analysis compares **1-mile Euclidean buffers** against **1-mile road-network service areas** around FQHC facilities to quantify true transit and pedestrian accessibility across vulnerable census tracts.

* **Tools:** `ArcGIS Pro` • `Network Analyst` • `Spatial Joins & Buffering` • `Cartographic Layout Design`
* **Data Sources:** 2017 U.S. Census American Community Survey (ACS) tract-level demographics, Federally Qualified Health Center (FQHC) locations, and U.S. Census TIGER/Line road network data (via CEHI).

---

## Key Quantitative Findings (1-Mile Service Coverage)

Comparing straight-line distance against actual road-network travel distance reveals substantial drops in estimated population coverage across every demographic group analyzed:

| Population Group | Total Population | Within 1 Mile (Euclidean) | Euclidean % | Within 1 Mile (Networked) | Networked % | Coverage Drop |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Below Poverty Line** | 350,783 | 189,206 | 53.90% | 157,151 | 44.80% | **-9.10%** |
| **Foreign-Born Residents** | 511,893 | 215,756 | 42.15% | 163,715 | 31.98% | **-10.17%** |
| **Employed Population** | 1,805,086 | 475,815 | 26.36% | 346,981 | 19.22% | **-7.14%** |
| **Bachelor's Degree or Higher** | 532,055 | 98,984 | 18.86% | 65,810 | 12.37% | **-6.49%** |

---

## Cartographic Deliverables

### 1. Socioeconomic Disparities & FQHC Distribution
Choropleth mapping of population below the poverty line by census tract overlaid with FQHC clinic locations to identify high-need service gaps.

![Equity in Healthcare: Below Poverty Census Tracts and FQHC Sites](images/poverty-fqhc-map.png)

### 2. Foreign-Born Population Distribution & Clinic Proximity
Spatial distribution of Connecticut's foreign-born communities relative to existing FQHC infrastructure.

![Equity in Diversity: Foreign-Born Communities and FQHC Sites](images/foreign-born-fqhc-map.png)

### 3. 1-Mile Euclidean vs. Network Buffer Comparison
Side-by-side spatial comparison illustrating how road-network routing constrains real-world 1-mile service areas compared to circular Euclidean buffers.

![Health Reach: 1-Mile Buffer Zones around FQHCs](images/network-vs-euclidean-buffers.png)


