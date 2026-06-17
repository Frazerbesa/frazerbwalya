# GIS Portfolio

A geospatial portfolio site built with [MkDocs](https://www.mkdocs.org/) +
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), following the
[Spatial Thoughts Geospatial Portfolio Workshop](https://courses.spatialthoughts.com/geospatial-portfolio-workshop.html).

## Quick start

```bash
# 1. (Recommended) create a virtual environment
python3 -m venv venv && source venv/bin/activate

# 2. Install
pip install -r requirements.txt

# 3. Preview locally at http://127.0.0.1:8000  (live-reloads as you edit)
mkdocs serve
```

## Publish to GitHub Pages (free)

1. Create a GitHub repo named **`<your-username>.github.io`**.
2. Set `site_url` in `mkdocs.yml` to `https://<your-username>.github.io`.
3. Push this folder to the repo's `main` branch.
4. Deploy:
   ```bash
   mkdocs gh-deploy
   ```
   Your site goes live at `https://<your-username>.github.io`.

## What to edit (search for `TODO`)

- **`docs/index.md`** — profile photo, tagline, bio.
- **`docs/experience.md`** — roles, education, skills, certifications.
- **`docs/contact.md`** — email / LinkedIn / GitHub links.
- **`mkdocs.yml`** — `site_url` and (optionally) colours.
- **`docs/images/`** — add `profile.png` and the four `*-cover.png` project images
  (landscape map screenshots, ~1200px wide).

## Structure

```
mkdocs.yml
docs/
  index.md                # Home
  experience.md
  contact.md
  projects/
    index.md              # project cards
    g20-income-rasters.md
    popex-clustering-dashboard.md
    worldpop-metro-projections.md
    isochrone-catchment-analysis.md
  images/                 # profile + cover images (add your own)
  stylesheets/extra.css
```

## Tips

- Keep cover/screenshot images optimised (~1200px wide).
- You can embed a Jupyter Notebook as a project page with the
  [`mkdocs-jupyter`](https://github.com/danielfrg/mkdocs-jupyter) plugin if you want to show
  code + maps inline.
