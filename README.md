# Housing Sales in Turkey: Financing and Buyer Composition across 81 Provinces, 2013–2026

ECON 332 Big Data Analytics, Istanbul 29 Mayıs University, Fall 2026. Final project.

## Research question
How did the financing and buyer composition of housing sales across Turkey's 81 provinces change between 2013 and 2026?

## Purpose
An exploratory data analysis (EDA) of official monthly housing sales statistics. The project describes patterns; it does not estimate causal effects.

## Data sources
| Dataset | Source | Downloaded on |
| --- | --- | --- |
| Housing sales by province (total, mortgaged, foreign buyers) | TÜİK, Housing Sales Statistics | _to be filled_ |
| Province population | TÜİK, Address Based Population Registration System | _to be filled_ |
| Housing loan interest rate | CBRT EVDS | _to be filled_ |

Raw files are stored unchanged in `data/raw/`.

## Folder structure
```
data/raw/         original downloaded files (never edited)
data/processed/   cleaned data produced by the notebook
notebooks/        analysis notebook
figures/          figures produced by the notebook (PNG, 300 dpi)
tables/           tables produced by the notebook (CSV)
report/           final report (Word/PDF)
```

## Requirements
Python 3.10+ and the packages in `requirements.txt`:
```
pip install -r requirements.txt
```

## How to run
**Google Colab:** open `notebooks/analysis.ipynb` from GitHub in Colab (File → Open notebook → GitHub tab), then Runtime → Run all. The first cell clones this repository so the relative paths work.

**Locally:** clone the repository, install the requirements, open `notebooks/analysis.ipynb` in Jupyter and run all cells.

## Reproducibility
Running the notebook from top to bottom recreates every file in `data/processed/`, `figures/` and `tables/` from the raw files.

## Use of AI
AI tools (Claude) were used for guidance on planning, code and writing, as permitted by the course syllabus. All analysis choices were reviewed and the code can be explained by the author.
