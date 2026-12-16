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
   - `add_facts` fetches each full English Wikipedia article. `kid_facts` skips taxonomy and
     reference sections, ranks sentences by `FUN_WORDS` minus `DULL_WORDS` and keeps up to 3 as
     `facts`. It backs off on 429 and honours Retry-After, so keep the pause between articles.
   - Output: `pages/data/species.json`.

`pages/index.html`:

- The audience is kids (around 8 years old) exploring with a parent. Keep the top level
  picture-first and plain-worded, and put technical detail under "More facts".
- **Grid view** (default): photo tiles only, with no text on them (the name goes in
  `aria-label`). The order is shuffled per visit. There are emoji group chips (`GROUPS`), a
  🎲 Surprise me button, plus search and sort.
- **Map view**: clustered markers coloured by iconic group, plus the area outline.
- **Detail view**: a `<dialog>`.
  - Top level: a swipeable photo carousel, the name, an emoji group badge, a ⚠️ Careful! note
    (`CAREFUL` rules match `name` or any ancestor), a kid-worded IUCN line, the fact with
    🔄 Another fact, and wrap-around ← Back / Next → buttons.
  - A `<details>` "More facts" section holds the taxonomy, summary, mini map and sightings.
    The mini map is built on first expand, because Leaflet can't size a hidden container.
  - It deep-links via `#taxon=<id>`. ←/→ (keys or buttons) step through the current filtered
    list.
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
