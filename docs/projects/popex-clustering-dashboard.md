# Operation-Area Clustering Dashboard

![Clustering dashboard cover](../images/popex-cover.png)

!!! abstract "At a glance"
    **Goal:** Group ZIP codes into balanced, contiguous operation areas (OAs) for territory
    planning — interactively.
    **Role:** Application design and implementation.
    **Stack:** Python · Streamlit · Folium · GeoPandas · PostGIS · scikit-learn · SciPy

## The problem

Planning service territories means dividing a region into areas that are *balanced* (similar
population), *contiguous* (no detached islands), and *compact* (reasonable drive times). Doing
this by hand over thousands of ZIP codes is slow and inconsistent.

## What I built

An interactive, two-tab web application backed by a PostGIS database of US ZIP-code boundaries.

### Interactive mode

- **Select ZIPs** by drawing a polygon on the map or uploading a CSV/GeoJSON.
- **Smart clustering** groups the selection into *N* operation areas using K-means to pick
  anchor ZIPs, then a haversine drive-time growth that fills toward the anchor with the
  smallest population — keeping areas balanced as they grow.
- **Connectivity enforcement** detects non-contiguous "island" polygons in a group and
  reassigns them to their best touching neighbour.
- **Post-hoc editing** — click ZIPs to move or remove them, bulk-merge groups, or auto-balance
  (split oversized groups, shift border ZIPs to smaller neighbours).
- **Export** results as GeoJSON, CSV, or KML.

### Batch mode

Upload multiple grouping CSVs, auto-balance each, and download all results as a single ZIP —
for processing many territories at once.

## How it works

```
PostGIS (ZIP boundaries + population)
   └─ spatial / list query → GeoDataFrame
        └─ K-means anchors + drive-time growth   → N balanced groups
        └─ connectivity enforcement              → fix island ZIPs
        └─ balance heuristic                     → split big / merge small / move borders
             └─ dissolve by group → metrics (pop, avg & max drive time)
                  └─ Folium map + tables + GeoJSON/CSV/KML export
```

Key techniques:

- **Spatial queries** against PostGIS to pull ZIP polygons and population by polygon or list.
- **K-means** (scikit-learn) for anchor selection, with a custom growth step that respects a
  drive-time bound and population balance rather than raw Euclidean distance.
- **Topology-aware fixes** — using polygon adjacency to guarantee each group is a single
  connected region.
- **Dissolve + zonal metrics** to report average and maximum drive time and population per
  group, and to name groups consistently.

## What I learned / highlights

- Clustering for the real world needs **constraints beyond distance** — contiguity and balance
  matter more than minimal within-cluster variance.
- Combining a **spatial database** with an interactive front-end lets non-technical users do
  sophisticated territory design without writing code.
- Designing **editable** outputs (move/merge/auto-balance) made the tool usable in practice,
  not just a one-shot algorithm.

<!-- TODO: add a screenshot of the map with coloured operation areas to images/ -->
