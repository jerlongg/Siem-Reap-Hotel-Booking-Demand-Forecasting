# Monthly Hotel Booking Demand Forecasting in Siem Reap

## Project context

A hospitality company managing a group of hotels in Siem Reap wants to forecast monthly room-night bookings to support staffing, room maintenance, marketing budgets, and other operational decisions. Demand changes with tourism seasons, local events, pricing choices, and broader travel activity. Historical booking patterns alone may not explain all of these changes.

Your group is acting as an independent analytics team. Investigate the available evidence and recommend a defensible forecasting approach for the company. Consider which business information would realistically be known when future bookings must be forecast. Different groups may develop different well-supported approaches.

## Dataset

| Dataset | Available information |
|---|---|
| Monthly Siem Reap hotel records (2013–2025) | Month, booked room-nights, advance marketing/pricing/event/operations plans, and observed online, tourism, weather, and market indicators (15 columns) |

## Suggested Tasks

### Task 1: Exploratory Data Analysis (EDA)

Develop an evidence-based understanding of monthly hotel-booking demand and the available business indicators. Investigate data quality, time-related patterns, associations among variables, and their possible business interpretations. Formulate questions of your own and distinguish informative relationships from potentially misleading ones.

### Task 2: Data Preparation for Training

Prepare and justify a suitable dataset for forecasting. Preserve chronological order, investigate whether transformations are necessary, and decide how historical observations will be used for model development and evaluation. Evaluate potential external predictors using appropriate evidence, including their relevance, redundancy, and availability at forecast time.

### Task 3: Baseline Forecasting Models

Establish meaningful reference forecasts before developing more complex models. Choose and justify simple forecasting approaches, evaluate them on appropriate observations, and explain what their performance reveals about the predictability of hotel-booking demand. Consider which baseline is most relevant to the company’s decisions.

### Task 4: Non-Stationary Time-Series Modeling and Evaluation

Investigate and compare algorithms for non-stationary time-series (ARIMA, SARIMA, and SARIMAX., etc) to forecasting monthly bookings. Use evidence to motivate differencing and candidate model structures, examine model diagnostics, and assess forecasts against the baselines. Consider whether selected external predictors improve forecasting and explain the practical implications and limitations of your findings.

## What a strong investigation demonstrates

The project is intentionally open-ended. There is no prescribed sequence of plots, model orders, or external variables, and no single approved conclusion. Strong submissions justify analytical decisions, compare models fairly, avoid using information that would not have been available at forecast time, and connect the findings and limitations to the hotel company’s operational decisions.

## Submission Guideline

Please name your files properly using the examples in the table below:

| File | File Name Example |
|---|---|
| Slides (PDF or pptx) | Group_1_Slides.pptx / .pdf |
| Jupyter Notebook File | Group_1.ipynb |

**Submission Link:** https://forms.gle/VJjsKMpkCDw8g8eC9

**Deadline:** Monday 30 November 2026, 8:00AM

## Appendix: Dataset Data Dictionary

The dataset contains 156 monthly observations (2013–2025) and 15 columns. The field names below match the supplied CSV file.

| Column name | Definition | Known for a 2025 forecast? |
|---|---|---|
| month | Beginning date of each monthly observation. | Calendar |
| room_nights_booked | Confirmed room-nights booked across the four hotels; target variable. | No — target |
| marketing_budget_usd | Approved monthly marketing budget (USD). | Yes — planned |
| planned_room_discount_pct | Announced room-rate discount (percentage points). | Yes — planned |
| scheduled_event_days | Number of announced event or holiday-calendar days. | Yes — planned |
| contracted_ad_impressions | Advertising impressions in pre-contracted inventory. | Yes — planned |
| planned_festival_shuttle_trips | Hotel shuttle trips planned for event periods. | Yes — planned |
| planned_maintenance_room_nights | Room-nights scheduled to be unavailable for maintenance. | Yes — planned |
| published_standard_room_rate_usd | Pre-published standard room rate (USD). | Yes — planned |
| planned_staff_training_hours | Staff training hours scheduled for the month. | Yes — planned |
| observed_website_sessions | Actual number of hotel website sessions during the month. | No — observed |
| reported_city_visitor_arrivals | Reported arrivals of visitors to Siem Reap during the month. | No — observed |
| observed_monthly_rainfall_mm | Actual rainfall recorded during the month (mm). | No — observed |
| guest_review_score_month_end | Average guest review score available at month-end. | No — observed |
| observed_competitor_room_rate_usd | Competitors’ average room rate observed during the month (USD). | No — observed |

### Forecast-time availability

“Yes — planned” means the 2025 values are assumed to be available from plans at the end of 2024. “No — observed” means the actual 2025 values are not known at that time. Calendar dates are known in advance, while future bookings are the forecasting target.
