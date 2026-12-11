# Relative-Value Pairs Research & Spread Tool

[![Relative Value Pairs Tool CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/relative-value-pairs-tool/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A discretionary relative-value pairs research and spread-analytics framework in Python for testing cointegration, estimating hedge ratios, and evaluating mean-reversion setups for decision support.

---

## Research Methodology & Architecture

* **Cointegration Testing:** Runs Augmented Dickey-Fuller (ADF) stationarity tests on spread series to evaluate mean-reverting relative-value relationships before reviewing entry setups.
* **Hedge Ratio Estimation:** Uses Ordinary Least Squares (OLS) regression to estimate hedge ratios across paired instruments and construct spread series.
* **Spread & Signal Diagnostics (`core/pairs_engine.py`):** Computes spreads, rolling z-scores, and stationarity checks inside a modular Python research engine.
* **Automated Validation & Governance:** Includes `pytest` test coverage (`tests/test_pairs_engine.py`) under GitHub Actions and static AST auditing (`repo_auditor.py`).

---

## Mathematical Specifications

### 1. OLS Hedge Ratio & Spread Construction

$$Y_{1,t} = \alpha + \beta Y_{2,t} + \varepsilon_t$$

$$S_t = Y_{1,t} - \hat{\beta} Y_{2,t}$$

Where $\hat{\beta}$ is the OLS-estimated hedge ratio and $S_t$ represents the spread tested for mean reversion.

### 2. Augmented Dickey-Fuller (ADF) Stationarity Test

$$\Delta S_t = \alpha + \gamma S_{t-1} + \sum_{i=1}^{p} \delta_i \Delta S_{t-i} + u_t$$

Evaluates the null hypothesis $H_0: \gamma = 0$ (unit root / non-stationary) against $H_1: \gamma < 0$ (stationary / mean-reverting spread).

### 3. Normalized Z-Score Signal

$$Z_t = \frac{S_t - \mu_t}{\sigma_t}$$

Where $\mu_t$ and $\sigma_t$ denote the rolling mean and standard deviation over lookback window $w$.

---

## Repository Structure

```text
relative-value-pairs-tool/
├── .devcontainer/           # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml           # GitHub Actions automated test workflow
├── core/
│   └── pairs_engine.py      # OLS regression, ADF test & z-score module
├── tests/
│   └── test_pairs_engine.py # Automated pytest suite
├── .gitignore
├── LICENSE                  # MIT License
├── README.md                # System documentation
├── repo_auditor.py          # Static AST analysis governance tool
└── requirements.txt         # Python dependencies
