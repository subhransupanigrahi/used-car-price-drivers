# What Drives the Price of a Used Car?

**Required Assignment 11.1 — Practical Machine Learning | CRISP-DM**

This project analyzes the course-provided 426K used-car listing dataset to identify attributes associated with advertised vehicle prices and translate the results into inventory and pricing considerations for a used-car dealer.

## Contents

- [what_drives_car_prices.ipynb](what_drives_car_prices.ipynb) — CRISP-DM notebook with data inspection, cleaning, visualizations, regression models, cross-validation, grid search, test-set evaluation, permutation importance, and dealer recommendations.
- [data/README.md](data/README.md) — dataset setup instructions.
- [requirements.txt](requirements.txt) — Python dependencies.

## Run the analysis

1. Download and extract the official course `practical_application_II_starter.zip`.
2. Copy its `data/vehicles.csv` to this project's `data/vehicles.csv`.
3. Install dependencies: `python -m pip install -r requirements.txt`.
4. Launch `jupyter lab what_drives_car_prices.ipynb` and run all cells from top to bottom.

The 52 MB source CSV is not committed here. Obtain it from the official starter ZIP and check course redistribution terms before sharing it.

## Methodology

The target is advertised price in USD. The notebook transparently filters records to price $500–$200,000, model years 1980–2022, and odometer readings 0–500,000 miles. These are analysis assumptions to remove free/placeholder and extreme records, not universal definitions of valid cars. Missing numeric fields are imputed within sklearn pipelines; missing categorical values are retained as `Unknown`. Listing identifiers and VIN are excluded as predictors.

The notebook compares Ridge regression, Random Forest, and Extra Trees with three-fold cross-validation; tunes Extra Trees with grid search; and reports held-out MAE, RMSE, and R². The target is modeled on the log scale, with dollar metrics computed after inverse transformation. Permutation importance describes predictive contribution.

## Findings and limitations

No numerical result is asserted in this README before execution against the course dataset. Run the notebook and transfer the generated metrics and feature rankings into a concise nontechnical summary. Asking prices are not completed transaction prices, and observational feature associations are not causal premiums. Validate the model against recent dealership sales before operational use.
