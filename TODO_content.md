# Content to add

## 02-Stationarity-Ergodicity

- [ ] Link the summability condition in the theorem on ergodicity for the mean (`thm-ergodicity-mean`) to the stationarity condition $|\phi| < 1$ of the AR(1) process. For a stationary AR(1), $\gamma(h) = \phi^{|h|} \gamma(0)$, so the sum of the absolute autocovariances is a geometric series (see `thm-geometric-series` in 01b):

  $$
  \sum_{h=-\infty}^{\infty} |\gamma(h)| = \gamma(0) \frac{1 + |\phi|}{1 - |\phi|} < \infty
  $$

  So $|\phi| < 1$ gives both stationarity and ergodicity for the mean. The autocovariances are derived only later, in 04-ARMA.
