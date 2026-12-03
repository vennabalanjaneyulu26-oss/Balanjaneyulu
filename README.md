# Mapping Regional Vulnerability to the UK Cost-of-Living Crisis

It downloads ONS household income, price and boundary data for all 361 UK Local Authorities, converts
income into real (inflation-adjusted) GDHI per head, maps where purchasing power fell most
between 2021 and 2023 (RQ1), and runs K-Means clustering across several feature/`k`
scenarios to identify groups of vulnerable Local Authorities and test whether those groups
form coherent geographic patterns (RQ2).

All code lives in `Dissertationcode.ipynb` (43 cells: 32 code cells, 10 empty markdown cells used as
section breaks, and an empty last cell).

## Research questions

- **RQ1:** How has the cost-of-living crisis evolved spatially across UK Local Authorities
  between 2021 and 2023? Which regions experienced the largest declines in household
  purchasing power?
- **RQ2:** Can K-Means clustering identify meaningful and interpretable clusters of
  geographically vulnerable Local Authorities? Do such clusters exhibit coherent spatial
  patterns?

## Data

| | |
|---|---|
| Income | ONS Regional GDHI by Local Authority, 1997–2024 edition: Table 1 (total GDHI, £ million), Table 2 (population), Table 3 (GDHI per head, £) |
| Prices | ONS CPI all items, series D7BT (2015 = 100), annual averages: 2021 = 111.6, 2022 = 121.7, 2023 = 130.5 |
| Boundaries | ONS Local Authority Districts, May 2024, UK BUC (ArcGIS FeatureServer), British National Grid (EPSG:27700) |
| Geography | 361 UK Local Authorities (England, Wales, Scotland, Northern Ireland) |
| Years | 2021–2023 |
| Unit | GDHI **per head**, converted to 2021 prices |

No data files need to be downloaded by hand. The notebook downloads everything on the first
run, saves it in `outputs/data/`, and reuses the saved files on later runs. Internet access
to `www.ons.gov.uk` and `services1.arcgis.com` is needed for the first run.

## Requirements

Python 3.12 with:

```
numpy
pandas
openpyxl      # needed by pandas.read_excel
requests
geopandas
matplotlib
scikit-learn
scipy
```

```bash
pip install numpy pandas openpyxl requests geopandas matplotlib scikit-learn scipy
```

No specialist spatial-statistics libraries (`libpysal`, `esda`) are used. Neighbours are
built with geopandas and SciPy's `cKDTree`.

Cells 0 and 1 install packages from inside the notebook (`!pip install geopandas`, then
`!pip install "numpy<2" "geopandas<1.0" --force-reinstall`). In the stored run these
produced numpy/pandas dependency conflicts in the Anaconda environment. If the packages are
already installed with the command above, skip cells 0 and 1.

## Running it

All paths are relative to the **current working directory**, so start Jupyter from the
project folder and run the cells in order. Outputs are created automatically:

```
project-folder/
├── doc_2.ipynb
└── outputs/                  ← created by cell 4
    ├── data/                 ← downloaded ONS files
    ├── tables/               ← CSV results
    └── figures/              ← PNG charts and maps
```

| Cell | What it does | Writes |
|---|---|---|
| 0–1 | Installs geopandas (optional, see Requirements). | |
| 2 | Imports libraries (pandas, numpy, geopandas, matplotlib, scikit-learn, scipy). | |
| 4 | Settings: output folders, study years `2021–2023`, `SEED = 42`, cluster colours and names. | `outputs/` folders |
| 6 | Helper functions: `download()` saves a file only if it is not already saved; `add_london_inset()` adds an enlarged London panel to maps. | |
| 8 | Downloads the GDHI workbook and reads Tables 1–3 (header on row 4), keeping 2021–2023. 361 rows in each table. | `data/gdhi_la_2024.xlsx` |
| 9 | Downloads CPI D7BT and keeps the 2021–2023 annual averages. Prices rose 16.9%. | `data/cpi_d7bt.json` |
| 10 | Downloads the 361 boundary shapes in two pages of 200. | `data/lad_0.geojson`, `data/lad_200.geojson` |
| 11 | Joins income, population and boundaries on the LA code (361 matched, 0 missing) and adds `country` from the first letter of the code. | |
| 12 | Converts GDHI per head to 2021 prices and calculates nominal and real change (2021→2023, 2021→2022, 2022→2023). Prints a worked example for Cardiff. | |
| 14 | Engineers the clustering features and removes two outliers (City of London, Isles of Scilly), leaving 359 LAs for clustering. | |
| 15 | `build_neighbours()`: neighbours = LAs sharing a border (`touches`) + 4 nearest LAs by centroid (`cKDTree`). Built for all 361 LAs and for the 359 clustered LAs. | |
| 17 | **RQ1** national picture: UK real change and number of LAs that lost purchasing power. | |
| 18 | **RQ1** change by period (one dot per LA, median bar). | `fig1_periods.png` |
| 19 | **RQ1** population-weighted real change by region, with the largest LA fall in each. | `table1_regions.csv` |
| 20 | **RQ1** regional bar chart with the UK figure as a dashed line. | `fig2_regions.png` |
| 21 | **RQ1** ten largest and ten smallest falls. | `table2_largest_falls.csv`, `table3_smallest_falls.csv` |
| 22 | **RQ1** map of real change (red = fall, blue = rise) with London inset. | `fig3_real_change_map.png` |
| 23 | **RQ1** each LA's neighbours' average real change, and the correlation between an LA's change and its neighbours' average. | |
| 24 | **RQ1** classifies each LA as Low-Low, Low-High, High-High or High-Low against the LA mean, and maps it. | `fig4_spatial_pattern_map.png` |
| 26 | Prints the RQ1 answer. | |
| 28 | **RQ2** K-Means for Scenarios A, B, C with k = 2…6: silhouette, Davies–Bouldin, inertia, cluster sizes. | |
| 29 | **RQ2** stability: seed ARI (10 refits) and bootstrap ARI (100 resamples). | |
| 30 | **RQ2** combines quality and stability; plots silhouette and bootstrap ARI by k. | `table4_model_selection.csv`, `fig5_model_selection.png` |
| 31 | **RQ2** fits the final model (Scenario A, k = 4) and renames clusters C1–C4 from their centres. | |
| 32 | **RQ2** cluster profiles and Kruskal–Wallis tests; prints typical members. | `table5_cluster_profiles.csv` |
| 33 | **RQ2** scatter of income level vs real change, coloured by cluster. | `fig6_cluster_scatter.png` |
| 34 | **RQ2** cluster map (excluded LAs in grey). | `fig7_cluster_map.png` |
| 35 | **RQ2** cluster-by-region cross-tab with χ² test and Cramér's V. | `table6_region_by_cluster.csv` |
| 36 | **RQ2** for each cluster, % of neighbours in the same cluster vs % expected at random. | |
| 37 | **RQ2** permutation test: same-cluster neighbour share vs 999 random shufflings of the labels. | |
| 38 | **RQ2** sensitivity: agreement between Scenario A and Scenario B at k = 4 (ARI). | |
| 39 | Prints the RQ2 answer. | |
| 41 | Exports the full results for all 361 LAs and prints every cluster's members. | `la_results.csv` |

Cells 8–15 must run before any of the analysis cells, since everything else uses the merged
`la` and `clus` tables and the neighbour lists.

## Features

Built per Local Authority from the 2021–2023 series:

- `real_YYYY` — GDHI per head in 2021 prices: `ph_YYYY × CPI(2021) / CPI(YYYY)`.
- `real_change` — real % change from 2021 to 2023; the main RQ1 measure.
- `real_change_21_22`, `real_change_22_23` — real % change in each year.
- `real_level` — mean real GDHI per head over 2021–2023.
- `log_level` — log of `real_level`, to reduce the skew from very high-income London boroughs.
- `volatility` — standard deviation of the two annual real changes.

All features are standardised with `StandardScaler` before clustering, since K-Means uses
Euclidean distance and the raw features are on very different scales.

## Method

**RQ1.** Real change is summarised nationally, by period, by region (population-weighted,
from summed GDHI and population) and by LA, and mapped. Spatial pattern is checked by
comparing each LA with the average of its neighbours (shared border + 4 nearest centroids):
a Pearson correlation, and a Low-Low / High-High / Low-High / High-Low classification
relative to the LA mean.

**RQ2.** Three feature scenarios are tested:

| Scenario | Features |
|---|---|
| A | `log_level` + `real_change` |
| B | `log_level` + `real_change` + `volatility` |
| C | `real_change` + `volatility` |

For each scenario, K-Means is fitted for k = 2…6 (`n_init=50`, `random_state=42`) and
scored on silhouette, Davies–Bouldin and inertia. Every configuration is then checked for
stability: refitted across 10 seeds (mean pairwise Adjusted Rand Index) and on 100
bootstrap resamples (mean ARI against the full model). The final model is chosen on both
quality and stability, not silhouette alone.

Spatial coherence of the final clusters is tested with a cluster-by-region χ² test
(Cramér's V), the share of same-cluster neighbours per cluster against the share expected
at random, and a permutation test (999 shufflings of the cluster labels).

## Results from the stored run

**RQ1**

- UK GDHI per head: £21,844 (2021) → £24,451 (2023), +11.9% nominal against +16.9% prices,
  so **−4.3% real**.
- 350 of 361 LAs lost purchasing power; the mean change was −3.7% in 2021→2022 and −0.6% in
  2022→2023.
- Largest regional falls: Wales (−6.0%), North East (−5.9%), London (−5.0%). Most
  resilient: Northern Ireland (−2.1%), South West (−3.0%), Scotland (−3.3%).
- Correlation with the neighbours' average change: r = 0.178. 97 Low-Low LAs, concentrated
  in London, Wales and the North East.

**RQ2: best k per scenario (by silhouette)**

| Feature set | Best k | Silhouette | Davies–Bouldin | Seed ARI | Bootstrap ARI |
|---|---|---|---|---|---|
| A: level + change | 4 | 0.381 | 0.884 | 0.978 | 0.799 |
| B: level + change + volatility | 5 | 0.261 | 1.102 | 0.747 | 0.571 |
| C: change + volatility | 5 | 0.360 | 0.864 | 0.958 | 0.722 |

**Final model: Scenario A, k = 4**

| Cluster | LAs | Population share | Mean real GDHI/head (£) | Mean real change |
|---|---|---|---|---|
| C1 Low income, severe squeeze | 132 | 39.7% | 17,638 | −5.7% |
| C2 Low income, relatively resilient | 123 | 31.5% | 20,204 | −2.4% |
| C3 Higher income, severe squeeze | 79 | 22.9% | 24,971 | −5.1% |
| C4 Affluent, resilient | 25 | 5.9% | 36,783 | −1.6% |

- Kruskal–Wallis: p = 5.5e-55 (real change), p = 4.3e-53 (income level).
- Region association: χ² = 221.9, df = 33, p = 7.3e-30, Cramér's V = 0.45.
- 47.4% of neighbours share a cluster, against 30.4% under random shuffling (p = 0.001).
- Sensitivity: Scenario A vs Scenario B at k = 4, ARI = 0.47.

## Caveats

- **Single UK deflator.** The ONS publishes no regional CPI, so the same CPI is applied to
  every LA. Differences in real change come only from differences in nominal income growth.
- **Three years of data.** `volatility` is computed from just two annual changes per LA,
  which is a thin basis. This is one reason Scenarios B and C score lower than A.
- **Outliers.** City of London and the Isles of Scilly are excluded from clustering but kept
  in all RQ1 results. City of London (−41.5%) is still included in its neighbours' averages
  in cell 23, which pulls down the averages for central London boroughs such as Tower
  Hamlets and Islington.
- **Descriptive spatial checks for RQ1.** The neighbour correlation (cell 23) and the
  Low-Low classification (cell 24) are not tested for significance. The classification
  compares against the unweighted LA mean (−4.3%), although the map legend says "UK mean".
- **Neighbour definition.** Shared border + 4 nearest is one reasonable choice; other
  definitions would give slightly different neighbour figures. `build_neighbours()` uses
  the table's row index as the LA position, so the input table must have a 0…n−1 index (as
  `la` and `clus` do).
- **Unused setting.** `N_PERM = 9999` is defined in cell 4 but not used; the permutation
  test in cell 37 uses 999 shufflings.
- **Data revisions.** The ONS revises GDHI each year; these results use the 1997–2024 edition.
- The stored outputs were produced on Windows (Anaconda); rerunning writes to `outputs/` in
  whatever directory Jupyter is started from.

## Changes from the earlier Scotland-only version

| Earlier version | This version |
|---|---|
| 32 Scottish LAs only | All 361 UK LAs |
| Total GDHI (£ million), which tracks population size | GDHI per head, so results are not driven by population |
| No inflation adjustment (CPI not merged) | GDHI deflated by CPI D7BT to 2021 prices |
| k chosen by silhouette alone | k chosen by silhouette, Davies–Bouldin, seed ARI and bootstrap ARI |
| No spatial analysis | Maps, neighbour comparison, region χ² test and neighbour permutation test |
