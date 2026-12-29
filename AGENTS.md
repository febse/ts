# Repository Guide for Agents

A template repository for courses built with [Quarto](https://quarto.org/) books and
Jupyter notebooks, using [uv](https://docs.astral.sh/uv/) for Python dependency
management and GitHub Actions for CI build checks and GitHub Pages publishing.

## Using this template

1. Click "Use this template" on GitHub to create a new repository from this one.
2. Update `_variables.yml` with the new repository's URL and GitHub links.
3. Update `_quarto.yml` (title, author) and `pyproject.toml` / `environment.yml`
   (project name).
4. Use `uv run` to run Python commands.
5. Use the conda environment defined in `environment.yml` for running R
   notebooks (if any). The default is Python, R code must not be added unless explicitly requested by the user.
6. Add course notebooks/`.qmd` chapters and list them under `book.chapters` in
   `_quarto.yml`.
7. Run `uv sync` to install dependencies, then `uv run quarto render .` to build
   locally.

## Structure

- `index.qmd` — book landing page.
- `_quarto.yml` — Quarto book configuration: only course-specific values (title, author, chapters, theme overrides); the shared settings come from the `courses` project type (`project: type: courses`, extension `febse/quarto-courses`).
- `_variables.yml` — reusable Quarto variables (site URL, repo links).
- `references.qmd` / `references.bib` — bibliography.
- `.github/workflows/pr-build.yml` — stub that calls the reusable build workflow of `febse/course-workflows` (renders the book on every PR to `main`).
- `.github/workflows/publish.yml` — stub that calls the reusable publish workflow of `febse/course-workflows` (renders and publishes to GitHub Pages on push to `main`).
- `quarto-extensions.txt` — pinned Quarto extensions; `pyproject.toml` pins `febse/course-lib` (`uv run course-videos` regenerates `99-Videos.ipynb` in `.githooks/pre-commit`, so do not edit that notebook by hand; `uv run course-strip-metadata` and `uv run course-strip-bib`, which removes Zotero `file` fields from `.bib` files, are used by `.githooks/pre-commit`).
- Boxes, notes, videos and solutions follow the rules in the `AGENTS.md` of the `courses` extension (`_extensions/febse/courses/AGENTS.md` after installing).
- `pyproject.toml` / `environment.yml` — Python dependencies (uv / conda).

## Project Rules

These rules define a lightweight standard for working in courses created from this template.

### 1) Scope and intent

- This repo is for course materials (Quarto + Jupyter notebooks).
- Keep changes educational, reproducible, and easy for students to follow.

### 2) File and naming conventions

- Prefix content files with a chapter number (e.g., `11-Continuous-Distributions.ipynb`).
- Use descriptive, stable file names; avoid renaming files unless necessary.
- Put generated outputs in `_site/`; do not hand-edit generated HTML.

### 3) Notebook authoring rules

- Use clear section headers and short explanatory markdown between code cells.
- Use display math with `$$ ... $$` for multi-line equations.
- Use `$` for inline math.
- Keep notation consistent within each notebook.
- Ensure examples are deterministic when possible (set random seeds in simulation cells).

### Writing style

- The primary rule: write in a conversational style. Talk to the student ("you", "we"), ask the
  questions that they would ask, and let one sentence lead to the next.
- No punchline headings ("The Problem: ...", "The Solution: ...", "Why It Is Important",
  "Back to ..."). A heading names the topic of the section in plain words.
- Every section starts with a short introductory text that describes the problem it deals with,
  before the first formula, table, figure or code cell.
- Introductions start from personal, everyday experience (waiting for the bus, sleep, savings,
  running). Economic examples come after that.

### 4) Code style in notebooks

- Keep cells focused: one concept/step per cell.
- Avoid hidden state assumptions; cells should run top-to-bottom.
- Use readable variable names (no one-letter names except standard math indices).
- Add brief comments only when they improve learning clarity.

### Notation

One notation for the book and for the videos (scenes in `ts/` of the animations repository).

- Series $x_t$, shock $e_t$ with variance $\sigma^2$. Constant $\phi_0$, coefficients $\phi_1, \ldots, \phi_p$ and $\theta_1, \ldots, \theta_q$ (MA terms with a plus sign). Plain $\phi$ only in 01-01 and 01-02.
- $y_t$ only where a second letter is needed: the integrated series next to its differences (03-08c and the exponential weights video), the response in a regression (03-03), an observed seasonal series $y_t = T_t + S_t + R_t$ (03-06, 05-xx).
- Autocovariance $\gamma(k)$, autocorrelation $\rho(k)$, long-run variance $\omega^2$ (not the GARCH constant $\omega$), sample size $T$.
- $E(\cdot)$ with round brackets, square brackets only if there are round ones inside, e.g. $E\left[E_t(x_{t+h})\right]$. $e_t \overset{iid}{\sim} N(0, \sigma^2)$, or $e_t \sim WN(\sigma^2)$ if the shocks are only uncorrelated.
- $E_{t-1}(\cdot) = E(\cdot \mid \mathcal{H}_{t-1})$, where $\mathcal{H}_{t-1}$ is the history up to $t - 1$. Forecast made at $t$ for $h$ periods ahead: $\hat{x}_{t+h \mid t}$, so $\hat{x}_{t+1 \mid t}$ for one period ahead. (The exponential weights video writes $\hat{y}_{t+1}$ for $\hat{y}_{t+1 \mid t}$.)
- Volatility: return $r_t = \sigma_t z_t$ with the standardized shock $z_t$, $\sigma^2_t = \omega + \alpha r^2_{t-1} + \beta \sigma^2_{t-1}$. Do not use $e_t$ or $\varepsilon_t$ for either.
- Matrices: $\mathbf{x}_t = (x_t, x_{t-1})'$, $A = V \Lambda V^{-1}$, $\mathbf{z}_t = V^{-1} \mathbf{x}_t$.
- Dickey-Fuller regression: $\beta_1$ for $x_{t-1}$, $\delta_i$ for the lagged differences. KPSS: $x_t = r_t + z_t$, random walk shocks $u_t$, residuals $e_t = x_t - \bar{x}$.

### Plot style

- Every chapter with figures loads `course_lib.plot_theme` (`febse/course-lib`) in a hidden cell
  (`#| include: false`, then `#ex-class`) before the first figure.
- Use its names (`C_BLUE`, `C_ORANGE`, `INK`, `MEAN`, `REF`, `BAR`, ...); no literal colours in chapters.
- Vermillion is for emphasis only (mean, model curve, highlighted area), not for a data series.

### 5) Mathematical content quality

- State assumptions explicitly before formulas/theorems.
- Distinguish theorem statement vs. proof vs. approximation notes.
- For approximations, include validity conditions.
- Prefer standard symbols/functions.

### 6) Quarto and rendering

- Keep `_quarto.yml` as source of truth for build configuration.
- Use markdown/MyST syntax compatible with Quarto.
- Verify rendering of math and theorem blocks before publishing.

### 7) Reproducibility and environment

- Use the project environment (`environment.yml` / `.venv`) when running notebooks.
- Add any new required dependency to the environment definition.
- Avoid OS-specific commands in notebook examples unless noted.

### 8) Contribution workflow

- Make minimal, targeted changes tied to one topic.
- Do not modify unrelated notebooks/content in the same change.
- Keep prose concise and pedagogically clear.
- Run/preview affected notebook(s) before finalizing edits.

### 9) Content safety checks before merge

- No broken LaTeX math blocks.
- No stale references to removed sections/files.
- No execution errors in modified notebook cells.
- No edits to generated artifacts except via normal render process.

### 10) Optional PR checklist

- [ ] Notebook runs top-to-bottom without errors.
- [ ] Math renders correctly in Quarto output.
- [ ] Theorem statements and proofs are clearly separated.
- [ ] Any approximation includes assumptions/conditions.
- [ ] No unrelated files were changed.
