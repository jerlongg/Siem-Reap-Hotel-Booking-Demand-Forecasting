# Presentation Team Plan — Group 8

**Deck:** `Group_8_Slides.html` / `Group_8_Slides.pdf`  
**Format:** 19 main slides + 6 appendix slides  
**Target:** 15 minutes including a short Q&A buffer  
**Speaking order:** Member 1 → Member 2 → Member 3 → Member 4 → Member 5

---

## 1. At-a-glance division

| Member | Slides | Section | Speaking time |
|---|---|---:|---:|
| **Member 1** | 1–4 | Cover, business problem, forecast deliverable, information rule | **2:10** |
| **Member 2** | 5–8 | Data audit, trend/break, seasonality, associations | **3:05** |
| **Member 3** | 9–12 | Redundancy, evaluation design, baselines, SARIMA identification | **2:45** |
| **Member 4** | 13–16 | SARIMA diagnostics, SARIMAX coefficients, stability, final comparison | **3:10** |
| **Member 5** | 17–19 | 2025 forecast, business actions, limitations/conclusion | **2:25** |
| **All** | — | Q&A and appendix ownership | **1:25 buffer** |

**Total speaking time:** about **13:35**, leaving **1:25** for transitions, pauses, and Q&A.

---

## 2. Member 1 — Framing and information set

**Slides:** 1, 2, 3, 4  
**Time:** 0:00–2:10  
**Role:** Opens the presentation, sets the business problem, defines the forecast deliverable, and establishes the end-2024 information rule.

| Slide | Content | Time | Key message |
|---|---|---:|---|
| 1 | Planning 2025, one month at a time | 0:15 | Four hotels, 12-month horizon, forecast made at end-2024 |
| 2 | The company must plan 2025 before demand is known | 0:40 | Seasonal demand + long lead times = expensive guesswork in both directions |
| 3 | What we forecast — and how it helps | 0:40 | Monthly room-nights with a range; four management decisions |
| 4 | Only what is known at the end of 2024 | 0:35 | Planned information is usable; observed indicators are not |

**Must-say line:**  
> “The company has to commit staff, rooms, marketing, and rates before it knows demand. Our forecast gives it a monthly room-night path for 2025 — built only from information it actually has at the end of 2024.”

**Handoff to Member 2:**  
> “That’s the problem, the forecast, and the rule behind it. Member 2 will now show what the data tell us.”

**Q&A ownership:** data dictionary, forecast-time availability, 2025 plan extrapolation, leakage demonstration.

---

## 3. Member 2 — Evidence from the data

**Slides:** 5, 6, 7, 8  
**Time:** 2:10–5:15  
**Role:** Explains the data quality, the trend/break, seasonality, and the correlation trap.

| Slide | Content | Time | Key message |
|---|---|---:|---|
| 5 | Data audit | 0:35 | 156 complete months; 2025 plans are a mild extrapolation |
| 6 | Trend and structural break | 0:50 | Growth regime changes; a single linear trend fails |
| 7 | Seasonality | 0:40 | Stable, modest, multiplicative; peak Nov–Dec, trough Jul |
| 8 | Associations | 1:00 | Raw correlations are mostly shared trend; discount is the short-run signal |

**Must-say line:**  
> “The raw heatmap says website sessions are the best predictor. After detrending, the relationship is still strong — but the variable is unavailable at the forecast origin.”

**Handoff to Member 3:**  
> “The evidence points to a trend-dominated series with a usable short-run discount signal. Next: how do we test models fairly?”

**Q&A ownership:** data quality, outliers, seasonality, correlations, VIF/redundancy.

---

## 4. Member 3 — Evaluation design and pure SARIMA

**Slides:** 9, 10, 11, 12  
**Time:** 5:15–8:00  
**Role:** Explains redundancy, the rolling-origin protocol, the baselines, and the SARIMA identification logic.

| Slide | Content | Time | Key message |
|---|---|---:|---|
| 9 | Redundancy | 0:40 | Event days = shuttle trips; marketing ≈ ad impressions |
| 10 | Evaluation design | 0:35 | Six rolling origins, 12-step horizon, 2025 retrospective |
| 11 | Baselines | 0:40 | Seasonal naive fails; ETS is the benchmark to beat |
| 12 | SARIMA identification | 0:50 | d=1 is needed; D=0 vs D=1 is an empirical choice |

**Must-say line:**  
> “Seasonal naive repeats last year and misses roughly 10% growth. ETS is the relevant benchmark, not seasonal naive.”

**Handoff to Member 4:**  
> “The baselines set the bar. Now the non-stationary models and the final comparison.”

**Q&A ownership:** metrics, rolling CV, stationarity tests, AICc, baseline definitions.

---

## 5. Member 4 — SARIMA diagnostics and SARIMAX

**Slides:** 13, 14, 15, 16  
**Time:** 8:00–11:10  
**Role:** Explains the AICc-vs-forecast tension, the planned-driver coefficients, the mixed stability result, and the final model choice.

| Slide | Content | Time | Key message |
|---|---|---:|---|
| 13 | SARIMA diagnostics | 0:50 | AICc-best model underforecasts; airline + drift wins |
| 14 | SARIMAX coefficients | 0:50 | Signs are plausible, but plans are endogenous |
| 15 | SARIMAX stability | 0:50 | Wins 4 of 6 folds; 2024 is worse — report it |
| 16 | Final comparison | 0:40 | 1% parsimony rule selects SARIMAX core_rate |

**Must-say line:**  
> “The exog model improves the average MAE from 230 to 188, but it loses in 2024. We report the loss rather than hiding it.”

**Handoff to Member 5:**  
> “That gives us the final model. Here is what it says for 2025 and what the company should do with it.”

**Q&A ownership:** residual diagnostics, AICc, SARIMAX coefficients, endogeneity, model selection, full model table.

---

## 6. Member 5 — Forecast, decisions, and close

**Slides:** 17, 18, 19  
**Time:** 11:10–13:35  
**Role:** Presents the 2025 forecast, translates it into business actions, states limitations, and moderates Q&A.

| Slide | Content | Time | Key message |
|---|---|---:|---|
| 17 | 2025 forecast | 0:50 | 102,451 room-nights; intervals; overforecast bias |
| 18 | Business actions | 1:00 | Staff peak, maintain trough, re-forecast monthly |
| 19 | Limitations and conclusion | 0:35 | Defensible plan; report uncertainty; questions |

**Must-say line:**  
> “The forecast is a planning baseline, not a promise. Staff to the upper interval in peak months, maintain in the trough, and refresh monthly.”

**Closing line:**  
> “That is our recommendation. We’re happy to take questions — the appendix has the full tables and diagnostics.”

**Q&A ownership:** monthly forecast numbers, intervals, scenarios, business recommendations, limitations. Also moderates the Q&A queue.

---

## 7. Appendix ownership

| Appendix | Content | Owner |
|---|---|---|
| A1 | Full model comparison table | Member 4 |
| A2 | Data dictionary and availability | Member 1 |
| A3 | SARIMA diagnostics and ACF/PACF | Member 3 |
| A4 | 2025 monthly forecast table | Member 5 |
| A5 | Leakage demonstration | Member 1 |
| A6 | Scenario table | Member 5 |

Members should be ready to jump to their appendix slide if a question goes deep. The presenter can say: “The appendix has the full table — let me show it.”

---

## 8. Timing and handoffs

| Time | Speaker | Slide | Handoff line |
|---|---|---:|---|
| 0:00 | Member 1 | 1 | “So what does the company actually need to decide?” |
| 0:15 | Member 1 | 2 | “That gap is what our project fills.” |
| 0:55 | Member 1 | 3 | “But a forecast is only useful if we can make it before the year starts.” |
| 1:35 | Member 1 | 4 | “That’s the problem, the forecast, and the rule behind it. Member 2 will now show what the data tell us.” |
| 2:10 | Member 2 | 5 | “The data are complete; now the shape of demand.” |
| 2:45 | Member 2 | 6 | “Around the trend sits a stable seasonal shape.” |
| 3:35 | Member 2 | 7 | “The correlations are where the data become misleading.” |
| 4:15 | Member 2 | 8 | “Some planned variables are also redundant.” |
| 5:15 | Member 3 | 9 | “Now the evaluation design.” |
| 5:55 | Member 3 | 10 | “First, the simple benchmarks.” |
| 6:30 | Member 3 | 11 | “Now the non-stationary models.” |
| 7:10 | Member 3 | 12 | “The diagnostics change the choice.” |
| 8:00 | Member 4 | 13 | “Does adding planned drivers improve on this?” |
| 8:50 | Member 4 | 14 | “Do these drivers improve out-of-sample forecasts?” |
| 9:40 | Member 4 | 15 | “How do we choose the final model?” |
| 10:30 | Member 4 | 16 | “Here is what it says for 2025.” |
| 11:10 | Member 5 | 17 | “What should the company do with it?” |
| 12:00 | Member 5 | 18 | “Limitations and the bottom line.” |
| 13:00 | Member 5 | 19 | “Questions welcome.” |
| 13:35 | All | — | Q&A / appendix |

---

## 9. Rehearsal plan

| Session | Focus | Target |
|---|---|---|
| Rehearsal 1 | Content only; each member speaks to their slides | 16–17 min |
| Rehearsal 2 | Full run with clicker and handoffs | 14–15 min |
| Rehearsal 3 | Q&A drill; appendix navigation; timing check | 13–14 min + Q&A |

**Operator:** Member 1 controls the clicker for the full deck so transitions are consistent. Member 5 moderates Q&A.

**Timing rule:** if a section runs long, cut detail — never cut the final recommendation or the limitations.

---

## 10. Contingency

- If a member is absent, the next member covers their slides at headline level and points to the appendix.
- If time is tight, shorten slide 3 (what we forecast) and slide 5 (data audit) — never cut the business problem or the information rule, and do not skip slides 17–19.
- If a question is highly technical, answer at headline level and open the relevant appendix slide.
- Keep the final line intact: **planned drivers + trend + uncertainty → a defensible 2025 plan.**
