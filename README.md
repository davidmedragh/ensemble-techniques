# Click Prediction Case Study

An end-to-end project for predicting whether a user clicks an item after an impression. The supplied data includes impression events, user profiles, and a product catalog.

## Tooling

This project uses **uv** for Python version management, dependency installation, and running project commands. Use `uv` rather than `pip` or `conda`.

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) if needed, then from the repository root run:

```bash
uv python install 3.11
uv sync
```

`uv sync` creates the project environment in `.venv`, installs the dependencies, and writes or updates `uv.lock`. Commit `uv.lock` so everyone gets the same resolved dependency versions.

Launch Jupyter with the project environment:

```bash
uv run jupyter lab
```

Open notebooks from the `notebooks/` directory. Run commands from the repository root so relative paths resolve. For example:

```bash
uv run python -c "import pandas, sklearn, xgboost; print('environment ready')"
```

Add a dependency with `uv add <package>` and a development-only dependency with `uv add --dev <package>`. Use `uv run ...` for Python tools and scripts so they run in the managed environment.

## Project layout

- `data/raw/` — source CSV files (`impressions.csv`, `user_profile.csv`, `product_catalog.csv`)
- `data/interim/` — intermediate datasets created during preparation
- `data/processed/` — model-ready datasets
- `notebooks/` — staged analysis from data understanding through reporting
- `src/` — reusable EDA, preprocessing, feature engineering, and modelling code
- `models/` — serialized model artifacts
- `reports/figures/` — charts and diagnostic plots

## Workflow

1. `01_data_understanding.ipynb` — inspect tables, schema, keys, and target definition
2. `02_eda.ipynb` — examine click rates, distributions, missingness, and relationships
3. `03_preprocessing.ipynb` — clean and join source tables; establish train/validation/test splits
4. `04_feature_engineering.ipynb` — create leakage-safe user, item, and impression features
5. `05_model_building.ipynb` — train baseline and ensemble classifiers
6. `06_test_performance.ipynb` — evaluate held-out performance with suitable classification metrics
7. `07_rankings_and_report.ipynb` — rank impressions by click probability and summarize findings

Keep raw data unchanged; write derived data to `data/interim/` or `data/processed/`.
