# Architecture and Rebuilding

This page is for anyone who wants to rebuild the data, run the site locally, or contribute.

## How it works

```
90 ASI CSV files ──build_database.py──▶ asi_relational.db (SQLite, 1.6 GB, not in the repo)
                                              │
                                     export_web_data.py
                                              ▼
                       docs/data/*.parquet (ZSTD, one file per table and year, ~330 MB)
                                              │
                               GitHub Pages serves docs/ as a static site
                                              ▼
              Browser: DuckDB-WASM downloads the files a query needs and queries them in memory
```

* **No server.** GitHub Pages only serves files. All queries run in the visitor's browser with [DuckDB-WASM](https://duckdb.org/docs/api/wasm/overview), loaded from the jsDelivr CDN.
* **Why Parquet, not the SQLite file?** GitHub rejects files over 100 MB. Parquet is columnar and compresses well: 1.6 GB of SQLite becomes about 330 MB, and the largest file is 12 MB.
* **Why whole files?** DuckDB can read parts of a remote file, but each request to GitHub Pages costs about 0.15 s, and one query needed hundreds of them. Downloading a whole year's file takes under a second (7.5 MB in about 0.6 s). The files are kept in memory for the session, so later queries are instant.

## Repository layout

| Path | Purpose |
|---|---|
| `schema.sql` | DDL: 18 dimension tables, 1 crosswalk table, 10 fact tables, keys and constraints |
| `views.sql` | `v_factory_profile`, `v_factory_kpi`, `v_state_industry_year` |
| `build_database.py` | ETL: reads the 90 CSVs, harmonises, loads, indexes and checks them |
| `queries.sql` | 10 example analyses for the SQLite database |
| `build_log.txt` | Output of the last build, with the integrity checks |
| `export_web_data.py` | Exports the database to Parquet in `docs/data/`, plus `meta.json` (code lists, row counts, file sizes) |
| `serve_local.py` | Local web server with HTTP Range support |
| `docs/index.html`, `docs/app.js`, `docs/style.css` | The explorer |
| `ROADMAP.md` | Planned features |

## Rebuild everything

Requirements: Python 3.10+ with `pandas`, `openpyxl` and `duckdb`, plus the ASI source CSVs in the layout `build_database.py` expects (`Data/ASI_DATA_<year>_CSV/`, `Data/Categorical_data/`).

```powershell
python sql_database/build_database.py      # ~2.5 min → asi_relational.db
python sql_database/export_web_data.py     # ~2.5 min → docs/data/
python sql_database/serve_local.py         # http://localhost:8000
```

Then commit and push. GitHub Pages redeploys in a few minutes.

## Rebuilding the state map

`docs/data/india_states.json` (about 60 KB) is built once from DataMeet's state shapefile, with no extra Python packages:

1. Download `Admin2.shp` and `Admin2.dbf` from <https://github.com/datameet/maps/tree/master/States> (CC BY 4.0) into a folder.
2. Run `python make_india_map.py <that folder>`.

The script projects the boundaries (Lambert conformal conic, standard parallels 12.47° N and 35.17° N), simplifies them, and maps each DataMeet state name to its ASI state code(s). The charts code is in `docs/charts.js` (`indiaMap`); `drawMap` in `docs/app.js` handles the ASI code changes for Ladakh and for Dadra & Nagar Haveli and Daman & Diu.

## Publishing on GitHub Pages

Repository **Settings → Pages → Deploy from a branch**, branch `main`, folder `/docs`. `docs/.nojekyll` stops Jekyll from processing the site.

## Cache busting

`index.html` loads `app.js?v=N` and `style.css?v=N`. Increase `N` when you change either file, so visitors don't get a stale copy. GitHub Pages lets browsers cache files for 10 minutes.

## Code map (`docs/app.js`)

| Section | What it does |
|---|---|
| Column dictionary | `FACTORY_GROUPS`, `LINE_GROUPS`, `DATASETS`: every column's label, description and type |
| Engine | `initEngine()` starts DuckDB and loads the code lists. `ensureFiles()` downloads fact files and creates the views. |
| Query builder | `baseParts()` builds FROM and WHERE, `buildSQL()` the full query, `summaryHTML()` the plain-English summary |
| Results | `runPreview()`, `drawCharts()`, the SVG bar charts (`hbar`, `vbar`) |
| Downloads | `exportCSV()`, `downloadCodebook()`, share links (`encodeState` / `restoreState`) |
| SQL console | `EXAMPLES`, `runSql()`, `filesForSql()` |
| Motion | progress bar, count-up numbers. Everything respects `prefers-reduced-motion`. |
