# Intelligent Predictive Maintenance

Remaining useful life (RUL) estimation on NASA C-MAPSS FD001 simulated turbofan engines.

## Experiments

- [01_machine_learning](https://colab.research.google.com/github/mohamedsaidieng-dev/intelligent-predictive-maintenance/blob/main/notebooks/01_machine_learning.ipynb)
- [02_deep_learning](https://colab.research.google.com/github/mohamedsaidieng-dev/intelligent-predictive-maintenance/blob/main/notebooks/02_deep_learning.ipynb)
- [03_robustness](https://colab.research.google.com/github/mohamedsaidieng-dev/intelligent-predictive-maintenance/blob/main/notebooks/03_robustness.ipynb)

## Protocol

Engine-disjoint training and validation split (80/20), official 100-engine test set, last observed cycle per test engine. Training-only standardization and feature selection; 30-cycle windows; training targets and predictions capped at 125 cycles, uncapped test ground truth. Random Forest and XGBoost use window statistics; LSTM and GRU use sequences with validation checkpoint selection. Metrics: RMSE, MAE, R² and asymmetric NASA score. Robustness: independent Gaussian perturbations in standardized feature space, five repetitions per nonzero noise level. Phase 3 retrains the models independently.

## Status and limitations

AI-assisted exploratory implementation. All three notebooks executed; exported CSV summaries inspected. FD001 is simulated, single operating condition; no claim of real-world deployment or cross-domain generalization. Data loaded from a public C-MAPSS mirror with fallback and shape checks. Each notebook exports a ZIP with predictions and metrics.

## Observed results

| Model | RMSE (cycles) | MAE | R² | NASA score |
|---|---:|---:|---:|---:|
| Constant | 49.82 | 39.08 | -0.437 | 166570.54 |
| Random Forest | 19.44 | 14.41 | 0.781 | 919.80 |
| XGBoost | 17.02 | 12.77 | 0.832 | 517.85 |
| LSTM | 15.85 | 11.32 | 0.854 | 448.25 |
| GRU | 15.10 | 11.51 | 0.868 | 352.31 |

GRU achieves 22.3% lower RMSE than Random Forest. LSTM has the lowest MAE and lowest mean RMSE at the strongest simulated noise level (sigma=0.5): 18.99 cycles versus 19.66 for GRU, 36.55 for Random Forest and 44.04 for XGBoost. Noise repetitions are not independent training seeds. Results are descriptive, not a statistical superiority claim. Prediction cap can underestimate high RUL. See [benchmark metrics](results/summary.csv) and [robustness RMSE](results/robustness_rmse.csv).
