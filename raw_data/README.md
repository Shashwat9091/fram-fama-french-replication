# Data setup

The notebooks expect eight monthly CSV inputs in this directory. They were originally downloaded from the [Kenneth R. French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) in the Developed Markets Factors and Returns section.

Select the **monthly** CSV download (not daily) for each item, extract it, and rename it exactly as shown.

| Official dataset | Local filename |
|---|---|
| Fama/French Developed 3 Factors | `developed_3_factors.csv` |
| Developed Momentum Factor (Mom) | `developed_momentum.csv` |
| 25 Developed Portfolios Formed on Size and Book-to-Market (5 x 5) | `developed_25_size_bm.csv` |
| 25 Developed Portfolios Formed on Size and Momentum (5 x 5) | `developed_25_size_momentum.csv` |
| Fama/French Japanese 3 Factors | `japan_3_factors.csv` |
| Japanese Momentum Factor (Mom) | `japan_momentum.csv` |
| 25 Japanese Portfolios Formed on Size and Book-to-Market (5 x 5) | `japan_25_size_bm.csv` |
| 25 Japanese Portfolios Formed on Size and Momentum (5 x 5) | `japan_25_size_momentum.csv` |

Use the raw monthly files including their headers and multiple sections; do not manually select or edit tables. Notebook 00 reads the monthly value-weighted portfolio section and the factor headers, converts dates, handles -99.99/-999 as missing values, and filters November 1990 through March 2011.

The original assignment's raw CSVs were labelled as July 2026 Bloomberg-vintage files. If you have that archive, copy its raw CSVs here instead of downloading revised files. The SHA-256 fingerprints below identify the exact archived raw inputs; differences from a fresh download are normal when the data library revises historical returns. The CSVs themselves are not committed.

| Archived input | SHA-256 |
|---|---|
| developed_25_size_bm.csv | c4d0a74eb920b909f92992a9b629b74236ba625f96ad2acdeaf9991fd251851a |
| developed_25_size_momentum.csv | 4f50e9ade5aec25af30019fff967428c82e84eaf160f30fce18e58b98178e72c |
| developed_3_factors.csv | f1ad68664d51e872b79761d7173281a3479b6205a85a5ba02422e6bb73ba860d |
| developed_momentum.csv | b980fed156db83efadb9a5a7dbe005a4e9486e551d6fbbc08588c2db1196b52e |
| japan_25_size_bm.csv | 3a13afd681a1c537ddf52e73bdddb6f55afe8dcb9208a4185d6c63722de1d246 |
| japan_25_size_momentum.csv | 4635572f6fde2a0f4b7dc05d4648210a27e3620b5ebf8ec533c7df4d6778760b |
| japan_3_factors.csv | a04e0fd953bd76c50f20fa3287b7a4de52eec97fad8485830007674d646188fa |
| japan_momentum.csv | db388cceb98b72adce3c16fde87f3d87c5ffd3f73b3e0537857e78703905eee8 |
