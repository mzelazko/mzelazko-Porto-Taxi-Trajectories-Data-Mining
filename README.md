# Porto taxi trajectory analysis

This project works with the **Taxi Service Trajectory** dataset from the **ECML/PKDD 2015** prediction challenge: GPS-based taxi trips in **Porto, Portugal**. The goal is to extract **business-relevant insights** from real movement data.

The full analysis is in the notebook `Porto_analysis.ipynb`. This README follows the **same section structure** as the notebook. But it contains only the outputs.

## Table of Contents

- [Introduction](#introduction)
- [Information About Taxi Trajectory Dataset](#information-about-taxi-trajectory-dataset)
- [Porto City](#porto-city)
- [Downloading and Preprocessing Data](#downloading-and-preprocessing-data)
- [Basic Visualizations](#basic-visualizations)
- [Basic Statistics](#basic-statistics)
- [Trip Distribution Throught the Year](#trip-distribution-throught-the-year)
- [Find Best Spots for New Taxi Stands](#find-best-spots-for-new-taxi-stands)
- [Region Divison of Porto](#region-divison-of-porto)
- [Case Study: Primavera Sound Festival](#case-study-primavera-sound-festival)

---

## Introduction

The main task of this project is to find insights that create business value.

---

## Information About Taxi Trajectory Dataset

![](plots/taxi_trajectories.png)

### Original Purpose of this Dataset

This dataset was used for predicting time of the trip and final destination, based on the initial trajectory. This was relevant at 2014/15, because taxi systems then only stored information on its current trip history, without the destination. Predictive model like this could allow dispatch center to assign new trips based on the predictions. Modern day systems specify much more information than this dataset provides, including the destination, which makes this challenge outdated.

However, this dataset still allows for infering other conclusions, which can provide useful bussiness value.

### External Sources

Dataset website:
https://archive.ics.uci.edu/dataset/339/taxi+service+trajectory+prediction+challenge+ecml+pkdd+2015

Challenge websites:

- https://web.archive.org/web/20200219181832/http://www.geolink.pt/ecmlpkdd2015-challenge/dataset.html
- https://www.kaggle.com/competitions/pkdd-15-predict-taxi-service-trajectory-i
- https://www.kaggle.com/competitions/pkdd-15-taxi-trip-time-prediction-ii

### Fields of the Dataset

| Field | Type | Description |
|-------|------|-------------|
| **TRIP_ID** | String | Unique trip identifier |
| **CALL_TYPE** | Char | How the trip was requested: 'A' = central dispatch, 'B' = taxi stand, 'C' = street hail |
| **ORIGIN_CALL** | Integer | Customer phone ID (only if CALL_TYPE='A', else NULL) |
| **ORIGIN_STAND** | Integer | Taxi stand ID (only if CALL_TYPE='B', else NULL) |
| **TAXI_ID** | Integer | Driver identifier |
| **TIMESTAMP** | Integer | Trip start time (Unix seconds) |
| **DAYTYPE** | Char | Day category: 'A' = normal, 'B' = holiday/special, 'C' = day before B. |
| **MISSING_DATA** | Boolean | TRUE if GPS coordinates are incomplete |
| **POLYLINE** | String | GPS trajectory as [[lon, lat], ...] in WGS84; sampled every 15s. First point = origin, last = destination |

### Privacy Concerns

This dataset is pseudonymous. It uses **ORIGIN_CALL** field, that identifies caller with ID. Two problems arise from this:

- pseudonymous data have to comply with GDPR laws
- there are known ways to de-pseudonymize this kind of data using very little information about someone's time and place of beeing
  - Anthony Tockar showed it by cross-referencing taxi trajectories and paparazzi photos with timestamps https://perma.cc/5LZG-YZM8
  - Yves-Alexandre de Montjoye et al. showed that in a mobile phone dataset containing 1.5 million users' locations over 15 months, recorded hourly at cell-tower precision, only 4 location-time pairs are needed to uniquely identify 95% of individuals https://pubmed.ncbi.nlm.nih.gov/23524645/

This dataset was published before GDPR law was created, and probably wouldn't it be possible to publish it now. Processing it should comply with GDPR.

The dataset is available online on respectible websites as [UC Irvine](https://archive.ics.uci.edu/dataset/339/taxi+service+trajectory+prediction+challenge+ecml+pkdd+2015), and [Kaggle officiall challenge](https://www.kaggle.com/competitions/pkdd-15-taxi-trip-time-prediction-ii/data). So one can assume that research on this dataset that does not try to identify individuals is acceptable.

### General Facts That Impact Porto's Number of Taxi Trips

- topography (steep terrain - approx. 170m height change in short distance)
- meteorological volatility
- transportation hubs
  - Francisco Sá Carneiro Airport
  - Campanhã Train Station: The main intercity railway station (located in the east). It acts as a massive generator of taxi demand, especially on Friday evenings and Sunday nights when students and professionals travel across the country.
  - São Bento Station: The central, historic train station handling local commuter trains.

---

## Porto City

The administrative boundary of Porto was fetched with **OSMnx** and drawn on an **interactive map**. A second map places **major POIs** (transport, hospitals, stadium, park, nightlife, shopping).

| Map | Description |
|-----|-------------|
| ![Official Porto administrative boundary](plots/porto_boundries.png) | Official boundary of *Município do Porto* from OSMnx. |
| ![Porto POIs and hubs](plots/porto_hotpoints.png) | Reference locations (airport, stations, hospitals, venues, etc.). |

---

## Downloading and Preprocessing Data

**Ingestion:** The data was taken from the **UCI** archive (published challenge zip).

**Types:** Columns were transformed to the correct types, e.g. **`CALL_TYPE`** to **`category`**, **`TAXI_ID`** to **`category`**, **`ORIGIN_CALL`** / **`ORIGIN_STAND`** to nullable integers, and **`TIMESTAMP`** from Unix seconds to **`datetime`**.

**POLYLINE:** The column was checked for **data quality** by verifying that each string has the expected **list-of-points** shape (**regex** on the text). **Very short** polylines were removed (minimum 5 location points). 

**Duplicate `TRIP_ID`** rows were dropped so each trip appears once.

**MISSING_DATA:** Rows with **`MISSING_DATA == True`** were removed; the column was then dropped.

**DAY_TYPE:** Because the raw field separate holidays incorrectly (stated by the authors of the dataset), **`DAY_TYPE`** was **recomputed** from each trip’s date using **Portuguese public holidays** for **Porto** (**normal** / **holiday** / **day before holiday**).

### Feature extraction

New columns were created: **`HOUR`**, **`WEEK_DAY`**, **`TRIP_DURATION`** (from the polyline and the **15 s** sampling step), **`START_LON`**, **`START_LAT`**, **`END_LON`**, **`END_LAT`** (first and last coordinate pair on the path).


---

## Basic Visualizations

Core **spatial and behavioral** views: 2D density of trip **end points**, an **hourly heatmap animation** for a chosen day, **stacked demand by hour and call type**, **weekday/month** volumes, **trip-duration** distribution (short trips), **stand workload** and **fleet/caller** distributions, **rank–frequency** of callers, and a **sample of polylines** on a dark basemap.

| Figure | Description |
|--------|-------------|
| ![Taxi trip end points (log density)](plots/end_points_density.png) | 2D histogram of end coordinates. |
| ![Hourly demand heatmap (single day)](plots/hourly_demand_heatmap.png) | Interactive **time-varying heatmap** of pickup locations by hour (screenshot). |
| ![Hourly demand by call type](plots/hourly_demand_by_call_type.png) | Stacked bars: hour × dispatch / stand / street hail. |
| ![Trips by weekday](plots/trips_by_weekday.png) | Bar chart of total trips per weekday. |
| ![Trips by month](plots/trips_by_month.png) | Bar chart of total trips per calendar month. |
| ![Trip duration under 60 minutes](plots/trip_duration_under_60min.png) | Histogram of short-trip durations. |
| ![Taxi stand workload](plots/taxi_stand_workload.png) | Top stands by volume and distribution of volume across stands. |
| ![Fleet workload](plots/fleet_workload.png) | Histogram of trips per taxi. |
| ![Caller concentration](plots/caller_concentration.png) | Bar and histogram views of repeat callers (excluding the dominant ID). |
| ![Rank–frequency of callers](plots/caller_rank_frequency.png) | Log–log rank vs frequency. |
| ![Sample trajectories](plots/sample_trajectories.png) | Five sampled paths (screenshot). |

---

## Basic Statistics


```text
Total trips: 1,658,552

--- DATASET TIMEFRAME ---
First trip: 2013-07-01 00:00:53
Last trip:  2014-06-30 23:57:06
Total days: 364 days

--- LENGTH OF TRIPS ---
Minimum (Min):     1.25 min
1st Quartile:      7.25 min
Median:           10.50 min
Average:          12.56 min
3rd Quartile:     15.00 min
Maximum (Max):   970.25 min

Outlier trips (> Q3 + 1.5 * IQR): 76604 (4.6%)

--- TAXI DRIVERS ---
Total drivers: 441
Concentration: Top 20% handle 31.3% of load
Minimum (Min):          0
1st Quartile:      2647.2
Median:            3661.0
Average:           3760.9
3rd Quartile:      4880.5
Maximum (Max):       7596
---------------------------------------

--- CALLERS (DISPATCH) ---
Total unique callers: 56,804
Retention rate: 50.8% (Repeat customers)
Minimum (Min):          1
1st Quartile:         1.0
Median:               2.0
Average:             6.36
3rd Quartile:         4.0
Maximum (Max):      57020
---------------------------------------

--- TAXI STANDS ---
Total active stands: 63
Market share: Stand #15 handles 9.9%
Minimum (Min):          6
1st Quartile:      2927.0
Median:            8128.0
Average:          12786.5
3rd Quartile:     16853.0
Maximum (Max):      79418
---------------------------------------

--- CALL-TYPE DISTRIBUTION ---
            count  percent
CALL_TYPE                 
A          361238    21.78
B          805551    48.57
C          491763    29.65

Peak hour: 9:00 (95,940 trips)
Trough hour: 2:00 (47,131 trips)
Peak-to-trough ratio: 2.0x

               TRIP_DURATION      HOUR  WEEK_DAY  ORIGIN_CALL   TAXI_ID
TRIP_DURATION       1.000000  0.032535 -0.049912    -0.051830  0.012392
HOUR                0.032535  1.000000 -0.137833    -0.055941 -0.012174
WEEK_DAY           -0.049912 -0.137833  1.000000     0.020642  0.020732
ORIGIN_CALL        -0.051830 -0.055941  0.020642     1.000000 -0.002007
TAXI_ID             0.012392 -0.012174  0.020732    -0.002007  1.000000
```

---

## Trip Distribution Throught the Year

- Weekly seasonality can be observed
- official holidays and special events impact trip count
  - Religious or family-centric holidays (like Christmas Day or Easter Sunday) typically show a massive drop in trips
  - Social or nightlife-heavy holidays (like New Year's or Carnival) create taxi demand
  - local events have also big impact (Queima des Fitas and champion's league match)

Below, we can see that the difference between the days with the lowest and highest number of trips is around 1,000.

**Daily trip counts** are plotted over the study period with **Portuguese holidays** (Porto subdivision), **special events**.

| Figure | Description |
|--------|-------------|
| ![Daily trips with highlights](plots/daily_trips_highlights.png) | Daily demand with holiday/event markers and Queima band. |
| ![Daily trips with 7-day rolling average](plots/daily_trips_rolling_7d.png) | Same series with rolling mean overlay. |

---

### Weekday Dependency

**Mondays vs Fridays** are highlighted on the daily series; **average trips by weekday** are summarized in a bar chart.

| Figure | Description |
|--------|-------------|
| ![Monday vs Friday pattern](plots/monday_friday_pattern.png) | Daily trips with Monday/Friday scatter highlights. |
| ![Average demand by weekday](plots/average_demand_by_weekday.png) | Mean trips per weekday (aggregated across all dates). |

---

## Find Best Spots for New Taxi Stands

### Investigate quality of taxi stand locations across trips

Despite significant inconsistency across trips, median seems to indicate the correct location of the taxi stand.

**Spatial spread** of pickup coordinates was summarized per stand (e.g. standard deviation). One stand with high dispersion is mapped: **per-trip points**, **median “center”**, and a **50 m** reference circle.

| Figure | Description |
|--------|-------------|
| ![Stand pickup dispersion](plots/stand_pickup_dispersion.png) | Circle markers around median for a high-dispersion stand (screenshot). |

### Find Current Taxi Stands

**Median** pickup coordinates per **taxi stand** were computed and plotted as a citywide **stand locator** map.

| Figure | Description |
|--------|-------------|
| ![Median locations of all stands](plots/taxi_stands_median_locations.png) | Markers at per-stand median lat/lon. |

### Clustering

A **regular grid** inside the **OSM** boundary used a **150 m** step. Points within **400 m** (great-circle) of an existing stand were removed using **`sklearn.neighbors.BallTree`** (**haversine** distances). **Demand** was **aggregated** to **rounded** lat/lon cells. **Up to 10** new stand locations were chosen with a **greedy maximum-covering** heuristic (**400 m** coverage radius, same spatial index); maps overlay **demand weights**, **current stands**, and **proposals**.

| Figure | Description |
|--------|-------------|
| ![Candidate grid over Porto](plots/candidate_grid_porto.png) | Grid points inside administrative boundary. |
| ![Grid after stand-exclusion filter](plots/grid_after_stand_exclusion.png) | Green = valid candidates, red = dropped near existing stands. |
| ![Demand-weight bubbles](plots/demand_weight_bubbles.png) | Sized circles from aggregated demand weights. |
| ![Existing stands vs MCLP proposals](plots/stands_mclp_proposals.png) | **Demand**, **existing stands**, and **proposed** sites from a **coverage**-based location model (radii). |

---

## Region Divison of Porto

Regions were built with **`sklearn.cluster.MiniBatchKMeans`** (**`k_regions = 5`**) on **stacked** start and end coordinates (same **k** for origins and destinations). Trip ends were assigned cluster labels for **origin** and **destination**; flows were cross-tabulated and shown as **seaborn** heatmaps—**row-normalized** (conditional destination mix) and **globally** normalized (city-wide shares, with **margins**). A **scatter** of sampled trips is colored by **origin region**; centroids are overlaid.

| Figure | Description |
|--------|-------------|
| ![Unified K-means regions](plots/unified_kmeans_regions.png) | Sample of starts colored by region; centroids marked. |
| ![Row-normalized inter-region flow %](plots/inter_region_flow_row_pct.png) | Where trips from each region go (percent of row). |
| ![Global inter-region flow %](plots/inter_region_flow_global_pct.png) | **Global** share of trips between regions (including total row/column). |

---

## Case Study: Primavera Sound Festival

This section focuses on trip analysis of Primavera Sound Festival days. Other days that could be also analysed:

- Champions League match
- Queima das Fitas carnival
- pre-Christmas traffic near the shopping malls

Trips near **Parque da Cidade** were compared between **festival** and **baseline** weekends: **hourly departures** from the park, **late-night destination mix** to key zones (airport, station, Boavista/Foz, Baixa, Ribeira), and an **interactive map** of **labeled catchment areas** around the festival and destinations.

| Figure | Description |
|--------|-------------|
| ![Park departures: festival vs baseline](plots/primavera_park_departures.png) | Average hourly trips starting in park box—festival vs baseline. |
| ![Late-night destinations from park](plots/primavera_late_night_destinations.png) | Comparison of trip ends by zone (festival window). |
| ![Late-night destinations (continued)](plots/primavera_late_night_destinations_2.png) | Second chart from the same **festival vs baseline** comparison. |
| ![Strategic regions and festival site](plots/primavera_regions_map.png) | Map of Parque da Cidade and destination catchments (screenshot). |

---
