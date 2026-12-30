# International Asset Pricing — Fama–French Replication

An empirical finance project completed as a team assignment for **Financial Risk and Management (FRAM)**. It reproduces selected analyses from Fama and French (2012) using monthly portfolio and factor returns for developed markets and Japan.

The objective is to evaluate how well common factor models explain the historical returns of portfolios sorted by company size, book-to-market ratio and prior-return momentum — not to build a trading strategy or recommend securities.

## Research scope

- **Sample:** November 1990–March 2011 (245 monthly observations).
- **Markets:** Developed markets (called global in the assignment) and Japan.
- **Portfolio sorts:** Size × book-to-market and size × momentum, each containing 25 value-weighted portfolios (5×5).
- **Model comparisons:** CAPM, Fama–French three-factor and four-factor (including momentum) regressions. For the size–momentum tests, the implementation uses the four-factor model.
- **Robustness checks:** Separate global and local factor specifications; repeat selected tests using 20 portfolios (4×5) after excluding the smallest size group.
- **Statistics:** Mean and volatility of monthly returns, t-statistics, portfolio regression alphas, adjusted R², alpha standard errors, the Gibbons–Ross–Shanken (GRS) joint-alpha statistic and the Sharpe ratio of the alpha vector.

## Workflow

```mermaid
flowchart TD
    A[Ken French Data Library: monthly CSV files] --> B[00 - Parse and clean data]
    B --> C[01 - Factor statistics and plots]
    B --> D[02 - Portfolio excess-return statistics]
    B --> E[03 - Size and value model tests]
    B --> F[04 - Size and momentum model tests]
    C --> G[Compare with published tables]
    D --> G
    E --> G
    F --> G
```

## Repository contents

| Notebook | Role |
|---|---|
| [00_clean_data.ipynb](00_clean_data.ipynb) | Extract the monthly data sections, parse dates, replace missing-value sentinels and restrict the sample. |
| [01_replicate_table1.ipynb](01_replicate_table1.ipynb) | Reproduce factor means, standard deviations and t-statistics, and visualize monthly factor returns. |
| [02_replicate_table2.ipynb](02_replicate_table2.ipynb) | Subtract the matched month's risk-free return and build 5×5 portfolio mean and standard-deviation tables. |
| [03_replicate_table3_table4.ipynb](03_replicate_table3_table4.ipynb) | Compare CAPM, three-factor and four-factor specifications on size–book-to-market portfolios; report joint diagnostics and individual alphas. |
| [04_replicate_table6_table7.ipynb](04_replicate_table6_table7.ipynb) | Test the four-factor specification on size–momentum portfolios; report joint statistics and alpha/t-statistic matrices. |

Additional files: [results summary](docs/results.md), [data preparation instructions](raw_data/README.md), [dependencies](requirements.txt).

Notebook outputs from the completed assignment are preserved, including the Table 1 plots and regression tables, so readers can inspect the results directly in GitHub. The archived ZIP versions are canonical. Standalone notebook copies and a redundant Python export were reviewed but not duplicated. Environment-installation cells have been removed and the kernel metadata standardized; the analytical code and saved results are retained. Course-template explanations have been shortened to section labels.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/Shashwat9091/fram-fama-french-replication.git
cd fram-fama-french-replication
```

### 2. Create a Python environment

Python 3.11 or 3.12 is recommended; the original notebooks used Python 3.13.

```bash
python -m venv .venv
```

Activate the environment: on Windows PowerShell use `.venv\Scripts\Activate.ps1`; on macOS/Linux use `source .venv/bin/activate`. Then install dependencies:

```bash
python -m pip install -r requirements.txt
```

### 3. Obtain the data

See [raw_data/README.md](raw_data/README.md) for the exact eight monthly datasets and filename mapping. Download them from the original source, or use the eight raw CSVs already present in the original assignment ZIP. Place them in `raw_data/`. The original files were labelled as the July 2026 Bloomberg data vintage. Raw and cleaned CSV files are not redistributed here; the source publishes downloadable research datasets, but redistribution permissions were not verified.

### 4. Run the notebooks

Launch Jupyter from the repository root:

```bash
jupyter lab
```

Run the notebooks in numeric order (00–04). Notebook 00 generates `cleaned_data/`; notebooks 01–04 read those generated CSVs. Select the standard Python 3 kernel from your environment. No API key or external service is needed once the data files are downloaded.

## Results at a glance

Based on the archived outputs for the 245-month sample:

| Diagnostic | Developed markets | Japan |
|---|---:|---:|
| Mean monthly market excess return (%) | 0.44 | -0.12 |
| Mean monthly value factor (HML, %) | 0.47 | 0.49 |
| Mean monthly momentum factor (WML, %) | 0.62 | 0.08 |

For the developed size–book-to-market portfolios, mean adjusted R² rose from 0.81 under CAPM to 0.95 under the three-factor specification. For Japan's size–book-to-market portfolios, the four-factor model had adjusted R² of 0.35 using global factors and 0.93 using local factors. The results concern historical model fit and do not establish out-of-sample predictive power.

See [results and interpretation](docs/results.md) for more detail.

## Validation and limitations

- The assignment archive passed its ZIP integrity test. All eight cleaned datasets contained 245 distinct months, the expected columns and no missing values. Re-running notebook 00's code reproduced all eight archived cleaned tables.
- The analytical cells of notebooks 01 and 02 ran successfully on the original data in a local headless Python environment.
- The saved results in notebooks 03 and 04 were checked independently using NumPy least-squares regression and matching the rounded aggregate statistics for all 24 model/market/portfolio-size configurations. Their original Statsmodels cells could not be re-executed in the review environment because Statsmodels was unavailable; the existing results remain visibly preserved.
- Dataset revisions mean that fresh downloads may not produce identical numbers to the team's original work or the 2012 paper.
- This is a limited academic replication (selected sections of Tables 1, 2, 3, 4, 6 and 7), not a replication of every region or table in the article. The project is not an investment recommendation.

## Reference and attribution

Fama, E. F., & French, K. R. (2012). *Size, Value, and Momentum in International Stock Returns*. Journal of Financial Economics, 105(3), 457–472. [DOI: 10.1016/j.jfineco.2012.05.011](https://doi.org/10.1016/j.jfineco.2012.05.011).

Data: [Kenneth R. French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html).

This repository is the cleaned, public-facing version of a collaborative student assignment. The original report, student identifiers, course handouts and publisher's paper are not redistributed; the conclusions are summarized independently in `docs/results.md`. No license has been assigned to third-party material.
