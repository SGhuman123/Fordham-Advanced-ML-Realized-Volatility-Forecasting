# Data access: what is not in this repository, and how to obtain it

Some inputs are licensed and cannot be redistributed. They, and files that embed them, have been removed from this repository and its history. This page explains how to get them and rebuild the project.

## What was removed

| File | Why |
|---|---|
| `Realize Volatility Data/iv_surface.mat` | Raw Bloomberg S&P 500 implied-volatility surface |
| `Realize Volatility Data/sp500.csv` | 5-minute S&P 500 bars, 25 Mar – 7 Oct 2026. Source not recorded, so treated as licensed. **No code uses it**; you don't need it |
| `Output/panel.mat` | Cache of all inputs, including the Bloomberg surface. The pipeline rebuilds it |
| `Output/data/design_SPY.csv`, `design_ES.csv` | Modelling datasets containing daily Bloomberg features. The pipeline rebuilds them |
| `value` and `train_median` for `iv_*` rows in `Output/tables/test/main/spike_shap_SPY_h1_C.csv` | Raw Bloomberg feature values, blanked. The Shapley values are kept |

The saved forecasts, result tables, figures and report are all here, so the results can be read and re-scored without a licence.

## Bloomberg: the implied-volatility surface

You need a Bloomberg Terminal (many university libraries have one) and must follow its download and redistribution terms.

**What to download**

- Security: the S&P 500 index (`SPX Index`).
- Fields: daily history of `<tenor>_IMPVOL_<moneyness>%MNY_DF`, one per tenor and moneyness. Check the exact field names on the Terminal with `FLDS`.
- Tenors (6): 1, 2, 3, 6, 12 and 24 months.
- Moneyness, strike ÷ spot (7): 90%, 95%, 97.5%, 100%, 102.5%, 105% and 110%.
- Dates: 3 January 2005 – 1 October 2026 (5,471 trading days). Extend the end date to continue the project.

Pull the series with the Bloomberg Excel add-in (`BDH`) or the Bloomberg API.

**How to save it**

Save `Realize Volatility Data/iv_surface.mat` with these four variables, which `Code/data/load_panel.m` reads:

| Variable | Size | Contents |
|---|---|---|
| `IV` | days × 7 × 6 | Implied vol as a **decimal** (0.181 = 18.1%), ordered day, moneyness, tenor |
| `ivDates` | days × 1 | MATLAB `datetime` |
| `moneyness` | 7 | `[0.90 0.95 0.975 1.00 1.025 1.05 1.10]` |
| `tenorYrs` | 6 | `[1/12 2/12 3/12 6/12 1 2]` |

```matlab
save(fullfile('Realize Volatility Data', 'iv_surface.mat'), 'IV', 'ivDates', 'moneyness', 'tenorYrs')
```

**Checks against our copy**

- Values run from 0.052 to 0.857.
- 658 of 229,782 values are missing, all in the 24-month tenor before 18 May 2005.
- On 20 September 2022 our 1-month at-the-money value was a one-day error (see report Section 8.7). We kept it, so a corrected download gives slightly different results.

The models use only five features from the surface: at-the-money vol at 1 month, 3 months and 1 year; the 1-month 90%–110% skew; and the 1-year minus 1-month term slope. The original cleaning script (`OptionPricingData.m`) came from another project and is not included.

## WRDS

**No WRDS file is needed to run this project, and none was found in the repository.** The proposal lists CRSP via WRDS as a source, but the pipeline takes S&P 500 daily prices from Yahoo Finance (`^GSPC`), in `features_daily.csv`. The team's query was not recorded.

If you want to use CRSP instead, you need a WRDS account through your institution. Request the daily S&P 500 index series from the CRSP index files, keep it out of Git, and note that CRSP has closing levels and returns but the Parkinson range features also need daily highs and lows.

## Other sources

Source links and release lags for every column of `features_daily.csv` are in [`DATA_DICTIONARY.md`](Realize%20Volatility%20Data/DATA_DICTIONARY.md). The realized-variance targets are described in [`README_RealizedVolTargets.md`](Realize%20Volatility%20Data/README_RealizedVolTargets.md) and [`README_VOLARE_ES.md`](Realize%20Volatility%20Data/README_VOLARE_ES.md). Risk Lab and VOLARE are for research use: check each source's terms before redistributing.

## Rebuild

1. Save `iv_surface.mat` as above.
2. Make sure `Output/panel.mat` does not exist.
3. From the repository root, run `Code/run_parallel.sh dev main`.

The licensed files are listed in `.gitignore`. Do not force-add them.
