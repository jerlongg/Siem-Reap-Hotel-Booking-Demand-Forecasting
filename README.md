# Monthly Hotel Booking Demand Forecasting in Siem Reap

Time-series analysis and 12-month forecasting of monthly room-night demand for a
four-hotel group in Siem Reap, Cambodia. The project asks a practical question:

> **What monthly room-night forecast should the hotel group use for 2025, and which
> information can legitimately be used to produce it?**

**Group 8 — Time Series Final Project**  
**Forecast origin:** end of December 2024  
**Forecast horizon:** January–December 2025  
**Target:** `room_nights_booked` (four hotels combined, monthly)

---

## Contents

- [Overview](#overview)
- [Key results](#key-results)
- [Data](#data)
- [Methodology](#methodology)
- [Repository structure](#repository-structure)
- [Quick start](#quick-start)
- [Running the notebook](#running-the-notebook)
- [Slides](#slides)
- [Documentation](#documentation)
- [Important caveats](#important-caveats)

---

## Overview

The analysis combines exploratory data analysis, baseline forecasts, SARIMA, and
SARIMAX with a strict forecast-time information set. Its central finding is that the
series is highly predictable — but most of that apparent predictability comes from
trend persistence, not from the 13 predictor columns. The strongest correlations come
from variables that are only observed *during* the forecast month and therefore
cannot be used honestly for a 12-month forecast.

The project deliberately treats a mixed result for external predictors as a valid
finding: the goal is a defensible, leakage-free comparison, not a forced
"ARIMAX wins" conclusion.

### Business decisions supported

| Decision | Why the forecast matters | Horizon |
|---|---|---|
| Staffing and training | Match housekeeping, front desk, and F&B capacity to demand | 1–12 months |
| Maintenance | Schedule room closures in low-demand months | 3–12 months |
| Marketing budget | Allocate spend across months and campaigns | 1–12 months |
| Rate and discount planning | Set published rates and planned discounts before the season | 1–12 months |

---

## Key results

Models are ranked by expanding-window rolling-origin 12-step **MAE** on the original
room-night scale. The final model is chosen with a 1% parsimony rule: among models
within 1% of the best MAE, pick the least complex.

| Model | CV MAE | CV MAPE | 2024 MAPE | 2025 MAPE |
|---|---:|---:|---:|---:|
| SARIMAX `all_planned` | 186.8 | 2.98% | 2.73% | 1.63% |
| **SARIMAX `core_rate`** (selected) | **187.5** | **3.00%** | **2.69%** | **1.62%** |
| SARIMAX `core` | 190.8 | 3.05% | 2.71% | 1.57% |
| SARIMA airline + drift | 229.8 | 3.69% | 2.07% | 2.93% |
| ETS additive | 248.8 | 4.10% | 2.67% | 3.59% |
| Seasonal naive | 475.0 | 7.49% | 9.27% | 10.20% |
| Deterministic trend | 907.4 | 14.39% | 14.46% | 16.24% |

**Selected model:** SARIMAX with the `core_rate` predictor set — marketing budget,
planned discount, event days, maintenance room-nights, and published room rate — on a
log target, with the airline structure `(0,1,1)(0,1,1)₁₂` plus drift.

**2025 forecast:** 102,451 room-nights versus 100,897 actual (**+1.5%**). The model
over-forecasts 11 of 12 months, by up to 3.6%; February is essentially on target. The
2025 result is a **retrospective** out-of-sample check, not a pristine holdout.

The planned-driver model improves average rolling accuracy but is not uniformly
better: it loses to the pure SARIMA in the 2024 fold. That trade-off is reported
explicitly rather than hidden.

---

## Data

`data/Cambodia_SR_Hotel_Bookings.csv` — 156 complete monthly observations,
January 2013 to December 2025, 15 columns. No missing values, duplicates, or gaps.

| Role | Columns | Available at end-2024? |
|---|---|---|
| Calendar | `month` | Yes |
| Target | `room_nights_booked` | No |
| Planned drivers | `marketing_budget_usd`, `planned_room_discount_pct`, `scheduled_event_days`, `contracted_ad_impressions`, `planned_festival_shuttle_trips`, `planned_maintenance_room_nights`, `published_standard_room_rate_usd`, `planned_staff_training_hours` | Yes |
| Observed indicators | `observed_website_sessions`, `reported_city_visitor_arrivals`, `observed_monthly_rainfall_mm`, `guest_review_score_month_end`, `observed_competitor_room_rate_usd` | No — realized during the month |

The distinction between **planned** and **observed** columns is the backbone of the
project. A model that uses `observed_website_sessions` or
`reported_city_visitor_arrivals` for 2025 is a nowcast with future information, not a
forecast. Observed variables are used for EDA and diagnostics and appear in a clearly
labelled leakage-demonstration appendix, but never in the recommended model.

---

## Methodology

1. **EDA** — data audit, trend and growth regime, STL decomposition, seasonal profile,
   structural-break tests, correlation at level / detrended / first-differenced
   horizons, VIF and redundancy checks, and outlier screening.
2. **Preparation** — log target, chronological expanding-window splits, predictor
   availability filter, and five candidate predictor sets (`none`, `core`,
   `core_rate`, `all_planned`, `observed_demo`).
3. **Baselines** — mean of last 12 months, naive, seasonal naive, drift, ETS, and a
   deterministic trend + monthly-dummy regression.
4. **SARIMA** — ADF/KPSS and ACF/PACF evidence, constrained order search with AICc,
   residual diagnostics after burn-in, and comparison of `D=0` versus `D=1`.
5. **SARIMAX** — planned-driver models evaluated on identical rolling origins, with
   coefficient stability, fold-level win/loss, and exog ablation.
6. **Evaluation** — rolling origins 2018-12 to 2023-12 (expanding window, 12-step
   horizon), a one-time 2025 retrospective check, MAE/RMSE/MAPE/sMAPE/MASE, interval
   coverage, and a fold-level stability table instead of a low-power DM test.
7. **Business translation** — 2025 monthly forecast with 80%/95% intervals,
   staffing/maintenance/marketing recommendations, and scenario analysis under the
   caveat that coefficients are associations, not causal elasticities.

---

## Repository structure

```text
.
├── data/
│   └── Cambodia_SR_Hotel_Bookings.csv   # 156 monthly observations, 2013–2025
├── docs/
│   ├── Final_Project_Guide.md           # Course brief and data dictionary
│   ├── Project_Plan.md                  # Research plan and findings
│   └── Notebook_Blueprint.md            # Cell-by-cell notebook design
├── notebook/
│   ├── Group_8.ipynb                    # Main submission notebook
│   └── README.md                        # Notebook run instructions
├── slide/
│   ├── Group_8_Slides.html              # Live HTML deck with speaker notes
│   ├── Group_8_Slides.pdf               # Print-ready 25-page deck
│   ├── figures/                         # 25 figures exported by the notebook
│   └── README.md                        # Deck controls and run of show
├── pyproject.toml                       # Project metadata and dependencies
├── uv.lock                              # Reproducible dependency lockfile
└── README.md
```

---

## Quick start

Requires **Python 3.10+**.

### With `uv` (recommended)

```bash
uv sync
uv run jupyter lab notebook/Group_8.ipynb
```

### With `pip`

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .
jupyter lab notebook/Group_8.ipynb
```

Dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `scipy`,
`scikit-learn`, and `jupyter`.

---

## Running the notebook

Open `notebook/Group_8.ipynb` from the repo root or from `notebook/`; the path logic
handles both. Then run all cells top-to-bottom on a clean kernel.

- **Expected runtime:** about 3–5 minutes, dominated by the constrained SARIMA grid
  search and rolling-origin re-fits.
- **Outputs:** 25 figures written to `slide/figures/`, all tables and metrics inline,
  a final 2025 forecast table with 80%/95% intervals, and the model-comparison table.
- The notebook reads `data/Cambodia_SR_Hotel_Bookings.csv` relative to the repo root
  and is otherwise self-contained.

---

## Slides

The 15-minute presentation is available in two forms:

- `slide/Group_8_Slides.html` — keyboard-driven deck with hidden speaker notes
  (press `S`), fullscreen (`F`), and touch/swipe navigation.
- `slide/Group_8_Slides.pdf` — 19 main slides + 6 appendix slides.

See [`slide/README.md`](slide/README.md) for controls, the run of show, and PDF
regeneration instructions.

---

## Documentation

| Document | Contents |
|---|---|
| [`docs/Final_Project_Guide.md`](docs/Final_Project_Guide.md) | Course brief, dataset description, and full data dictionary |
| [`docs/Project_Plan.md`](docs/Project_Plan.md) | Research questions, EDA findings, analysis plan, and recommendation logic |
| [`docs/Notebook_Blueprint.md`](docs/Notebook_Blueprint.md) | Cell-by-cell notebook design, helper functions, and leakage guardrails |
| [`notebook/README.md`](notebook/README.md) | Notebook requirements, runtime, and outputs |
| [`slide/README.md`](slide/README.md) | Deck controls, timing, and printing instructions |

---

## Important caveats

- **No future information in the model.** The five `observed_*` columns are realized
  during the forecast month and are excluded from the recommended model.
- **2025 is a retrospective check.** Exploratory work inspected 2025 before the final
  notebook, so model selection uses rolling CV through 2024 only, and the 2025
  evaluation is labelled as illustrative.
- **Associations are not causal effects.** Marketing, discounts, events, and shuttle
  trips may be set in response to expected demand; their coefficients should not be
  read as causal elasticities.
- **The growth regime is uncertain.** A structural change around 2017–2018 and faster
  growth after 2020 make the 2025 extrapolation a judgement call.
- **Transformation bias.** Log forecasts are back-transformed with a smearing
  correction; all reported accuracy metrics remain on the original room-night scale.
- **Small evaluation sample.** Six rolling folds and 12 holdout months give noisy
  rankings, which is why fold-level stability is reported alongside average accuracy.
