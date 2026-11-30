# Monthly Hotel Booking Demand Forecasting in Siem Reap
## Draft Project Plan

**Group:** Group 8  
**Prepared:** 29 November 2026  
**Deadline:** Monday 30 November 2026, 08:00  
**Submission files:** `notebook/Group_8.ipynb`, `slide/Group_8_Slides.pdf` (or `.pptx`)

---

## 1. Executive summary

The company needs a defensible 12-month forecast of monthly room-nights for its four Siem Reap hotels, made at the end of 2024 for 2025. The forecast will support staffing, maintenance scheduling, marketing budgets, and rate/discount planning.

The proposed investigation has one central narrative:

> **The series is highly predictable, but most of its apparent predictability comes from trend and level persistence, not from the 13 predictor columns. The strongest correlations are with observed variables that would not be known when the 2025 forecast is made. A small set of genuinely planned drivers adds useful information, but only if the evaluation is honest about forecast-time availability.**

Proposed approach:

1. **EDA:** establish the trend, weak-but-stable seasonality, structural change around 2017–2018 and faster growth after 2020, and the difference between planned and observed predictors.
2. **Preparation:** model the log of room-nights, preserve chronology, exclude all `observed_*` variables from the main 12-month model, remove redundant planned variables, and evaluate with rolling-origin 12-step forecasts.
3. **Baselines:** naive, seasonal naive, drift, 12-month mean, ETS, and a deterministic trend + monthly-dummy regression. The most relevant benchmark is the drift/ETS family, not seasonal naive, because seasonal naive ignores the trend.
4. **SARIMA/SARIMAX:** use ADF/KPSS and ACF/PACF to motivate differencing; compare constrained SARIMA specifications with AICc, residual diagnostics, and rolling forecast accuracy; then test whether planned drivers improve out-of-sample forecasts.
5. **Recommendation:** a SARIMAX model with a small, availability-safe set of planned drivers if it is stable across folds; otherwise the robust pure SARIMA with drift. Report prediction intervals, scenario analysis, and limitations.

The plan is intentionally written so that a **negative or mixed result for external predictors is still a valid finding**. The guideline rewards justified decisions and fair comparison, not a forced "ARIMAX wins" conclusion.

---

## 2. Business question and forecast setting

### 2.1 Decision context

| Decision | Why the forecast matters | Relevant horizon |
|---|---|---|
| Staffing and training | Match housekeeping, front desk, and F&B capacity to demand | 1–12 months |
| Maintenance | Schedule room closures in low-demand months to protect revenue | 3–12 months |
| Marketing budget | Allocate spend across months and campaigns | 1–12 months |
| Rate and discount planning | Set published rates and planned discounts before the season | 1–12 months |

### 2.2 Forecast object and information set

- **Target:** `room_nights_booked`, monthly, four hotels combined.
- **Forecast origin:** end of December 2024.
- **Forecast horizon:** 12 months (January–December 2025).
- **Known at origin:** calendar; the eight planned business columns (approved marketing budget, announced discount, event calendar, contracted ad impressions, planned shuttle trips, planned maintenance, pre-published room rate, planned training hours).
- **Not known at origin:** all five `observed_*` columns and the target itself.

This distinction is the backbone of the project. A model that uses `observed_website_sessions` or `reported_city_visitor_arrivals` for 2025 is not a forecast; it is a nowcast with future information.

### 2.3 Loss function and business asymmetry

Under-forecasting can mean understaffing, overtime, and lost bookings; over-forecasting can mean idle staff and unnecessary room closures. The exact cost ratio is not supplied, so the primary metrics will be symmetric (RMSE, MAE, MASE), with a discussion of asymmetry and prediction intervals. A useful extension is to report the cost of errors under plausible under/over-forecast penalty ratios.

---

## 3. What the data already tells us (preliminary EDA)

These are exploratory findings from `data/Cambodia_SR_Hotel_Bookings.csv`; they motivate the plan and should be reproduced cleanly in the notebook.

### 3.1 Data quality

| Check | Result | Implication |
|---|---|---|
| Rows / period | 156 rows, 2013-01 to 2025-12 | Complete monthly history |
| Frequency | Monthly, no gaps, no duplicates | Can use a 12-period seasonal model |
| Missing values | None | No imputation needed |
| Target range | 3,798–9,143 room-nights; mean 5,725 | No impossible values |
| 2025 plan values | Mostly inside historical ranges; marketing max 6,400 vs 5,350 historical, ad impressions 133,830 vs 132,222, published rate 74.92 vs 72.6 | Mild extrapolation risk in 2025 drivers |
| Outliers | STL residuals highlight 2015-05, 2021-12, 2015-06, 2017-11, 2016-05 | Investigate, but do not delete automatically; test sensitivity |

### 3.2 Trend and structural change

Annual average log growth is not constant:

| Period | Approximate annual growth |
|---|---|
| 2014–2017 | Negative (−1% to −6%) |
| 2018–2019 | +4% to +6% |
| 2020–2022 | +9% to +10% |
| 2023 | +4.4% |
| 2024–2025 | +10% to +11% |

A segmented-trend test (log target, trend + monthly dummies, post-break intercept and slope) rejects no-break for every candidate year 2017–2022 (p < 1e-13), with the strongest improvement around 2017–2018. The practical conclusion is:

- Do **not** extrapolate a single 2013–2025 linear trend.
- Use first differencing plus a drift term, a flexible trend model, or an explicit break/intervention dummy.
- Treat 2025 as an extrapolation of the recent growth regime, not of the full-sample average.

### 3.3 Seasonality

Monthly factors (month mean divided by that year's mean) are stable and modest:

| Month | Factor | Month | Factor |
|---|---:|---|---:|
| Jan | 1.041 | Jul | **0.901** |
| Feb | 1.016 | Aug | 0.933 |
| Mar | 0.995 | Sep | 0.969 |
| Apr | 1.024 | Oct | 1.022 |
| May | 0.984 | Nov | **1.087** |
| Jun | 0.938 | Dec | **1.091** |

- Peak: November–December; trough: June–July.
- Peak-to-trough range is about 21% of the annual mean.
- The pattern is similar in 2013–2016, 2017–2020, and 2021–2025, so seasonality is stable rather than evolving.
- Seasonality looks multiplicative (amplitude grows with the level), which supports a log transformation. This should still be compared with the level model in cross-validation rather than assumed.

STL confirms the same picture: trend strength ≈ 0.986, seasonal strength ≈ 0.83. The series is trend-dominated.

### 3.4 Associations with the target: level, detrended, and differenced

| Variable | Level correlation | Detrended correlation | First-difference correlation | Forecast-time status |
|---|---:|---:|---:|---|
| `observed_website_sessions` | 0.975 | 0.927 | 0.617 | Not known |
| `reported_city_visitor_arrivals` | 0.925 | 0.810 | 0.337 | Not known |
| `published_standard_room_rate_usd` | 0.824 | 0.268 | 0.171 | Known (planned) |
| `observed_competitor_room_rate_usd` | 0.768 | 0.100 | 0.075 | Not known |
| `contracted_ad_impressions` | 0.696 | 0.290 | 0.377 | Known (planned) |
| `marketing_budget_usd` | 0.687 | 0.233 | 0.386 | Known (planned) |
| `planned_festival_shuttle_trips` | 0.154 | 0.228 | 0.376 | Known (planned) |
| `scheduled_event_days` | 0.145 | 0.216 | 0.370 | Known (planned) |
| `planned_room_discount_pct` | 0.062 | 0.046 | **0.683** | Known (planned) |
| `planned_staff_training_hours` | 0.019 | −0.072 | 0.103 | Known (planned) |
| `planned_maintenance_room_nights` | 0.001 | −0.057 | −0.047 | Known (planned) |
| `guest_review_score_month_end` | −0.072 | 0.008 | −0.025 | Not known |
| `observed_monthly_rainfall_mm` | −0.185 | −0.296 | −0.174 | Not known |

Interpretation:

- **Website sessions and visitor arrivals** are almost mirrors of the target, but both are realized during the month. Their high correlations are the clearest leakage trap in the dataset.
- **Published rate, competitor rate, marketing budget, and ad impressions** are strongly correlated with the target mainly because they all trend upward. After detrending, their associations shrink substantially.
- **Discount** has almost no level correlation but the strongest first-difference correlation (0.68). It co-moves with short-run demand, likely because discounts are scheduled around high-demand festival periods or in response to expected demand. This is informative but endogenous; the coefficient should not be read as a causal price elasticity.
- **Event days and shuttle trips** have similar first-difference correlations because they are essentially the same variable.
- **Rainfall** has a weak negative association; it is observed, so it cannot be used for the 2025 forecast.

### 3.5 Redundancy and multicollinearity

| Pair | Correlation | Action |
|---|---:|---|
| `scheduled_event_days` ↔ `planned_festival_shuttle_trips` | 1.00 | Keep one (event days is more interpretable) |
| `marketing_budget_usd` ↔ `contracted_ad_impressions` | 0.93 | Keep one, or use a combined marketing index / ridge |
| `published_standard_room_rate_usd` ↔ marketing | 0.73 | Retain with care; test with and without |
| `published_standard_room_rate_usd` ↔ ad impressions | 0.71 | Same |

VIF confirms the redundancy: event days and shuttle trips have VIF ≈ 223; marketing and ad impressions ≈ 8–9; the other planned variables are close to 1.

### 3.6 EDA questions to answer explicitly in the notebook

1. Is demand trend-dominated or season-dominated?
2. Is seasonality stable and multiplicative?
3. Is there a structural break, and when?
4. Which predictor associations survive detrending and differencing?
5. Which predictors are genuinely available at the forecast origin?
6. Which planned predictors are redundant, and which are endogenous?
7. Are there outliers or data-quality issues that change the conclusion?

The notebook should distinguish **informative relationships** (e.g., short-run discount/event co-movement) from **misleading ones** (e.g., website sessions or published rate as "drivers" of demand).

---

## 4. Analysis plan by task

### Task 1 — Exploratory Data Analysis

**Deliverables in the notebook:**

1. Data audit table: shape, date range, frequency, missing values, duplicates, ranges, 2025 plan-vs-history comparison.
2. Target time series with 12-month moving average and shaded 2025 holdout.
3. Yearly averages and annual growth plot.
4. Monthly boxplots / seasonal profile; STL decomposition.
5. Correlation heatmap at three levels: raw, linearly detrended, first-differenced.
6. VIF table and redundancy notes.
7. Availability matrix: planned vs observed vs target.
8. Structural-break evidence: segmented trend plot and break test table.
9. Outlier table (STL residuals) and a statement that outliers are investigated, not automatically removed.

**Key message for the slides:** the data look almost too predictable at first glance, but the strongest correlations come from variables that are unavailable at forecast time and from a shared trend.

---

### Task 2 — Data Preparation for Training

#### 4.1 Chronology and splits

| Sample | Period | Use |
|---|---|---|
| Development | 2013-01 to 2024-12 | Fit and rolling-origin evaluation |
| Rolling CV | origins 2018-12 to 2023-12 (expanding window) | Model selection; 12-step-ahead forecasts |
| Final holdout | 2025-01 to 2025-12 | One-time out-of-sample evaluation |

Rules:

- Never shuffle or randomly split time-series observations.
- Refit the model at each rolling origin; do not use future data to set scaling, differencing, or hyperparameters.
- Use the 2025 holdout only after the model family and predictor set are fixed.
- If 2024 is used as a final validation fold, say so explicitly and do not also present it as untouched test data.
- **Important honesty note:** the exploratory work behind this plan has already looked at 2025. In the final notebook, either (a) select the model only with rolling CV through 2024 and describe 2025 as a *retrospective* out-of-sample check, acknowledging that it was inspected during planning, or (b) state clearly that the 2025 evaluation is illustrative rather than a pristine holdout. Do not claim 2025 was untouched if the preliminary results in this plan influenced the model choice.

#### 4.2 Transformation

- Model `log(room_nights_booked)` as the main specification because seasonality is multiplicative and the series grows substantially.
- Compare against the level specification in rolling CV; do not choose log just because it is conventional.
- Back-transform forecasts with a bias correction (e.g., smearing estimator) when reporting expected room-nights; also report the median forecast for comparison.
- Keep all reported accuracy metrics on the original room-night scale so they are business-readable.

#### 4.3 Predictor availability filter

**Use in the main model:** the eight planned business columns, plus calendar month effects.

**Exclude from the main 12-month model:** all five observed columns. They are realized during the forecast month and are unavailable at the end of 2024. They may appear in EDA and in a clearly labelled "nowcast/leakage demonstration" appendix, but not in the recommended model.

**Optional extension:** lagged observed variables (e.g., December 2024 website sessions, lagged review score) are available for the first forecast month only. A separate 1-step nowcast exercise can show their value without contaminating the 12-month comparison.

#### 4.4 Predictor screening

Proposed sequence:

1. **Availability:** drop observed variables from the main model.
2. **Redundancy:** drop `planned_festival_shuttle_trips` (perfectly collinear with event days).
3. **Multicollinearity:** choose one of marketing budget / ad impressions, or combine them; test published rate with and without.
4. **Economic plausibility:** retain discount, event days, maintenance, and price for interpretation; treat training hours as a weak candidate.
5. **Out-of-sample value:** compare predictor sets by rolling CV, not by in-sample R² or p-values alone.

Candidate predictor sets:

| Set | Variables | Purpose |
|---|---|---|
| `none` | — | Pure SARIMA benchmark |
| `core` | marketing, discount, event days, maintenance | Parsimonious, interpretable |
| `core_rate` | core + published rate | Adds planned price |
| `all_planned` | all eight non-calendar planned variables | Tests whether more is better (expected: overfitting/redundancy) |
| `observed_demo` | observed variables | Diagnostic only; demonstrates leakage, never recommended |

#### 4.5 Stationarity and differencing evidence

Preliminary ADF/KPSS results:

| Series | ADF p-value | KPSS p-value | Reading |
|---|---:|---:|---|
| Level | 0.999 | 0.010 | Non-stationary |
| First difference | 0.313 | 0.100 | Still persistent; borderline |
| Seasonal difference | 0.767 | 0.010 | Non-stationary |
| First + seasonal difference | 0.000 | 0.042 | Stationary/borderline |

Interpretation:

- First differencing is clearly needed.
- Seasonal differencing is defensible, but the seasonal pattern is stable, so seasonal differencing may over-difference. Compare `D=0` and `D=1` by diagnostics and rolling CV rather than by test p-values alone.
- The combination `d=1, D=1` with a drift/constant is the leading pure-SARIMA candidate.

#### 4.6 Outliers and robustness

- Use STL residuals and standardized residuals to identify unusual months.
- Do not automatically remove them; they may be genuine events (e.g., festival or recovery months).
- Run the final comparison with and without outlier dummies / robust settings.
- Discard the first `d + 12D` initialization residuals before computing Ljung–Box tests; otherwise the first observation can dominate the statistic.

---

### Task 3 — Baseline Forecasting Models

The baselines must be meaningful, simple, and evaluated on the same 12-step-ahead protocol as the complex models.

| Baseline | Definition | Why it is included |
|---|---|---|
| Mean of last 12 months | Repeat the recent average | "No trend, no season" reference |
| Naive | Repeat the last observed month | Minimal persistence benchmark |
| Seasonal naive | Repeat the same month one year earlier | Standard monthly seasonal benchmark |
| Drift | Last value plus average historical monthly change | Captures the trend; closest simple "business as usual" |
| Linear trend + monthly dummies (log) | Deterministic trend and fixed month effects | Interpretable trend/season decomposition |
| ETS (additive trend and seasonality; damped variant) | Exponential smoothing | Strong automatic benchmark; handles changing level |

**Which baseline is most relevant?** The company needs a 12-month forecast in a growing market. Seasonal naive would repeat 2024 month-by-month and systematically underforecast 2025 by roughly the growth rate. The drift and ETS forecasts are the relevant "do nothing smarter" benchmarks because they carry the current level and trend forward.

**Preliminary evidence (exploratory, 12-month holdouts):**

| Model | 2024 RMSE | 2024 MAPE | 2025 RMSE | 2025 MAPE |
|---|---:|---:|---:|---:|
| Seasonal naive | 711 | 9.3% | 882 | 10.2% |
| Naive | 413 | 4.6% | 440 | 3.8% |
| Drift | 438 | 4.9% | 335 | 2.9% |
| ETS (additive) | 244 | 2.7% | 342 | 3.6% |
| Linear trend + month dummies | 1,104 | 14.5% | 1,389 | 16.2% |

The linear trend fails because the growth rate is not constant. Seasonal naive fails because it ignores growth. This is exactly the kind of baseline evidence the guideline asks for: it shows that the series is predictable, but only if the trend is handled.

---

### Task 4 — Non-Stationary Time-Series Modeling and Evaluation

#### 4.7 Candidate SARIMA/SARIMAX models

Use a constrained search so that the selected model is stationary and invertible:

- `p, q ∈ {0,1,2}`
- `P, Q ∈ {0,1,2}`
- `d, D ∈ {0,1}`, with `d=1` motivated by the unit-root evidence
- trend/constant: none, constant, linear
- seasonal period 12
- `enforce_stationarity=True`, `enforce_invertibility=True`

Selection protocol:

1. Rank within the SARIMA class by AICc.
2. Reject models with unstable/near-boundary roots or non-significant parameters.
3. Check residual diagnostics after burn-in: ACF, Ljung–Box (12, 24), Jarque–Bera, heteroskedasticity.
4. Compare the surviving models by rolling-origin 12-step MAE/RMSE.
5. Do not select on the 2025 holdout.

**AICc caveat:** AICc values are not strictly comparable across different differencing orders because the effective sample and the transformed series change. Use AICc to screen orders within a given `(d, D)`, then use rolling CV and diagnostics to compare across `(d, D)`. Do not report a single "AICc winner" as the final model without this caveat.

Leading candidates from the preliminary search:

| Model | Role | Comment |
|---|---|---|
| SARIMA(0,1,1)(0,1,1)₁₂ + drift | Robust pure model | Classic airline model with drift; best pure-model rolling MAE in preliminary tests |
| SARIMA(0,1,1)(1,0,1)₁₂ | AICc-best constrained model | Cleaner AICc and residuals, but no drift and weaker 12-step forecasts; useful as a contrast |
| SARIMA(1,1,1)(0,1,1)₁₂ | Alternative | Similar to airline; compare parsimony and diagnostics |
| SARIMAX with `core` or `core_rate` | Planned-driver model | Tests whether exogenous information improves forecasts |

#### 4.8 Diagnostics to report

- Parameter estimates, standard errors, significance, and implied roots.
- Residual time plot and ACF/PACF after burn-in.
- Ljung–Box tests at lags 12 and 24.
- Jarque–Bera normality test.
- Heteroskedasticity test / residual variance plot.
- Forecast intervals (80% and 95%) and their empirical coverage in rolling CV.
- Sensitivity to outliers and to the training window.

#### 4.9 SARIMAX with planned predictors

Specification:

\[
\log(y_t) = \beta_0 + \sum_j \beta_j x_{j,t} + \eta_t, \qquad
\phi(B)\Phi(B^{12})(1-B)^d(1-B^{12})^D \eta_t = \theta(B)\Theta(B^{12})\varepsilon_t
\]

where \(x_{j,t}\) are planned drivers known at the forecast origin.

Questions:

1. Do planned drivers improve **rolling 12-step** forecasts, not just in-sample fit?
2. Which coefficients are stable across folds and economically plausible?
3. Does the exog model beat the pure SARIMA on the 2025 holdout?
4. Are the gains concentrated in particular months or horizons?
5. Does adding observed variables improve fit only because of leakage? (Diagnostic appendix.)

Preliminary evidence is mixed and should be reported honestly:

| Model | Rolling CV mean MAE | 2024 MAPE | 2025 MAPE |
|---|---:|---:|---:|
| SARIMA airline + drift, no exog | 236 | 2.05% | 2.92% |
| SARIMAX `core` | 182 | 2.83% | 1.68% |
| SARIMAX `core_rate` | 180 | 2.08% | 1.83% |
| SARIMAX `all_planned` | 176 | 2.81% | 1.81% |

The planned drivers improve the average rolling forecast and the 2025 holdout, but they are slightly worse in the 2024 fold. That is a legitimate finding: the exog model is not uniformly better. The final recommendation should either:

- prefer the exog model if the average gain is robust across most folds and the coefficients are stable, or
- prefer the pure SARIMA if the exog gain is concentrated in one fold and the coefficients look endogenous/unstable.

Either conclusion is acceptable if the evidence is shown.

#### 4.10 Model comparison and statistical tests

- Primary ranking: rolling-origin 12-step **MAE** and **RMSE** on the original scale.
- Secondary: MAPE, sMAPE, MASE, and error by forecast horizon (1–3, 4–6, 7–12 months).
- Use the Diebold–Mariano test for pairwise forecast accuracy, with a small-sample caveat.
- Compare interval coverage, not just point forecasts.
- Show a forecast plot with actuals, point forecasts, and 80%/95% intervals for 2025.

---

## 5. Evaluation protocol (summary)

| Element | Decision |
|---|---|
| Validation scheme | Expanding-window rolling origin, 12-step horizon, origins 2018-12 to 2023-12 |
| Final test | 2025 holdout, one-time evaluation after model selection |
| Primary metric | MAE (room-nights) and RMSE |
| Secondary metrics | MAPE, sMAPE, MASE, interval coverage |
| Transform | Log for main model; level as robustness check |
| Predictor availability | Planned only in main model; observed only in leakage demonstration |
| Model selection | Rolling CV + diagnostics; not 2025 holdout |
| Uncertainty | 80%/95% prediction intervals; scenario analysis |
| Robustness | Level vs log, outlier treatment, training window, exog sets, alternative orders |

**MASE scaling:** use the seasonal-naive error on the training sample as the scale, so MASE is comparable across models and interpretable relative to a standard benchmark.

---

## 6. Business interpretation and recommendation

### 6.1 Recommended forecast

Produce a table of 2025 monthly forecasts with 80% and 95% intervals, plus the implied annual total. Show the selected model against the best baseline and the actual 2025 values (for evaluation only).

### 6.2 Operational actions

| Function | Action suggested by the forecast |
|---|---|
| Staffing | Plan peak headcount for November–December; schedule training and leave in June–July |
| Maintenance | Cluster room closures in the low season, while monitoring the small negative supply effect |
| Marketing | Front-load campaigns before the Nov–Dec peak; test discount/event scenarios rather than assuming a causal elasticity |
| Rate/discount | Use the forecast interval to set rate fences; avoid treating the discount coefficient as a causal price effect |
| Monitoring | Refresh the forecast monthly as observed data arrive; track error by month and trigger re-planning if actuals leave the interval |

### 6.3 Scenario analysis

Use the preferred model to simulate:

- ±10% marketing budget,
- a 5-percentage-point change in planned discount,
- an extra event week,
- a 5% change in published rate.

Present the scenarios as **conditional associations under the model**, not as guaranteed causal effects.

### 6.4 Recommendation logic

- If SARIMAX with planned drivers is stable across folds and beats the pure SARIMA on rolling CV and the 2025 holdout, recommend it for planning, with the caveat that some drivers are endogenous.
- If the exog gain is fragile, recommend the pure SARIMA with drift as the operational forecast, and use the exog model only as a scenario/interpretation tool.
- In either case, recommend a prediction interval and a monthly re-forecasting routine, because the structural break and the 2025 extrapolation are the main risks.

---

## 7. Limitations and robustness

1. **Short aggregate series:** 156 monthly observations for four hotels combined; no hotel-level heterogeneity.
2. **Structural break:** the growth regime changed around 2017–2018 and accelerated after 2020; extrapolating it into 2025 is a judgement, not a certainty.
3. **Endogenous plans:** marketing, discounts, events, and shuttle trips may be set in response to expected demand. Their coefficients are associations, not causal elasticities.
4. **Observed variables unavailable:** the strongest contemporaneous correlates cannot be used for a 12-month forecast. Lagged observed variables help only at short horizons.
5. **No external shocks:** the data do not include a pandemic-style collapse, competitor capacity, or booking-curve information.
6. **Model uncertainty:** AICc, unit-root tests, and residual diagnostics can disagree; report the disagreement rather than hiding it.
7. **Transformation bias:** log forecasts back-transformed without correction estimate the median, not the mean; use a smearing correction and report original-scale errors.
8. **Plan extrapolation:** some 2025 planned values lie slightly outside the historical range; flag this in the forecast risk section.
9. **Small test set:** 12 holdout months give a noisy model ranking; rolling CV is the primary evidence.

---

## 8. Notebook structure (cell-by-cell outline)

> See **`docs/Notebook_Blueprint.md`** for the detailed cell-by-cell blueprint, required figures/tables, helper functions, leakage guardrails, and runtime guidance.

| Section | Content | Key outputs |
|---|---|---|
| 0. Title and summary | Business context, forecast origin, research questions | One-paragraph executive summary |
| 1. Setup | Imports, plotting style, random seed, data path | Reproducible environment |
| 2. Data audit | Load, parse dates, check frequency, missing, duplicates, ranges | Audit table |
| 3. EDA: target | Time series, yearly averages, growth, STL, monthly profile | Trend/season/break figures |
| 4. EDA: predictors | Time-series grid, distributions, availability matrix | Predictor overview |
| 5. EDA: associations | Correlation heatmaps (level/detrended/diff), VIF, redundancy table | "Informative vs misleading" table |
| 6. Data preparation | Log transform, splits, exog sets, scaling, stationarity tests | Prepared matrices and ADF/KPSS table |
| 7. Baselines | Naive, seasonal naive, drift, mean, ETS, deterministic trend | Baseline forecast plot and metrics |
| 8. SARIMA | ACF/PACF, constrained grid, AICc, diagnostics, forecast | Selected pure model and diagnostics |
| 9. SARIMAX | Exog sets, coefficients, diagnostics, forecast | Exog comparison table |
| 10. Evaluation | Rolling CV, 2025 holdout, DM test, interval coverage | Final comparison table and forecast plot |
| 11. Business implications | 2025 forecast table, staffing/maintenance/marketing, scenarios | Recommendation and action table |
| 12. Limitations and conclusion | Risks, what would change the recommendation | Closing message |
| Appendix | Leakage demonstration, extra diagnostics, equations, references | Reproducibility notes |

---

## 9. Slide structure (15 slides)

1. **Title:** Monthly Hotel Booking Demand Forecasting in Siem Reap.
2. **Business problem:** four hotels, 12-month forecast, decisions at stake.
3. **Forecast-time information set:** planned vs observed vs target; the leakage trap.
4. **EDA 1 — trend and break:** 2013–2025 path; growth regime; why a single trend fails.
5. **EDA 2 — seasonality:** Nov–Dec peak, Jun–Jul trough; stable and multiplicative.
6. **EDA 3 — associations:** raw vs detrended vs differenced correlations; website sessions and arrivals are mirrors, not drivers.
7. **EDA 4 — redundancy:** event days = shuttle trips; marketing ≈ ad impressions; VIF.
8. **Data preparation and validation design:** log target, rolling origin, 2025 holdout, exog sets.
9. **Baselines:** seasonal naive fails; drift/ETS are the relevant benchmarks.
10. **SARIMA evidence:** ADF/KPSS, differencing, candidate orders, diagnostics.
11. **SARIMAX evidence:** do planned drivers help? Coefficient table and exog ablation.
12. **Model comparison:** rolling CV and 2025 holdout; honest mixed result.
13. **Recommended forecast:** monthly 2025 path with 80%/95% intervals.
14. **Business actions and limitations:** staffing, maintenance, marketing, risks.
15. **Conclusion / Q&A:** one-sentence recommendation and what would change it.

Keep each slide to one message. Put model equations and extra diagnostic plots in the appendix.

---

## 10. Work plan and checklist

| Time | Task | Output |
|---|---|---|
| 29 Nov, morning | Finalize data audit and EDA figures | Sections 2–5 of notebook |
| 29 Nov, midday | Build prepared matrices, stationarity table, baseline forecasts | Sections 6–7 |
| 29 Nov, afternoon | Fit and diagnose SARIMA candidates | Section 8 |
| 29 Nov, evening | Fit SARIMAX sets, rolling CV, 2025 holdout | Sections 9–10 |
| 29 Nov, night | Business interpretation, limitations, notebook polish | Sections 11–12 |
| 30 Nov, early morning | Build slides from notebook outputs | 15-slide deck |
| 30 Nov, 07:00 | QA: file names, runtime, no leakage, figures readable | Final PDF/PPTX and `.ipynb` |
| 30 Nov, 07:30 | Submit via the Google Form | Confirmation |

**Final QA checklist:**

- [ ] Notebook runs top-to-bottom without errors on a clean kernel.
- [ ] No 2025 target or 2025 observed values enter model fitting or selection.
- [ ] Train/validation/test dates are printed and consistent.
- [ ] All metrics are on the original room-night scale.
- [ ] At least one baseline and one SARIMA/SARIMAX model are compared on identical folds.
- [ ] Residual diagnostics are shown, including burn-in handling.
- [ ] The exog result is reported honestly, including any folds where it loses.
- [ ] Slides contain the business recommendation, not just model tables.
- [ ] Files are named `Group_8.ipynb` and `Group_8_Slides.pdf`/`.pptx`.
- [ ] Submission link (`https://forms.gle/VJjsKMpkCDw8g8eC9`) is opened and the files are attached before 08:00.

---

## 11. Appendix: key equations and preliminary tables

### 11.1 SARIMA notation

\[
\phi(B)\Phi(B^{12})(1-B)^d(1-B^{12})^D y_t
= \theta(B)\Theta(B^{12})\varepsilon_t
\]

With a constant/drift term, the model is written as:

\[
\phi(B)\Phi(B^{12})(1-B)^d(1-B^{12})^D (y_t - \mu t)
= \theta(B)\Theta(B^{12})\varepsilon_t
\]

For SARIMAX, replace \(y_t\) with \(\log(y_t) - x_t'\beta\).

### 11.2 Preliminary rolling CV (mean MAE, 12-step forecasts)

| Model | Mean MAE |
|---|---:|
| Seasonal naive | 529 |
| Naive | 367 |
| Drift | 375 |
| ETS additive | 257 |
| SARIMA airline + drift | 236 |
| SARIMAX `core` | 182 |
| SARIMAX `core_rate` | 180 |
| SARIMAX `all_planned` | 176 |

These are indicative, from an exploratory run. Reproduce them with the final, documented folds before quoting them in the slides.

### 11.3 References

- Hyndman, R. J., & Athanasopoulos, G. *Forecasting: Principles and Practice* (3rd ed.) — ARIMA, seasonal models, evaluation, MASE.
- Statsmodels documentation: `SARIMAX`, `ARIMA`, `adfuller`, `kpss`, `acorr_ljungbox`.
- Diebold, F. X., & Mariano, R. S. (1995). Comparing predictive accuracy. *Journal of Business & Economic Statistics*.
- Dickey, D. A., & Fuller, W. A. (1979). Distribution of the estimators for autoregressive time series with a unit root.
- Kwiatkowski, D., et al. (1992). Testing the null hypothesis of stationarity against the alternative of a unit root.

---

## 12. Open decisions for the group

1. **Final model:** pure SARIMA with drift vs SARIMAX with planned drivers. Decide from rolling CV, not from a single holdout.
2. **Predictor set:** `core` vs `core_rate` vs `all_planned`. Prefer the simplest set with stable coefficients.
3. **Training window:** full 2013–2024 vs post-2018 only. Test both; the break may justify a shorter window.
4. **Loss function:** symmetric MAE/RMSE vs an asymmetric business loss. If time permits, add a small cost-sensitivity table.
5. **Slides depth:** keep the main deck non-technical; put AICc tables, roots, and extra diagnostics in the appendix.
