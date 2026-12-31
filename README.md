# Oslo Bysykkel — Hourly Demand Forecasting

University team project by Turki Ahmad Alturki, Obay bin Khadra and safwakakeh. Data: Oslo Bysykkel open data (NLOD 2.0).

Predicting how many Oslo City Bike trips start in each hour (city-wide), using calendar-only features. The project compares a historical-average Baseline, Random Forest and a PyTorch MLP, plus residual variants that learn the deviation from the Baseline.

## Results

- MLP+Res had the best mean over both rolling validation folds: MAE 45.8, RMSE 72.0 and R² 0.843.
- In 2025, the Baseline had the lowest MAE: 44.3 vs 45.2 for MLP+Res.

See `oslo_bysykkel/docs/frozen_decisions.md` for the order in which experiments were run and decisions were fixed.

## Documentation

Project documentation, configuration and requirements are in [`oslo_bysykkel/`](oslo_bysykkel/), including [`oslo_bysykkel/README.md`](oslo_bysykkel/README.md) and [`oslo_bysykkel/SOURCE_ATTRIBUTION.md`](oslo_bysykkel/SOURCE_ATTRIBUTION.md).

> Note: this public copy currently contains the project documentation, configuration and requirements. The full source code, outputs and bundled dataset from the original private team repository still need to be pushed here from a local clone.

## Data

Historical trip data (April–September 2023–2026) comes from Oslo Bysykkel open data: https://oslobysykkel.no/en/open-data/historical (Norwegian Licence for Open Government Data, NLOD 2.0). The bundled dataset zip from the original private repository is not included in this public copy; download the monthly CSV files from the source above and place them as described in `oslo_bysykkel/README.md`.
