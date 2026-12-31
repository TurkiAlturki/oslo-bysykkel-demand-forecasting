# Oslo Bysykkel — Hourly Demand Forecasting

**Status:** Experiments run on the real Oslo data (April–September 2023–2026). Results are in `outputs/` in the original private repository; the order of runs and frozen decisions is documented in `docs/frozen_decisions.md`.

## Research question

How does a PyTorch MLP compare with a Random Forest when predicting the number of Oslo City Bike trips starting in each hour, and how does training-data quantity change their predictive performance?

- **Target:** demand = number of trip starts per hour across all Oslo stations.
- **Predictors:** calendar features available before the hour (hour, weekday, month, cyclic encodings, summer, weekend and a rush-hour indicator).
- **Not included:** weather or lagged demand; do not claim these were used.
- **Models:** historical-average Baseline (mean per month × day type × hour, training data only); `RandomForestRegressor` from scikit-learn; PyTorch MLP with hidden layers 64/32; and RandomForest+Res / MLP+Res, which learn demand − Baseline and add the Baseline back.
- **Experiment 1:** compare RF and MLP at 100% of the 2023+2024 training data.
- **Experiment 2:** compare 25%, 50% and 100% of 2023+2024 training days, sampled within each year-month with fixed seed; validation and test are never resampled.
- **Evaluation:** MAE, RMSE, R², plots, saved hourly predictions and training curves.

## Results

- MLP+Res had the best mean over both rolling validation folds: MAE 45.8, RMSE 72.0 and R² 0.843.
- In 2025, the Baseline had the lowest MAE: 44.3 vs 45.2 for MLP+Res.

## Data source & licence

Oslo Bysykkel historical trips: https://oslobysykkel.no/en/open-data/historical

The official open data are distributed under the Norwegian Licence for Open Government Data (NLOD) 2.0: https://data.norge.no/nlod/no/2.0 . Attribute Oslo Bysykkel as the data source.

Each file contains anonymised trips, with an offset-aware `started_at` timestamp. Individual trip records are transformed to hourly trip-start counts. Only `started_at` is used; `ended_at`, trip duration, station destination etc. cannot leak into features.

Folder naming convention (six months April–September per year, 24 files total):

```text
data/raw/
  2023/04.csv  2023/05.csv ...  2023/09.csv
  2024/04.csv  2024/05.csv ...  2024/09.csv
  2025/04.csv  2025/05.csv ...  2025/09.csv
  2026/04.csv  2026/05.csv ...  2026/09.csv
```

Why April–September? To compare the same six months over four years and avoid extrapolating across the off-season. Conclusions do not apply to winter.

## Setup (Python 3.10 or later)

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

`torch` may need installation using the official PyTorch CPU or GPU wheel as appropriate for your platform: https://pytorch.org/get-started/locally/

## Run

```bash
python extract_dataset.py
python prepare_data.py
python run_experiments.py --phase validation
python run_experiments.py --phase rolling
python run_experiments.py --phase final
python analyze_errors.py --phase final_test
python predict.py --hour "2026-09-15 08:00"
```

## Validation / leakage rules

- Train: April 2–September 30 2023 and 2024 (`split.train_years` in `config.json`).
- Validation: April 2–September 30 2025. Used for MLP early stopping and method design.
- Test: April 2–September 30 2026. No tuning or model selection on this set.
- Only training data fit the MLP input/target scalers.
- Each training fraction samples whole days within each month with a fixed seed.
- Same target and input features for both models; no future trip counts as features.
- The models are calendar-only: no weather, events or recent-demand lags.

## Project map

```text
config.json                  # All choices and fixed hyperparameters
extract_dataset.py           # Unpack the bundled dataset zip into data/raw/
import_csv.py                # Put a downloaded month in the right folder
prepare_data.py              # Read trip CSVs and aggregate hours
run_experiments.py           # RF/MLP, two comparisons, metrics, figures
predict.py                   # Optional inference from trusted RF model
src/data.py                  # Offset-aware dates, input validation, splits
src/features.py              # Calendar-only predictors
src/models.py                # RF + MLP training and checkpoint persistence
src/evaluate.py              # Metrics, figures, prediction CSVs
analyze_errors.py            # Error breakdown from saved predictions
make_report_figures.py       # Figures from saved results
feature_importance.py        # Grouped permutation importance for RF (2025 only)
rf_settings_check.py         # Exploratory RF settings check on 2024/2025 only
bysykkel.ps1 / start.cmd     # One-command runner
tests/test_pipeline.py       # Automated checks without actual results
docs/EXPERIMENT_PLAN.md      # Original (first) plan, kept for the record
docs/frozen_decisions.md     # Decisions fixed before the final 2026 run
START_HERE_AR.md             # Step-by-step instructions in Arabic
SOURCE_ATTRIBUTION.md        # Credit and reproducibility details
```

## Code reference

The following public repository informed the project's workflow and layout: Alvaro Gonzalez, *Bike-Sharing Hourly Demand Forecasting*: https://github.com/alvarogrojas/bike-sharing-demand-forecasting (original project uses UCI Washington D.C. data, 2011–2012). This code is a freshly written adaptation, not a fork and not a verbatim copy of the upstream files. See `SOURCE_ATTRIBUTION.md`.
