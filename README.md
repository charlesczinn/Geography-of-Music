# The Geography of Music: 1940–2015

A spatial analysis of place references in popular music lyrics, examining how geographic mentions in song lyrics reflect demographic and regional patterns in the United States.

## Project Description

This project extracts place names from a large corpus of song lyrics using a rule-based gazetteer approach, geocodes them, maps them to U.S. census tracts, and joins tract-level demographic data to analyze the geographic and demographic drivers of lyrical place references — both overall and by macro genre.

## Requirements

### Python dependencies

```bash
pip install -r requirements.txt
```

### Data

Several data files are required before running the notebook. See [`data/README_data.md`](data/README_data.md) for full instructions on how to obtain each file.

### API keys

Two sections of the notebook require external API keys:

| Section | API | Where to get a key |
|---|---|---|
| 2.4 Last.fm Genre Tagging | Last.fm | https://www.last.fm/api/account/create |
| 2.5 Geocoding | Geocodio | https://www.geocod.io |

These sections can be **skipped** if using the pre-generated `data/place_mentions_with_artist_tags_and_coords.xlsx` file (see `data/README_data.md`). All API keys have been removed from the notebook.

## Repository Structure

```
geography-of-music/
├── README.md
├── requirements.txt
├── .gitignore
├── combined_notebook.ipynb      # Main analysis notebook
├── data/
│   ├── README_data.md           # Instructions for obtaining data files
│   ├── 2025_Gaz_state_national.txt
│   ├── R50137299_SL140.csv
│   └── newPlace_list_forFiltering.xlsx
└── outputs/                     # Generated on run — not tracked by git
```

## Running the Notebook

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Follow `data/README_data.md` to place all required data files
4. Open `combined_notebook.ipynb` and run from top to bottom

Sections 2.1–2.3 (corpus processing) are computationally intensive and may take significant time on first run. Sections 2.4 and 2.5 require API keys and can be skipped using the pre-generated intermediate file.

## Notebook Structure

| Section | Description |
|---|---|
| 1. Setup | Imports, file paths, and constants |
| 2. Data Processing | Matrix construction, gazetteer building, place name extraction, genre tagging, geocoding, spatial mapping, demographic join |
| 3. Descriptive Analysis | Genre frequency, top place mentions, proportional symbol maps, DBSCAN clustering |
| 4. Statistical Analysis | OLS regression, Gradient Boosting (song count and genre shares), regional chi-square test, region-augmented ML models |
| 5. Conclusion | Summary of findings |
| 6. Limitations & Ethical Considerations | Methodological caveats and ethics statement |

## Authors

Charles Zinn & Gus Stephens, Department of Geography, University of Utah
