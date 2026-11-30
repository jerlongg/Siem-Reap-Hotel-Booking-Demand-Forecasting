# Notebook — how to run

**File:** `Group_8.ipynb`  
This is the Group 8 submission file.

## Requirements

Python 3.10+ with:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy scikit-learn jupyter
```

The notebook prints the exact package versions used when it was executed.

## Running

Open the notebook from the repo root or from this folder. The path logic handles both:

```bash
jupyter notebook notebook/Group_8.ipynb
```

Run all cells top-to-bottom. Expected runtime: about 3–5 minutes, dominated by the constrained SARIMA grid search and the rolling-origin re-fits.

## What it produces

- 25 figures saved to `slide/figures/` for use in the slide deck.
- All tables and metrics displayed inline.
- A final 2025 forecast table with 80% and 95% prediction intervals.
- A model-comparison table, diagnostic plots, and business scenario analysis.

## Important notes

- The main model uses **planned predictors only**. The five `observed_*` columns are realized during the forecast month and are not available at the end of 2024.
- The 2025 evaluation is a **retrospective out-of-sample check**, because the exploratory work inspected 2025. Model selection uses rolling-origin forecasts through 2024.
- The selected model is chosen by rolling-origin 12-step MAE with a 1% parsimony rule. See Section 8 of the notebook for the decision table.
- The notebook is self-contained; it reads `../data/Cambodia_SR_Hotel_Bookings.csv` relative to the repo root.

## Submission files

| File | Example name |
|---|---|
| Notebook | `Group_8.ipynb` |
| Slides | `Group_8_Slides.pdf` or `Group_8_Slides.pptx` |
