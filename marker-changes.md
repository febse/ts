# Changes that were marked with (YYY) *old* **new**

Each entry gives the old text (an XXX todo or an earlier wording) and what replaced it.

## 01-02-Non-Homogeneous-Difference-Equations.ipynb
- Old: `(XXX, show this in the equation)` after the random-walk paragraph.
  New: a paragraph and equation showing that two walks with first shocks $e^*_1 = e_1 + 10$ and $e_1$ differ by $x^*_t - x_t = e^*_1 - e_1 = 10$ for every $t \geq 1$, so the difference never shrinks.
- Old: `(XXX, add ts/ar1-shock-memory and reference it)`.
  New: a sentence citing `@fig-ar1-shock-memory` and a video box with `{{< cfvideo ts/ar1-shock-memory >}}`.

## 01-03-Second-Order-Equations.ipynb
- Old: `Look at an example of this in (XXX, add reference to the video and embed ts/ar2-unit-root)`.
  New: "Look at an example of this in the video in @fig-ar2-unit-root." and a video box with `ts/ar2-unit-root`.
- Box "Why is this called a second order difference equation?":
  Old derivation: it differenced the whole equation (which brought in $x_{t-3}$ and $e_{t-1}$), dropped $e_{t-1}$ in the next step, and its last equations did not follow.
  New derivation: subtract $x_{t-1}$, substitute $x_{t-2} = x_{t-1} - \Delta x_{t-1}$, subtract $\Delta x_{t-1}$, which gives
  $\Delta^2 x_t = (\phi_1 + \phi_2 - 1)\,x_{t-1} - (\phi_2 + 1)\,\Delta x_{t-1} + e_t$.
  Also fixed the typo `- 1` to `- x_{t - 1}` in the first equation.

## 04-00-AR-Variance.ipynb
- Old: `In (XXX, reference the ARIMA part)`.
  New: "In the chapter on forecasting with ARMA processes (@sec-arma-forecasting)".
- Old: `(XXX, add a note why in an appendix)` (uncorrelated versus independent for normal shocks).
  New: `(see @sec-uncorrelated-independent)` and the new appendix `A-04-Uncorrelated-Independent.ipynb`.

## 04-01a-Volatility-Descriptive.ipynb
- Old: `(XXX, todo: embed ts/sp500-returns here)`.
  New: a sentence citing `@fig-sp500-returns` and a video box with `ts/sp500-returns`.
- Old: `(XXX, todo: embed ts/sp500-rolling-volatility here)`.
  New: a sentence citing `@fig-sp500-rolling-volatility` and a video box with `ts/sp500-rolling-volatility`.

## 04-01c-GARCH.ipynb
- Old: `(XXX, reference the AR variance section)`.
  New: "(see the chapter on the variance of an AR process, @sec-ar-variance)".
- Old: "By far the most popular model (XXX, check claim)".
  New: "One of the most widely used models".
- Old: "... in econometrics (XXX, check claim) to borrow heavily from Greek and Latin."
  New: "... in econometrics to build technical terms from Greek and Latin roots and to use Greek letters for parameters."
- Old: `(XXX, todo: fix the formulas above to run up to t from 1, not t-1 from 0)`.
  New: all sums run from $i = 1$ to $t$:
  window $\frac{1}{w}\sum_{i=1}^{w} r_{t-i}^2$,
  cumulative average $\frac{1}{t}\sum_{i=1}^{t} r_{t-i}^2$,
  EWMA $(1-\lambda)\sum_{i=1}^{t}\lambda^{i-1} r_{t-i}^2$,
  geometric series $\sum_{i=1}^{\infty}\lambda^{i-1} = 1/(1-\lambda)$.
  Old versions started at $i = 0$ (up to $t-1$) and used $\lambda^i$.
- Old: `(XXX, show why the sum is the variance in the previous period times $\lambda$)`.
  New: derivation with $j = i - 1$, taking out one factor $\lambda$ and recognising $\sigma^2_{t-1}$ by its definition.
- Old: `Watch the video in @fig-XXX` and `(XXX, todo embed ts/arima011-exponential-weights here)`.
  New: `@fig-arima011-exponential-weights` and a video box with `ts/arima011-exponential-weights`.
- Old: "Hence the "Moving Average" part of the name in "ARIMA" (XXX, check this claim)."
  New: "For an ARIMA(0, 1, 1) process the optimal forecast is an exponentially weighted moving average of the past values of the series. (The "Moving Average" in the name refers to the MA(1) term in the model for the differences, not to the EWMA itself.)"
- Old: `@#eq-garch-from-ewma ... (XXX cite Bollerslev 1986 and verify that this is the original paper)`.
  New: `@eq-garch-from-ewma` (typo fixed) and a citation `[@BOLLERSLEV1986GeneralizedAutoregressiveConditional]`.
- Old: `(XXX, add reference)` for the KPSS long-run variance.
  New: `(@sec-kpss)`.

## Not noted in the text
- `04-01c-GARCH`: "A smaller value of $\lambda$ means that older returns have a greater impact" is backwards (a larger $\lambda$ does). It was not changed.
- The videos `ts/ar1-shock-memory`, `ts/ar2-unit-root`, `ts/sp500-returns`, `ts/sp500-rolling-volatility` and `ts/arima011-exponential-weights` are not in `videos.json` and have no poster in `posters/ts/`. The titles are guesses.

# One notation for the book and the videos (2026-12-23)

The standard is in `AGENTS.md`, section "Notation". Formulas were changed without (YYY) markers.

- 01-03, A-03: $A = ELE^{-1}$ is now $A = V \Lambda V^{-1}$; the stacked vector $z_t$ is $\mathbf{x}_t$ and the transformed $y_t$ is $\mathbf{z}_t$, as in the video `ts/ar2-unit-root`.
- 02-01, 02-05: $\gamma_0, \gamma_k$ are now $\gamma(0), \gamma(k)$. 02-05: the sample size $n$ is $T$ (also in the printed output and the plots).
- 02-06: $\mathcal{N}$ is $N$. 02-01, 03-03, 03-05, 04-00, 04-01b: iid is always written above the $\sim$.
- 03-01: $\hat{x}_{T+h}$ is $\hat{x}_T(h)$. 03-02: the prediction $\hat{x}_{t+1}$ is $\hat{x}_t(1)$ and the weights $\theta_k^h$ of a general forecast are $c_k$.
- 03-04: $\rho - 1$ is $\beta_1$ and $\theta_i$ is $\delta_i$ in the ADF regression.
- 03-05: the stationary component $\varepsilon_t$ is $z_t$. New note: the long-run variance $\omega^2$ is not the GARCH constant $\omega$. The sentence about $\varepsilon_t$ in the videos is deleted.
- 04-00: $\hat{x}_{t|t-1}$ is $\hat{x}_{t-1}(1)$; the history $\mathcal{H}_{t-1}$ is introduced.
- 04-01b: half a sentence added, $\theta_1 = -\lambda$ in the ARIMA(0, 1, 1).
- 05-01: the remainder $e_t$ is $R_t$, as in the video `ts/ma-decomposition`.
- A-02: $e_t, h^2_t$ are $r_t, \sigma^2_t$ and the horizon $k$ is $h$; the note on the notation is deleted.
