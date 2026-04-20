# Meta → Google Incrementality Workbench
## Full Technical Specification

---

## 1. Overview

**Tool name:** `incrementality-workbench` (working title)

**Purpose:** End-to-end tool for measuring the incremental impact of Meta advertising on Google conversions (branded search, non-branded search, organic branded traffic, and direct traffic). Covers experiment design, automated statistical analysis, interactive exploration, and stakeholder-ready reporting.

**Tech stack:**
- Python 3.10+
- CLI entry point via `click` or `argparse`
- FastAPI dashboard server (interactive HTML output)
- No Node.js dependencies

**Core libraries:**
| Library | Purpose |
|---|---|
| `pandas` | Data ingestion, alignment, manipulation |
| `numpy` | Numerical operations |
| `scipy` | Cross-correlation, statistical tests |
| `statsmodels` | Granger causality, VAR models, ADF stationarity tests, seasonal decomposition |
| `causalimpact` (or `tfcausalimpact`) | Bayesian structural time-series counterfactual |
| `plotly` | Interactive charts for HTML dashboard |
| `jinja2` | HTML report templating |
| `click` | CLI interface |
| `fastapi` + `uvicorn` | Dashboard web server |

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  CLI Entry Point                         │
│  incrementality run --meta meta.csv --gads gads.csv     │
│                      --ga4 ga4.csv --market MY           │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│           Module 1: Data Ingestion & Prep                │
│  • Parse CSVs (Meta, Google Ads, GA4)                   │
│  • Field mapping & validation                           │
│  • Date alignment (daily grain)                         │
│  • Stationarity testing (ADF)                           │
│  • Seasonal decomposition                               │
└────────────────────────┬────────────────────────────────┘
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
┌──────────────────────┐ ┌──────────────────────┐
│  Layer 1: Correlation │ │  Layer 2: Granger    │
│  & Lag Analysis       │ │  Causality           │
│  • Cross-correlation  │ │  • VAR model fitting │
│  • Lag heatmap        │ │  • BIC lag selection  │
│  • Seasonality strip  │ │  • F-tests           │
└──────────┬───────────┘ │  • Impulse response   │
           │             └──────────┬───────────┘
           │                        │
           ▼                        ▼
┌──────────────────────┐ ┌──────────────────────┐
│  Layer 3: Causal     │ │  Layer 4: Geo        │
│  Impact              │ │  Holdout             │
│  • Auto-detect off   │ │  • Market matcher    │
│    periods           │ │  • Power calculator  │
│  • Bayesian BSTS     │ │  • Diff-in-diff      │
│  • Counterfactual    │ │  • Lift estimation   │
└──────────┬───────────┘ └──────────┬───────────┘
           │                        │
           └──────────┬─────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│           Module 6: Output Engine                        │
│  • Interactive HTML dashboard (Plotly + FastAPI)         │
│  • Stakeholder report (static HTML / PDF)               │
│  • Evidence strength ladder per finding                  │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Data Schema

### 3.1 Meta Ads Export (CSV)

**Source:** Meta Ads Manager → Export → Daily breakdown

| Field | Type | Required | Notes |
|---|---|---|---|
| `date` | date (YYYY-MM-DD) | Yes | Reporting date |
| `campaign_name` | string | Yes | Used for objective inference if `objective` missing |
| `campaign_objective` | string | No | e.g. CONVERSIONS, TRAFFIC, AWARENESS. Auto-inferred from campaign name if missing |
| `spend` | float | Yes | Daily spend in local currency |
| `impressions` | int | Yes | |
| `clicks` | int | Yes | Link clicks |
| `conversions` | float | No | Meta-reported conversions (for comparison, not primary) |
| `reach` | int | No | Unique users reached |
| `frequency` | float | No | Avg impressions per user |

**Aggregation logic:** Tool rolls up to daily totals. Optionally segments by `campaign_objective` to analyze prospecting vs retargeting separately.

### 3.2 Google Ads Export (CSV)

**Source:** Google Ads → Reports → Campaign report, daily

| Field | Type | Required | Notes |
|---|---|---|---|
| `date` | date (YYYY-MM-DD) | Yes | |
| `campaign_name` | string | Yes | |
| `campaign_type` | string | No | SEARCH, PMAX, DISPLAY, etc. |
| `spend` | float | Yes | |
| `impressions` | int | Yes | |
| `clicks` | int | Yes | |
| `conversions` | float | Yes | Primary conversion action |
| `conversion_value` | float | No | Revenue if tracked |
| `search_term` | string | No | For brand/non-brand classification |
| `match_type` | string | No | |

**Brand classification logic:**
- If `search_term` field is present: classify using brand keyword list (configurable)
- If not: classify by `campaign_name` containing brand markers (e.g. "Brand", "Branded", company name)
- Output columns: `branded_conversions`, `nonbranded_conversions`, `branded_clicks`, `nonbranded_clicks`

### 3.3 GA4 Export (CSV)

**Source:** GA4 → Explore → Export, or BigQuery export, or Looker Studio export

| Field | Type | Required | Notes |
|---|---|---|---|
| `date` | date (YYYY-MM-DD) | Yes | |
| `source` | string | Yes | e.g. google, (direct), facebook |
| `medium` | string | Yes | e.g. organic, cpc, referral, (none) |
| `sessions` | int | Yes | |
| `conversions` | float | Yes | Key event count |
| `users` | int | No | |

**Derived metrics (computed by ingestion module):**
- `organic_branded_sessions`: sessions where source=google, medium=organic (proxy for branded organic — refine with Search Console data if available)
- `direct_sessions`: sessions where source=(direct)
- `paid_search_sessions`: sessions where source=google, medium=cpc
- `total_google_conversions`: all conversions from google sources (organic + cpc)

### 3.4 Unified Daily Table (internal)

After ingestion, the tool merges everything into a single DataFrame:

```python
unified_schema = {
    "date": "datetime64",
    "market": "str",  # from CLI arg

    # Meta metrics (daily totals)
    "meta_spend": "float64",
    "meta_impressions": "int64",
    "meta_clicks": "int64",
    "meta_reach": "float64",  # nullable
    "meta_conversions": "float64",  # nullable

    # Google Ads metrics
    "gads_spend": "float64",
    "gads_branded_clicks": "int64",
    "gads_branded_conversions": "float64",
    "gads_nonbranded_clicks": "int64",
    "gads_nonbranded_conversions": "float64",
    "gads_total_conversions": "float64",

    # GA4 metrics
    "ga4_organic_branded_sessions": "int64",
    "ga4_direct_sessions": "int64",
    "ga4_paid_search_sessions": "int64",
    "ga4_total_google_conversions": "float64",
}
```

---

## 4. Module Specifications

### 4.1 Module 1: Data Ingestion & Prep

**File:** `ingestion.py`

```python
class DataIngestion:
    """Parse, validate, align, and merge CSV inputs into unified daily table."""

    def __init__(self, meta_path: str, gads_path: str, ga4_path: str, market: str, brand_keywords: list[str] = None):
        """
        Args:
            meta_path: Path to Meta Ads CSV export
            gads_path: Path to Google Ads CSV export
            ga4_path: Path to GA4 CSV export
            market: Market identifier (e.g. "MY", "SG", "ID", "TH")
            brand_keywords: List of brand terms for brand/non-brand classification
                            Default: ["carro", "carros"]
        """

    def parse_meta(self, path: str) -> pd.DataFrame:
        """Parse Meta CSV. Handle common export quirks:
        - Currency symbols in spend column
        - Date format variations (DD/MM/YYYY vs YYYY-MM-DD)
        - Missing campaign_objective (infer from campaign_name)
        Returns daily aggregated DataFrame.
        """

    def parse_google_ads(self, path: str) -> pd.DataFrame:
        """Parse Google Ads CSV. Handle:
        - Brand/non-brand split using brand_keywords
        - Multiple conversion actions (sum to total)
        - '--' or empty values in numeric columns
        Returns daily aggregated DataFrame with branded/nonbranded split.
        """

    def parse_ga4(self, path: str) -> pd.DataFrame:
        """Parse GA4 CSV. Handle:
        - Source/medium combination parsing
        - Compute derived session metrics
        Returns daily aggregated DataFrame.
        """

    def validate(self, df: pd.DataFrame) -> dict:
        """Run validation checks:
        - Date range overlap between all three sources
        - Missing days (gaps > 1 day)
        - Zero-spend periods (flag for causal impact analysis)
        - Outlier detection (IQR method, flag days > 3x IQR)
        Returns dict of warnings and data quality score.
        """

    def align_and_merge(self) -> pd.DataFrame:
        """Merge all three sources on date. Inner join on overlapping dates.
        Returns unified daily DataFrame.
        """

    def test_stationarity(self, series: pd.Series, name: str) -> dict:
        """Run Augmented Dickey-Fuller test.
        Returns dict with test_stat, p_value, is_stationary (p < 0.05),
        recommended_differencing order.
        """

    def seasonal_decompose(self, series: pd.Series, period: int = 7) -> dict:
        """Decompose into trend, seasonal, residual.
        Default period=7 (weekly seasonality for daily data).
        Returns dict with components and seasonal strength metric.
        """

    def run(self) -> tuple[pd.DataFrame, dict]:
        """Full pipeline. Returns (unified_df, diagnostics_dict)."""
```

### 4.2 Layer 1: Correlation & Lag Analysis

**File:** `correlation.py`

```python
class CorrelationAnalyzer:
    """Cross-correlation analysis between Meta inputs and Google outputs at multiple lags."""

    def __init__(self, df: pd.DataFrame, max_lag: int = 30):
        """
        Args:
            df: Unified daily DataFrame from ingestion
            max_lag: Maximum lag in days to test (default 30)
        """

    # Meta input metrics to test
    META_METRICS = ["meta_spend", "meta_impressions", "meta_clicks", "meta_reach"]

    # Google output metrics to test against
    GOOGLE_METRICS = [
        "gads_branded_clicks",
        "gads_branded_conversions",
        "gads_nonbranded_conversions",
        "gads_total_conversions",
        "ga4_organic_branded_sessions",
        "ga4_direct_sessions",
        "ga4_total_google_conversions",
    ]

    def compute_cross_correlation(self, x: pd.Series, y: pd.Series, max_lag: int) -> pd.DataFrame:
        """Compute Pearson cross-correlation at each lag from 0 to max_lag.
        Apply first-differencing if either series is non-stationary.
        Returns DataFrame with columns: lag, correlation, p_value, significant (p < 0.05).
        """

    def build_correlation_matrix(self) -> pd.DataFrame:
        """Build full matrix: rows = Meta metrics, columns = Google metrics.
        Each cell = (best_lag, correlation_at_best_lag, p_value).
        "Best lag" = lag with highest absolute correlation.
        Returns DataFrame suitable for heatmap rendering.
        """

    def detect_seasonality_interference(self) -> dict:
        """Check if correlations are driven by shared weekly/monthly seasonality.
        Method: Compute correlation on seasonally-adjusted (residual) series.
        Compare with raw correlation.
        Returns dict with raw_vs_adjusted comparison per metric pair.
        """

    def generate_heatmap_data(self) -> dict:
        """Package results for Plotly heatmap.
        Returns dict with:
        - matrix: 2D array of correlations at optimal lag
        - lag_matrix: 2D array of optimal lags
        - x_labels, y_labels
        - annotations (correlation value + lag in days)
        """

    def generate_lag_curve_data(self, meta_metric: str, google_metric: str) -> dict:
        """For a specific pair, return correlation at every lag for line chart.
        Returns dict with lags, correlations, p_values, peak_lag.
        """

    def run(self) -> dict:
        """Full correlation analysis. Returns results dict."""
```

### 4.3 Layer 2: Granger Causality

**File:** `granger.py`

```python
class GrangerCausalityAnalyzer:
    """VAR-based Granger causality testing with automated lag selection."""

    def __init__(self, df: pd.DataFrame, max_lag: int = 21):
        """
        Args:
            df: Unified daily DataFrame
            max_lag: Maximum lag order to test for VAR model
        """

    def select_optimal_lag(self, x: pd.Series, y: pd.Series) -> dict:
        """Fit VAR models at lag orders 1 to max_lag.
        Select optimal lag using BIC (Bayesian Information Criterion).
        Returns dict with optimal_lag, bic_values, aic_values.
        """

    def test_granger(self, cause: pd.Series, effect: pd.Series, cause_name: str, effect_name: str) -> dict:
        """Run Granger causality F-test.
        Steps:
        1. Ensure stationarity (difference if needed)
        2. Select optimal lag via BIC
        3. Fit restricted and unrestricted VAR models
        4. F-test for Granger causality

        Returns dict with:
        - cause_name, effect_name
        - optimal_lag
        - f_statistic, p_value
        - is_significant (p < 0.05)
        - direction: "cause → effect" or "no significant relationship"
        - differencing_applied: bool
        - interpretation: human-readable summary string
        """

    def compute_impulse_response(self, cause: pd.Series, effect: pd.Series, periods: int = 30) -> dict:
        """Compute impulse response function.
        Shows how a 1-unit shock to `cause` flows through to `effect` over `periods` days.
        Returns dict with periods, response_values, confidence_bands (95%).
        """

    def run_all_pairs(self) -> list[dict]:
        """Test all Meta → Google metric pairs.
        Also tests reverse direction (Google → Meta) to check for confounding.
        Returns list of test result dicts, sorted by p_value ascending.
        """

    def generate_summary(self, results: list[dict]) -> dict:
        """Summarize findings.
        Returns dict with:
        - significant_pairs: list of pairs where p < 0.05
        - strongest_pair: pair with lowest p-value
        - reverse_causation_warnings: pairs where Google → Meta is also significant
        - seasonality_explanation: % of variance explained by time trends
        - overall_verdict: human-readable paragraph
        """

    def run(self) -> dict:
        """Full Granger analysis pipeline. Returns complete results dict."""
```

### 4.4 Layer 3: Causal Impact

**File:** `causal_impact.py`

```python
class CausalImpactAnalyzer:
    """Bayesian structural time-series counterfactual analysis."""

    def __init__(self, df: pd.DataFrame, spend_drop_threshold: float = 0.8, min_off_days: int = 3):
        """
        Args:
            df: Unified daily DataFrame
            spend_drop_threshold: % drop in Meta spend to qualify as "off" period (default 80%)
            min_off_days: Minimum consecutive days of low spend to count (default 3)
        """

    def detect_intervention_periods(self) -> list[dict]:
        """Auto-detect periods where Meta spend dropped significantly.
        Algorithm:
        1. Compute rolling 7-day average Meta spend
        2. Identify days where spend < (1 - threshold) * rolling_avg
        3. Group consecutive low-spend days
        4. Filter groups >= min_off_days
        5. Define pre-period (all days before the drop) and post-period (the drop)

        Returns list of dicts, each with:
        - start_date, end_date (of the low-spend period)
        - avg_spend_during (should be near zero)
        - avg_spend_before
        - duration_days
        - pre_period: (pre_start, pre_end)
        - post_period: (post_start, post_end)
        """

    def run_causal_impact(
        self,
        target_metric: str,
        pre_period: tuple[str, str],
        post_period: tuple[str, str],
        covariates: list[str] = None,
    ) -> dict:
        """Run CausalImpact analysis.
        Args:
            target_metric: Google metric to measure impact on
            pre_period: (start_date, end_date) before intervention
            post_period: (start_date, end_date) during intervention
            covariates: Additional time series to include in the model
                        (e.g. gads_spend as control, day_of_week dummies)

        Returns dict with:
        - target_metric
        - pre_period, post_period
        - predicted_counterfactual: what would have happened without intervention
        - actual: what actually happened
        - absolute_effect: actual - predicted (daily and cumulative)
        - relative_effect_pct: % change
        - credible_interval_95: (lower, upper) bounds
        - probability_of_effect: posterior probability that the effect is real
        - summary_text: auto-generated "Meta was responsible for X% of Y"
        - plot_data: dict for rendering the counterfactual chart
            - dates, actual_values, predicted_values, ci_lower, ci_upper
        """

    def run_all_metrics(self, period: dict) -> list[dict]:
        """Run CausalImpact for all Google metrics on a given intervention period.
        Returns list of result dicts.
        """

    def run(self, manual_periods: list[dict] = None) -> dict:
        """Full pipeline.
        If manual_periods provided, use those.
        Otherwise, auto-detect intervention periods.
        Returns complete results dict with all periods × all metrics.
        """
```

### 4.5 Layer 4: Geo Holdout

**File:** `geo_holdout.py`

```python
class GeoHoldoutAnalyzer:
    """Geo-based holdout experiment design and diff-in-diff analysis."""

    def __init__(self, df: pd.DataFrame, geo_column: str = None):
        """
        Args:
            df: Unified daily DataFrame. If geo data available, should contain
                a geo_column (e.g. state, city, region).
            geo_column: Column name for geographic split. If None, tool operates
                        in cross-market mode (compare separate market CSVs).
        """

    # --- Experiment Design Functions ---

    def compute_similarity_matrix(self, geo_groups: dict[str, pd.DataFrame]) -> pd.DataFrame:
        """Score similarity between geographic regions based on:
        - Pre-period conversion volume (Euclidean distance)
        - Pre-period conversion trend (DTW or correlation)
        - Pre-period variance (similar noise levels)
        Returns DataFrame of pairwise similarity scores (0-1, higher = more similar).
        """

    def recommend_holdout_groups(self, geo_groups: dict, n_test: int = 1) -> dict:
        """Recommend which regions to suppress Meta in.
        Selects test regions that:
        - Are most similar to remaining control regions
        - Represent a meaningful % of total volume (but not >30%)
        Returns dict with test_regions, control_regions, similarity_score.
        """

    def calculate_power(
        self,
        control_conversions: pd.Series,
        test_conversions: pd.Series,
        expected_effect_pct: float = 0.10,
        alpha: float = 0.05,
        power: float = 0.80,
    ) -> dict:
        """Calculate minimum test duration for statistical significance.
        Returns dict with:
        - min_days: minimum test duration
        - detectable_effect_pct: minimum detectable effect at given power
        - daily_variance
        - recommendation_text
        """

    def generate_test_calendar(
        self,
        start_date: str,
        duration_days: int,
        cooldown_days: int = 7,
    ) -> dict:
        """Generate a test execution calendar.
        Returns dict with:
        - pre_period: (start, end) — observation only
        - cooldown_period: (start, end) — transition
        - test_period: (start, end) — Meta suppressed in test regions
        - post_test: (start, end) — Meta restored, monitor recovery
        """

    # --- Post-Test Analysis Functions ---

    def run_diff_in_diff(
        self,
        test_df: pd.DataFrame,
        control_df: pd.DataFrame,
        pre_period: tuple[str, str],
        post_period: tuple[str, str],
        metric: str,
    ) -> dict:
        """Difference-in-differences analysis.
        Returns dict with:
        - pre_test_avg, pre_control_avg
        - post_test_avg, post_control_avg
        - did_estimate: the incremental effect
        - standard_error
        - t_statistic, p_value
        - confidence_interval_95
        - relative_lift_pct
        - interpretation_text
        """

    def estimate_incrementality(self, did_results: list[dict]) -> dict:
        """Aggregate DID results across metrics.
        Returns dict with:
        - incremental_conversions_per_day
        - incremental_value_per_day (if conversion_value available)
        - meta_cost_per_incremental_conversion
        - true_roas (if value available)
        - verdict_text
        """

    def run(self, mode: str = "analyze") -> dict:
        """
        Args:
            mode: "design" for experiment planning, "analyze" for post-test analysis
        Returns complete results dict.
        """
```

### 4.6 Module 5: Experiment Design Engine

**File:** `experiment_designer.py`

```python
class ExperimentDesigner:
    """Unified experiment design across Layer 3 (time-based) and Layer 4 (geo-based)."""

    def __init__(self, df: pd.DataFrame):
        pass

    def suggest_time_based_test(self) -> dict:
        """Recommend on/off test periods based on:
        - Historical variance patterns (prefer low-variance periods)
        - Avoid holidays, promos, seasonal peaks
        - Minimum 2-week pre-period, 1-week test, 1-week post

        Returns dict with:
        - recommended_schedule
        - risk_assessment (what could confound the results)
        - data_requirements
        """

    def suggest_geo_test(self) -> dict:
        """Wrapper around GeoHoldoutAnalyzer.recommend_holdout_groups.
        Returns dict with recommended design.
        """

    def generate_briefing_doc(self, test_design: dict) -> str:
        """Generate a stakeholder-ready test brief.
        Returns HTML string with:
        - Test objective
        - Methodology
        - Timeline
        - Expected precision
        - Risks and mitigations
        - Success criteria
        """
```

### 4.7 Module 6: Output Engine

**File:** `output.py`

```python
class DashboardGenerator:
    """Generate interactive HTML dashboard using Plotly."""

    def __init__(self, results: dict, market: str):
        """
        Args:
            results: Combined results from all layers
            market: Market identifier for display
        """

    def build_overview_tab(self) -> str:
        """Summary page:
        - KPI cards: total Meta spend, total Google conversions, estimated incremental %
        - Evidence strength indicator (which layers produced significant results)
        - Key findings list with confidence ratings
        """

    def build_correlation_tab(self) -> str:
        """Layer 1 visualizations:
        - Correlation heatmap (Meta metrics × Google metrics, colored by strength)
        - Click-to-drill lag curve for any cell
        - Seasonality-adjusted vs raw toggle
        """

    def build_granger_tab(self) -> str:
        """Layer 2 visualizations:
        - Results table with pass/fail indicators
        - Impulse response chart for significant pairs
        - Reverse causation warnings
        """

    def build_causal_impact_tab(self) -> str:
        """Layer 3 visualizations:
        - Counterfactual chart (actual vs predicted with CI band)
        - Cumulative impact chart
        - Period selector dropdown
        """

    def build_geo_tab(self) -> str:
        """Layer 4 visualizations:
        - Test vs control comparison charts
        - DID results table
        - Incrementality estimates
        """

    def build_experiment_tab(self) -> str:
        """Experiment design tools:
        - Test calendar view
        - Power calculator (interactive sliders)
        - Geo market matcher results
        """

    def render(self) -> str:
        """Combine all tabs into single HTML file.
        Returns complete HTML string.
        """


class ReportGenerator:
    """Generate stakeholder-ready summary report."""

    def __init__(self, results: dict, market: str):
        pass

    def build_executive_summary(self) -> str:
        """2-3 paragraph summary:
        - What we tested
        - What we found (lead with the number)
        - What we recommend

        Use evidence ladder language:
        - 'Correlation suggests...' (Layer 1)
        - 'Statistical tests confirm...' (Layer 2)
        - 'Causal analysis estimates...' (Layer 3)
        - 'Controlled experiment proves...' (Layer 4)
        """

    def build_methodology_section(self) -> str:
        """Brief, jargon-light methodology explanation.
        Aimed at marketing leaders, not statisticians.
        """

    def build_findings_section(self) -> str:
        """Detailed findings with charts embedded.
        One section per layer that produced significant results.
        Skip layers with no significant findings.
        """

    def build_recommendations_section(self) -> str:
        """Actionable recommendations:
        - Budget allocation implications
        - Next experiment to run
        - Confidence level in each recommendation
        """

    def render_html(self) -> str:
        """Full HTML report. Returns HTML string."""

    def render_pdf(self, html: str, output_path: str) -> None:
        """Convert HTML report to PDF using weasyprint or playwright."""
```

---

## 5. CLI Interface

**File:** `cli.py`

```python
@click.group()
def cli():
    """Meta → Google Incrementality Workbench"""
    pass


@cli.command()
@click.option("--meta", required=True, type=click.Path(exists=True), help="Meta Ads CSV export path")
@click.option("--gads", required=True, type=click.Path(exists=True), help="Google Ads CSV export path")
@click.option("--ga4", required=True, type=click.Path(exists=True), help="GA4 CSV export path")
@click.option("--market", required=True, type=str, help="Market code (MY, SG, ID, TH)")
@click.option("--brand-keywords", default="carro,carros", help="Comma-separated brand terms")
@click.option("--max-lag", default=30, type=int, help="Max lag days for correlation/Granger")
@click.option("--output-dir", default="./output", help="Output directory for dashboard and report")
@click.option("--layers", default="1,2,3,4", help="Comma-separated layers to run (1=corr, 2=granger, 3=causal, 4=geo)")
@click.option("--intervention-start", default=None, help="Manual intervention start date (YYYY-MM-DD)")
@click.option("--intervention-end", default=None, help="Manual intervention end date (YYYY-MM-DD)")
@click.option("--dashboard/--no-dashboard", default=True, help="Launch interactive dashboard")
@click.option("--report/--no-report", default=True, help="Generate stakeholder report")
def run(meta, gads, ga4, market, brand_keywords, max_lag, output_dir, layers, intervention_start, intervention_end, dashboard, report):
    """Run full incrementality analysis pipeline."""
    pass


@cli.command()
@click.option("--meta", required=True, type=click.Path(exists=True))
@click.option("--gads", required=True, type=click.Path(exists=True))
@click.option("--ga4", required=True, type=click.Path(exists=True))
def validate(meta, gads, ga4):
    """Validate CSV inputs without running analysis. Reports data quality issues."""
    pass


@cli.command()
@click.option("--meta", required=True, type=click.Path(exists=True))
@click.option("--market", required=True, type=str)
def detect_periods(meta, market):
    """Detect natural experiment periods (Meta spend drops) in the data."""
    pass


@cli.command()
@click.option("--output-dir", default="./output")
@click.option("--port", default=8501, type=int)
def dashboard(output_dir, port):
    """Launch interactive dashboard server for existing results."""
    pass
```

### Usage Examples

```bash
# Full analysis with all layers
python -m incrementality run \
  --meta data/meta_my_2025.csv \
  --gads data/gads_my_2025.csv \
  --ga4 data/ga4_my_2025.csv \
  --market MY \
  --brand-keywords "carro,jual kereta" \
  --output-dir output/my_analysis

# Quick correlation + Granger only
python -m incrementality run \
  --meta data/meta_my_2025.csv \
  --gads data/gads_my_2025.csv \
  --ga4 data/ga4_my_2025.csv \
  --market MY \
  --layers 1,2 \
  --no-report

# With manual intervention period
python -m incrementality run \
  --meta data/meta_sg_2025.csv \
  --gads data/gads_sg_2025.csv \
  --ga4 data/ga4_sg_2025.csv \
  --market SG \
  --intervention-start 2025-03-01 \
  --intervention-end 2025-03-14

# Just detect off-periods in Meta data
python -m incrementality detect-periods \
  --meta data/meta_my_2025.csv \
  --market MY

# Relaunch dashboard from saved results
python -m incrementality dashboard --output-dir output/my_analysis --port 8501
```

---

## 6. Output Files

Each run produces the following in `--output-dir`:

```
output/my_analysis/
├── data/
│   ├── unified_daily.csv              # Merged dataset
│   ├── diagnostics.json               # Data quality report
│   └── stationarity_tests.json        # ADF test results per series
├── results/
│   ├── correlation_matrix.json        # Layer 1 results
│   ├── correlation_heatmap.json       # Plotly-ready heatmap data
│   ├── granger_results.json           # Layer 2 results
│   ├── impulse_response.json          # IRF data for significant pairs
│   ├── causal_impact_results.json     # Layer 3 results per period × metric
│   ├── geo_holdout_results.json       # Layer 4 results (if applicable)
│   └── summary.json                   # Cross-layer summary + verdicts
├── dashboard.html                     # Interactive HTML dashboard (single file)
├── report.html                        # Stakeholder report
└── report.pdf                         # PDF version of stakeholder report
```

---

## 7. Dashboard Design

### Layout
- **Tab-based navigation**: Overview → Correlation → Granger → Causal Impact → Geo → Experiment Design
- **Single-file HTML** with Plotly.js loaded from CDN
- **Color system**: Use a consistent palette across all charts
  - Meta metrics: `#1877F2` (Meta blue)
  - Google metrics: `#4285F4` (Google blue) for paid, `#34A853` (Google green) for organic
  - Significant results: `#0F6E56` (teal-green)
  - Non-significant: `#888780` (gray)
  - Confidence intervals: light fill with 0.15 opacity

### Key Interactions
- Heatmap cells are clickable → drill into lag curve for that pair
- Causal impact chart has period selector dropdown
- Impulse response chart has metric pair selector
- All charts have export-to-PNG button (Plotly built-in)

### Evidence Strength Indicator
Displayed on the Overview tab as a visual ladder:

```
████░░░░ Correlation (suggestive)     → "Meta spend correlates with branded search at 7-day lag"
████████ Granger (directional)        → "Meta spend Granger-causes organic branded sessions"
████████████ Causal Impact (causal)   → "Removing Meta reduced Google conversions by 18%"
████████████████ Geo Holdout (proven) → "Controlled test: Meta drives 22% incremental lift"
```

Each bar only fills if that layer found statistically significant results.

---

## 8. Build Phases

### Phase 1: MVP (Target: 1 Claude Code session)
**Scope:** Module 1 + Layer 1 + Layer 2 + basic HTML dashboard (Correlation + Granger tabs only)
**Files to build:**
- `ingestion.py`
- `correlation.py`
- `granger.py`
- `dashboard.py` (partial: overview, correlation, granger tabs)
- `cli.py` (run command only)
- `requirements.txt`

**Estimated size:** ~600-800 lines Python

**Definition of done:**
- `python -m incrementality run --meta x --gads y --ga4 z --market MY --layers 1,2` produces a working HTML dashboard with heatmap and Granger results

### Phase 2: Causal Engine
**Scope:** Layer 3 (Causal Impact) + auto-detection of intervention periods + Causal Impact tab in dashboard
**Files to build/modify:**
- `causal_impact.py`
- `dashboard.py` (add causal impact tab)
- `cli.py` (add detect-periods command, intervention flags)

**Estimated size:** ~400-500 lines Python

### Phase 3: Experiment Design + Geo
**Scope:** Layer 4 + Experiment Designer + remaining dashboard tabs
**Files to build/modify:**
- `geo_holdout.py`
- `experiment_designer.py`
- `dashboard.py` (add geo and experiment tabs)

**Estimated size:** ~500-600 lines Python

### Phase 4: Reporting + Polish
**Scope:** Stakeholder report generator + PDF export + Overview tab finalization
**Files to build/modify:**
- `output.py` (report generator)
- `dashboard.py` (finalize overview tab with evidence ladder)
- `cli.py` (add dashboard relaunch command)

**Estimated size:** ~300-400 lines Python

---

## 9. Edge Cases & Error Handling

| Scenario | Handling |
|---|---|
| Meta CSV has no `campaign_objective` column | Infer from `campaign_name` using regex patterns. Log warning. |
| Date ranges don't fully overlap | Use inner join. Warn user of truncated range. Fail if overlap < 30 days. |
| All-zero spend days in Meta | Flag as potential intervention periods, don't drop from dataset |
| Non-stationary series | Auto-apply first differencing. If still non-stationary after 2nd differencing, warn and proceed. |
| Granger test on small samples | Require minimum 90 data points. Warn if fewer. |
| CausalImpact with short pre-period | Require minimum 30-day pre-period. Error if shorter. |
| No significant results in any layer | Generate report with "no significant relationship detected" and suggest larger sample or different granularity. |
| Multiple currency formats in CSV | Detect currency symbols, strip them, parse as float. Log detected currency. |
| GA4 export missing source/medium split | Fall back to total sessions/conversions only. Skip organic/direct breakdown. Warn. |

---

## 10. Configuration File (Optional)

Support a `config.yaml` for repeated use:

```yaml
market: MY
brand_keywords:
  - carro
  - jual kereta
  - sell car
  - beli kereta

analysis:
  max_lag: 30
  significance_level: 0.05
  min_data_points: 90
  seasonality_period: 7

causal_impact:
  spend_drop_threshold: 0.80
  min_off_days: 3
  min_pre_period_days: 30

geo_holdout:
  max_test_region_share: 0.30

output:
  dashboard: true
  report: true
  report_format: both  # html, pdf, or both
```

---

## 11. Future Enhancements (Post-V1)

- **API integration:** Direct pulls from Meta Marketing API + Google Ads API + GA4 Data API (replace CSV ingestion)
- **Multi-market comparison:** Run same analysis across markets, compare effect sizes
- **Automated scheduling:** n8n or cron integration for weekly/monthly re-analysis
- **Business line split:** C2B vs B2C segmentation
- **Meta campaign objective segmentation:** Analyze prospecting vs retargeting impact separately
- **LLM-powered insights:** Feed results to Claude API for natural language interpretation
- **Slack/email alerts:** Automated notifications when new off-periods are detected or when incrementality score changes significantly
