# WorldPop Metro Population Projections

![WorldPop projections cover](../images/worldpop-cover.png)

!!! abstract "At a glance"
    **Goal:** Estimate current and projected population for US metropolitan areas from gridded
    population rasters.
    **Role:** Data engineering and zonal analysis.
    **Stack:** Python · rasterio · GeoPandas · Census TIGER · WorldPop

## The problem

Metropolitan population totals are useful for market sizing and planning, but official metro
definitions (CBSAs) and gridded population estimates live in different formats. The task: turn
100m WorldPop rasters into clean population totals per metro, for multiple years.

## What I built

- A tool to **extract WorldPop population totals** from GeoTIFFs for arbitrary KML/GeoJSON
  shapes — summing raster values within each polygon (zonal statistics).
- A step to **download Census TIGER CBSA shapefiles** and assemble a clean `us_metros.geojson`
  of metropolitan boundaries.
- Pre-computed **2025 and 2030 population** estimates for ~55 US metros, drawn from the
  WorldPop constrained projections series.

## How it works

```
WorldPop 100m raster (per year)        Census TIGER CBSA boundaries
            └──────────────┬───────────────────┘
                  zonal sum per metro polygon
                           │
              metro population table (2025, 2030)
```

- **Raster–vector overlay** with rasterio masking to sum population inside each metro polygon.
- Careful handling of **coordinate systems** and pixel-area semantics so totals are accurate.
- Working with **projected population scenarios** (WorldPop's 2015–2030 series) to compare
  current vs future metro size.

## What I learned / highlights

- **Zonal statistics done right** depends on matching CRS, resolution, and NoData handling
  between raster and vector layers.
- WorldPop's projection series makes it possible to compare metros on a **consistent global
  methodology** rather than stitching together national sources.

<!-- TODO: add a choropleth of metro populations to images/ -->
