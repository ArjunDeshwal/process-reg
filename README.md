# process-reg

Gaussian Process regression implemented end-to-end from scratch in NumPy, with Bayesian predictive uncertainty.

- RBF, Matérn, and composite kernels with Cholesky-based inference
- Hyperparameters learned by maximizing the log marginal likelihood (gradient-based optimization)
- Calibrated predictive uncertainty (mean and variance); negative log-likelihood and RMSE benchmarked against scikit-learn's GP and Bayesian Ridge baselines on UCI regression datasets

See `gaussian-process-regression.ipynb`.
