# GINIcast · Phase 1: data pipeline

A Python pipeline that gathers 49 US economic and social indicators from public sources and turns them into one clean, consistent dataset for studying income inequality, measured by the **Gini coefficient**.

![US Gini coefficient of household income rose from 0.397 in 1967 to 0.488 in 2022](docs/gini_us.png)

GINIcast is a senior design team project at Purdue University Northwest. This repository is **Phase 1**: getting the data. Each indicator is pulled, checked, and saved in the same six-column format, so the later analysis can treat inflation, wages, taxes, and markets the same way.

## What it does

- **Pulls 40 series from the FRED API and 1 from the BLS API** automatically, with timeouts and up to 4 retries with exponential backoff on network errors.
- **Reads hand-downloaded files** for sources without a simple API (Census, WIID, OECD) from `data/raw_manual/`. The US Gini coefficient (Census, 1967–2022) and Palma ratio (WIID) are included.
- **Standardizes every series** to the same columns: `date, value, metric, source, frequency, units`, with dates normalized to `YYYY-MM-DD` and non-numeric values turned into blanks instead of errors.
- **Keeps a record of every pull:** the raw data, the standardized CSV, and a JSON metadata file with the source series ID, units, date range, row count and retrieval time.
- **Audits coverage:** one command reports each metric's date range, row count, missing values, and inferred frequency, as CSV and Markdown.
- **Is driven by config, not code:** every indicator is one entry in `config/metrics.yaml`, so adding a metric doesn't need any Python changes.

## The indicators

19 **core** metrics are required for the analysis. 30 more are **candidates** that can be pulled with `--all`.

| Group | Core metrics |
|---|---|
| Inequality | Gini coefficient *(the target variable)*, Palma ratio |
| Prices | CPI (total), core CPI, food CPI, energy CPI, Producer Price Index, PCE price index |
| Labor | Unemployment rate (U-3), labor force participation, federal minimum wage, average hourly earnings |
| Income and output | GDP, disposable personal income |
| Taxes | Individual income tax rate, corporate tax rate |
| Markets and debt | S&P 500, national debt, Case-Shiller home price index |

The candidates include the top 1% income share, interest rates, money supply, household and credit card debt, rent and medical prices, union membership, poverty, real median household income, and population measures. The full list, with each series ID, units and frequency, is in [`config/metrics.yaml`](config/metrics.yaml).

## How it works

```
config/metrics.yaml ─▶ registry ─▶ fetcher for each source ─▶ data/raw/<source>/
   (49 indicators)                  FRED · BLS (API)                │
                                    Census · WIID · OECD (files)    ▼
                                                     standardize (dates, schema)
                                                                    │
                                     data/standardized/<metric>.csv ◀┘ + data/metadata/<metric>.json
                                                                    │
                                              ginicast-data audit ──▶ data/audit/summary.csv, summary.md
```

Each source has its own fetcher class behind a shared interface (`fetch(metric) -> (DataFrame, metadata)`), so a new source only needs one new class.

## Run it

You need Python 3.11+ and a free [FRED API key](https://fred.stlouisfed.org/docs/api/api_key.html). A [BLS key](https://data.bls.gov/registrationEngine/) is optional.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e .
cp .env.example .env               # then add your FRED_API_KEY
```

```bash
ginicast-data doctor               # check that the config loads
ginicast-data pull --core          # pull the 19 core metrics
ginicast-data pull --all           # pull all 49
ginicast-data audit                # write the coverage report to data/audit/
```

`scripts/run_core19.sh` and `scripts/run_all.sh` run a pull followed by the audit.

**Tests:** `pip install pytest`, then run `pytest`. The FRED smoke test is skipped unless `FRED_API_KEY` is set.

## Adding an indicator

Add an entry to `config/metrics.yaml`:

```yaml
- metric_id: "unemployment_rate_u3"
  display_name: "Unemployment Rate (U-3)"
  category: "core"              # or "candidate"
  source: "fred"                # fred, bls, census, wiid, oecd or manual
  source_series_id: "UNRATE"
  expected_frequency: "monthly"
  units: "Percent"
```

For a file-based source, save a CSV with `date` and `value` columns as `data/raw_manual/<source>/<metric_id>.csv`.

## Project structure

```
config/
  metrics.yaml      the 49 indicators: source, series ID, units, frequency
  sources.yaml      API base URLs, rate-limit hints, required keys
src/ginicast_data/
  cli.py            the ginicast-data command (pull, audit, doctor)
  pipeline.py       fetch → write raw → standardize → write standardized + metadata
  registry.py       loads the YAML config
  fetch/            one fetcher per source (fred, bls, census, wiid, oecd, manual)
  standardize/      date normalization and the standard schema
  audit.py          coverage report
  io/, utils/       file paths, readers/writers, HTTP retries, logging
data/raw_manual/    hand-downloaded source files (Census Gini, WIID Palma ratio)
tests/              schema, date-parsing, config and FRED smoke tests
```

## Status

Phase 1, data acquisition, is complete for the API sources and the bundled files. A few candidate indicators still have no automated source yet (marked `TBD` in the config), and Census, WIID and OECD data are loaded from files rather than their APIs.
