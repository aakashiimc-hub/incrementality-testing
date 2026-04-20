# CLAUDE.md

## Project Overview

This is the **Meta → Google Incrementality Workbench** — a Python CLI tool that measures the incremental impact of Meta advertising on Google conversions. It ingests CSV exports from Meta Ads Manager, Google Ads, and GA4, then runs a four-layer statistical analysis pipeline and outputs an interactive HTML dashboard + stakeholder report.

The full technical spec lives in `incrementality-workbench-spec.md`. Refer to it for data schemas, function signatures, CLI interface, and module architecture.

## Tech Stack & Constraints

- **Python 3.10+** only. No Node.js, no npm. The developer cannot install Node.js.
- CLI via `click`. Dashboard via `FastAPI` + `uvicorn`. No Streamlit, no Gradio.
- All HTML outputs must be **single-file** (inline CSS/JS, Plotly loaded from CDN).
- No Jupyter notebooks. Everything runs from the command line.

## Project Structure

```
incrementality-workbench/
├── CLAUDE.md
├── incrementality-workbench-spec.md
├── requirements.txt
├── config.yaml.example
├── incrementality/
│   ├── __init__.py
│   ├── __main__.py          # Entry point: python -m incrementality
│   ├── cli.py               # Click CLI commands
│   ├── ingestion.py          # Module 1: CSV parsing, validation, merging
│   ├── correlation.py        # Layer 1: Cross-correlation & lag analysis
│   ├── granger.py            # Layer 2: Granger causality & impulse response
│   ├── causal_impact.py      # Layer 3: Bayesian counterfactual (Phase 2)
│   ├── geo_holdout.py        # Layer 4: Geo experiment design & DID (Phase 3)
│   ├── experiment_designer.py # Experiment planning tools (Phase 3)
│   ├── dashboard.py          # Interactive HTML dashboard generator
│   ├── report.py             # Stakeholder report generator (Phase 4)
│   └── utils.py              # Shared helpers (date parsing, formatting, etc.)
├── templates/
│   ├── dashboard.html        # Jinja2 template for dashboard
│   └── report.html           # Jinja2 template for stakeholder report
├── tests/
│   ├── test_ingestion.py
│   ├── test_correlation.py
│   ├── test_granger.py
│   └── fixtures/             # Sample CSV files for testing
│       ├── meta_sample.csv
│       ├── gads_sample.csv
│       └── ga4_sample.csv
└── output/                   # Default output directory (gitignored)
```

## Build Phases

Build in this order. Do not skip ahead.

1. **Phase 1 (MVP):** `ingestion.py` + `correlation.py` + `granger.py` + `dashboard.py` (correlation & granger tabs only) + `cli.py` (run command)
2. **Phase 2:** `causal_impact.py` + auto-detect intervention periods + dashboard causal impact tab
3. **Phase 3:** `geo_holdout.py` + `experiment_designer.py` + dashboard geo & experiment tabs
4. **Phase 4:** `report.py` + PDF export + dashboard overview tab with evidence ladder

## Coding Conventions

- **Type hints everywhere.** All function signatures must have full type annotations.
- **Docstrings on every public method.** Use Google-style docstrings. Include Args, Returns, and Raises sections.
- **No print statements for user output.** Use `click.echo()` in CLI context, or Python `logging` module elsewhere. Set up logger per module: `logger = logging.getLogger(__name__)`.
- **Pandas:** Use explicit column references, never positional indexing. Always use `.loc[]` or `.iloc[]`, never chained indexing.
- **Error handling:** Wrap all CSV parsing in try/except with descriptive error messages that tell the user which file and which column caused the issue. Never let a raw pandas error bubble up to the user.
- **No wildcard imports.** Always `from module import specific_thing`.
- **f-strings** over `.format()` or `%`.
- **Constants** in UPPER_SNAKE_CASE at module level.

## Key Design Decisions

### CSV Parsing
- Meta and Google Ads exports vary wildly in column naming. Build flexible column mappers that try multiple known column name variants before failing.
- Common Meta column names: `"Date"`, `"Reporting starts"`, `"Campaign name"`, `"Amount spent (MYR)"`, `"Amount spent (SGD)"`. The currency is baked into the column name.
- Common Google Ads column names: `"Day"`, `"Campaign"`, `"Cost"`, `"Conv."`, `"Conversions"`.
- Always strip whitespace from column names after reading.
- Detect date format automatically. Support: `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY`, `YYYY/MM/DD`.

### Brand Classification
- Default brand keywords: `["carro"]`. User can override via `--brand-keywords` flag.
- Match is case-insensitive, partial match (i.e. "carro" matches "carro malaysia", "sell car carro").
- If no `search_term` column exists in Google Ads data, fall back to classifying by `campaign_name`.

### Statistical Tests
- Always check and enforce stationarity before running Granger or correlation. Use ADF test with p < 0.05 threshold.
- Apply first differencing if non-stationary. If still non-stationary after second differencing, log a warning and proceed with differenced series.
- For Granger: use BIC for lag selection, not AIC. BIC penalises complexity more and avoids overfitting on daily data.
- For correlation: report both raw and seasonally-adjusted correlations. Let the dashboard toggle between them.
- Minimum data requirement: 90 days for Granger, 30 days pre-period for CausalImpact.

### Dashboard
- Single HTML file output. All Plotly charts rendered inline.
- Load Plotly.js from CDN: `https://cdn.plot.ly/plotly-latest.min.js`
- Tab navigation via vanilla JS (no framework). Each tab is a `<div>` that toggles visibility.
- Charts must be responsive (use Plotly's `responsive: true` config).
- Color palette:
  - Meta: `#1877F2`
  - Google Paid: `#4285F4`
  - Google Organic: `#34A853`
  - Significant: `#0F6E56`
  - Non-significant: `#888780`
  - CI bands: use metric color at `0.15` opacity

### Output
- All intermediate results saved as JSON in `output/results/`.
- The unified daily DataFrame saved as CSV in `output/data/`.
- Dashboard and report saved at the root of the output directory.
- JSON outputs should be human-readable (indent=2).

## Dependencies

```
pandas>=2.0
numpy>=1.24
scipy>=1.10
statsmodels>=0.14
causalimpact>=1.3.0
plotly>=5.15
click>=8.1
fastapi>=0.100
uvicorn>=0.23
jinja2>=3.1
pyyaml>=6.0
```

Use `causalimpact` (the lightweight Google port), not `tfcausalimpact`. If `causalimpact` causes dependency issues, fall back to implementing BSTS manually with `statsmodels`.

## Testing

- Generate small fixture CSVs (30-60 rows) in `tests/fixtures/` with known patterns baked in so tests can assert expected outputs.
- For correlation tests: create a fixture where Meta spend at lag=7 perfectly predicts Google conversions. Assert the tool finds lag=7 as the peak.
- For Granger tests: create a fixture where one series is a lagged copy of another plus noise. Assert Granger finds significance.
- For ingestion tests: include edge cases — missing columns, mixed date formats, currency symbols in spend column, zero-spend days.

## Common Pitfalls

- **Don't use `ccf` from statsmodels directly** — it normalises differently than expected. Use `scipy.signal.correlate` with `mode='full'` and normalise manually, or compute Pearson correlation at each lag with a loop.
- **Granger causality in statsmodels** (`grangercausalitytests`) returns a nested dict structure that's annoying to parse. Extract the F-test p-value from `results[lag][0]['ssr_ftest'][1]`.
- **CausalImpact pre/post periods** must be passed as date strings, not datetime objects, depending on the library version. Check the docs of whichever version is installed.
- **Plotly in single-file HTML** — use `plotly.io.to_html(fig, include_plotlyjs='cdn', full_html=False)` to get an embeddable div, not a full page.
- **Meta CSV encoding** — sometimes exports come in UTF-8-BOM. Always read with `encoding='utf-8-sig'`.

## What NOT to Build

- No database. Everything is file-based (CSV in, JSON + HTML out).
- No user authentication or multi-user support.
- No real-time data streaming. This is a batch analysis tool.
- No integration with Meta or Google APIs in V1. CSV only.
- No Streamlit, Dash, or Gradio. Dashboard is a single HTML file served by FastAPI.
