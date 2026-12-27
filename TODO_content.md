# Content to add

## 01-03-Second-Order-Equations

- [ ] Add a simulation of Samuelson's multiplier-accelerator model (opening cell, @SAMUELSON1939InteractionsMultiplierAnalysis): a code cell that computes the path of $Y_t = 1.2\, Y_{t-1} - 0.4\, Y_{t-2} + G$ after $G$ rises from 20 to 22 and plots it with the old level 100 and the new level 110 as reference lines, so that the overshooting above 110 is visible. Optionally let the student change the consumption share (0.8) and the accelerator (0.5) to get monotone, oscillating and explosive paths.

## 02-01-Stationarity-Ergodicity

- [ ] Link the summability condition in the theorem on ergodicity for the mean (`thm-ergodicity-mean`) to the stationarity condition $|\phi| < 1$ of the AR(1) process. For a stationary AR(1), $\gamma(h) = \phi^{|h|} \gamma(0)$, so the sum of the absolute autocovariances is a geometric series (see `thm-geometric-series` in 01b):

  $$
  \sum_{h=-\infty}^{\infty} |\gamma(h)| = \gamma(0) \frac{1 + |\phi|}{1 - |\phi|} < \infty
  $$

  So $|\phi| < 1$ gives both stationarity and ergodicity for the mean. The autocovariances are derived only later, in 02-03a-AR1-Process.

## ARMA part

- [ ] Define the mixed ARMA(p, q) model and derive the mean, variance and autocovariances of the ARMA(1, 1). The chapter 03-08c-ARIMA-Forecasting uses this model, but no chapter defines it.
- [x] Derive the mean, variance and autocovariances of the general MA(q). Done in 02-04c-MAq-Process, the MA(2) in 02-04b-MA2-Process.
- [ ] Decide whether the notebook on model fitting (05-ARMA-Fitting) should be in the book. 02-06-AIC refers to it, but it is not listed in `_quarto.yml`.
- [ ] Show the Yule-Walker equations for the AR(p) process in more detail.

- [ ] MA: explain ambiguity of the MA(1) model and how to resolve it imposing the invertibility condition $|\theta| < 1$ (see 02-04a-MA1-Process and 02-04e-Wold-Decomposition). Show why the autocovariances of the MA(1) are the same for $\theta$ and $1/\theta$ and that the autocorrelation can be at most 0.5 in absolute value. 


## Forecasting

- [ ] Revisit ARIMA forecasting in 03-08c-ARIMA-Forecasting and explain standard errors in arima forecasts

## 03-05-KPSS

- [ ] Publish the 12 re-rendered videos with the new notation (see `marker-changes.md`) together with the book. The scenes
  are changed and checked in low resolution; the live videos still show the old symbols ($u_t$ is $\varepsilon_t$ in the KPSS videos).

## 05-ARMA-Fitting

- [ ] Review the notebook again. It was not part of the review of the book chapters. The errors in the Ljung-Box section, the R code and the Colab link are already fixed.
