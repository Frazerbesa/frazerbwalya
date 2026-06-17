# Drive-Time Catchment Analysis

![Catchment analysis cover](../images/isochrone-cover.png)

!!! abstract "At a glance"
    **Goal:** Model store catchments and accessibility using drive-time isochrones.
    **Role:** Data collection and spatial analysis.
    **Stack:** Python · OpenRouteService API · GeoPandas · web scraping

## The problem

To understand who a network of locations actually serves, straight-line buffers aren't enough —
real accessibility follows the road network. This project builds **drive-time catchments** for
a full set of store locations.

## What I built

- A **scraper** that collects all store locations for a retail chain into a clean coordinate
  dataset (CSV).
- A step that fetches **15-minute drive-time isochrones** for each store via the
  [OpenRouteService](https://openrouteservice.org/) API — turning point locations into
  realistic catchment polygons.

## How it works

```
Store locator (scrape) → store points (CSV)
        └─ OpenRouteService isochrones API → 15-min drive-time polygons
             └─ overlay with population / demographics → catchment insights
```

- **Network-based isochrones** instead of radial buffers, so catchments respect roads, rivers,
  and barriers.
- **API orchestration** — batching requests per store and persisting results for reuse.
- Catchment polygons can be overlaid with population or income surfaces (see the
  [G20 income raster](g20-income-rasters.md) and
  [WorldPop projections](worldpop-metro-projections.md) projects) for market analysis.

## What I learned / highlights

- **Drive-time geometry** tells a very different story than distance buffers, especially in
  areas with rivers, highways, or sparse road networks.
- Combining **scraped point data** with routing APIs and demographic rasters is a powerful,
  low-cost way to do accessibility and market analysis.

<!-- TODO: add a map of overlapping isochrones to images/ -->
