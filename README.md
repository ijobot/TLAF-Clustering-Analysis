# TLAF Clustering Analysis — Island of Ireland Power Grid

Analysis of Transmission Loss Adjustment Factor (TLAF) rates across 212 matched electricity generators on the island of Ireland, using OpenStreetMap power plant data and SEMO's published TLAF spreadsheets. Four clustering algorithms (K-Means, DBSCAN, HAC, GMM) are applied across two feature sets — a baseline 6-feature matrix (V1) and an enhanced 12-feature matrix (V2) incorporating HV transmission line distances and load centre proximity.

---

## File Tree

```
project/
│
├── README.md
│
├── main.ipynb                          # Main analysis notebook
├── overpass_scraper.ipynb              # Scrapes power plant data from OpenStreetMap
├── overpass_scraper_lines.ipynb        # Scrapes power lines data from OpenStreetMap
│
├── raw_data/
│   └── power/
│       └── full_osm_grid.pbf           # Geofabrik OSM extract (island of Ireland)
│
├── data/
│   └── semo_tlaf.xlsx                  # SEMO published TLAF spreadsheet
│
├── compiled_data/
│   ├── full_island/
│   │   └── island.geojson              # Island of Ireland boundary
│   ├── power_plants_397.geojson        # All 397 named OSM power plants
│   ├── plants_matched_212.geojson      # 212 manually matched plants with TLAF rates
│   ├── plants_matched_212.csv
│   ├── transmission_lines.geojson      # 2007 HV transmission line segments (110/220/400kV)
│   ├── plants_matched_v2.geojson       # V2 feature matrix with distance features
│   ├── plants_matched_v2.csv
│   ├── shap_feature_importance.csv     # SHAP results V1
│   ├── shap_feature_importance_v2.csv  # SHAP results V2
│   └── shap_delta_v1_v2.csv           # SHAP delta comparison
│
└── output/
    ├── island.geojson
    ├── tlaf_gradient_map.png
    ├── tlaf_interactive_map.html
    ├── transmission_lines_map.png
    ├── transmission_lines_map.html
    ├── kmeans_k3_map.png
    ├── kmeans_k4_v2_map.png
    ├── kmeans_elbow_v2.png
    ├── dbscan_kdistance_v2.png
    ├── hac_dendrogram.png
    ├── hac_dendrogram_v2.png
    ├── hac_k3_map.png
    ├── hac_k4_v2_map.png
    ├── gmm_bic_aic.png
    ├── gmm_bic_aic_v2.png
    ├── gmm_k3_map.png
    ├── gmm_k4_v2_map.png
    ├── evaluation_v1_v2_comparison.png
    ├── shap_global_importance.png
    ├── shap_global_importance_v2.png
    ├── shap_per_cluster.png
    ├── shap_per_cluster_v2.png
    ├── shap_delta_v1_v2.png
    └── shap_v1_v2_original_features.png
```

---

## Requirements

```bash
pip install geopandas pandas numpy matplotlib folium scikit-learn xgboost shap osmium requests
```

---

## Scrapers

### overpass_scraper.ipynb
Queries the Overpass API for all named power plants (`power=plant`) within the island of Ireland bounding box. Filters to station-level plants only and saves the result to `compiled_data/power_plants_397.geojson`. Run this once before `main.ipynb` if the compiled data folder is empty.

```
Bounding box: 51.2, -10.7, 55.4, -5.4
Output: 397 named station-level power plants
```

### Transmission Lines (built into main.ipynb)
Transmission line data is parsed directly from the Geofabrik OSM extract using `osmium`. No separate scraper is needed. Place the PBF file at `raw_data/power/full_osm_grid.pbf` before running. Download the latest extract from:

```
https://download.geofabrik.de/europe/ireland-and-northern-ireland-latest.osm.pbf
```

---

## Running the Project

1. Download the Geofabrik PBF file and place it in `raw_data/power/`
2. Run `overpass_scraper.ipynb` to generate `power_plants_397.geojson`
3. Open `main.ipynb` and run all cells top to bottom

`main.ipynb` checks for existing compiled data files at each stage and loads them if present, skipping re-computation. Delete files from `compiled_data/` to force a fresh run of any stage.

The manual matching step between OSM plants and SEMO TLAF data is documented inline in `main.ipynb` and does not need to be repeated — `plants_matched_212.geojson` is the output of that process and is included in the repository.

---

## Data Sources

| Source | Description | URL |
|--------|-------------|-----|
| OpenStreetMap / Geofabrik | Power plant and transmission line geometries | https://download.geofabrik.de |
| SEMO | Published TLAF rates by generator | https://www.semopx.com |

---
