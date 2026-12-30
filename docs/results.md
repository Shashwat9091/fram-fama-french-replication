# Replication results and interpretation

The archived project compares monthly factor and portfolio returns from November 1990 to March 2011, using 245 months in both market samples. The tables below summarize computed results rather than reproducing the publisher's tables.

## Factor returns (Table 1 scope)

| Factor | Developed mean (%) | Developed t-statistic | Japan mean (%) | Japan t-statistic |
|---|---:|---:|---:|---:|
| Market excess return (Mkt-RF) | 0.44 | 1.57 | -0.12 | -0.31 |
| Size (SMB) | 0.08 | 0.58 | -0.09 | -0.41 |
| Value (HML) | 0.47 | 2.90 | 0.49 | 2.58 |
| Momentum (WML) | 0.62 | 2.28 | 0.08 | 0.27 |

The sample exhibited positive value-factor means in both regions. Momentum had a considerably higher mean in developed markets than in Japan, where its mean was close to zero. The graph in notebook 01 shows that near-zero averages can still coexist with considerable month-to-month variation.

## Portfolio excess returns (Table 2 scope)

For each monthly value-weighted size–book-to-market or size–momentum portfolio return, notebook 02 subtracts the same month's risk-free rate. It calculates the mean and standard deviation for each of the 25 portfolios and reshapes the results into market-specific 5×5 matrices. Inspect the notebook's saved matrices for the detailed comparisons.

## Size–book-to-market portfolios (Tables 3 and 4 scope)

For the full 5×5 sample, selected regression diagnostics are:

| Portfolio / factor market | Model | GRS | Mean absolute alpha (%) | Mean adjusted R² |
|---|---|---:|---:|---:|
| Developed / developed | CAPM | 4.54 | 0.21 | 0.81 |
| Developed / developed | Three-factor | 4.11 | 0.13 | 0.95 |
| Developed / developed | Four-factor | 3.66 | 0.11 | 0.95 |
| Japan / developed | Four-factor | 1.18 | 0.68 | 0.35 |
| Japan / Japan | Four-factor | 0.90 | 0.11 | 0.93 |

Adding size and value factors substantially improved average fit for developed-market portfolios in this historical sample. Local Japanese factors explained substantially more of the variation in Japanese portfolios than developed-market factors did. Notebook 03 also evaluates the 4×5 portfolios and reports individual alpha and t-statistic matrices.

## Size–momentum portfolios (Tables 6 and 7 scope)

| Portfolio / factor market | Model | GRS | Mean absolute alpha (%) | Mean adjusted R² |
|---|---|---:|---:|---:|
| Developed / developed | Four-factor | 3.86 | 0.14 | 0.94 |
| Japan / developed | Four-factor | 1.64 | 0.62 | 0.35 |
| Japan / Japan | Four-factor | 1.04 | 0.11 | 0.93 |

High adjusted R² does not imply zero pricing errors: the GRS statistic assesses the alphas jointly, and the individual alpha matrices in notebook 04 show where residual pricing errors remained. The local Japanese model had markedly better average fit than the global-factor specification.

## Reading the diagnostics

Alpha is the regression intercept (an average return not explained by the included factors); smaller absolute alpha is often desirable in a pricing-model evaluation. Adjusted R² measures in-sample explanatory fit with a penalty for additional regressors. The GRS statistic tests jointly whether the portfolio intercepts are zero under its assumptions; it is not a return prediction. Results may vary from the original paper because the data vintage differs.

The full archived report covered each of notebooks 01–04. This public summary deliberately excludes the report's identifying cover page and other course materials. For detailed output tables and graphs, refer to the notebooks themselves. These are educational, historical results.
