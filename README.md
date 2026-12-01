# Do Migration Communities Reflect Similar Country Profiles?

A network and clustering analysis of bilateral migrant stocks in 2000.
Course project, *Social Media Analytics* — Aya Achour, 30 November 2026.

**Report (PDF):** [`report/Project_Report_Aya_Achour.pdf`](report/Project_Report_Aya_Achour.pdf)
**Main notebook (with all code and outputs):** [`notebooks/02_migration_communities_report.ipynb`](notebooks/02_migration_communities_report.ipynb)

## Research question
Do groups of countries that exchange many migrants (network communities) also share similar economic and social characteristics? Which countries are the hubs, sources and bridges of the migration network?

## Main findings
- The year-2000 migration network (132 countries, 295 links of at least 100,000 migrants, covering 73% of all migrants) has **12 stable communities** (Louvain modularity 0.64); 84% of the migrants on its links move inside a community.
- The communities follow **geography and history** (Americas and Pacific Rim, Europe, UK-centred English-speaking world, post-Soviet space, South Asia and the Gulf, Middle East, ...). Agreement with World Bank regions is high (adjusted mutual information 0.56), with country profiles (13 World Bank indicators, k-means clusters) only 0.16, and with income group 0.12. All are above chance (permutation tests), but economic profile explains little.
- Countries in the same community resemble each other mostly in **demographic** indicators (fertility, life expectancy, infant mortality), **not in income**.
- **Net destinations** are much richer and more urban than net sources (median GDP per capita about US$ 24,000 against 2,500), but the biggest hubs are not only high-income countries (5 of the 15 largest host countries had a GDP per capita below US$ 10,000).
- The results are robust to the clustering method, the number of clusters, missing-data handling, the community algorithm and the link threshold (50,000 / 100,000 / 200,000).

## Repository structure
```
├── README.md
├── requirements.txt
├── report/
│   └── Project_Report_Aya_Achour.pdf        # report, generated from the notebook
├── notebooks/
│   ├── 01_data_collection.ipynb             # builds the network and downloads World Bank indicators (needs internet)
│   └── 02_migration_communities_report.ipynb# full analysis and report (Title, Introduction, Methods, Results, Conclusions, References)
├── data/
│   ├── raw/
│   │   └── bilateral_migration_2000.csv     # World Bank Global Bilateral Migration Database, year 2000, total
│   └── processed/
│       ├── node_attributes_2000.csv         # 132 countries: indicators, totals, region, income group
│       ├── edges_2000.csv                   # 295 directed links (origin -> destination, migrants)
│       ├── bilateral_pairs_2000.csv         # all 23,718 positive country pairs (for threshold checks)
│       ├── node_results_2000.csv            # centralities, community, attribute cluster, PCA scores
│       ├── attribute_coverage.csv, threshold_sensitivity.csv, provenance.json
│       └── table_*.csv                      # result tables (method comparison, agreement tests, assortativity, Kruskal-Wallis)
└── figures/                                 # fig1-fig5 used in the report
```

## Data
- **Migration:** World Bank, *Global Bilateral Migration Database*, matrix for 2000, both sexes (Özden, Parsons, Schiff and Walmsley 2011). Values are **migrant stocks** (people born in A living in B), not yearly flows. https://datacatalog.worldbank.org/search/dataset/0039577/global-bilateral-migration-database
- **Country indicators:** World Bank, *World Development Indicators*, year 2000 (nearest year within ±2 years if missing). Download date and indicator codes are in `data/processed/provenance.json`.
- Please check the World Bank Data Catalog pages for the terms of use of the data.

## How to reproduce
1. Install the packages: `pip install -r requirements.txt` (Python 3.10+).
2. *(Optional, needs internet)* Run `notebooks/01_data_collection.ipynb` to rebuild everything in `data/processed/` from the raw matrix and the World Bank API. The processed files are already included, so this step can be skipped.
3. Run `notebooks/02_migration_communities_report.ipynb` from top to bottom. It reads `data/processed/`, runs the whole analysis (about 2 minutes), and rewrites the figures and tables. All random steps use a fixed seed (2026), so results are reproducible.

## Limitations
Migrant **stocks** of a single year; links below 100,000 migrants are not in the network; geography is measured by World Bank regions only (colonial, language and distance data were not collected); attribute clusters are weakly separated and some indicator values were imputed; income group and region are today's World Bank classifications. The findings are associations, not causal effects. Details are in the report.
