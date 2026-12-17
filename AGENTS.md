# AGENTS.md

Guidance for coding agents (Claude Code, Codex, Cursor, …) working in this repo.

## What this is

A fork-and-go template. GPX files → an area polygon → iNaturalist species → a static
species-card site on GitHub Pages. Each fork is one area. Users fork the repo, ingest
their own GPX folder and push the generated data.

## Hard rules

- **Never commit GPX files**, and never copy them into the repo. Read them in place. `.gitignore`
  blocks `*.gpx`. Check `git status` before committing anyway.
- Don't publish anything derived from the tracks except the buffered convex hull. That means no
  route lines, track points, GPX file names or timestamps under `pages/`.
- The site stays **buildless**: one plain `pages/index.html` with no external libraries, reading
  `pages/data/*.json`. Don't add a bundler or framework.
- Keep the site fork-agnostic. Nothing in `pages/` may hardcode an owner, repo or area. The tab
  title comes from `area.geojson`.
- Every photo shows its `attribution` (iNaturalist photos are CC licensed).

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

- The audience is kids (around 8 years old) exploring with a parent. It's one calm, scrollable
  list of species cards with no header, map or view switching. Keep the wording plain.
- Sticky filters at the top: emoji group chips (`GROUPS`) and a search box.
- Each card has a full-width photo with its attribution, the name, the emoji group and a
  "seen N times" line, a ⚠️ careful note (`CAREFUL` rules match `name` or any ancestor), one
  fact (the first `facts` entry, or else the summary's first sentence) and links to Wikipedia
  and iNaturalist.
- Cards render 20 at a time (`PAGE`). More load as the reader nears the "Show more" button,
  or when they tap it. Images use `srcset` across iNat's small/medium/large sizes.
- Search is debounced, ignores accents (`fold`) and highlights the match in the name. A hidden
  `aria-live` line announces the result count. Last seen is shown as relative time ("2 weeks ago").

`.github/workflows/pages.yml` deploys `pages/` on pushes to `main` that touch `pages/**`. The
repo's Pages source must be set to "GitHub Actions".

## Conventions

- Python ≥ 3.11, managed with uv, linted with ruff (line length 110). Tests use `unittest`,
  live in `tests/`, cover only the pure helpers and must not touch the network.
- Be polite to the iNaturalist API: keep the pauses between pages, retry with backoff on
  429/5xx, and keep the descriptive User-Agent without personal contact details.
- Commit generated data as separate `data:` commits from code changes.
