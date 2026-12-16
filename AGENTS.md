# AGENTS.md

Guidance for coding agents (Claude Code, Codex, Cursor, …) working in this repo.

## What this is

A fork-and-go template. GPX files → an area polygon → iNaturalist species → a static
photo-grid and map site on GitHub Pages. Each fork is one area. Users fork the repo, ingest
their own GPX folder and push the generated data.

## Hard rules

- **Never commit GPX files**, and never copy them into the repo. Read them in place. `.gitignore`
  blocks `*.gpx`. Check `git status` before committing anyway.
- Don't publish anything derived from the tracks except the buffered convex hull. That means no
  route lines, track points, GPX file names or timestamps under `pages/`.
- The site stays **buildless**: one `pages/index.html` with Leaflet from a CDN, reading
  `pages/data/*.json`. Don't add a bundler or framework.
- Keep the site fork-agnostic. Nothing in `pages/` may hardcode an owner, repo or area. The
  title comes from `area.geojson`, and the "Source" link is derived from the
  `<owner>.github.io/<repo>` URL.

## Commands

```bash
make setup                                        # uv sync
make area GPX_DIR=<folder> NAME="<name>" [BUFFER=3]
make fetch [TAXON=birds] [QUALITY=research]
make run GPX_DIR=... NAME=...                     # area + fetch
make serve                                        # http://localhost:8000
make test                                         # offline unit tests (no network)
make lint / make fmt                              # ruff
```

The `/ingest-gpx` skill (`.claude/skills/ingest-gpx/SKILL.md`) wraps area → fetch → sanity
check. Follow it when a user hands over a GPX folder.

## Architecture

`scripts/wildlife.py` is the whole pipeline. It's a one-shot CLI with two subcommands:

1. `area`
   - `find_gpx` scans the folder recursively.
   - `parse_gpx` takes track points, falling back to route points and then waypoints.
   - `build_area` reprojects to the local UTM zone (`utm_epsg`), takes the convex hull,
     buffers it by `--buffer` km, simplifies it and reprojects back to WGS84.
   - Output: `pages/data/area.geojson`, one Feature whose properties are `name`,
     `buffer_km`, `area_km2`, `gpx_files` and `generated`.
2. `fetch`
   - `iter_observations` queries the polygon's bbox, cursor-paginated by `id_above`.
   - `collect_species` clips observations to the polygon with a prepared shapely geometry.
     Obscured records are kept with `obscured: true`, unclipped.
   - Observations are grouped by taxon id.
   - `fetch_taxa` gets full taxon records 30 at a time.
   - `build_species_record` adds photos, with local observation photos first, then curated
     taxon photos, plus ancestors, conservation statuses, the plain-text Wikipedia summary and
     the global count.
   - Output: `pages/data/species.json`.

`pages/index.html`:

- **Grid view** (default): cards with search, group chips and sorting.
- **Map view**: clustered markers coloured by iconic group, plus the area outline.
- **Detail view**: a `<dialog>` with a photo carousel, taxonomy, conservation status, summary,
  a mini map and the sightings. It deep-links via `#taxon=<id>`, and ←/→ steps through the
  current filtered list.
- Leaflet gotcha: give a map its view with `fitBounds` *before* adding vector layers, or
  `_clipPoints` throws.

`.github/workflows/pages.yml` deploys `pages/` on pushes to `main` that touch `pages/**`. The
repo's Pages source must be set to "GitHub Actions".

## Conventions

- Python ≥ 3.11, managed with uv, linted with ruff (line length 110). Tests use `unittest`,
  live in `tests/`, cover only the pure helpers and must not touch the network.
- Be polite to the iNaturalist API: keep the pauses between pages, retry with backoff on
  429/5xx, and keep the descriptive User-Agent without personal contact details.
- Commit generated data as separate `data:` commits from code changes.
