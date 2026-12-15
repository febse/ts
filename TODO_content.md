# Content to add

## 02-01-Stationarity-Ergodicity

- [ ] Link the summability condition in the theorem on ergodicity for the mean (`thm-ergodicity-mean`) to the stationarity condition $|\phi| < 1$ of the AR(1) process. For a stationary AR(1), $\gamma(h) = \phi^{|h|} \gamma(0)$, so the sum of the absolute autocovariances is a geometric series (see `thm-geometric-series` in 01b):

  $$
  \sum_{h=-\infty}^{\infty} |\gamma(h)| = \gamma(0) \frac{1 + |\phi|}{1 - |\phi|} < \infty
  $$

  So $|\phi| < 1$ gives both stationarity and ergodicity for the mean. The autocovariances are derived only later, in 02-03-AR-Processes.

## ARMA part

- [ ] Define the mixed ARMA(p, q) model and derive the mean, variance and autocovariances of the ARMA(1, 1). The chapter 03-02-ARIMA-Forecasting uses this model, but no chapter defines it.
- [ ] Derive the mean, variance and autocovariances of the general MA(q) in 02-04-MA-Processes. Only the MA(1) is derived now.
- [ ] Decide whether the notebook on model fitting (05-ARMA-Fitting) should be in the book. 02-06-AIC refers to it, but it is not listed in `_quarto.yml`.
- [ ] Show the Yule-Walker equations for the AR(p) process in more detail.

- [ ] MA: explain ambiguity of the MA(1) model and how to resolve it imposing the invertibility condition $|\theta| < 1$ (see 02-04-MA-Processes). Show why the autocovariances of the MA(1) are the same for $\theta$ and $1/\theta$ and that the autocorrelation can be at most 0.5 in absolute value. 


## Forecasting

- [ ] Revisit ARIMA forecasting in 03-02-ARIMA-Forecasting and explain standard errors in arima forecasts

## 03-05-KPSS

- [ ] Re-render the two KPSS videos (`ts/kpss-numerator` and `ts/kpss-volatility`) with the notation used in the text. The videos use the symbols the other way round:
  - white noise shocks: $e_t$ (now $\varepsilon_t$ in both videos)
  - residuals: $\hat{\varepsilon}_t = x_t - \bar{x}$ and $S_t = \sum_{i \leq t} \hat{\varepsilon}_i$ (now $e_t$ and $e_i$ in `ts/kpss-numerator`)

  Then delete the sentence "In the first two videos the symbols are the other way round ..." above the videos in 03-05-KPSS.

## 05-ARMA-Fitting

- [ ] Review the notebook again. It was not part of the review of the book chapters. The errors in the Ljung-Box section, the R code and the Colab link are already fixed.
