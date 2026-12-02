# Slide deck — 15-minute presentation

**Files**

- `Group_8_Slides.html` — live minimal HTML deck (keyboard navigation + speaker notes)
- `Group_8_Slides.pdf` — print-ready PDF: 19 main slides + 6 appendix slides = 25 pages
- `figures/` — charts exported from the notebook
- `Presentation_Team_Plan.md` — 5-member speaking split, timings, handoffs, appendix ownership

Submission files are already named for Group 8.

## Controls

| Key | Action |
|---|---|
| `→` / `Space` / `PageDown` | Next slide |
| `←` / `PageUp` | Previous slide |
| `Home` / `End` | First / last slide |
| `S` | Toggle speaker notes |
| `F` | Fullscreen |
| `Esc` | Close notes |
| Swipe left/right | Navigate on touch devices |

The HTML deck includes speaker notes with timings. Press `S` while presenting.

## 15-minute run of show

| Slide | Content | Time |
|---|---|---:|
| 1 | Planning 2025, one month at a time | 0:15 |
| 2 | The company must plan 2025 before demand is known | 0:40 |
| 3 | What we forecast — and how it helps | 0:40 |
| 4 | Only what is known at the end of 2024 | 0:35 |
| 5 | Data audit | 0:35 |
| 6 | Trend and structural break | 0:50 |
| 7 | Seasonality | 0:40 |
| 8 | Associations: informative vs misleading | 1:00 |
| 9 | Redundancy and multicollinearity | 0:40 |
| 10 | Evaluation design | 0:35 |
| 11 | Baselines | 0:40 |
| 12 | SARIMA identification | 0:50 |
| 13 | SARIMA diagnostics | 0:50 |
| 14 | SARIMAX coefficients | 0:50 |
| 15 | SARIMAX stability | 0:50 |
| 16 | Final model comparison | 0:40 |
| 17 | 2025 forecast | 0:50 |
| 18 | Business actions and scenarios | 1:00 |
| 19 | Limitations, conclusion, Q&A | 0:35 |
| **Total** | | **~13:30 + buffer** |

Appendix A1–A6: full model table, data dictionary, diagnostics, monthly forecast, leakage demonstration, scenarios.

## Printing to PDF

The PDF is already generated. To regenerate after editing the HTML:

1. Open `Group_8_Slides.html` in Chrome or Edge.
2. Print (`Ctrl/Cmd + P`).
3. Destination: **Save as PDF**.
4. Layout: **Landscape**.
5. Paper size: **13.333 × 7.5 in** (or A4 landscape with “Fit to page”).
6. Margins: **None**.
7. Enable **Background graphics**.
8. Save as `Group_8_Slides.pdf`.

The CSS already sets `@page { size: 13.333in 7.5in; margin: 0; }` and hides navigation/speaker notes in print.

## Speaker notes

Every slide contains a hidden `<div class="notes">` block with:

- suggested timing;
- the main point to say;
- a transition to the next slide.

Press `S` to show the notes drawer. The notes are not printed.

## Key numbers used in the deck

- Final model: **SARIMAX core_rate** — marketing, planned discount, event days, maintenance, published rate.
- Rolling CV MAE: **187.5** vs 229.8 pure SARIMA and 248.8 ETS.
- 2025 retrospective MAPE: **1.62%**.
- 2025 annual forecast: **102,451 room-nights** vs 100,897 actual (+1.5%).
- Model overforecasts 11 of 12 months, by up to 3.6%.
- 2025 is a **retrospective** check; model selection uses rolling CV through 2024.
