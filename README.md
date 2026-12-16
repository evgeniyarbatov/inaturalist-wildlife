# iNaturalist Wildlife Explorer

**See what lives along your hiking and trail-running routes.** Point it at a folder of GPX files
and it draws one area around all of them, pulls every iNaturalist species recorded inside that
area, and publishes a photo-grid and map site on GitHub Pages. Your GPX tracks never leave your
machine. Only the area outline is published.

**Live example:** [Núi Dinh wildlife](https://evgeniyarbatov.github.io/inaturalist-wildlife/)
(224 species around a cluster of hikes near Bà Rịa, Vietnam)

It's built for **curious kids** (and the grown-ups hiking with them):

- The home page is a wall of photos, freshly shuffled on every visit, with no text in the way.
- Big emoji buttons filter it: 🐦 Birds, 🦎 Snakes & lizards, 🐸 Frogs, 🦋 Bugs, 🕷️ Spiders…
- 🎲 **Surprise me!** opens a random critter.

![Photo grid of species](docs/screenshot-grid.jpg)

Tap a photo to meet it:
- big swipeable photos and its name
- a **💡 Did you know?** fact picked from Wikipedia, with **🔄 Another fact!** for more
- a "how rare is it" line
- a **⚠️ Careful!** warning on venomous snakes, scorpions, giant centipedes, fire ants and the like
- **← Back / Next →** to flip through like a picture book

A folded **📖 More facts** section holds the grown-up details:
- scientific name, taxonomy and IUCN status
- the Wikipedia summary
- a map of where it was seen in the area
- every sighting, linked back to iNaturalist

![Species detail view](docs/screenshot-detail.jpg)

## Make your own (fork → ingest → push)

No server and no build step. A fork of this repo is your own public site.

1. **Fork** this repo on GitHub (**Fork** button, top right). Forks of a public repo are public,
   so your site will be too. You can rename the fork, e.g. `dolomites-wildlife`.
2. **Turn on Pages in your fork:** **Settings → Pages → Build and deployment → Source: GitHub
   Actions**.
3. **Turn on Actions in your fork:** open the **Actions** tab and click *"I understand my
   workflows, go ahead and enable them"*. GitHub turns workflows off in new forks.
4. **Clone and ingest your GPX files.** You need [uv](https://docs.astral.sh/uv/) and,
   optionally, [Claude Code](https://claude.com/claude-code).
   ```bash
   git clone git@github.com:<you>/inaturalist-wildlife.git
   cd inaturalist-wildlife
   claude
   > /ingest-gpx ~/path/to/my-gpx-folder
   ```
   Or skip Claude and use make:
   ```bash
   make area GPX_DIR=~/path/to/my-gpx-folder NAME="Dolomites" BUFFER=3
   make fetch
   make serve        # preview at http://localhost:8000
   ```
5. **Commit and push** the two data files:
   ```bash
   git add pages/data/area.geojson pages/data/species.json
   git commit -m "data: my area"
   git push
   ```
   The *Deploy GitHub Pages* workflow runs and your site goes live at
   `https://<you>.github.io/<repo-name>/`. The page's title, subtitle and "Source" link adapt
   to your area and your fork on their own, so you don't need to edit any code.

To refresh the species later, run `make fetch` (or `/ingest-gpx` again) and push.

## How the area is built

- Every track point from every `*.gpx` in the folder (subfolders included) is reprojected to
  the local UTM zone, so distances are real metres.
- Those points are wrapped in a **convex hull** and buffered by `BUFFER` km (default 3). That
  covers the ground between and around your routes, not just thin strips along them, and the
  outline doesn't trace your tracks.
- iNaturalist is queried for the area's bounding box. The pipeline pages by observation id, so
  there's no 10k-result cap. Each observation is then clipped to the polygon.
- Records whose location iNat obscures (many threatened species are blurred by ~20 km) can't
  be clipped honestly. They're kept, marked "approx." in the sightings list, and left off the
  maps.
- The pipeline then fetches photos, taxonomy, Wikipedia summary and conservation status per
  species in batches.
- Finally it reads each species' full English Wikipedia article and keeps up to 3 short,
  kid-friendly sentences: size, food, venom, night life and so on beat naming trivia. Taxonomy
  and etymology sections are skipped. Wikipedia rate-limits this step, so it can take a few
  minutes.

| Option   | Default    | Meaning                                                              |
|----------|------------|----------------------------------------------------------------------|
| `BUFFER` | `3`        | km around the hull. Use 1–2 for one long linear route, 5–10 for a sparse area. |
| `TAXON`  | all        | `birds`, `reptiles`, `amphibians`, `snakes`, `mammals`, `insects`, `plants`, `fungi` |
| `QUALITY`| `research` | `research`, `needs_id`, `casual` or `any`                             |

The ⚠️ Careful! notes come from a short rule list (`CAREFUL` in `pages/index.html`), matched on
family or genus, e.g. all vipers and all scorpions. They're a rough guide for kids, not safety
advice. Add rules for your area's hazards.

## Privacy

- `*.gpx` is in `.gitignore`. GPX files are read from wherever they are and never copied in.
- Published: the buffered hull polygon, the area name, the number of GPX files and the
  iNaturalist data.
- Not published: track points, route lines, file names, timestamps.

## Development

```bash
make setup   # uv sync
make test    # offline unit tests
make lint    # ruff
```

See [AGENTS.md](AGENTS.md) for the architecture and the conventions for coding agents.

## Credits

Observations and photos come from [iNaturalist](https://www.inaturalist.org) contributors under
the licences shown with each photo. Check them before reusing anything. Summaries and facts come from
Wikipedia, maps from [OpenStreetMap](https://www.openstreetmap.org/copyright) via
[Leaflet](https://leafletjs.com). The code is MIT-licensed.
