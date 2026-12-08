# Kenai-EoA Agent Context

Last updated: 2026-12-08 (netmap_prep.qmd rebuilt around GDB inputs and version parameters; focus-HUC assignment, predicted vs observed plot and correction-factor feasibility section added; not yet re-rendered; uncommitted changes pending; earlier notes below)

Agent context file: `other/agent_context/agent_context.qmd` (plain text notes from the user; check for task context before starting new work).

------------------------------------------------------------------------

## Project Overview

This is a **Quarto book** (`_quarto.yml`, `type: book`) that documents fish habitat mapping work for the Kenai Peninsula Borough (KPB). The book will grow over time with additional chapters. Current chapters:

| File | Status |
|----|----|
| `index.qmd` | Preface / landing page (placeholder). Stays at the project root — Quarto requires the book's home page to live outside any subfolder. |
| `chapters/intro.qmd` | Introduction |
| `chapters/acknowledgements.qmd` | Acknowledgements — placeholder (content TK) |
| `chapters/arcgis_data_intake.qmd` | ArcGIS Online Data Intake — drafted and working (see Open Work section): reads the KWF feature service, saves a dated snapshot, applies a manual exclusion CSV, writes a filtered GeoPackage. First chapter in the **Methods - Fish Habitat Data** part (per `_quarto.yml`), ahead of New Fish Observations. Its data also feeds other chapters (existing fish obs, and eventually NetMap Preparation). |
| `chapters/geographic_data/focus_areas.qmd` | Project Focus Areas — planned content: leaflet map of project HUCs, shapefile download, description/justification. Early draft, no analysis code yet. Part of the **Methods - Geographic Data** part. |
| `chapters/fish_habitat_data/existing_fish_obs.qmd` | Existing fish observations — compiles and harmonizes freshwater fish observation data to support EoA and End of Fish modeling. **Complete through Merged Dataset section.** Part of the **Methods - Fish Habitat Data** part. |
| `chapters/geographic_data/field_site_selection.qmd` | Field Site Selection — stratified proportional random sampling of candidate survey sites for Last Fish Observed (LFO) field surveys. **Complete implementation with optional road/trail accessibility filter.** Inputs: `data/input/netmap/netmap_draft.gpkg` (draft NetMap stream network), `data/input/netmap/awc_snapped.gpkg` (AWC fish obs snapped to NetMap lines), and optional `data/input/roads_trails/roads_trails.gpkg` (roads/trails layer). All chunks `eval: false` pending GIS inputs. Each step documents the equivalent ArcGIS Pro workflow alongside the R implementation. Part of the **Methods - Geographic Data** part. |
| `chapters/geographic_data/netmap_prep.qmd` | NetMap Preparation — reads field-collected stream width survey data and prepares it for delivery to Terrainworks. **Working implementation; narrative prose still to be added by user.** See its own section near the bottom of this file. Part of the **Methods - Geographic Data** part. |
| `chapters/fish_habitat_data/new_fish_obs.qmd` | New Fish Observations — placeholder (content TK). Will draw on the ArcGIS Online Data Intake chapter. Part of the **Methods - Fish Habitat Data** part. |
| `chapters/results.qmd` | Results — placeholder (content TK) |
| `chapters/discussion.qmd` | Discussion — placeholder (content TK) |
| `chapters/references.qmd` | References |

The book renders to HTML and is published via **GitHub Pages** (see Deployment section). Output goes to `docs/` (`output-dir: docs` in `_quarto.yml`). The book also renders to a Word (.docx) file (see MS Word output format note under Recent Updates).

**Book structure / parts:** `_quarto.yml`'s `book.chapters` list uses Quarto's `part:` syntax to group chapters into two sidebar sections, "Methods - Geographic Data" and "Methods - Fish Habitat Data". Quarto books do not support nested parts (a part cannot itself contain sub-parts), so these are top-level parts with "Methods - " baked into the label text rather than a literal nested "Methods" sidebar entry. They sit between the Acknowledgements and Results chapters in the chapter list. `execute-dir: project` (set under the `project:` key) means every chapter's R chunks execute with the project root as the working directory regardless of how deep the chapter file lives in subfolders, so existing `data/input/...` / `data/output/...` relative paths in chunk code did not need to change. Chapters with their own `bibliography:` front matter (`focus_areas.qmd`, `existing_fish_obs.qmd`) point to `../../references.bib` (two levels up, since they now live in `chapters/geographic_data/` or `chapters/fish_habitat_data/`). The `chapters/arcgis_data_intake.qmd` chapter is listed first inside the "Methods - Fish Habitat Data" part (it was originally a standalone top-level chapter, and was moved into the part on 2026-10-30). Its data also feeds chapters in the Geographic Data part (eventually NetMap Preparation), so downstream chapters read the filtered GeoPackage regardless of which part they sit in.

> **Note:** The Data Sources, Output Schema, Standardized Vocabularies, and Chunk Structure sections below pertain specifically to `chapters/fish_habitat_data/existing_fish_obs.qmd`. The `chapters/geographic_data/field_site_selection.qmd` and `chapters/geographic_data/netmap_prep.qmd` chapters are documented in their own sections near the bottom of this file.

------------------------------------------------------------------------

## Collaboration Standards

This is a long-term monitoring project. Code must remain readable and editable by future scientists.

**The agent must explain proposed code changes in plain language and wait for the user to confirm they understand before implementing anything.** This is not just a confirmation step — the goal is for the user to actively learn what is happening and why, not simply approve changes blindly. Do not write or edit any code or files without that explanation-and-confirmation step.

Raw data files are received from researchers and must remain untouched.

### Writing style

Narrative prose in book chapters should read like a scientist wrote it, not an AI assistant. Specifically avoid:

- Em-dashes used as stylistic separators (use a comma, colon, or rewrite the sentence)
- Openers like "This chapter documents/requires/takes..."
- Constructions like "The result is a sample that is statistically sound..."
- "ensures", "leverages", "facilitates", "seamlessly"
- Closing phrases like "for use in future modeling and field navigation applications"
- Overly smooth transitions that add no information

Code comments, callout box headers, and ArcGIS Pro numbered step lists are less subject to this constraint; focus on the connecting prose paragraphs.

------------------------------------------------------------------------

## Data Folder Structure

```         
data/
  input/
    fish_obs/          ← all existing fish observation source data
      affi/            ← AFFI Excel + pre-processed affi_clipped.gpkg
      awc/             ← AWC GDB + pre-processed awc_clipped.gpkg
      kbnerr/          ← KBNERR Excel files (2006, 2008, 2011)
      kwf/             ← KWF Excel files (2021-2024, 2025)
      uaf/             ← UAF EPSCoR Excel files (2015, 2016)
      lookups/         ← species lookup CSVs (read at render time)
    kpb_boundary/      ← KPB boundary GeoPackage (used for clipping)
    netmap/            ← NetMap stream network + GIS-derived products
                          netmap_draft.gpkg      (draft NetMap for focus HUCs)
                          awc_snapped.gpkg       (AWC obs snapped to NetMap lines)
                          netmap_stream_widths_snapping_20260925.csv
                            (field stream width survey export, ArcGIS Pro
                            snapping layer; see netmap_prep.qmd section)
    focus_hucs/        ← HUC boundary polygons for stratification
    arcgis_online/     ← written by arcgis_data_intake.qmd: dated KWF snapshot
                          (kwf_stream_surveys_20261030.gpkg, EPSG:4326),
                          excluded_points.csv (hand-edited OBJECTID list), and
                          kwf_stream_surveys_20261030_filtered.gpkg (created at render)
  output/
    kenai_fish_obs.gpkg           ← merged harmonized fish obs (from existing_fish_obs.qmd)
    kenai_anadromous_fish_obs.gpkg ← anadromous-species subset (from existing_fish_obs.qmd)
    field_sites/
      stratified_survey_sites.gpkg  ← sampled field sites (from field_site_selection.qmd)
    netmap/
      netmap_stream_widths_prepared_20260925.csv ← prepared stream widths (from netmap_prep.qmd)
      .gitkeep    ← placeholder so this empty-at-times folder stays tracked in Git
```

------------------------------------------------------------------------

## Data Sources

All raw data lives under `data/input/fish_obs/`. All outputs go to `data/output/`.

| Source label | Files | Notes |
|----|----|----|
| `AFFI` | `data/input/fish_obs/affi/AFFI_DataExport_8Aug2024.xlsx` | Multi-tab relational DB; filtered to South Central region. Pre-processed output saved to `data/input/fish_obs/affi/affi_clipped.gpkg` so the large Excel file does not need to be bundled for deployment. |
| `KBNERR_2006` | `data/input/fish_obs/kbnerr/HWS_Field_Data_2006_FINAL.xls` | Tabs: `FISH_CT`, `MASTER LAND REACH FISH` |
| `KBNERR_2008` | `data/input/fish_obs/kbnerr/Final Fish Data_2008.xls` | No coordinates; borrowed from 2006 master |
| `KBNERR_2011` | `data/input/fish_obs/kbnerr/HWS_2011_data_111011_cw_review.xlsx` | Coordinates as UTM Zone 5N; reprojected to WGS84 |
| `UAF_EPSCoR_2015` | `data/input/fish_obs/uaf/2015_EPSCoR_Aquatic_Ecology_Database.xlsx` | Tabs: `B Fishing Site Info`, `C Diet & LW Data` |
| `UAF_EPSCoR_2016` | `data/input/fish_obs/uaf/2016_EPSCoR_Aquatic_Ecology_Database.xlsx` | Same tab structure; 2016 coordinates are `**` placeholders — use 2015 coords |
| `AWC_2025` | `data/input/fish_obs/awc/awc_2025.gdb` (layer: `awc_points_2025`) | ADF&G Anadromous Waters Catalog — catalog of documented fish presence/use compiled from many sources over many years, not individual dated surveys. `surveyDate` and `abundance` are `NA`. Species codes parsed from packed string (e.g. `"COrs"`) using `species_lookup_awc` and `lifestage_lookup_awc`. Pre-processed output saved to `data/input/fish_obs/awc/awc_clipped.gpkg` so the GDB does not need to be bundled for deployment. |
| `KWF_2021_2024` | `data/input/fish_obs/kwf/2021_2024_fish_survey_data.xlsx` | 3-tab relational DB: `F_Fish_ID` (observations), `A_Sample_Event` (coordinates), `C_Sample_Effort` (gear). Only Minnow Trap records retained; Seine and Hook-and-Line excluded. |
| `KWF_2025` | `data/input/fish_obs/kwf/2025_fish_survey_data.xlsx` | Single wide-format tab (`T2025_KWF_Stream_Surveys`) from ArcGIS field form. Up to 6 fish slots per GPS point row; pivoted long. Rows with no fish detected filtered out. |

KPB boundary: `data/input/kpb_boundary/kpb_boundary.gpkg` (reprojected to EPSG:4326 for clipping). A `.shp` version also exists in the same folder but the `.gpkg` is used for rendering and deployment.

------------------------------------------------------------------------

## Output Schema

All data sources are harmonized into a single schema. Each row is one site × survey date × species combination.

| Column | Type | Notes |
|----|----|----|
| `siteID` | character | Site identifier from source data |
| `surveyDate` | Date | Date of observation |
| `commonName` | character | Common name (see lookup below) |
| `scientificName` | character | Scientific name; `NA` if identification not possible to genus + species |
| `lifeStage` | character | Lowercase; from AFFI controlled vocab (e.g. `"juvenile"`, `"adult"`) |
| `sampleGears` | character | Standardized gear name (see below) |
| `abundance` | integer | Count of individuals |
| `decDegLat2` | double | WGS84 latitude |
| `decDegLon2` | double | WGS84 longitude |
| `source` | character | Source label (e.g. `"KBNERR_2006"`, `"UAF_EPSCoR_2015"`) |

------------------------------------------------------------------------

## Standardized Vocabularies

### Species name lookup CSVs

Larger species lookup tables are stored as CSV files in `data/input/fish_obs/lookups/` and read into the QMD via `read_csv()`. **To add a species mapping, edit the relevant CSV directly** — no R editing required. Smaller source-specific format lookups remain as inline `tribble()` calls in the QMD.

| File | Used by chunk | Purpose |
|----|----|----|
| `species_lookup_affi.csv` | `species-lookup` | AFFI raw common names → `commonName` + `scientificName` |
| `species_lookup_awc.csv` | `awc-lookup` | AWC 2-letter codes → `commonName` + `scientificName` |
| `species_lookup_kbnerr_uaf.csv` | `species-lookup` | KBNERR/UAF scientific names → `commonName` |
| `species_lookup_kwf_2021_2024.csv` | `kwf-lookup` | KWF 2021-2024 common names → `commonName` + `scientificName` |
| `species_lookup_uaf.csv` | UAF processing chunk | UAF raw abbreviations → scientific names |

**Inline lookups (kept in QMD):** `species_lookup_kbnerr` (8-char KBNERR codes), `species_lookup_2011` (2011 2-char codes), `species_lookup_kwf_2025` (2025 scientific/family names), `lifestage_lookup_awc` (AWC activity letters → lifeStage).

Non-fish records (e.g. "no fish collected or observed", "western floater mussel") are excluded from lookups and filtered out during harmonization.

`scientificName` is `NA` for unresolved groups (e.g. "lamprey sp.", "sculpin sp.") and for species complexes where a full binomial cannot be assigned.

`species_lookup_affi` is used by the archived `affi-parse-raw` chunk (`eval: false`). Do not remove the `read_csv()` call in `species-lookup` even though AFFI is not re-parsed during normal rendering.

### Gear types (`sampleGears`)

- `"Electrofishing"` — used in all KBNERR datasets
- `"Dip Net"` — used in UAF EPSCoR datasets (`"Aq. Net"` in raw data)
- `"Minnow Trap"` — used in KWF datasets

### Life stage (`lifeStage`)

Values match AFFI controlled vocabulary (lowercase): `"juvenile"`, `"adult"`, `"adult spawning"`, `"alevin"`, `"smolt"`, `"juvenile/adult"`, `"not applicable"`, `"not recorded"`, `"planktonic egg"`

UAF EPSCoR records are set to `"juvenile"` (dataset exclusively targets juvenile fish). KBNERR and KWF records are set to `NA` (life stage not recorded).

------------------------------------------------------------------------

**AFFI:** Complex relational database. Abundance = measured individuals (Fish Individual tab) + additional counts (Fish AddCount tab). Species and life stage come from Fish Observation tab. Coordinates are `decDegLat2`/`decDegLon2`. Original parsing code (ChatGPT-assisted) is archived in the `affi-parse-raw` chunk (`eval: false`).

**KBNERR 2008:** Individual fish measurements (length/weight); no gear column — electrofishing assumed. Coordinates borrowed from 2006 master using base Site ID (stripping `-L`/`-M`/`-U` suffixes).

**KBNERR 2011:** UTM Zone 5N coordinates (EPSG:32605) reprojected to WGS84. Site V41 has a data entry error in northing (corrected by ×10). Sites V12 and V17A have no coordinates.

**UAF EPSCoR:** Fish records are individual rows in `C Diet & LW Data`, joined to site coordinates via `Site ID`. 2016 site coordinates are missing (`**`) — 2015 coordinates are used for both years. Species abbreviations differ between years and are resolved via `species_lookup_uaf`.

**AWC 2025:** ADF&G Anadromous Waters Catalog. Each row in the raw data is a waterbody point with species codes packed into a single comma-separated string (e.g. `"COrs,Kpr"`). Each code is parsed by splitting on uppercase (species) vs. lowercase (activity) characters, then expanded to one row per species × activity combination. Species codes resolved via `species_lookup_awc`; activity codes (`p`/`r`/`s`/`m`) resolved via `lifestage_lookup_awc`. `surveyDate`, `sampleGears`, and `abundance` are all `NA`.

**KWF 2021-2024:** 3-tab relational Excel. `F_Fish_ID` joined to `A_Sample_Event` via `site + site_depart_date` for coordinates; `C_Sample_Effort` used to identify Minnow Trap events (Seine and Hook-and-Line excluded). 25 records across 9 sites lack coordinates and are dropped during spatial clip. `siteID` = value from `site` column. `lifeStage` = `NA`.

**KWF 2025:** Wide ArcGIS field form. Up to 6 fish slots per row (Species_1–Species_6 / Count_1–Count_6) pivoted long. `siteID` = `"2025_" + OBJECTID`. Gear detected from presence of `Trap_deployment_time` vs. `Electrofishing_Start_Time`; the 2 rows with both columns filled are assigned `"Minnow Trap"`. `Rana sylvatica` (wood frog) excluded as non-fish.

------------------------------------------------------------------------

## Current State (as of 2026-05-12)

`existing_fish_obs.qmd` is complete through the Merged Dataset section. All source sections are written and produce clipped sf objects that are merged into a single harmonized output.

| Object | Contents |
|----|----|
| `fish_sc_clipped` | AFFI data clipped to KPB (intermediate; used by `affi-parse-raw` only) |
| `affi_harmonized` | AFFI data harmonized to output schema; loaded from `affi_clipped.gpkg` |
| `kbnerr_clipped` | KBNERR 2006 + 2008 + 2011 merged and clipped to KPB |
| `uaf_clipped` | UAF EPSCoR 2015 + 2016 merged and clipped to KPB |
| `awc_clipped` | AWC 2025 points parsed and clipped to KPB |
| `kwf_clipped` | KWF 2021-2024 + 2025 merged and clipped to KPB (501 records) |
| `all_fish_clipped` | All five sources merged; exported to `data/output/kenai_fish_obs.gpkg` |

Species names are fully harmonized: `all_fish_clipped` has separate `commonName` and `scientificName` columns. **\~15,700 records** across sources (8,259 AFFI + 5,717 AWC_2025 + \~278 KBNERR + 253 UAF + 501 KWF \[494 from 2021-2024 + \~7 from 2025 after clip\]). Records with unresolvable species are filtered out during the merge step.

The Merged Dataset section includes: - A `species × source` record-count summary table (`knitr::kable` + `kableExtra`) with a self-contained CSV download link above it (base64-encoded via `base64enc`) - A separate KWF CSV download link (base64-encoded) in the KWF section, followed by a KWF shapefile download (base64-encoded zip); shapefile uses `kwf_clipped` and excludes the 25 coordinate-less records - A leaflet map with points color-coded by source (Dark2 palette) and hover tooltips showing species, source, site ID, date, and life stage

### Chunk structure

| Chunk label | Section | Contents |
|----|----|----|
| `affi-process` | AFFI Data | Reads `affi_clipped.gpkg` → `affi_harmonized`; loads `kpb_boundary` |
| `affi-parse-raw` | AFFI Data | `eval: false` — re-run only if `AFFI_DataExport_8Aug2024.xlsx` changes |
| `awc-lookup` | AWC Data | Reads `species_lookup_awc.csv`; defines `lifestage_lookup_awc`, `schema_cols`, `base_cols` |
| `awc-process` | AWC Data | Reads pre-processed `awc_clipped.gpkg` → `awc_clipped` |
| `awc-parse-raw` | AWC Data | `eval: false` — re-run only if `awc_2025.gdb` changes |
| `kwf-lookup` | KWF Data | Reads `species_lookup_kwf_2021_2024.csv`; defines `species_lookup_kwf_2025` inline |
| `kwf-process` | KWF Data | Reads both KWF Excel files → `kwf_harmonized` → clips to KPB → `kwf_clipped` |
| `kwf-download` | KWF Data | Base64 CSV download link for KWF data (`echo: false`); includes 25 coordinate-less records |
| `kwf-download-shp` | KWF Data | Base64 zipped shapefile download for KWF data (`echo: false`); uses `kwf_clipped` (coordinate-less records excluded) |
| `kwf-parse-raw` | KWF Data | `eval: false` — archive of raw parsing notes |
| `species-lookup` | Merged Dataset | Reads `species_lookup_affi.csv`, `species_lookup_kbnerr_uaf.csv` |
| `merge-all` | Merged Dataset | Merges all sources → `all_fish_clipped`; writes GeoPackage |
| `summary-table` | Merged Dataset | Base64 CSV download link (echo: false) |
| `summary-table-render` | Merged Dataset | Record-count kable table (scrollable) |
| `map-all-fish` | Merged Dataset | Leaflet map |

`schema_cols` and `base_cols` are defined in `awc-lookup` (not `merge-all`) so they are available to `awc-process`, which runs first.

### HTML output conventions

- Global `execute: message: false, warning: false` in YAML suppresses package and sf messages
- All processing chunks use `output: false` (code is foldable via global `code-fold: true`, no printed output)
- `summary-table`, `kwf-download`, and `kwf-download-shp` use `echo: false` (output visible, no fold button — download links appear cleanly)
- Only `summary-table`, `kwf-download`, `kwf-download-shp`, `summary-table-render`, and `map-all-fish` render visible output
- Initial setup chunk (`rm` + `library`) uses `include: false`
- YAML includes: `author` (Kenai Watershed Forum + email), `date: last-modified`, `toc: true`, `toc-location: left`, `toc-depth: 3`, `toc-title: "Contents"`, `number-sections: true`

### Known limitations / future work

- 4 KBNERR_2008 records had blank species fields in the source spreadsheet and are dropped during harmonization
- AWC records have no survey date or abundance — presence-only catalog
- "steelhead" (AWC `SH` code) and "rainbow trout" (AFFI/KBNERR/UAF/KWF) are the same species (*Oncorhynchus mykiss*) but appear under different common names across sources
- 25 KWF 2021-2024 records lack coordinates (9 sites including Lou Morgan Crossing, Mackey Lakes, etc.) and are excluded from `kwf_clipped` but included in the KWF CSV download
- Potential additional data sources not yet integrated: USFWS Kenai National Wildlife Refuge (check USFWS ServCat at ecos.fws.gov/ServCat), GBIF occurrence records for KPB. StreamNet does not cover Alaska. USFS Clearinghouse does not have fish survey data.

Note: the AFFI section uses `%>%` (magrittr pipe) in places due to its ChatGPT-generated origin — that is pre-existing and does not need to be changed now.

------------------------------------------------------------------------

## field_site_selection.qmd

Path: `chapters/geographic_data/field_site_selection.qmd`

### Purpose

Generates candidate field survey sites for the Last Fish Observed (LFO) method using a stratified proportional random sampling design. **Complete implementation with optional road/trail accessibility filter.** Takes GIS inputs prepared in ArcGIS Pro and performs all classification, filtering, and sampling in R. All chunks are `eval: false` pending the GIS input files.

Each pipeline step documents both the R implementation and the equivalent ArcGIS Pro tool workflow.

### Inputs

| File | Path | Notes |
|----|----|----|
| Draft NetMap stream network | `data/input/netmap/netmap_draft.gpkg` | Must include `GRADIENT` (unitless proportion) and `OUT_DIST` (km to mouth) attributes |
| Snapped AWC fish observations | `data/input/netmap/awc_snapped.gpkg` | AWC presence points manually snapped to NetMap lines in ArcGIS Pro |
| Focus HUC boundaries | `data/input/focus_hucs/focus_hucs.gpkg` | Polygon layer; stratification field set by `STRATIFY_BY` parameter |
| Roads and trails (optional) | `data/input/roads_trails/roads_trails.gpkg` | Polyline layer; only loaded if road accessibility filter is enabled |

### Output

`data/output/field_sites/stratified_survey_sites.gpkg` — includes `dist_to_road_m` column documenting distance to nearest road/trail when filter is enabled, or `NA` when disabled.

### User parameters (top of script)

| Parameter | Default | Meaning |
|----|----|----|
| `TARGET_N` | 150 | Total field sites to select |
| `GRADIENT_MAX` | 0.20 | Gradient threshold above which reaches are considered inaccessible (unitless, not percent) |
| `STRATIFY_BY` | `"huc_name"` | Column in the HUC layer to use as stratification variable |
| `SET_SEED` | 8419 | Random seed for reproducible sampling |
| `FILTER_BY_ROAD_PROXIMITY` | `TRUE` | Boolean: enable/disable road proximity filtering |
| `ROADS_TRAILS_PATH` | `"data/input/roads_trails/roads_trails.gpkg"` | Path to roads/trails GIS file (shapefile, GeoPackage, GeoJSON, etc.) |
| `ROAD_PROXIMITY_KM` | 2.0 | Maximum distance in km from a road/trail for candidate sites |

### Pipeline steps

1.  **Load data** — reads three required + one optional input, aligns CRS to streams layer
2.  **Network classification** — uses `st_intersects()` to find reaches containing fish points; classifies all reaches with `OUT_DIST > max(fish reach OUT_DIST)` as `"Unknown"`, remainder as `"Present"`. Simplified vs. topological trace; see callout in chapter.
3.  **Filter to accessible unknown reaches** — `filter(fishstatus == "Unknown", GRADIENT < GRADIENT_MAX)`
4.  **Filter to road-accessible reaches (optional)** — when enabled, computes `st_distance()` from each launch point to roads/trails; filters to points ≤ `ROAD_PROXIMITY_KM`; adds `dist_to_road_m` column. When disabled, all points proceed with `dist_to_road_m = NA`. Uses Euclidean distance; callout notes this may underestimate walking distance in high-relief terrain.
5.  **Extract launch points** — `st_line_sample(geometry, sample = 0)` extracts downstream (start) vertex of each reach, assuming mouth-to-source digitization (consistent with `OUT_DIST` increasing toward headwaters)
6.  **Landscape stratification** — `st_join(launch_points, hucs, join = st_within)`; points outside all polygons dropped
7.  **Quota calculation** — proportional allocation with largest-remainder rounding correction to guarantee total = `TARGET_N`
8.  **Sampling** — `slice_sample()` per stratum inside a nested tibble pipeline
9.  **Export** — `st_write()` to GeoPackage; summary kable table and leaflet map (with optional road layer overlay) rendered as visible output

### ArcGIS Pro equivalent workflows

**Network classification:** Spatial Join (stream reaches to fish points; Count matching records); all results populated into new field.

**Gradient filter:** Select by Attributes on `GRADIENT < 0.20`; Export selected features.

**Road proximity filter:** Select by Location — Input = launch points, Selecting Features = roads/trails, Relationship = "Within a distance of", Distance = 2 km; Export selected points.

**Extract launch points:** Feature Vertices to Points with "Start" option.

**Stratification:** Spatial Join (launch points to HUC polygons); all results populated into new field.

**Sampling & quota:** Done in R (no direct ArcGIS equivalent); results exported back to GIS for field deployment.

### Known limitations

- The `OUT_DIST` classification approach is a simplification; on branching networks it may over-assign `"Present"` to untested tributaries. The ArcGIS Trace Network approach (Chapter 4) provides the topologically rigorous alternative.
- Gradient barrier filter removes individual steep segments only — flat reaches above a cascade are retained. Upstream pruning from barriers should be done in ArcGIS before exporting the input NetMap layer if topological accuracy is required.
- Road proximity filter uses Euclidean distance; actual walking distance may be longer in high-relief terrain. Cost-distance refinement (raster-based distance weighted by slope) is a potential enhancement for future work.
- Road/trail layer quality and completeness directly affect filter accuracy; ensure input layer includes all user-accessible corridors (including spurs, foot trails, and access roads) not just main highways.

------------------------------------------------------------------------

## netmap_prep.qmd

Path: `chapters/geographic_data/netmap_prep.qmd`

### Purpose

Reads the field-collected stream width point layer (ArcGIS Field Maps survey, snapped to NetMap in ArcGIS Pro), prepares observed stream width in meters for delivery to Terrainworks (CSV + GeoPackage), and pairs each observation with the predicted width (`WIDTH_M`) of the nearest NetMap segment for analysis. Working implementation as of 2026-12-07; narrative prose still to be filled in by the user.

**Both input layers will be updated again during the project** (a newer NetMap delivery from Terrainworks and a newer stream width point layer). The chapter is built for this: `NETMAP_VERSION` and `STREAM_WIDTHS_VERSION` parameters sit in the `read-data` chunk, the NetMap path and layer name are derived from `NETMAP_VERSION`, and output file names carry both version tags so earlier outputs are never overwritten. To refresh: (1) drop the new NetMap `.gdb` into `data/input/netmap/` and the new point layer into `data/input/arcgis_online/`, (2) re-snap the points to the new NetMap lines in ArcGIS Pro, (3) update the version parameters (and `STREAM_WIDTHS_GDB`/`STREAM_WIDTHS_LAYER` if the file names change), (4) re-render. The `netmap-attributes` chunk stops with an error if the new NetMap lacks any field in `NETMAP_KEEP`, and the `snap-flagged` table lists points beyond the snapping tolerance (5 m) or near more than one channel.

### Input

- Points: `data/input/arcgis_online/stream_widths_2026.gdb` (layer `stream_widths_2026`, EPSG:3857, 106 points as of 2026-12-07), an ArcGIS Pro-edited copy of the field survey points snapped to the NetMap layer. Field names are truncated to 10 characters (`Stream_Wid`, `Stream_W_2`, `Stream_W_3` = the three width ranges; `Stream_W_1` = unit; `Survey_Tim`, `Dominant_S`, `Sub_Domina`); blank values are empty strings and are converted to `NA`. Rows have `GlobalID` but no usable `OBJECTID` (GlobalIDs do not match the earlier snapping CSV).
- NetMap: `data/input/netmap/netmap_kenai_focus_20261130.gdb` (layer of the same name, 16,452 segments, NAD83 Albers). Attributes used: `ID`, `CHAN_ID`, `STRM_ORDER`, `AREA_SQKM`, `ELEV_M`, `GRADIENT`, `MEANANNCMS`, `DEPTH_M`, `WIDTH_M` (predicted width).

**History (superseded 2026-12-07 by the GDB point layer above; the old `netmap_stream_widths_snapping_20260925.csv`, 151 rows, is no longer read). Why a snapping layer, not the raw export:** the raw ArcGIS Online field export's GNSS metadata fields (`esrignss_latitude`/`esrignss_longitude`) are populated only when a point is captured live via the device's GPS; points manually repositioned on the map leave those fields blank (16 of 151 raw records were affected). The point geometry itself is always present in the source feature service, so the snapping layer's recalculated `latitude1`/`longitude1` fields have zero missing coordinates. Confirmed via direct query of the ArcGIS Online feature service (`2025_KWF_Stream_Surveys/FeatureServer`, publicly queryable, no login required) that geometry exists for records missing GNSS attribute values.

### Output

All in `data/output/netmap/`, tagged with version parameters:

- `netmap_stream_widths_prepared_<STREAM_WIDTHS_VERSION>.csv` and `.gpkg` — observed widths only, for Terrainworks (who may use them to adjust their output; expect to re-deliver after updates). Columns: `GlobalID`, `survey_datetime`, `latitude`, `longitude`, `crs`, `stream_width_obs_m`, `width_excluded_reason`, `Dominant_Substrate`, `Sub_Dominant_Substrate`. The `OBJECTID` column of earlier deliveries is replaced by `GlobalID`.
- The chapter's HTML output has CSV and GeoPackage download links for the observed widths (`download-observed` chunk, `xfun::embed_file()` wrapped in `knitr::asis_output(paste(...))`; do NOT use `htmltools::tagList()`, it escapes the link into plain text).
- The paired table `netmap_paired` is in memory only (no file written; earlier `netmap_stream_widths_paired_*` files on disk are leftovers and can be deleted). It is observed plus predicted: adds `snap_dist_m`, `n_channels_in_tol`, the NetMap attributes above (`WIDTH_M` keeps its NetMap name as the predicted width), `obs_pred_ratio`, `pair_excluded_reason` and `usable_pair`. No rows are dropped; analyses should filter on `usable_pair`.
- Older `netmap_stream_widths_prepared_20260925.csv` remains on disk from the earlier workflow.

### Processing logic

- **Coordinates:** `latitude`/`longitude` are taken from the point geometry transformed to EPSG:4326 (the layer is stored in Web Mercator, EPSG:3857). A `crs` column records `"EPSG:4326 (WGS 1984), decimal degrees"` for downstream users.
- **Missing units:** points with a width but no unit (6 of 106 on 2026-12-07; 1 more has no width) get `stream_width_obs_m = NA` and a `width_excluded_reason`, since binned ranges like `0-1` are plausible in either feet or meters. They remain in the tables.
- **Snapping check:** distance to the nearest NetMap segment (all within 1.25 m on 2026-12-07) and number of distinct `CHAN_ID`s within `SNAP_TOLERANCE_M` (5 m). Points are not moved in R; snapping is done in ArcGIS Pro.
- **Pairing:** nearest segment via `st_nearest_feature()`; `usable_pair` is TRUE when the observed width exists, snap distance is within tolerance, only one channel is in range, and a predicted width exists (99 of 106 on 2026-12-07). First look: median observed/predicted ratio about 0.15, so draft NetMap widths are well above observations at these sites.
- **Stream width:** the raw data has up to three width measurements per site (`Stream_Width`, `Stream_Width_2`, `Stream_Width_3`), recorded as range strings (e.g. `"0-1"`) with a shared unit field (`Stream_Width_Unit`, `ft` or `m`). A helper function `parse_width_range()` takes the midpoint of each range and converts feet to meters (× 0.3048) as needed; `stream_width_obs_m` (renamed from `stream_width_m` to distinguish field-observed from predicted widths) is the mean of the (up to three) converted values per row, ignoring `NA`s.
- **Environment:** the setup chunk begins with `rm(list = ls())` to clear the R environment on each render.

### Known limitations

- `data/output/netmap/` is an otherwise-empty folder; Git does not track empty directories, so a `.gitkeep` placeholder was added to keep it from disappearing from the working tree. If this folder vanishes again, recreate it before rendering.

------------------------------------------------------------------------

## YK_IP Software Release

### Location

`other/documents/YK_IP_Software_Release/` — downloaded from https://code.usgs.gov/cooperativeresearchunits/alaska/salmon-freshwater-habitat. Developed by the Alaska Cooperative Fish & Wildlife Research Unit (USFWS Research Work Order 230) for Chinook habitat analysis in Yukon-Kuskokwim river basins.

### What it is

Seven Jupyter notebook files (`.ipynb`) containing ArcPy code designed to run inside ArcGIS Pro. All notebooks require `arcpy` (Esri's Python library) and a valid ArcGIS Pro license. Notebooks IP 4–7 also require the **Spatial Analyst** extension. The notebooks cannot be run outside of ArcGIS Pro.

### Pipeline summary

| Notebook | Output | Purpose |
|----|----|----|
| IP 1 | HUC8 polygon subset | Clip NHD HUC8 polygons to NetMap extent |
| IP 2 | Pruned + clipped NetMap reaches | Keep reaches ≥ 5 km² catchment; clip to HUC8 |
| IP 3 | IFSAR DEM mosaic | Merge IFSAR DEM tiles by HUC8 extent |
| IP 4 | RCA polygons | Build Reach Contributing Areas (RCAs) from stream network + DEM via cost allocation |
| IP 5 | Valley bottom polygons | Resample IFSAR; delineate valley bottoms |
| IP 6 | RCA-clipped valley bottoms | Clip valley bottoms to RCA boundaries and clean |
| IP 7 | Valley bottom width table | Tabulate valley bottom width per reach |

### Relevance to this project

The end products — RCAs and per-reach valley bottom width — are key landscape habitat attributes used in salmon End-of-Anadromy (EoA) and End-of-Fish (EoF) spatial models, the eventual modeling goal of this project. The Kenai project already uses NetMap stream networks (same input format). IFSAR DEM is available for the Kenai Peninsula from the same source (USGS National Map). The scripts are geographically adaptable — all file paths and GDB names are user-supplied at the top of each notebook.

### Planned approach

1.  **Understand the pipeline** — read through each notebook to understand inputs, outputs, and logic in plain language before touching any code.
2.  **Assess prerequisites** — confirm: (a) Kenai IFSAR DEM is downloaded, (b) NetMap data is in a `.gdb` format compatible with ArcPy (not only `.gpkg`), (c) Spatial Analyst is licensed in ArcGIS Pro.
3.  **Python orientation** — user is currently Python-illiterate; IP 1 and IP 2 are the simplest notebooks and are good starting points for reading ArcPy code.
4.  **Adapt for Kenai** — modify user-input cells (file paths, GDB names, field names) and run notebook by notebook, checking outputs in ArcGIS Pro at each step.

### Key data notes

- Input NetMap data for the YK project used `.gdb` format; the Kenai project currently stores NetMap in `.gpkg`. ArcPy can read `.gpkg` files, but the scripts assume `.gdb` workspace environments — this will need to be reconciled.
- IFSAR DEM source: https://apps.nationalmap.gov/downloader/ (5m DSM tiles; see IP 4 for details).
- Outputs from this pipeline would likely be stored in `data/input/netmap/` once produced, as reach-level habitat attributes to join to the NetMap network.

------------------------------------------------------------------------

## Open Work and Notes (2026-10-30)

### arcgis_data_intake.qmd (drafted, working)

Path: `chapters/arcgis_data_intake.qmd`. Reads the public KWF feature service (`2025_KWF_Stream_Surveys/FeatureServer/0`) with `arcgislayers`, transforms to EPSG:4326, and saves a dated snapshot `data/input/arcgis_online/kwf_stream_surveys_20261030.gpkg` (444 records). Points listed by `OBJECTID` in `data/input/arcgis_online/excluded_points.csv` (columns `OBJECTID`, `reason`, `date_excluded`; currently empty) are dropped, and the result is written to `data/input/arcgis_online/kwf_stream_surveys_20261030_filtered.gpkg`. A leaflet map shows kept and excluded points with their `OBJECTID`. The filtered file is created when the chapter renders (it does not exist until then). Not yet verified with a full `quarto render`; code was tested chunk by chunk in the R console.

User intent: all other chapters should use the filtered GeoPackage, not the raw snapshot.

### Pending: switch existing_fish_obs.qmd to the filtered snapshot

Not yet done. The KWF 2025 block (`kwf-process` chunk) still reads `data/input/fish_obs/kwf/2025_fish_survey_data.xlsx` (64 rows, OBJECTID 1-64). The snapshot has 444 records (the extra 380 are 2025-10 to 2026-10 surveys). Findings from comparing the two:

- OBJECTIDs 1-64 match between Excel and snapshot; fish counts agree; `OBJECTID` 21 differs (Excel "None", snapshot "Salvelinus sp."). `GlobalID` values differ everywhere. The Excel `date` column equals `as.Date()` of the snapshot's UTC `Survey_Time_and_Date` (100% match); Alaska local date would differ for about 3% of records.
- Snapshot `Latitude`/`Longitude` attributes are empty; take coordinates from the geometry.
- Proposed changes (awaiting user confirmation): read the filtered gpkg; `source = paste0("KWF_", year)`; `siteID = paste0(year, "_", OBJECTID)`; keep UTC dates; have the intake chapter also write an undated `kwf_stream_surveys_filtered.gpkg` that all chapters read; add new species to the 2025 lookup.
- Species in the snapshot missing from `species_lookup_kwf_2025`: Pungitius pungitius, Gasterosteus aculeatus, Oncorhynchus nerka, Cottus cognatus, Dallia pectoralis, Lampetra sp. (lamprey sp.), Osmerus mordax (rainbow smelt), Salvelinus sp. (char sp.), Rana sylvatica (exclude as non-fish), and "Semelparous Oncorhynchus sp." (2 records, no mapping decided). Life stage "tadpole" (7 records, wood frog) is also new.
- User will repair data issues in the species names directly in ArcGIS Online, so re-check the species list after a snapshot refresh before finalizing the lookup.

### Pending: netmap_prep.qmd exclusions

Not done. `data/input/netmap/netmap_stream_widths_snapping_20260925.csv` has its own `OBJECTID` (1-161) and `GlobalID` values that do NOT match the live service (about 20% of widths agree on OBJECTID join; no GlobalID overlap). The service `OBJECTID` exclusion list therefore cannot be applied to the snapping CSV. Options: (a) separate exclusion list keyed to the CSV's own OBJECTIDs, or (b) rebuild the snapping layer from the service snapshot in ArcGIS Pro so IDs match (preferred by the agent).

### Status update (2026-12-08)

- `netmap_prep.qmd` additions (all tested in the console, chapter not re-rendered): (1) `assign-focus-huc` chunk reads `data/input/focus_hucs/focus_hucs_boundaries.gdb` (layer `focus_hucs_boundaries`, 6 polygons, NAD83 Alaska Albers; HUC10 areas Moose River 1902030216 and Lower Kenai River 1902030218, HUC12 areas Headwaters Russian River, Outlet Russian River, Ptarmigan Lake-Ptarmigan Creek, Granite Creek) and joins `focus_huc_code` (HUC12 if present, else HUC10; blank HUC12 is a single space, so it is trimmed), `focus_huc_name` and `focus_huc_area_km2` onto `netmap_paired`. All 106 points fall in exactly one area: 71 Lower Kenai River, 10 Moose River, 25 Outlet Russian River. Granite Creek (190203020406) was deliberately excluded from the width analysis (no LiDAR); no points yet in Ptarmigan Creek. (2) `pair-plots`: observed (x) vs predicted (y) width for usable pairs, 1:1 dashed line, colored by focus area, faceted by `STRM_ORDER`. (3) New section "Feasibility of a Correction Factor" (chunks `corr-data`, `corr-ratio-summary`, `corr-ratio-plot`, `corr-models`, `corr-coefficients`), at the end of the file.
- Correction-factor analysis context: NetMap `WIDTH_M` is bankfull width; the field crew measured wetted width, so part of the gap is definitional. Observed widths are range midpoints (about 38 of 99 equal 0.5 m) and many points share a segment (99 points on 57 segments), so CV is leave-one-segment-out and leave-one-focus-area-out. Models on the log scale: null, A_constant, B_rescale (log obs ~ log pred), C_area, D_area_order; fitted with and without two outliers (observed > 10 m, `OUTLIER_OBS_M`). Findings: obs/pred ratio falls with drainage area (geometric mean 0.17, sd of log ratio about 0.94); a constant multiplier is worse than the null model; B and C improve only modestly (log RMSE about 0.81 vs 0.83 null with all points, 0.66 vs 0.71 without outliers); no model beats null when a focus area is left out; log-scale slopes about 0.3 to 0.4. Stream order and focus area are partly confounded. Scope agreed with user: assessment of feasibility only, no corrected NetMap output yet. User intends this to justify bringing in external bankfull width observations. Prose in the section is an AI draft for the user to edit.
- Possible next steps: log-log observed vs predicted plot with fitted lines; check the two large observed widths (about 13 m Moose River order 1, 16 m Lower Kenai River order 1) in field data; find external bankfull width data.

### Status update (2026-12-07)

- `netmap_prep.qmd` now reads the GDB point layer and NetMap GDB (see its section); the stray `xfun::` chunk and the old CSV-based exclusion question are moot. It has not been rendered end to end since the rewrite; verify the download links and inline text.
- The predicted width now exists in the data (`WIDTH_M` from NetMap, kept under that name in `netmap_paired`). For the 11/12 plotting plan, `AREA_SQKM`, `ELEV_M`, `STRM_ORDER` are available; HUC and DEM type are not, so ask where they come from. Suggested first look: observed vs predicted width colored by stream order.
- Uncommitted: `netmap_prep.qmd`, `AGENTS.md`, the user's agent_context note, the untracked filtered KWF gpkg, several `docs/` files. Leftover files in `data/output/netmap/` (`..._paired_nm20261130_pts20261207.*`) can be deleted.
- Still open: the `existing_fish_obs.qmd` switch to the filtered KWF snapshot and the intake chapter's undated filtered gpkg (below).

### Status update (2026-11-13)

- The intake chapter has now been rendered: `data/input/arcgis_online/kwf_stream_surveys_20261030_filtered.gpkg` exists on disk (untracked in Git as of this date). `excluded_points.csv` is still header-only.
- Still not done: the `existing_fish_obs.qmd` switch to the filtered snapshot (user go-ahead given in principle, specific proposals above not explicitly confirmed, "Semelparous Oncorhynchus sp." mapping undecided), and the `netmap_prep.qmd` exclusion approach (user chose Option A, but it does not work; options (a) separate list keyed to the CSV's OBJECTIDs or (b) rebuild the snapping layer from the snapshot are awaiting a user decision). Also still to do: write an undated `kwf_stream_surveys_filtered.gpkg` from the intake chapter.
- `netmap_prep.qmd` has uncommitted user edits: a new subsection heading "Reconciling Field Survey Observations of Stream Width" and a stray incomplete chunk at the end (`xfun::` with nothing after it) that will error on render; the user presumably intends an `embed_file()` call.
- User's 11/12/2026 note (next session): plot observed vs predicted channel width, segregated by HUC, DEM type and elevation, looking for trends; also plot channel width against basin area and decide how to segregate. No predicted-width data are in the repo yet, so ask where they come from (likely Terrainworks NetMap output) before starting.

### Git and line endings (2026-10-30)

- A pull/push sync (ort merge `cfaa9fd`) was audited and found clean: no conflicts, and all local intake work intact. The remote side only deleted `data/input/fish_obs/kbnerr/Walker et al. 2009 ... .pdf` (not referenced by any chapter) and converted `fish-habitat-mapping.Rproj` from CRLF to LF.
- Added `.gitattributes` (`* text=auto`, `*.Rproj text eol=lf`, and `binary` for gpkg, xlsx, xls, docx, pdf, png) to stop CRLF/LF churn between machines. `git add --renormalize .` changed nothing else. Committed in `ca1b606`.

### Note on editing this repo

The `edit` tool corrupted `chapters/arcgis_data_intake.qmd` (merged text into the YAML closing `---`) even for a single-line replacement. After any edit, re-read the file; use a full `write` rewrite if something looks wrong.

------------------------------------------------------------------------

## Recent Updates (2026-10-14)

### Chapter/subchapter reorganization

Restructured the book into a scientific-report layout per the user's 2026-10-14 agent context notes (Preface, Introduction, Acknowledgements, Methods grouped by theme, Results, Discussion, References):

- Moved `focus_areas.qmd`, `field_site_selection.qmd`, and `netmap_prep.qmd` into `chapters/geographic_data/`.
- Moved `existing_fish_obs.qmd` (and its `existing_fish_obs_files/` figure asset folder, used for docx figure output) into `chapters/fish_habitat_data/`.
- `_quarto.yml`'s `book.chapters` list now groups those two folders under `part: "Methods - Geographic Data"` and `part: "Methods - Fish Habitat Data"`. Quarto books cannot nest parts, so there is no literal "Methods" sidebar entry on its own — the user chose to bake "Methods - " into each part's label text instead, so the two theme parts sit at the top level of the chapter list.
- Added four new placeholder chapters (title + "Content TK.", matching the existing `summary.qmd` pattern that was removed): `chapters/acknowledgements.qmd`, `chapters/results.qmd`, `chapters/discussion.qmd`, and `chapters/fish_habitat_data/new_fish_obs.qmd` (a future chapter for newly collected fish observation data, including a planned direct ArcGIS Online intake).
- Deleted `chapters/summary.qmd` (superseded by the new separate Results and Discussion chapters) and the orphaned root-level `fish_status.qmd` (removed from the book back in July 2026 but never deleted from disk).
- Updated `bibliography:` front matter in `focus_areas.qmd` and `existing_fish_obs.qmd` from `../references.bib` to `../../references.bib` to account for the extra folder depth.
- Fixed two stale cross-chapter links in `field_site_selection.qmd`: the hardcoded `[Chapter 2](focus_areas.qmd)` label (chapter numbers shift once parts are introduced, so this is now a plain, un-numbered link) and the dangling `[Chapter 4](fish_status.qmd)` reference (rewritten as prose noting the ArcGIS Pro Trace Network approach as a planned future enhancement, since no chapter anywhere implements it).
- Full `quarto render` (HTML + docx) confirmed successful after the move; the part headers render correctly in the HTML sidebar.

### Standalone ArcGIS Online Data Intake chapter (historical; later moved into the Fish Habitat Data part)

Added `chapters/arcgis_data_intake.qmd` as a new standalone, top-level placeholder chapter (title + "Content TK."), positioned right after Acknowledgements and before the two Methods parts. The user requested this separation because the ArcGIS Online feature-service intake it will document is shared infrastructure feeding multiple downstream chapters (New Fish Observations today, and eventually NetMap Preparation, which currently reads a downloaded Field Maps CSV export instead of a live feed) rather than being specific to one theme. Updated `chapters/fish_habitat_data/new_fish_obs.qmd`'s placeholder text to reference this new chapter instead of describing the intake itself.

------------------------------------------------------------------------

## Recent Updates (2026-09-25)

### New chapter: NetMap Preparation

Added `netmap_prep.qmd` as a new chapter after `field_site_selection.qmd` (registered in `_quarto.yml`). See the dedicated `netmap_prep.qmd` section above for full details on inputs, outputs, and processing logic.

### Docx rendering bug fixes

A full `quarto render` of the book (needed once the new chapter was added) surfaced two pre-existing, unrelated bugs that blocked the Word (docx) output:

1. **`existing_fish_obs.qmd` — raw HTML in docx target.** The `summary-table-render` chunk's `kableExtra::kable_styling(bootstrap_options = "striped")` and `scroll_box()` calls both force literal HTML (Bootstrap CSS classes and a scrolling `<div>` only make sense in HTML), which Pandoc cannot embed in a `.docx` file. This was **not** a leaflet/htmlwidget problem — installing `webshot2` did not fix it, since `kable_styling()`/`scroll_box()` output is raw HTML text, not a screenshot-able htmlwidget. Fixed by wrapping both calls in `if (knitr::is_html_output())`, so the docx version falls back to a plain `knitr::kable()` table.
2. **`netmap_prep.qmd` — missing output folder.** `data/output/netmap/` did not exist at render time (Git does not track empty directories), causing `write_csv()` to fail. Recreated the folder with a `.gitkeep` placeholder.

`webshot2` is now installed in the project R environment and remains useful for genuine htmlwidget-in-docx cases (e.g. if a leaflet map is ever needed in the Word output), even though it was not the fix for either bug above.

------------------------------------------------------------------------

## Previous Updates (2026-07-23)

### Chapter removals and restructuring

- **Removed `fish_status.qmd`** (former Chapter 4, "Knowledge Status of Fish Presence/Absence") from the book. Its intended content and workflow (network classification, Trace Network tools, reach-level status assignment) is now addressed in `field_site_selection.qmd` (now Chapter 4 after removal). The chapter list in `_quarto.yml` has been updated accordingly.

### Code folding standardization

All chapters now render with consistent code folding behavior:
- Code blocks are **collapsed by default** with a clickable "Show code" button
- Applied to: `index.qmd`, `intro.qmd`, `focus_areas.qmd`, `existing_fish_obs.qmd`, `field_site_selection.qmd`, and `summary.qmd`
- **YAML configuration:** Each chapter now includes in the `format.html` section:
  ```yaml
  code-fold: true
  code-summary: "Show code"
  ```

### MS Word output format

Added MS Word (DOCX) as an output format alongside HTML:
- **Config location:** `_quarto.yml` → `format.docx` section with:
  - `toc: true` — includes table of contents
  - `toc-depth: 3` — matches HTML TOC depth
  - `number-sections: true` — preserves section numbering
- **Navbar download button:** Added a download icon to the HTML navbar that links to the generated Word document:
  - **Config:** `format.html.navbar.tools` in `_quarto.yml`
  - **Icon:** `download` (display icon next to GitHub button)
  - **Text:** "Download as Word"
  - **Target:** `fish-habitat-mapping.docx` in project root

**Publishing note:** After rendering with `quarto render`, the generated `fish-habitat-mapping.docx` file must be committed and pushed to GitHub for the download link to work on the published site.

------------------------------------------------------------------------

## Deployment

### GitHub Pages (current method)

The book is published via GitHub Pages. Rendered output goes to `docs/` (`output-dir: docs` in `_quarto.yml`). `docs/` is committed to the repo and served by GitHub Pages.

**To publish an update:**

1.  Render the book (`quarto render` in the Terminal, or Render Book in RStudio).
2.  Commit and push — include the `docs/` folder.

**One-time repo setup** (already done): In the GitHub repo → Settings → Pages, set source to `Deploy from a branch`, branch `main`, folder `/docs`.

### Large data file notes

- The AFFI Excel (19MB) and AWC GDB are excluded from the repo; pre-processed GeoPackages are used instead.
- **Never commit raw multi-file formats** (shapefiles, GDBs) — always use single-file GeoPackages.
- If adding a new large data source, save a pre-processed GeoPackage to `data/input/fish_obs/<source>/`, archive raw processing in an `eval: false` chunk, and read from the GeoPackage in the active chunk.
- `data/input/fish_obs/lookups/` CSV files must be included in the repo — they are read at render time.
- `data/output/` contains `kenai_fish_obs.gpkg` and `kenai_anadromous_fish_obs.gpkg` (from `existing_fish_obs.qmd`), `field_sites/stratified_survey_sites.gpkg` (from `field_site_selection.qmd`), and `netmap/netmap_stream_widths_prepared_20260925.csv` (from `netmap_prep.qmd`).
- Empty output subfolders (e.g. `data/output/netmap/`) need a `.gitkeep` placeholder file, or Git will silently drop them from the working tree since it does not track empty directories.
