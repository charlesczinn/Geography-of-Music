# Data Sources

This file documents all data required to run `combined_notebook.ipynb` and explains how to obtain files that are not included in this repository.

---

## Files included in this repository

These files are either public domain, produced by the authors, or small enough to commit directly.

| File | Source | Notes |
|---|---|---|
| `2025_Gaz_state_national.txt` | U.S. Census Bureau | Public domain. State-level gazetteer. |
| `R50137299_SL140.csv` | Social Explorer (2020 Decennial Census) | Tract-level demographic variables. |
| `newPlace_list_forFiltering.xlsx` | Authors | Manually curated place name filter list used in gazetteer construction. |

---

## Files not included — must be obtained separately

### 1. LyricFind Corpus — `data/txt/`

The lyric corpus is a licensed dataset and cannot be publicly redistributed.

**Contact:** Sound and Music Computing Laboratory, National University of Singapore (NUS)  
**Reference:** LyricFind Corpus (2015)

Once obtained, place the following three files in `data/txt/`:

```
data/txt/LF_SUBTLEX_merged_20150719.txt
data/txt/LFID_WordIDs.txt
data/txt/metadata_plus_LNS_360919_lyrics_20150707.txt
```

These files are required to run **Sections 2.1–2.3** of the notebook.

---

### 2. Census TIGER/Line Shapefiles — `data/shp/`

Download the 2023 TIGER/Line shapefiles from the U.S. Census Bureau:  
https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html

The following files are required. Place them in the directory structure shown:

**National-level files** (place in `data/shp/`):
- `tl_2023_us_state.shp` (+ `.dbf`, `.prj`, `.shx`)
- `tl_2023_us_county.shp` (+ `.dbf`, `.prj`, `.shx`)
- `tl_2023_us_cbsa.shp` (+ `.dbf`, `.prj`, `.shx`)

**State-level place files** (one folder per state FIPS code):
```
data/shp/places/{state_fips}/tl_2023_{state_fips}_place.shp
```

**State-level tract files** (one folder per state FIPS code):
```
data/shp/tracts/{state_fips}/tl_2023_{state_fips}_tract.shp
```

These files are required to run **Section 2.7** of the notebook.

---

### 3. SimpleMaps U.S. Cities Database — `data/simplemaps_uscities_basicv1.93/`

Download the free basic dataset from SimpleMaps:  
https://simplemaps.com/data/us-cities

Place the downloaded file at:
```
data/simplemaps_uscities_basicv1.93/uscities.xlsx
```

Please review the SimpleMaps licence before redistribution.  
This file is required to run **Section 2.2** of the notebook.

---

### 4. API-generated intermediate file — `data/place_mentions_with_artist_tags_and_coords.xlsx`

This file is produced by Sections 2.4 (Last.fm genre tagging) and 2.5 (Geocodio geocoding) of the notebook. Running those sections requires:

- A **Last.fm API key**: https://www.last.fm/api/account/create
- A **Geocodio API key**: https://www.geocod.io

If you do not have these keys, a pre-generated version of this file can be requested from the authors. Place it at:

```
data/place_mentions_with_artist_tags_and_coords.xlsx
```

This file is required to run **Sections 2.6 onwards**.

---

## Full data directory layout

Once all files are in place, your `data/` directory should look like this:

```
data/
├── README_data.md
├── 2025_Gaz_state_national.txt
├── R50137299_SL140.csv
├── newPlace_list_forFiltering.xlsx
├── place_mentions_with_artist_tags_and_coords.xlsx   ← API-generated or provided
├── txt/
│   ├── LF_SUBTLEX_merged_20150719.txt
│   ├── LFID_WordIDs.txt
│   └── metadata_plus_LNS_360919_lyrics_20150707.txt
├── shp/
│   ├── tl_2023_us_state.shp  (+ .dbf .prj .shx)
│   ├── tl_2023_us_county.shp (+ .dbf .prj .shx)
│   ├── tl_2023_us_cbsa.shp   (+ .dbf .prj .shx)
│   ├── places/
│   │   ├── 01/  (Alabama)
│   │   ├── 04/  (Arizona)
│   │   └── ...  (all contiguous states + DC)
│   └── tracts/
│       ├── 01/
│       ├── 04/
│       └── ...
└── simplemaps_uscities_basicv1.93/
    └── uscities.xlsx
```
