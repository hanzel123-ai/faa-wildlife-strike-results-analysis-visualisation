# Results interpretation

The same internal evaluation subset contains 39,245 reports, with 11.35% reported damage.

PCA compresses 82 encoded columns to 35 components and retains 95.29% of variance. This percentage measures feature variance, not retained predictive information.

Prepared ROC-AUC is 0.8231; with PCA it is 0.8147 (difference -0.0084). AP changes from 0.4671 to 0.4499 (difference -0.0172). These are observed holdout differences, without a claim of statistical significance.

Accuracy is supplementary: Prepared accuracy is 89.92%, while always predicting no damage achieves 88.65%.

Convergence conclusions must follow the recorded warning. Stopped-fit AUCs remain computable but cannot separate representation effects from incomplete optimisation.

The evaluation population is the filtered A holdout used for modelling in Part C and analysed in Part D. Part B raw and prepared analyses have independent splits; do not interpret them as a controlled preprocessing comparison. Removing overlap does not undo all prior exploratory exposure. Reports are voluntary and the target is reported damage, not exposure-adjusted flight risk.

Minimal was not converged after 2000 iterations (cap 2000). Recorded warning: lbfgs failed to converge (status=1):
STOP: TOTAL NO. OF ITERATIONS REACHED LIMIT.

Increase the number of iterations (max_iter) or scale the data as shown in:
    https://scikit-learn.org/stable/modules/preprocessing.html
Please also refer to the documentation for alternative solver options:
    https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression

No standardisation was not converged after 2000 iterations (cap 2000). Recorded warning: lbfgs failed to converge (status=1):
STOP: TOTAL NO. OF ITERATIONS REACHED LIMIT.

Increase the number of iterations (max_iter) or scale the data as shown in:
    https://scikit-learn.org/stable/modules/preprocessing.html
Please also refer to the documentation for alternative solver options:
    https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression