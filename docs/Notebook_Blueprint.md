# Notebook Blueprint
## `Group_8.ipynb` — what the notebook should contain

This is the cell-by-cell plan for the final notebook. It is written so the notebook reads as an **analytical report**, not a scratchpad: every important code block is followed by a short interpretation, and every section ends with a decision that affects the next section.

**Core principle:** the notebook must show *why* each choice was made, not just *what* was run. The guideline rewards justified decisions, fair comparisons, no leakage, and business interpretation.

---

## 1. Notebook at a glance

| Section | Purpose | Guideline task |
|---|---|---|
| 0. Title and executive summary | State the business question, forecast origin, and headline findings | Context |
| 1. Setup and reproducibility | Imports, constants, helper functions, versions | Reproducibility |
| 2. Data audit | Check shape, frequency, missingness, ranges, 2025 plan extrapolation | Task 1 |
| 3. EDA | Trend, seasonality, structural break, associations, redundancy, outliers | Task 1 |
| 4. Data preparation | Log transform, splits, predictor availability, stationarity | Task 2 |
| 5. Baselines | Naive, seasonal naive, drift, mean, ETS, deterministic trend | Task 3 |
| 6. SARIMA | Differencing evidence, candidate search, diagnostics, forecast | Task 4 |
| 7. SARIMAX | Do planned drivers improve forecasts? | Task 4 |
| 8. Model comparison | Rolling CV, 2025 retrospective holdout, DM test, interval coverage | Task 4 |
| 9. Business implications | 2025 forecast table, staffing/maintenance/marketing, scenarios | Context |
| 10. Limitations and conclusion | Risks, what would change the recommendation, final answer | Context |
| Appendix | Leakage demo, robustness checks, equations, versions | Supporting |

---

## 2. Cell-by-cell blueprint

### Section 0 — Title and executive summary

**Markdown cells**

1. **Title block:** project title, group number, date, data file, forecast origin (end-2024), horizon (Jan–Dec 2025).
2. **Business question:** one paragraph on the four hotels and the staffing, maintenance, marketing, and rate decisions.
3. **Information set:** a small table of target / planned / observed columns. State explicitly that observed variables are unavailable for a 2025 forecast.
4. **Executive summary:** 4–6 bullets, written last but placed first:
   - demand is trend-dominated with mild stable seasonality;
   - observed website sessions and arrivals are leakage traps;
   - planned drivers are partly redundant and partly endogenous;
   - the best pure model vs the best exog model;
   - the recommended forecast and its uncertainty.
5. **Research questions:** 5–6 questions the notebook answers (e.g., "Is seasonality stable?", "Do planned drivers improve 12-step forecasts?", "Which baseline is most relevant?").

**Why:** a reader should understand the entire project from the first page without reading the code.

---

### Section 1 — Setup and reproducibility

**Code cells**

1. Imports: `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `scipy`, `sklearn.metrics`, `pathlib`, `warnings`.
2. Constants:
   ```python
   DATA_PATH = Path("../data/Cambodia_SR_Hotel_Bookings.csv")
   FIG_DIR = Path("../slide/figures"); FIG_DIR.mkdir(parents=True, exist_ok=True)
   TARGET = "room_nights_booked"
   PLANNED = [...]
   OBSERVED = [...]
   ```
3. Plot style, `pd.set_option`, random seed, warning filters.
4. Print package versions and Python version.
5. Define helper functions **once**:
   - `load_data()` — parse dates, set monthly index, sort, assert no gaps.
   - `metrics(y_true, y_pred)` — RMSE, MAE, MAPE, sMAPE.
   - `mase(y_true, y_pred, y_train, season=12)` — seasonal-naive scaling.
   - `forecast_baseline(train, h, method)` — mean12, naive, seasonal naive, drift, deterministic trend, ETS.
   - `fit_sarima(...)` — wrapper with constrained stationarity/invertibility and convergence handling.
   - `rolling_origin(...)` — expanding-window 12-step evaluation.
   - `back_transform(...)` — exponentiate + smearing correction.
   - `residual_diagnostics(...)` — residual plot, ACF, Ljung–Box, Jarque–Bera, heteroskedasticity.
   - `savefig(name)` — save a high-resolution figure to `slide/figures/`.
6. A short markdown note: "All models use the same metric functions and the same folds; no metric is computed differently for different models."

**Why:** reproducibility and consistency. The helper functions prevent accidental differences in evaluation.

---

### Section 2 — Data audit

**Code cells**

1. Load the CSV; show `head()`, `tail()`, `shape`, `dtypes`.
2. Assert:
   - 156 rows;
   - monthly start frequency;
   - no duplicate dates;
   - no missing values;
   - no gaps in the monthly index.
3. Summary statistics table (count, mean, std, min, quartiles, max).
4. Column-role table:

   | Column | Role | Available at end-2024? |
   |---|---|---|
   | `month` | calendar | Yes |
   | `room_nights_booked` | target | No |
   | eight `planned_*` / `published_*` columns | planned drivers | Yes |
   | five `observed_*` columns | realized indicators | No |

5. 2025 plan values vs 2013–2024 historical ranges (min/max), flagging values outside the historical range.
6. Optional: a missingness heatmap (will be uniformly complete; useful to show the check was done).

**Markdown cells**

- **Data audit findings:** complete monthly panel, no missing/duplicates, plausible ranges.
- **Risk flags:** some 2025 plans (marketing, ad impressions, published rate) are slightly above historical maxima → mild extrapolation risk.
- **Implication:** no imputation needed; focus on trend, break, seasonality, and predictor availability.

---

### Section 3 — Exploratory data analysis

#### 3.1 Target over time

**Code cells**
- Plot `room_nights_booked` with a 12-month moving average; shade 2025.
- Yearly average table and bar/line plot.
- Annual log growth table and plot.

**Markdown**
- **Trend/regime:** decline 2013–2017; growth 2018–2019; faster growth 2020–2022; ~10% growth in 2024–2025.
- **Implication:** a single linear trend is inappropriate; use first differencing + drift, a flexible trend, or a break dummy.
- **Takeaway:** level persistence, not seasonality, is the dominant feature.

#### 3.2 Seasonality

**Code cells**
- Monthly boxplot (or seasonal profile with confidence bands).
- Monthly factor table: month mean ÷ year mean.
- STL decomposition (trend, seasonal, residual) on the log target.
- Seasonal strength / trend strength summary.

**Markdown**
- **Pattern:** November–December peak (≈ +9%), June–July trough (≈ −9%); peak-to-trough ≈ 21%.
- **Stability:** similar pattern across 2013–2016, 2017–2020, 2021–2025.
- **Multiplicative shape:** supports log transform, to be verified in CV.
- **Takeaway:** seasonality is real but modest; it cannot explain the growth path.

#### 3.3 Structural break

**Code cells**
- Plot the log target with a segmented trend (pre/post a candidate break, e.g., 2018).
- Segmented-trend / Chow-style test table for candidate break years 2017–2022: F statistic, p-value, R².
- Optional: rolling mean or rolling growth plot.

**Markdown**
- **Evidence:** all candidate break years reject "no break"; strongest improvement around 2017–2018.
- **Business interpretation:** a change in tourism demand/regime, not a one-month outlier.
- **Modeling implication:** do not extrapolate the full-sample trend; compare full-sample vs post-2018 training windows.
- **Takeaway:** the break is a model-selection issue, not a data-cleaning issue.

#### 3.4 Predictor overview

**Code cells**
- Small-multiple time-series grid for all 13 predictors (or 8 planned + 5 observed in two panels).
- Availability matrix: rows = variables, columns = available at origin / observed during month / target.
- Optional: distribution plots for planned variables.

**Markdown**
- **Planned variables** trend and move with the calendar; **observed variables** track demand contemporaneously.
- **Scale differences:** marketing in USD, discount in percentage points, impressions in counts → standardize before SARIMAX.
- **Takeaway:** availability is the first filter; relevance comes later.

#### 3.5 Associations: raw, detrended, differenced

**Code cells**
- Correlation heatmap of all numeric variables (raw).
- Detrended correlation heatmap: regress each variable on a linear trend, correlate residuals.
- First-difference correlation heatmap.
- Bar chart comparing the target's correlation with each predictor across the three transformations.
- Scatterplots for 3–4 key variables with trend lines:
  - website sessions vs target (strong, unavailable);
  - published rate vs target (trend-driven);
  - discount vs target (weak level, stronger differences);
  - event days vs target (seasonal/planned).

**Markdown**

Include a table like:

| Relationship | Evidence | Interpretation | Use? |
|---|---|---|---|
| Website sessions ↔ bookings | r = 0.975 raw; 0.927 detrended | Demand mirror; realized contemporaneously | No — unavailable |
| Visitor arrivals ↔ bookings | r = 0.925 raw; 0.810 detrended | Demand mirror | No — unavailable |
| Published rate ↔ bookings | r = 0.824 raw; 0.268 detrended | Mostly shared trend | Cautious — planned but endogenous |
| Competitor rate ↔ bookings | r = 0.768 raw; 0.100 detrended | Spurious trend | No — unavailable |
| Marketing ↔ bookings | r = 0.687 raw; 0.233 detrended; 0.386 differenced | Some short-run signal | Yes — planned |
| Discount ↔ bookings | r = 0.062 raw; 0.683 differenced | Short-run/festival co-movement; endogenous | Yes — with caveat |
| Event days / shuttle ↔ bookings | r ≈ 0.37 differenced | Planned festival demand | Yes — keep one |
| Rainfall ↔ bookings | r = −0.185 raw; −0.296 detrended | Weak weather effect | No — unavailable |
| Training / maintenance / review | | Weak or ambiguous | No / sensitivity |

- **Key message:** raw correlations are misleading because almost everything trends. The interesting relationships are the ones that survive detrending/differencing, and even those may be endogenous.
- **Takeaway:** do not build a model from the correlation heatmap alone.

#### 3.6 Redundancy and multicollinearity

**Code cells**
- Correlation matrix among planned predictors.
- VIF table for the planned predictors.
- Optional: condition number.

**Markdown**
- Event days and shuttle trips: r = 1.00, VIF ≈ 223 → keep one.
- Marketing and ad impressions: r = 0.93 → keep one or combine.
- Published rate correlates with marketing/ad impressions at 0.71–0.73 → test with and without.
- **Takeaway:** a smaller, non-redundant predictor set is more defensible than "all variables".

#### 3.7 Outliers

**Code cells**
- STL residual plot with ±3 SD bands.
- Table of the 8–10 largest absolute residuals with dates and values.

**Markdown**
- Outliers are concentrated in specific months (e.g., 2015-05, 2021-12); they may be genuine events.
- Do not delete automatically; test sensitivity with/without outlier dummies.
- **Takeaway:** outlier treatment is a robustness check, not the main story.

---

### Section 4 — Data preparation for training

#### 4.1 Transformation

**Code cells**
- Plot target and log target side by side.
- ADF/KPSS table for:
  - level,
  - first difference,
  - seasonal difference,
  - first + seasonal difference.
- Optional: variance-by-level plot or residual diagnostics from a trend+season regression.

**Markdown**
- Level is non-stationary; first differencing is needed.
- Seasonal differencing is defensible; compare `D=0` vs `D=1` in CV because seasonality is stable and over-differencing is possible.
- Log transform is justified by multiplicative seasonality, but it must earn its place in CV.
- **Takeaway:** `d=1` is the minimum; `D=1` is a candidate, not an assumption.

#### 4.2 Chronology and splits

**Code cells**
- Define:
  ```python
  DEV_END = "2024-12-01"
  TEST_START = "2025-01-01"
  TEST_END = "2025-12-01"
  ORIGINS = ["2018-12-01", ..., "2023-12-01"]
  ```
- Print train/test counts and date ranges.
- Plot the series with vertical lines at each rolling origin and a shaded 2025 holdout.
- Assertions:
  - all training dates ≤ origin;
  - no 2025 target in any training/validation fold;
  - 12-step test windows for each origin.

**Markdown**
- **Why expanding window:** preserves chronology, uses all available history, mimics real re-forecasting.
- **Why 12-step horizon:** matches the annual planning cycle.
- **Why 2025 is retrospective:** the exploratory work already inspected it; model selection must rely on rolling CV through 2024. Say this explicitly.
- **Takeaway:** the evaluation design is fixed before model fitting.

#### 4.3 Predictor sets

**Code cells**
- Table of candidate sets:

  | Set | Variables | Rationale |
  |---|---|---|
  | `none` | — | Pure SARIMA benchmark |
  | `core` | marketing, discount, event days, maintenance | Parsimonious, interpretable |
  | `core_rate` | core + published rate | Adds planned price |
  | `all_planned` | all eight planned variables | Tests overfitting/redundancy |
  | `observed_demo` | observed variables | Leakage demonstration only |

- Define dictionaries mapping names to column lists.
- Define a `standardize(train, test, cols)` helper that uses **training-only** mean and standard deviation.
- Show the transformed matrix shapes.

**Markdown**
- Explain the availability filter, redundancy filter, and economic plausibility filter.
- State that `observed_demo` will never be recommended.
- **Takeaway:** predictor selection is driven by availability, redundancy, and out-of-sample value — not by in-sample p-values.

#### 4.4 Prepared data

**Code cells**
- Build `y`, `log_y`, and the exog DataFrames.
- Show `head()` and check no missing values after differencing.
- Optional: save a processed CSV for reproducibility (not required).

**Markdown**
- Summary of the final modeling sample: dates, number of observations, target transform, exog sets.
- **Takeaway:** the data are ready; the next section establishes the baseline.

---

### Section 5 — Baseline forecasting models

**Code cells**
1. Implement/illustrate each baseline:
   - 12-month mean,
   - naive,
   - seasonal naive,
   - drift,
   - linear trend + monthly dummies (log),
   - ETS additive (and damped variant).
2. Forecast 2024 and 2025 for illustration; plot actual vs forecasts.
3. Metrics table for 2024 and 2025 on the original scale.
4. Rolling-origin CV for all baselines; results table and bar chart.
5. Optional: MASE table.

**Markdown**
- **Seasonal naive fails** because it repeats last year and ignores ~10% growth.
- **Naive and drift** are decent because the level is persistent.
- **ETS** is the strongest simple benchmark.
- **Deterministic linear trend** fails because growth is not constant.
- **Which baseline is most relevant?** Drift/ETS, because the company needs a growing-market forecast; seasonal naive is a standard but misleading benchmark here.
- **Takeaway:** the series is predictable, but the predictability comes mainly from trend/level, not from seasonality.

---

### Section 6 — SARIMA

#### 6.1 Identification

**Code cells**
- ACF/PACF grid for:
  - log level,
  - first difference,
  - seasonal difference,
  - first + seasonal difference.
- Print the significant lags / patterns.

**Markdown**
- Level ACF decays slowly → differencing.
- Seasonal spikes at 12/24 → seasonal structure.
- Combined differencing may be needed; check for over-differencing.
- **Takeaway:** candidate models should include `d=1` and consider `D=0/1`.

#### 6.2 Candidate search

**Code cells**
- Constrained grid search over `p,q ∈ {0,1,2}`, `P,Q ∈ {0,1,2}`, `d,D ∈ {0,1}`, trend ∈ {none, constant, linear}.
- Record AICc, Ljung–Box p-value at lag 12, convergence status, and parameter count.
- Display the top 10 models only.
- Highlight the leading candidates:
  - `(0,1,1)(0,1,1)₁₂ + drift` (robust airline model);
  - `(0,1,1)(1,0,1)₁₂` (AICc-best constrained model);
  - `(1,1,1)(0,1,1)₁₂` (alternative).

**Markdown**
- AICc caveat: not strictly comparable across `d/D` because the effective sample changes; use it within a differencing order, then CV across orders.
- AICc-best is not automatically best for forecasting.
- **Takeaway:** shortlist 2–3 models for diagnostics and CV.

#### 6.3 Diagnostics

**Code cells**
- Fit the leading pure model on the development sample.
- Print coefficient table, standard errors, p-values, and roots.
- Residual diagnostics **after burn-in**:
  - residual time plot,
  - ACF/PACF,
  - Ljung–Box at 12 and 24,
  - Jarque–Bera,
  - heteroskedasticity test.
- Fit the AICc-best alternative and compare diagnostics.

**Markdown**
- Discuss parameter significance, root stability, and residual whiteness.
- Note that the first `d + 12D` initialization residuals must be discarded; otherwise the first observation can dominate Ljung–Box.
- If the AICc-best model has a near-unit root or no drift and forecasts poorly, say so.
- **Takeaway:** choose a model that is both diagnostically acceptable and forecast-competitive.

#### 6.4 Pure SARIMA forecast

**Code cells**
- Forecast 2025 with 80% and 95% intervals.
- Plot actual 2025 vs forecast and intervals.
- Metrics table: RMSE, MAE, MAPE, MASE.
- Optional: forecast 2024 as a validation illustration.

**Markdown**
- Interpret the forecast path and interval width.
- Compare with the best baseline.
- **Takeaway:** pure SARIMA is a strong, defensible benchmark; the next question is whether planned drivers improve it.

---

### Section 7 — SARIMAX with planned predictors

#### 7.1 Model fits and coefficients

**Code cells**
- Fit SARIMAX for `core`, `core_rate`, and `all_planned` on the development sample.
- Table of AICc, log-likelihood, number of parameters, Ljung–Box p.
- Coefficient table for `core_rate` (standardized exog), with signs and significance.
- Coefficient plot with confidence intervals.

**Markdown**
- Interpret the signs: marketing positive, discount positive, event days positive, published rate positive, maintenance near zero.
- **Endogeneity warning:** plans may respond to expected demand; these are associations, not causal elasticities.
- **Redundancy warning:** `all_planned` includes collinear variables; its fit may look better but forecasts may be unstable.
- **Takeaway:** exog improves in-sample fit; the real test is out-of-sample.

#### 7.2 Rolling-origin comparison

**Code cells**
- Run the same rolling-origin CV for `none`, `core`, `core_rate`, `all_planned`.
- Table: mean MAE, RMSE, MAPE, MASE by model; optionally per-fold MAE.
- Bar chart of mean MAE.
- Fold-level heatmap or table to show where exog wins/loses.

**Markdown**
- Report the mixed result honestly: exog improves the average but may lose in some folds (e.g., 2024).
- Discuss why: the exog model may capture the growth path better in some years but overfit/endogenous in others.
- **Takeaway:** the decision depends on stability, not just the average.

#### 7.3 SARIMAX forecast

**Code cells**
- Forecast 2025 with the preferred exog set, using 2025 planned values.
- Plot actual vs forecast with intervals.
- Metrics table vs pure SARIMA.
- Optional: scenario forecast (see Section 9).

**Markdown**
- Compare 2025 accuracy with pure SARIMA.
- State whether the gain is large enough to justify the extra complexity and endogeneity risk.
- **Takeaway:** either recommend SARIMAX or recommend pure SARIMA; both are defensible if the evidence is shown.

---

### Section 8 — Model comparison and evaluation

**Code cells**
1. Master results table:

   | Model | Rolling MAE | Rolling RMSE | MASE | 2024 MAPE | 2025 MAPE | 80% coverage | 95% coverage |
   |---|---:|---:|---:|---:|---:|---:|---:|

2. Bar chart of rolling MAE (baselines + SARIMA + SARIMAX).
3. Error-by-horizon table or heatmap (1–3, 4–6, 7–12 months).
4. Error-by-month heatmap for the 2025 forecast.
5. Diebold–Mariano test table for key pairwise comparisons (with small-sample caveat).
6. Interval coverage table.

**Markdown**
- **Final model selection:** state the criteria (rolling MAE primary, diagnostics, stability, interpretability) and the decision.
- **What would change the decision:** if exog gains are concentrated in one fold, if coefficients flip sign, if intervals are too wide, etc.
- **Takeaway:** the recommended model and the evidence for it.

---

### Section 9 — Business implications

**Code cells**
1. 2025 monthly forecast table: month, point forecast, 80% interval, 95% interval, implied annual total.
2. Forecast plot with intervals.
3. Staffing/maintenance/marketing table:

   | Month/season | Forecast | Operational action |
   |---|---|---|
   | Nov–Dec | peak | staff up, limit maintenance |
   | Jun–Jul | trough | maintenance, training, leave |
   | ... | ... | ... |

4. Scenario analysis:
   - ±10% marketing budget,
   - ±5 percentage points discount,
   - +1 event week,
   - ±5% published rate.
   Plot or table of scenario forecasts.

**Markdown**
- Translate the forecast into decisions, not just numbers.
- Emphasize prediction intervals for capacity buffers.
- Caveat scenario results as conditional associations, not causal effects.
- **Takeaway:** the forecast is useful because it supports specific operational choices.

---

### Section 10 — Limitations and conclusion

**Markdown cells**
1. **Limitations:** short aggregate series, structural break, endogenous plans, unavailable observed variables, no external shocks, model uncertainty, log back-transform bias, 2025 plan extrapolation, small holdout.
2. **What would change the recommendation:** a new structural break, a different cost ratio, stable exog coefficients, additional hotel-level data, or a longer history.
3. **Conclusion:** one paragraph answering the business question; one sentence on the recommended model; one sentence on uncertainty.
4. **Next steps:** monthly re-forecasting, monitor forecast error, update plans, consider hotel-level models.

---

## 3. Appendix cells

| Appendix | Content | Why |
|---|---|---|
| A. Leakage demonstration | Fit a model with `observed_website_sessions` / `reported_city_visitor_arrivals`; show artificially strong fit; explain why it is invalid for 2025 | Makes the availability lesson concrete |
| B. Level vs log | Same model on level and log; compare rolling CV and residuals | Justifies the transformation |
| C. Training window | Full sample vs post-2018; compare rolling CV | Tests sensitivity to the structural break |
| D. Outlier sensitivity | Add/remove outlier dummies; compare coefficients and forecasts | Shows robustness |
| E. Model equations | SARIMA/SARIMAX equations, log back-transform, MASE formula | Supports slides |
| F. Reproducibility | Package versions, runtime, random seed, data path | Meets reproducibility standards |

---

## 4. Required figures (save to `slide/figures/`)

1. `01_target_timeseries.png` — target + 12-month MA + 2025 shade.
2. `02_yearly_growth.png` — yearly average and annual log growth.
3. `03_seasonal_profile.png` — monthly boxplot/factor.
4. `04_stl_decomposition.png` — trend/season/residual.
5. `05_structural_break.png` — segmented trend.
6. `06_correlation_raw.png` — raw correlation heatmap.
7. `07_correlation_detrended.png` — detrended heatmap.
8. `08_correlation_diff.png` — first-difference heatmap.
9. `09_availability_matrix.png` — planned vs observed vs target.
10. `10_baseline_forecasts.png` — 2024/2025 baseline forecasts.
11. `11_acf_pacf.png` — ACF/PACF grid.
12. `12_sarima_diagnostics.png` — residual diagnostics.
13. `13_rolling_cv.png` — rolling MAE bar chart.
14. `14_forecast_2025.png` — final forecast with intervals.
15. `15_error_heatmap.png` — error by month/horizon.
16. `16_scenarios.png` — scenario analysis.

Use consistent colors, readable fonts, and descriptive titles. A slide figure should be understandable without the notebook.

---

## 5. Required tables

1. Data audit summary.
2. Column roles and availability.
3. 2025 plans vs historical ranges.
4. Monthly seasonal factors.
5. Structural break tests.
6. Correlation comparison (raw/detrended/differenced).
7. VIF / redundancy.
8. ADF/KPSS stationarity tests.
9. Predictor sets and rationale.
10. Baseline metrics (2024, 2025, rolling CV).
11. SARIMA AICc top 10.
12. SARIMA coefficient/diagnostic table.
13. SARIMAX coefficient table.
14. Master model comparison.
15. 2025 forecast table with intervals.
16. Scenario analysis table.

Keep tables narrow enough to read; put full grids in the appendix.

---

## 6. Narrative prompts to use after each section

Use these short markdown prompts to keep the notebook interpretive:

- **What does this show?** (one sentence)
- **Why does it matter for the company?** (one sentence)
- **What decision does it change?** (one sentence)
- **What is the caveat?** (one sentence)

Examples:

- "The raw correlation between website sessions and bookings is 0.975, but sessions are realized during the month. Using them would be a nowcast, not a forecast."
- "Seasonal naive is 9–10% off because it repeats last year; the business is growing ~10% per year."
- "The AICc-best model has cleaner residuals but no drift, so it underforecasts the trend. Forecast accuracy, not AICc alone, decides."

---

## 7. Leakage and evaluation guardrails

Add these checks as code assertions or markdown warnings:

1. `assert train.index.max() <= forecast_origin` for every fold.
2. `assert not any(c.startswith("observed_") for c in exog_cols)` in the main model.
3. `assert test_exog.index.equals(test_dates)` for SARIMAX forecasts.
4. No 2025 target values in any fit or model-selection step.
5. Same folds, same metrics, same transformation for all compared models.
6. Original-scale metrics for business reporting.
7. Discard initialization residuals before Ljung–Box.
8. Report convergence failures; do not silently drop them.
9. Report the exog result even if it is negative or mixed.
10. Label 2025 as a retrospective holdout if it was inspected during planning.

---

## 8. Runtime and reproducibility

- Target notebook runtime: **under 5 minutes** on a normal laptop.
- Cache the SARIMA grid results to a CSV or dictionary if the grid is slow; rerun only when the specification changes.
- Suppress convergence warnings but count and report them.
- Set a random seed for any bootstrapping or simulation (not needed for SARIMA).
- Print package versions at the end of the setup section.
- Use relative paths (`../data/...`) so the notebook runs from the `notebook/` folder.
- Do not rely on hidden state; the notebook must run top-to-bottom on a clean kernel.

---

## 9. Mapping to the guideline

| Guideline requirement | Notebook evidence |
|---|---|
| Data quality and time patterns | Sections 2, 3.1–3.3 |
| Associations and business interpretation | Sections 3.4–3.6 |
| Informative vs misleading relationships | Section 3.5 table |
| Chronological preparation and transformations | Sections 4.1–4.4 |
| Predictor relevance, redundancy, availability | Sections 3.4–3.6, 4.3 |
| Meaningful baselines and their implications | Section 5 |
| Differencing evidence and candidate structures | Sections 6.1–6.2 |
| Diagnostics | Section 6.3 |
| Comparison against baselines | Sections 7.2, 8 |
| Do external predictors improve forecasts? | Sections 7.1–7.3 |
| Practical implications and limitations | Sections 9–10 |

---

## 10. What to avoid

- A notebook that is only code, with no interpretation after the outputs.
- Using `observed_*` variables in the main model.
- Selecting the model on the 2025 holdout.
- Showing 50 AICc rows; show the top 10 and explain the shortlist.
- Claiming causality from SARIMAX coefficients.
- Ignoring the structural break and extrapolating a single linear trend.
- Reporting only log-scale accuracy; business readers need room-nights.
- Hiding a negative or mixed exog result.
- Forgetting prediction intervals and scenario analysis.
- Leaving the final recommendation implicit.
