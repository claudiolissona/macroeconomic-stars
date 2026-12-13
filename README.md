# Macroeconomic Stars

Timely, model-based estimates of macroeconomic "stars": quantities such as potential output that cannot be observed and must be estimated. Each page shows a nowcast, a two-year projection and bootstrap confidence bands, and is updated every quarter as new data arrive.

**Site:** https://claudiolissona.github.io/macroeconomic-stars/

## Available estimates

| Page | Content |
|---|---|
| [`ea-output-gap/`](ea-output-gap/) | Euro area output gap and potential output growth: nowcast, two-year projection, 68% and 84% bands, revisions across releases |

## Method

The estimates come from a non-stationary dynamic factor model of a large panel of euro-area quarterly series. The model splits the common component of each series into a common trend and common cycles. Potential output is the trend component of GDP, and the output gap is its cyclical component. Quarters with incomplete data (the ragged edge) are handled by the Kalman filter, and the bands come from a bootstrap that re-estimates the model on simulated panels.

- Methodology: [`ea-output-gap/methodology.pdf`](ea-output-gap/methodology.pdf)
- Reference: Barigozzi, M., C. Lissona and M. Luciani (2026), "Measuring the Euro Area Output Gap", *European Economic Review* 188, 105412. [doi:10.1016/j.euroecorev.2026.105412](https://doi.org/10.1016/j.euroecorev.2026.105412)

## Data

Each page comes with its data, in `data/`:

- `latest.js`: the current release (estimates, projection and bands);
- `og_latest.csv`: the same series as a table, ready to download;
- `vintages/`: one file per archived release, kept unchanged so that revisions can be traced.

Each release records the data vintage it is based on, the version of the estimates and the bootstrap settings.

## Disclaimer

These are model-based estimates using public data. They are not official estimates and do not represent the views of the Board of Governors, the Federal Reserve System, or the European Central Bank. The most recent quarters and the projection are revised quarterly as new data arrive.
