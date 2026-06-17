# G20 Gridded Income Rasters

![G20 income raster cover](../images/g20-cover.png)

!!! abstract "At a glance"
    **Goal:** Produce comparable, high-resolution gridded household-income surfaces for G20
    countries, aligned to global population grids.
    **Role:** Data sourcing, pipeline design, and implementation.
    **Stack:** Python · GeoPandas · rasterio · Shapely (STRtree) · NumPy · pandas · openpyxl

## The problem

Income statistics are published by every country at *different* administrative levels, in
different currencies, for different reference years, and using different income concepts
(household median, per-capita, taxable income). To make this usable as a single spatial layer,
each country's income data needs to be (1) sourced at the finest open level available,
(2) joined to official boundaries, and (3) rasterized onto a consistent 100m grid that aligns
with the [WorldPop](https://www.worldpop.org/) constrained population product — so income only
appears where people actually live.

## What I built

A reproducible pipeline that, for each country:

1. **Sources income** at the lowest open administrative level from the national statistical
   agency (e.g. Canada CSDs, US block groups, Australia SA2s, France communes, Japan
   municipalities).
2. **Joins** income to the official boundary shapefile on a shared geographic identifier and
   reprojects to WGS84.
3. **Rasterizes** the income surface to a 100m grid that exactly matches the WorldPop raster,
   constrained so that zero-population pixels become NoData.

### Memory-safe, tiled rasterization

National 100m grids can exceed several billion pixels (the United States grid is ~50,000 ×
40,000). Loading that into memory is not viable, so the rasterizer processes the grid in
**2048 × 2048 tiles**:

- Each tile reads only its window of the population raster.
- Tiles with **no population are skipped** entirely (often 30–60% of land area).
- For populated tiles, an **STRtree spatial index** returns only the handful of polygons that
  intersect that tile — instead of testing all polygons every time.

This keeps memory flat regardless of country size and turns a multi-hour job into minutes.

### Area-weighted boundary blending

Rather than a hard "centre-of-pixel" assignment, boundary pixels are **area-weighted**: each
100m pixel is super-sampled (4×), every sub-pixel is assigned to the polygon it falls in, and
the values are averaged back down. A pixel split 75/25 between two districts gets a blended
value proportional to the area share — smoothing artificial edges along administrative borders.

```python
# Each 100m pixel is divided into OVERSAMPLE × OVERSAMPLE sub-pixels,
# rasterized at the finer scale, then averaged back to 100m.
income_sub = rasterize(shapes, out_shape=(h*OS, w*OS), transform=sub_transform, fill=np.nan)
income_tile = np.nanmean(income_sub.reshape(h, OS, w, OS), axis=(1, 3))
income_tile[all_subpixels_nan] = NODATA
```

### Honest metadata & provenance

Because income concepts and currencies differ, every output carries the truth with it:

- **Embedded GeoTIFF tags** — measure, currency, reference year, admin level, source citation,
  and a "how to read" note (values are *local currency, not normalised*; NoData ≠ zero).
- A **companion README** and a tracking spreadsheet documenting per-country source, vintage,
  and any caveats (e.g. France is *equivalised disposable income per consumption unit*, not
  per-household; suppressed small areas remain NoData).

## Selected outputs

| Country | Measure | Admin level | Units |
|---|---|---|---|
| United States | Median household income (ACS 5-year) | Block group | ~242,000 |
| Canada | Median total household income | Census Subdivision | ~5,100 |
| France | Median equivalised disposable income | Commune | ~35,000 |
| Japan | Taxable income per taxpayer | Municipality | ~1,700 |
| Australia | Median total household income | SA2 | ~2,500 |

## What I learned / highlights

- Designing for **scale and memory** changes the whole architecture — tiling + spatial
  indexing beat a naïve "rasterize everything" approach by orders of magnitude.
- **Data provenance is a first-class feature**, not an afterthought — especially when
  combining heterogeneous national sources.
- Practical fluency with national statistical portals, boundary vintages, and the gap between
  "the data exists" and "the data is cleanly downloadable."

<!-- TODO: add 1–2 map screenshots, e.g. a validated income raster over a city, to images/ -->
