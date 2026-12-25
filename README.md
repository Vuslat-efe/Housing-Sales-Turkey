# How Are Homes Paid For, and Who Buys Them? Housing Sales in Turkey's 81 Provinces, 2013–2026

ECON 332 Big Data Analytics, Istanbul 29 Mayıs University, Fall 2026. Final project.

## Research question
How did the financing and buyer composition of housing sales across Turkey's 81 provinces change between 2013 and 2026?

After a first look at the market (total sales over time, homes sold per 1,000 people by province), it answers three sub-questions:

1. How did the share of mortgaged sales in total housing sales move with mortgage interest rates?
2. In which provinces do foreigners buy the most homes?
3. How did home sales to foreigners change after the citizenship rule changes?

The project is an exploratory data analysis (EDA). It describes patterns in official data and does not estimate causal effects.

## Data sources
All files were downloaded on 19 December 2026 and are stored unchanged in `data/raw/`.

| Dataset | Source | Frequency |
| --- | --- | --- |
| Housing sales by province, sale type and status (DF_SATIS_SEKLI_DURUMU_ILILCE) | TÜİK data portal | Monthly |
| Housing sales to foreigners by province (DF_YABANCILARA_SATILAR_ILILCE) | TÜİK data portal | Monthly |
| Population by province (DF_ADNKS_T30) | TÜİK data portal | Yearly |
| Housing loan interest rate, TL, weighted average (TP.KTF12) | CBRT EVDS | Monthly |

Coverage: 81 provinces, January 2013 – November 2026 (167 months). TÜİK revised the housing sales series back to 2013 in February 2026; this project uses the revised numbers.

## Folder structure
```
data/raw/         original downloaded files (not edited)
data/processed/   housing_panel.csv, the clean table made by notebook 01
notebooks/        01_data_cleaning.ipynb, 02_eda.ipynb
figures/          8 figures made by notebook 02 (PNG)
tables/           3 tables made by notebook 02 (CSV)
```

## How to run
Run the notebooks in this order:

1. `notebooks/01_data_cleaning.ipynb` reads the four raw files and saves `data/processed/housing_panel.csv` (13,527 rows × 17 columns).
2. `notebooks/02_eda.ipynb` reads the clean table and saves all figures and tables.

**Google Colab:** open a notebook from GitHub in Colab, for example
https://colab.research.google.com/github/Vuslat-efe/Housing-Sales-Turkey/blob/main/notebooks/01_data_cleaning.ipynb,
and run the cells from top to bottom. The first cell clones this repository, so the relative paths work.

**Locally:** clone the repository and run `pip install -r requirements.txt`. The notebooks use paths from the repository folder, so in Jupyter replace the first (Colab) cell with `%cd ..` and then run the rest.

## Outputs
| File | Content |
| --- | --- |
| `figures/fig1_monthly_sales.png` | Monthly housing sales, Türkiye |
| `figures/fig2_sales_per_1000_hist.png` | Homes sold per 1,000 people, 81 provinces, 2025 |
| `figures/fig3a_mortgage_vs_other.png` | Mortgaged and other sales |
| `figures/fig3b_share_vs_rate.png` | Mortgage share vs mortgage interest rate |
| `figures/fig4_mortgage_share_box.png` | Mortgage share across provinces, by year |
| `figures/fig5_top10_foreign.png` | Top 10 provinces, sales to foreigners |
| `figures/fig6_foreign_yearly.png` | Yearly total sales to foreigners with rule changes |
| `figures/fig7_foreign_share_metro.png` | Foreign share, metropolitan vs other provinces |
| `tables/table1_sales_per_1000.csv` | Homes sold per 1,000 people, 2025 |
| `tables/table2_mortgage_share_provinces.csv` | Highest, median and lowest province by mortgage share, each year |
| `tables/table3_foreign_by_period.csv` | Average monthly sales to citizens and foreigners, by rule period |

## Use of AI
I used Claude (Anthropic) for help with planning, writing and explaining Python code, checking sources and editing the English of the report. I ran and checked all code myself in Google Colab. The analysis choices and the final text are my responsibility.
