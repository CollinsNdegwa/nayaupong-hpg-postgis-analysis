# Nayaupong / Nasal HPG PostGIS Analysis (WIP)

Work-in-progress spatial database and Python (Jupyter) analysis of the Nayaupong / Nasal HPG Week 1–2 baseline package (West Pokot).

## Database & CRS
- **Database:** PostgreSQL / PostGIS (`geospatial_lockin`), schema `nayaupong_wk1_2`
- **Vectors (reprojected to `EPSG:32636` / UTM 36N):**
  - `group2b_paddocks_9_clean` — 9 paddocks (2,837.98 ha)
  - `agwapetoi` — drought reserve paddock (443.23 ha)
- **Tabular series:** CHIRPS monthly/seasonal rainfall & 1991–2020 normals, MODIS NDVI / ET / LST (2015–2025), and the Sep 2025–Nov 2026 post-HPG extension.

## Key Caveats
- **HPG start:** September 2025 (`pre_HPG` < Sep 2025; `post_HPG` >= Sep 2025). Within 2015–2025, `post_HPG` covers only **4 months** (Sep–Dec 2025, a wet stretch).
- **Nov 2026 rainfall:** CHIRPS rainfall is not yet released (`NaN`), while MODIS NDVI/ET/LST are available.
- **Weighted NDVI:** The comparison chart weights extension NDVI by month count (`n=15`) to avoid skewing toward the single unreleased-rainfall month.
- **Treatment labels:** Still **provisional** awaiting confirmation from the project team; paddock-level treatment comparisons will be added once confirmed.

## Contents
- `notebooks/nayaupong_wk1_2_postgis_summary.ipynb` — Inspection, PostGIS upload, spatial indexing, area check, SQL summaries, and plotting.
- `outputs_summary/` — Exported summary CSVs and weighted pre- vs. post-HPG comparison chart.
