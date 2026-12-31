# Frozen decisions before `--phase final` (2026-11-27)

Written **before** running `python run_experiments.py --phase final`, based only on `outputs/validation/` (train 2023-2024 -> 2025) and `outputs/rolling/` (train 2023 -> 2024, train 2023-2024 -> 2025). No setting is changed after the final run.

## Context / honesty note

The original design (`outputs/test/`, train 2023-2024 -> 2026) was run and seen earlier. The Baseline, the residual variants, the rolling check and the 2023-2025 final training were added after that. `outputs/test/` is the main pre-planned experiment and `outputs/final_test/` is a follow-up experiment.

## Decisions

- All five models go to the final run unchanged: Baseline, RandomForest, MLP, RandomForest+Res, MLP+Res. Hyperparameters in `config.json` are not touched.
- Primary model: MLP+Res. Best mean over both rolling folds on MAE (45.8), RMSE (72.0) and R² (0.843); best on all three metrics for 2024, best RMSE/R² for 2025 (Baseline had the lowest 2025 MAE: 44.3 vs 45.2).
- RandomForest+Res is not recommended: worst on both folds (RF fits residual noise).
- Final training data: 2023 + 2024 + 2025, evaluated on 2026, fractions 25/50/100 %.
- MLP epochs are frozen from `outputs/validation/metrics.csv` (median best epoch per model and fraction over 5 seeds), since 2025 is in training and no early-stopping set remains.

## Known bias in validation numbers

In validation and rolling, the MLP early-stops on the same year it is scored on, so its validation scores are slightly optimistic relative to Baseline/RF. The final run has no such bias (fixed epochs).
