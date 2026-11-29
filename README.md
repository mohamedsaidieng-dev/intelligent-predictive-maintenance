# Intelligent Predictive Maintenance

Remaining useful life (RUL) estimation on NASA C-MAPSS FD001 simulated turbofan engines.

## Experiments

- [01_machine_learning](https://colab.research.google.com/github/mohamedsaidieng-dev/intelligent-predictive-maintenance/blob/main/notebooks/01_machine_learning.ipynb)
- [02_deep_learning](https://colab.research.google.com/github/mohamedsaidieng-dev/intelligent-predictive-maintenance/blob/main/notebooks/02_deep_learning.ipynb)
- [03_robustness](https://colab.research.google.com/github/mohamedsaidieng-dev/intelligent-predictive-maintenance/blob/main/notebooks/03_robustness.ipynb)

## Protocol

Engine-disjoint training and validation split (80/20), official 100-engine test set, last observed cycle per test engine. Training-only standardization and feature selection; 30-cycle windows; training targets and predictions capped at 125 cycles, uncapped test ground truth. Random Forest and XGBoost use window statistics; LSTM and GRU use sequences with validation checkpoint selection. Metrics: RMSE, MAE, R² and asymmetric NASA score. Robustness: independent Gaussian perturbations in standardized feature space, five repetitions per nonzero noise level. Phase 3 retrains the models independently.

## Status and limitations

AI-assisted exploratory implementation. Execution and empirical results pending. FD001 is simulated, single operating condition; no claim of real-world deployment or cross-domain generalization. Data loaded from a public C-MAPSS mirror. Each notebook exports a ZIP with predictions and metrics.
