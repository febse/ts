# Book review: findings

Status: part 1 (difference equations) is done and confirmed. Part 2 (ARMA: 02-01 to 02-07) is done, its fixes are marked with (YYY) and wait for confirmation.

## Part 1: difference equations

### Fixed (marked with (YYY))
- 01-01, box "Why it it called a difference equation?": typo, now "Why is it called".
- 01-02, shock paragraph: "the yellow series" is the orange one in the plot, now "orange".
- 01-02, random walk paragraph: the sentence "Look a @fig-... to a very different behavior" was garbled, and "makes to force" was wrong. Now "@fig-random-walks-shock-difference shows a very different behavior..." and "that forces this difference to zero".
- 01-03, section "Solution": the text announces $y_t = E^{-1} z_t$ but the equations call the transformed variables $z_t$, $z_{1,t}$, $z_{2,t}$. That clashes with $z_t = (x_t, x_{t-1})'$. Now $y_t$, $y_{1,t}$, $y_{2,t}$ throughout, and "Since $y_t = E^{-1} z_t$, we have $z_t = E y_t$".

### Checked and correct
- 01-01: the table values, the limits and the derivative $\partial x_t / \partial x_0 = \phi^t$.
- 01-02: the solution for $y_{t+j}$, the $j = 2$ check, $\partial y_{t+j} / \partial e_t = \phi^j$, the geometric series and the shift $10/(1-\phi)$.
- 01-03: both characteristic equations, the roots of the unit root example (1 and -0.5), the determinant and the matrix powers $A^t = E L^t E^{-1}$.

### Also applied after confirmation
- 01-02: the notation is $x_t$ throughout (text and code), not $y_t$.
- 01-03: the explanation of the decomposition $A = ELE^{-1}$ is replaced by a link to the eigenvalue appendix (@sec-eigenvalues-eigenvectors), in two places.
- 01-03: "not stationary" in the unit root section now refers to @def-stationarity.

### Open findings (not changed)
- Low, 01-02: the effect of adding 10 to every shock is not discussed for $\phi = -1$ (the sum alternates between 1 and 0) and $\phi < -1$.
- Low, 01-01, 01-02, 01-03: the plot theme cells install `course-lib@v0.2.0` in Colab, while the book pins v0.3.0. Works as is.
- The diagonal matrix powers $L^t$ and $A^t = E L^t E^{-1}$ in 01-03 are not in the appendix. They stay in the chapter.

## Part 2: ARMA chapters (02-01 to 02-07)

### Fixed (marked with (YYY))
- 02-02: the ACF and autocovariance formulas use $x_t$ and $\bar{x}$ instead of $y_t$ and $\bar{y}$.
- 02-03, rules for expectations: $Var(X) = E(X - E(X))^2$ was written without brackets, so read literally it is the square of the mean deviation (zero). Now $E\left[(X - E(X))^2\right]$.
- 02-03, notation: $\gamma(1) = Cov(x_{t-k}, x_{t-k-1}), \forall t, k$ used $k$ as a free index although $k$ is the lag. Now $Cov(x_t, x_{t-1}), \forall t$ (and the same for lag 2).
- 02-03, Yule-Walker section: "help use see" is "help us see", the doubled "because ... because" sentence is fixed, a stray "." after a display is removed, and "Yule Walker" in a box title is "Yule-Walker".

### Checked and correct
- 02-01: the AR(1) mean and variance, the ergodicity theorem (Slutsky condition and the summable case), the random level example ($\tau^2 + \sigma^2 = 5$), the band $\sigma / ((1-\phi)\sqrt{t})$.
- 02-02: the numbers in the text (0.064, 0.125, 0.035 and 0.071, 0.137, 0.035) were reproduced by running the code.
- 02-03: the AR(1) mean, variance, $\gamma(k) = \phi^k \gamma(0)$, the Yule-Walker equations for AR(2), the roots in the exercise, and the regression numbers (0.53, -0.53, -99.2) from the saved outputs.
- 02-04: variance $(1 + \theta^2)\sigma^2$, $\gamma(1) = \theta\sigma^2$, $\rho(1) = \theta / (1 + \theta^2)$, $\gamma(2) = 0$.
- 02-05: $\omega^2 = 25$, the approximate bias $-\gamma_0 (1 + \phi) / ((1 - \phi) n)$, the rule $L = 5$ for $n = 500$, and the conclusions (about 20 and about 91%) match the saved output.
- 02-06: the derivation (n+1) versus (n-1), the bias 1, AIC, AICc, and the BIC remark for $n \geq 8$.

### Also applied after your decisions
- White noise has a single definition (@def-white-noise in 02-01). It states that purely random process, pure noise and white noise are used synonymously, and that normality is often assumed but the results need only uncorrelated shocks. 02-01 (pure noise section), 02-02, 02-03 and 02-04 refer to it.
- Notation in the ARMA part: AR(1) constant $\phi_0$ and coefficient $\phi_1$ (02-01, 02-05, as in 02-03), and the lag is $k$ in 02-01. The strict stationarity definition keeps $h$ for the time shift.
- The "Class Version" badges in 02-02, 02-03 and 02-04 point to the class version of the chapter.
- 02-03: the "(TODO: clean-up)" is removed.
- 02-06: the reference to an earlier model selection section is removed, and the law of total expectation box is replaced by a link to the appendix (@sec-law-of-iterated-expectations, @thm-lie). 03-02 cited the removed box and now cites @thm-lie.
- 02-07: kept, and the file is renamed to `02-07-AR1-Shocks.ipynb` (the title is "An AR(1) Process and Its Shocks"). `_quarto.yml` and the class copy are updated.
- Not added: the ARMA(p, q) model.

### Open findings (not changed)
- Medium, 02-07: the chapter has no prose, only an equation, code and two videos. "Mean reversion" is not defined.
- Low, 02-05: "its sampling variability is larger than in the iid case" is stated in the conclusions, but the chapter never simulates the iid case.
- Low, 02-01: no introduction before the first section, and the videos use `fig-` boxes with local mp4 files.
- Low, 02-03: "roots can be complex if the order is 2 or higher" (they are real or complex).
- Missing content (from TODO_content.md): moments of the general MA(q), invertibility of the MA(1), and the Yule-Walker equations in more detail.

## Part 3: Integrated processes and unit roots (03-01 to 03-05, 03-04b)

Numbers checked against the stored outputs: the spurious regression estimates and rejection rates (66%, 83%, 92%), the DF simulation (9%, 45%, 77%), the test statistics and critical values in 03-04 and 03-05. The hand calculations of the three ARIMA examples in 03-02 (ARIMA(1,1,1), (2,1,1), (1,1,2)) and the MA(1) example were recomputed and are correct, as are the quadratic trend formula in 03-01 and the ADF reparametrisation.

### Fixed (marked with `(YYY)`)
- 02-01: the notation $e_t \sim WN(\sigma^2)$ is now introduced in the white noise definition (it is used in 03-01 to 03-04 but was never defined).
- 03-02: the random walk derivation had a misaligned display (first line without an alignment point); aligned.
- 03-02: the Wold representation assumed $e_t \sim N(0, \sigma^2)$; it needs only white noise, now $WN(\sigma^2)$.
- 03-02: "start with the observation at $t = 2$" in the ARIMA(1,1,1) example contradicts the table (the first forecast is made at $t = 1$); corrected.
- 03-04: a line break inside `e_{t}` in the random walk with drift.
- 03-04: "$-0.27 > -1.62$" now says that this is the 10% critical value.

### Open findings
- **Medium, 03-04b:** the chapter is not listed in `_quarto.yml`, so it is not part of the book. It has no section id, no Colab badge and no number, and no chapter links to it. Decide whether to add it (as an optional chapter after the ADF test) or to drop it.
- **Medium, repetition:** the random walk is introduced again in 03-02, 03-03 (twice), 03-04 (twice) and 01-02. Proposal: one definition box (`@def-random-walk`, with and without drift, with the sum-of-shocks form) and links from the other chapters.
- **Medium, ARIMA is never defined:** 03-01 uses ARIMA(0,2,0) and ARIMA(1,2,0), and 03-02 ARIMA(p,d,q) without saying that ARIMA(p,d,q) means an ARMA(p,q) model for the $d$-th difference. A one-paragraph definition in 03-01 would be enough. (ARMA(p,q) itself is not defined either, as agreed.)
- **Medium, order of concepts:** 03-03 says that a random walk "has a unit root" before the term is explained (03-04, characteristic equation). Add a link to @sec-adf-test, or move the unit root explanation to 03-01.
- **Low, 03-02:** the Wold paragraph says that every stationary ARMA process is MA($\infty$); strictly, Wold's theorem covers every purely nondeterministic stationary process, and for ARMA this is the causal representation.
- **Low, 03-02:** $\hat{x}_t(0)$ is used in the AR(1) recursion without a definition (it is $x_t$); the MA(1) example writes $e_3$ where it means the estimate $\hat{e}_3$.
- **Low, 03-02:** the chapter title says ARMA, the file and section say ARIMA. The hand-written forecast tables appear in three examples; the Python check at the end could replace the third (ARIMA(1,1,2)) to shorten the chapter.
- **Low, 03-01:** no Colab badge (all other chapters of this part have one); the exercise on the third difference has no solution.
- **Low, notation:** the series is $x_t$ in 03-01, 03-03 (regressor) and 03-05, and $y_t$ in 03-02 (integrated series), 03-03 (response) and 03-04. The shocks are $e_t$, $e_{x,t}$, $u_t$ and $\varepsilon_t$ in 03-05.
- **Low, 03-05:** the formula for the long-run variance estimate $\hat\omega^2$ and the choice of `nlags=4` are not explained (only the video). There is no summary on how to combine the ADF and KPSS results (reject/not reject in each test). The text says that the first two videos use $\varepsilon_t$ for the shocks, which is a notation clash that stays visible to readers.
- **Low, 03-04:** the Colab pin in the plot theme cell is `@v0.2.0` (same in 03-03, 03-05).

### Part 3: applied after your decisions (marked with `(YYY)`)
- 03-04b is now the appendix `A-05-ADF-Trend-Planes.ipynb` (`@sec-adf-trend-planes`, listed in `_quarto.yml`, class copy renamed). 03-04 links to it after the trend plot.
- One definition of the random walk (`@def-random-walk`, `@sec-random-walk`, with and without a drift) in 01-02. 03-02, 03-03 and 03-04 link to it instead of repeating it.
- New section "ARIMA Models" (`@def-arima`) at the end of 03-01's integration part, with the examples ARIMA(1,0,0), (1,1,0), (1,1,1) and (1,1,2). 03-02 links to it.
- 03-03 links to 03-04 (`@sec-adf-test`) where it first says "unit root".
- 03-04: the video `ts/ar2-unit-root` (the one from 01-03) is embedded in the ADF section after the unit root condition of the AR(2).
- Notation: $x_t$ is the series in 03-01, 03-04 (was $y_t$) and A-05; the stationary AR(1) component in the simulations of 03-04 and A-05 is $z_t$ (was $x_t$). Two documented exceptions need two letters: 03-02 (integrated series $y_t$, difference $x_t = \Delta y_t$) and 03-03 (response $y_t$, regressor $x_t$). Left as they are: 03-05 uses $e_t$ for the demeaned series (the videos use it) and $u_t$, $\varepsilon_t$ for the two shocks.

## Part 4: Volatility models (04-00, 04-01a, 04-01b, 04-01c)

Checked: the conditional and unconditional variance formulas of the AR(1) in 04-00, the EWMA recursion and its box, the unconditional variance of the GARCH(1,1), the forecast recursion, and the statements about the ARCH(p) model (overlapping squared returns, the window estimate as a special case).

### Fixed (marked with `(YYY)`)
- 04-01b: the statement "a smaller value of $\lambda$ means that older returns have a greater impact" was reversed (the weight of the $i$-th return is $\lambda^{i-1}$).
- 04-01b: in the box on conditional and unconditional moments, "the conditional expectation of $r_t e_t$" should be of $r_t = \sigma_t e_t$, and $E(r_t^2)$ was written for $E_{t-1}(r_t^2)$. The step with $Var(r_t) = E(Var_{t-1}(r_t)) + Var(E_{t-1}(r_t))$ is the law of total variance, not the law of iterated expectations. The condition $\alpha + \beta < 1$ was missing (also for the forecasts converging).
- 04-01b: the standardized shock was $e_t$ in the GARCH(1,1) section and $z_t$ in the ARCH section; now $z_t$ everywhere. The forecast formulas used $h^2$, $e^2$ and the horizon $k$; now $\sigma^2$, $r^2$ and $h$.
- 04-01b: typos ("A to relax", "model replaces ... model", "Consider the a model").
- 04-01a: the window length is $l$ (as in the GARCH chapter) and no longer $k$. "The red line" is now "the dashed line" (04-01a) and "the orange line" (04-01c), as in the plots. The sentence "The video shows how they are related" pointed to a video that is in 04-00 and now links to @sec-ar-variance.
- 04-00: wording ("In the first presentation you have also shown", "we known", "conditional variance are derived", "will be around to be around"), an unclear "It is larger than..." and a note that the formulas keep $\phi_0$ although the example sets it to zero.
- 04-01b and 04-01c downloaded data up to "today", so the numbers changed every day. Both now end on 2026-12-21 as 04-01a does.
- 04-01c: "the ARCH and GARCH models" now refers to the previous chapter.

### Open findings
- **Medium, 04-01b:** the paragraph "A very important difference is the constant..." does not say what the difference is. The important point is that the EWMA is the special case $\omega = 0$, $\alpha = 1 - \lambda$, $\beta = \lambda$ with $\alpha + \beta = 1$, which has no finite unconditional variance, while $\omega > 0$ and $\alpha + \beta < 1$ give the long-run variance $\omega / (1 - \alpha - \beta)$. Proposal: replace the paragraph by this explanation.
- **Medium, 04-01b:** the sums run over $i = 1, \ldots, t$ with $r_{t-i}$, so the last term is $r_0$, which does not exist (the first return is $r_1$). Either add "where $r_0$ is a presample value" or let the sums end at $t - 1$ (and use $1/(t-1)$).
- **Low, 04-01b:** the example of the weights 1/2, 1/4, 1/8 appears before the weights are normalised; they are the weights $(1 - \lambda) \lambda^{i-1}$ for $\lambda = 1/2$, while the formula right below has $\lambda^{i-1}$.
- **Low, 04-01b:** the ARCH section demands $\omega > 0$, but the window estimate as a special case has $\omega = 0$. The GJR-GARCH condition (positive variance needs $\alpha + \gamma \geq 0$) is not stated.
- **Low, 04-01b:** the text about the Q-Q plot, the number of degrees of freedom and the residual autocorrelations is qualitative only; no numbers are quoted, so nothing to verify.
- **Low, 04-01c:** the Q-Q plot video is a bare embed without a figure box (planned for the video conversion). The chapter, placed after GARCH, motivates the model that the previous chapter has already introduced; consider a short sentence on that.
- **Low, 04-00:** the Colab badge says "Open Class Version In Colab" but points to the chapter itself (same in 04-01a, 04-01b, 04-01c; the same wording is used by the badges that point to the class version).

### Part 4: open findings fixed (marked with `(YYY)`)
- 04-01b: the paragraph about the constant now explains the difference (EWMA is $\omega = 0$, $\alpha + \beta = 1$, no long-run variance); the box ends with the same remark.
- 04-01b: all sums over past returns end at $t - 1$ (and $1/t$ is now $1/(t-1)$), including the recursion box (the remaining sum ends at $t - 2$). The weights sum to $1 - \lambda^{t-1}$.
- 04-01b: the example weights are $1, 1/2, 1/4$ (the weights $\lambda^{i-1}$ for $\lambda = 1/2$). The window estimate has $\omega = 0$ (noted in the ARCH section). The GJR-GARCH conditions are $\omega > 0$, $\alpha, \beta \geq 0$, $\alpha + \gamma \geq 0$.
- 04-01c: a motivating paragraph (the problem solved by the previous chapter). The Colab badge text of all four chapters is now "Open In Colab". The bare Q-Q plot video stays for the video conversion.

## Moving Average notebook (requested)
- `02-04-MA-Processes.ipynb` is renamed to `02-04-Moving-Average.ipynb` (title "Moving Average", id `@sec-moving-average`; `_quarto.yml`, badges, the class copy and `TODO_content.md` updated).
- New section "Smoothing White Noise: the Slutsky Effect" with a theorem (the average of the last $m$ white noise values is an MA($m-1$) with $\rho(k) = 1 - k/m$) and its proof, a simulation of 240 months of white noise with a 12-month moving average (series, sample ACF against the theoretical line, variance), and a section on smoothing twice. The conclusion: seasonal smoothing makes a series autocorrelated by construction.
- Note on the build: `quarto render` does not execute the `.ipynb` files, it shows the stored outputs. I executed the changed notebooks (`02-04-Moving-Average`, `03-04-ADF-Test`, `A-05-ADF-Trend-Planes`) so that their outputs are current. The notebooks changed earlier in the review (for example 01-02, 03-01 to 03-03, 04-01a to 04-01c) still show their previous outputs; only text and variable names changed there, not results.

## Seasonality part linked in the book (requested)
- The section on smoothing white noise (Slutsky effect) is moved out of `02-04-Moving-Average.ipynb` into the new chapter `05-01b-Smoothing-Autocorrelation.ipynb` (`@sec-slutsky`). 02-04 ends with a link to it, and the new chapter links back to `@sec-moving-average` and to `@sec-seasonality` (an id added to the heading of 05-01).
- `_quarto.yml`: the part "Seasonality and Spectral Analysis" is no longer commented out. It lists 05-01, 05-01b, 05-02 and 05-03.
- The chapters 05-01 to 05-03 contain your own `(YYY)` markers (5, 7 and 4); they are visible in the rendered book until you confirm them. They have not been reviewed yet.

## Whole-book review: problem first (branch `dev-problem-first`)

All 26 listed chapters and the 5 appendices were read in full, except `99-Videos` (generated). Nothing in the chapters has been changed. Each suggestion has a code, so you can answer with a list such as "apply E1-E12, G1, C1".

- **E**: error or broken link, small and safe to fix.
- **G**: gap, an incomplete note.
- **S**: structure, so that the chapter starts from a problem and returns to it.
- **C**: detail to collapse in a `.rigor` box. No chapter uses these boxes yet. Each box leaves one sentence in the text that says what it shows.

### Start here: the changes that help students most

1. **S5, one real series for the ARMA part.** Part 2 has no real time series at all. Students derive moments and never see what they are for.
2. **G1, 02-04 Moving Average.** Almost only algebra. A sample outline is at the end of this section.
3. **G3, define ARMA(p, q)** before 03-01 and 03-02 use it.
4. **S8, split 03-02.** It is by far the longest chapter (about 5,300 words) and mixes stationary and integrated forecasting.
5. **C1, collapse the matrix algebra in 01-03.** It is the first hard obstacle in the book, and the result can be used without it.
6. **G2, write the text of 02-07**, or merge it into 02-03.
7. **E1 to E13**, the errors below.

### Models to copy

Two chapters already work the way you describe:

- **03-03 Spurious Regression**: surprising result, "was this bad luck?", simulation, explanation, what to do about it.
- **03-02, first third**: the bank manager who must predict tomorrow's balance. The conditional mean appears as the answer to a question.

### Errors and broken links

- **E1, 05-01**: the residual formula is wrong. $\hat{y}_{t,ma}$ is defined as the *detrended* series, $y_t - \hat{T}_t$, but the residual is written as $y_t - \hat{y}_{t,ma} - \hat{S}_t$. It should be $y_t - \hat{T}_t - \hat{S}_t$. The code is correct.
- **E2, 04-01a, "The Formula"**: the window length was renamed to $l$, but the sums still use $k$.
- **E3, 04-01b**: "write the $1/t$ inside the sum" should be $1/(t - 1)$, as in the formula.
- **E4, 03-06**: the exercise "Seasonal Pattern and the ADF Test" is empty, students see only a title. Write it or remove it.
- **E5, 01-03**: the box "Why is this called a second order difference equation?" has `collapsed=` instead of `collapse=`, so it is open.
- **E6, broken references**: `@sec-seasonality-unit-root` (05-00), `@sec-fourier-regression` (05-01) and `@sec-seasonality` (05-01b). The first two belong to unlisted drafts (and the id in 03-07 is now `sec-moving-average-operation-unit-root`), the third to a renamed heading (now `@sec-moving-average-operation`).
- **E7, broken Colab links**: `index.qmd` to `01-03-AR2-Stationarity.ipynb`, and the badge of 05-01 to `05-01-Seasonality.ipynb`. Neither file exists in the root folder.
- **E8, 13 visible `(YYY)` notes**: 02-02 (1), 03-01 (1), 03-02 (5), 03-03 (1), 03-04 (3), 04-01c (1), A-05 (1).
- **E9, 04-00**: `N(0, \sigma^2)` without dollar signs is printed as raw LaTeX.
- **E10, A-02**: says that the GARCH chapter uses $\nu_t = e^2_t - h^2_t$. It does not. The appendix also writes $h^2_t, e_t$ where the chapter writes $\sigma^2_t, r_t$.
- **E11, 05-01**: `fig-label` should be `fig-cap`; the first figure has no caption.
- **E12, 00**: the simulated example has the values 0, 1, 2 with other probabilities than the table above it, and the variable `E_x` is later overwritten with a sample mean. The equation for $y_i$ is printed twice.
- **E13, typos**: 03-04 ("solution fo", "back to to"), 04-01b ("depends only the returns", "at this point it time"), 05-00 ("lot ot", "patters", "tends"), 04-01c ("shows that their tails", unclear "their"), A-03 ("is saying that the matrix").

### Gaps (incomplete notes)

- **G1, 02-04**: no motivation, no intuition for the cut-off of the ACF, no invertibility. The simulation at the end has no text.
- **G2, 02-07**: one equation, code and two videos. Missing: what regression to the mean is, and why a high value is followed by a lower one *on average* although nothing pulls it down on purpose. The darts game is a good opening problem.
- **G3, ARMA(p, q)**: never defined on its own. 03-01 defines ARIMA as "a stationary ARMA model" of the differences.
- **G4, 02-03**: the Yule-Walker equations are derived but not used. One example answers "why?": put the sample autocorrelations into the equations and solve for $\phi_1$ and $\phi_2$.
- **G5, 02-03**: the PACF is explained with income, age and experience, and never computed for a time series step by step.
- **G6, 02-06**: no code, no numbers and no time series. Add a comparison of ARMA models for one series.
- **G7, 02-01**: the link between $|\phi_1| < 1$ and the summability condition (already in `TODO_content.md`).
- **G8, 03-05**: the long-run variance and `nlags=4` are not explained in the text. A short guide is missing: both tests agree, only one rejects, both reject.
- **G9, 03-02**: how forecast intervals behave for an integrated series. The contrast (the AR(1) interval levels off, the random walk interval grows with $\sqrt{h}$) is the main practical message and is not stated.
- **G10, 05-00**: the last practice item stops after "a break in the seasonal pattern,".
- **G11, 04-01b**: the videos on the t-distribution interrupt the explanation of $\omega$. The estimated parameters are not interpreted in units that students can picture, for example "a shock loses half of its effect after ... days".
- **G12, 02-02**: it computes the ACF of noise only. Without a series that *has* autocorrelation the plot has nothing to be compared with.

### Structure: from a problem to the theory

- **S1, 00 Statistics Review**: opens with four videos and no text. Open with the question of the book: we have one series, what can we say about its next value? Then say which review topic answers which part (mean: best guess; variance: how wrong; conditional distribution: what the past tells us).
- **S2, 01-01**: good, the bank account is concrete. Only state the question at the start: does the starting amount still matter after many years?
- **S3, 01-02**: starts well, then leaves the account for general $x_{t + j}$. Do one deposit of 10 with numbers first (10, 5, 2.5, ...), then the formula. The text uses "characteristic equation" and "stationary" before they are defined.
- **S4, 01-03**: open with a problem that needs two lags, for example a customer who reacts to the balances of the last two months. Order: two paths after a shock, the roots as the tool that predicts what we saw, the unit root case. The matrix part comes last (C1).
- **S5, 02-01 to 02-07**: use **US GDP growth** (quarterly, 1959 to 2009, `statsmodels.datasets.macrodata`) as the running example. It needs no download. I checked it: 202 values, autocorrelations 0.30 and 0.24 at lags 1 and 2 (band ±0.14), ADF p-value below 0.001. The AIC chooses AR(2) and the BIC AR(1), so the example also gives 02-06 a real decision.
  - 02-01: we see one history of the economy. When may we average over time?
  - 02-02: is there anything in GDP growth that helps to predict the next quarter?
  - 02-03: which AR model produces such autocorrelations?
  - 02-06: AR(1) or AR(2)?
- **S6, 02-01**: the same simulation is shown three times in the order AR(1), noise, random level, and the AR(1) is used before it is introduced. Suggested order: noise (simplest), random level (the time average fails), AR(1) (dependence that dies out).
- **S7, 02-05**: the title is a method, the problem is hidden at the end: a 95% confidence interval for the mean that covers the truth much less often. Start there.
- **S8, 03-02**: split in two. *Forecasting ARMA processes* (bank manager, AR(1), MA(1)) closes Part 2. *Forecasting ARIMA processes* stays in Part 3 after 03-01.
- **S9, 03-01**: open with a question, for example "prices or inflation?", before the table of lags. The ARIMA definition sits between two sections on constants; move it to the end.
- **S10, 03-04**: open with the question left by 03-03: how do we know that a series is a random walk before we run a regression? Now it opens with a definition.
- **S11, 03-05**: open with the weakness of the ADF test: not rejecting a unit root does not prove it. KPSS turns the question around.
- **S12, 04-00 to 04-01c**: state one question for the part in 04-00: how large could tomorrow's loss be? 04-01c (constant variance fails) reads more naturally before 04-01b (GARCH). You placed it after GARCH, so this is only an option.
- **S13, 05-01**: decomposes a synthetic series. Use a real one and keep the synthetic series as a check, because there the true components are known. The electricity data should stay reserved for the exercise.
- **S14, 05-01b**: good idea, hidden problem. Open with the plot of the waves and ask "what causes this cycle?", then reveal that the data are noise.

### Details to collapse at first reading

- **C1, 01-03**: from "AR(2) as a Vector AR(1) Process" to "How to get to the original variables?" (five sections). Keep in the text: each root behaves like the $\phi$ of its own AR(1), so shocks die out only if all roots are below one in absolute value.
- **C2, 02-01**: strict stationarity (keep one sentence) and the ergodicity theorem. Keep: time averages work if the dependence dies out.
- **C3, 02-03**: the rules for expectations (move them to 00 and link), the $\gamma(2)$ derivation, and the income regression.
- **C4, 02-05**: the bias formula and the Newey-West formula. Keep the coverage simulation.
- **C5, 02-06**: "Technical Details" and the derivative that gives $\hat{\beta}$. Keep: the fit to old data is too optimistic, by about one unit per parameter.
- **C6, 03-01**: the four cases of the second difference and "A Constant in the Second Difference".
- **C7, 03-02**: the general Wold variance, the closed form for the ARMA(1, 1) forecast, and the third hand-computed example, ARIMA(1, 1, 2). The Python check at the end covers it.
- **C8, 03-04**: the algebra of the trend regression and the general AR(p) form. Keep the AR(2) step, because it explains where the lagged differences come from.
- **C9, 04-01b**: the ARCH parameter conditions. The recursion and the moments are already collapsed. Move the result $\omega / (1 - \alpha - \beta)$ out of the box, since the text uses it.
- **C10, 05-01b**: the proof of the autocorrelation formula. Keep the overlap argument (two neighbouring windows share $m - 1$ values).

### Correction to the plan

I proposed the UK inflation data in `data/` for Part 2. They do not fit: the series is seasonal and not stationary in the full sample, and the simple ARMA models that I tried leave clear autocorrelation in the residuals (Ljung-Box p-values of 0.005 or less). They remain useful for Part 3 or Part 5.

### Sample: new outline for 02-04 Moving Average

**Problem.** Inflation jumps in one quarter. How long does the jump affect the *change* of inflation? Data: change of US CPI inflation from `macrodata`, 201 values.

1. **Look at the data.** Plot the series and its ACF. One clear negative value at lag 1 ($-0.43$), then mostly small values; lags 3 and 4 are slightly outside the band. The ACF of an AR(1) with the same first value would alternate and fade: $-0.43, 0.18, -0.08$.
2. **Intuition.** Suppose a one-time price shock raises inflation in this quarter only. The change of inflation is positive now, negative in the next quarter, then the shock is gone. The process has a memory of one period.
3. **A small example by hand.** Four shocks, $\theta_1 = -0.6$, a short table of $e_t$, $e_{t - 1}$ and $x_t$. Mark the shock that two neighbouring values share, and show that values two periods apart share none.
4. **The model.** Definition of the MA(1). Then $\rho(1) = \theta_1 / (1 + \theta_1^2)$ and $\rho(k) = 0$ for $k > 1$, as the answer to "why does the ACF stop?". The line-by-line derivation goes into a `.rigor` box.
5. **Back to the data.** The estimate is $\hat{\theta}_1 = -0.63$, which implies $\rho(1) = -0.45$, close to the observed $-0.43$.
6. **A puzzle: two models, one ACF.** Solving $\theta_1 / (1 + \theta_1^2) = -0.43$ gives $-0.57$ and $-1.76$. Which one do we take? This motivates invertibility, $|\theta_1| < 1$: only then can we recover the shocks from the past data, which forecasting needs.
7. **More terms.** The MA(q): the ACF stops after lag $q$. Then a short definition of the ARMA(p, q) (closes G3).
8. **Summary and exercise.** AR: the ACF fades, the PACF stops. MA: the reverse. Exercise: which model for GDP growth?

Not needed at first reading: the derivation in step 4 and the general MA(q) moments.
