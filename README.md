> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Fixed Income VaR & Backtesting Engine

An end-to-end quantitative risk management pipeline for a **$2B multi-sector fixed income portfolio**. The engine simulates interest rate paths with the Hull-White and Vasicek short-rate models, prices linear and non-linear instruments through full Monte Carlo revaluation, calculates key risk metrics (VaR/CVaR), and validates models against strict regulatory frameworks (Basel, SR 11-7).

---

## 📌 Project Overview
This project runs a comprehensive, enterprise-level risk management and model validation pipeline for a diversified $2B portfolio spanning Treasuries, investment-grade corporates, high-yield bonds, agency MBS (with PSA prepayment modeling), and ABS:

1. **Data Ingestion**: A simulated high-performance SQL pipeline retrieves real-time positions and curves.
2. **Rate Model Initialisation**: Calibrates short-rate dynamics (Hull-White or Vasicek) to fit the initial term structure.
3. **Monte Carlo Simulation**: Runs full-revaluation P&L simulations across multiple paths to derive non-linear portfolio risk.
4. **Stress Testing**: Evaluates the portfolio across 6 distinct historical and hypothetical macro scenarios.
5. **Model Validation**: Performs regulatory backtesting and sensitivity analysis to detect structural model risk.
6. **Documentation Generation**: Produces automated reports that meet regulatory expectations (e.g., SR 11-7 guidelines).

---

## 💼 Portfolio Composition

| Sector | Notional | % of Portfolio |
| :--- | ---: | ---: |
| **U.S. Treasuries** (2Y, 5Y, 10Y, 30Y) | $1,000M | 51.5% |
| **Investment-Grade Corporates** (GS, JPM) | $300M | 15.5% |
| **High-Yield Corporate** | $60M | 3.1% |
| **Agency MBS** (FNMA, FHLMC, PSA prepayment) | $400M | 20.6% |
| **ABS** (Auto, Credit Card) | $180M | 9.3% |
| **Total** | **$1,940M** | **100%** |

---

## 🧮 Model Framework
The engine uses short-rate models to generate forward interest rate paths and perform full portfolio repricing:
* **Vasicek Model**: Uses a strict mean-reversion process.
* **Hull-White Model**: Extends the Vasicek framework with time-varying parameters to ensure perfect calibration to the initial market term structure.

Instead of relying on standard duration or convexity approximations, the engine uses a **Full-Revaluation** framework to price complex portfolios accurately under extreme market shifts.

---

## 🧪 Validation & Backtesting
To confirm model soundness under regulatory guidelines (e.g., Basel and Federal Reserve SR 11-7), the framework runs statistical validation tests:
* **Kupiec Proportion of Failures (POF) Test**: A likelihood-ratio test that checks whether the frequency of historical exceptions matches the target significance level.
* **Christoffersen Independence Test**: Checks whether exceptions are statistically independent or clustered over time.
* **Basel Traffic Light System**: Classifies performance automatically into **Green**, **Yellow**, or **Red** zones based on the total number of exceptions.
* **Historical Simulation Benchmark**: Benchmarks parametric and Monte Carlo results against a non-parametric baseline.

---

## 📊 Results
The table below summarizes model performance for the $2B portfolio:

| Metric | Value |
| :--- | ---: |
| **Total Notional** | $1,940,000,000 |
| **VaR (99%, 1-day)** | $11,883,719 |
| **CVaR (99%, 1-day)** | $13,618,198 |

| Test Type | Test Statistic | p-value / Count | Status / Zone |
| :--- | :---: | :---: | :---: |
| **Kupiec POF** | 1.177 | 0.278 | **Accept Model** |
| **Christoffersen CC** | 1.185 | 0.553 | **Independent** |
| **Basel Traffic Light** | — | k = 3.0× | **Green Zone** |

### Key Finding
Backtesting robustness analysis (30 fat-tailed samples) revealed a **1.56% exception rate versus the 1% expected** — a 56% excess indicating systematic tail risk underestimation. For a $2B portfolio, this translates to approximately **$12–20M in annual unhedged tail exposure** under the Basel framework, highlighting the need for model recalibration or supplementary tail risk measures.

### Benchmark: MC vs Historical Simulation

| Method | VaR (99%) | CVaR (99%) |
| :--- | ---: | ---: |
| **Monte Carlo** | $11,883,719 | $13,618,198 |
| **Historical Simulation** | $8,623,938 | $10,685,268 |
| **Δ (MC vs HS)** | +37.8% | +27.4% |

---

## 📸 Screenshots
The engine generates 9 light-themed charts automatically saved to `charts/`:
* `01_pnl_distribution.png` — Portfolio P&L Distribution and VaR Thresholds
* `02_rate_paths.png` — Short Rate Simulations & Yield Curve Fitting
* `03_stress_tests.png` — 6-Scenario Stress Test Results
* `04_var_sensitivity.png` — VaR Sensitivity Heatmap (σ × confidence)
* `05_var_backtest.png` — Rolling 250-Day VaR Backtesting
* `06_krd_profile.png` — Key Rate Duration Profile
* `07_kr01_profile.png` — KR01 (Dollar Duration) Profile
* `08_var_heatmap.png` — VaR Heatmap Across Parameters
* `09_backtest_robustness.png` — Fat-Tailed Backtesting Robustness

---

## 🚀 How to Run

### 1. Prerequisites
Ensure you have Python 3.8+ installed. Install the essential quantitative stack:
```bash
pip install numpy pandas scipy matplotlib
```

### 2. Execute
```bash
python fi_var_engine_v5.py
```

The engine will run all 6 stages automatically and output:
- Risk metrics to console (VaR, CVaR, stress tests, KRD, backtesting)
- 9 chart files to `charts/`
- SR 11-7 model risk documentation to `model_risk_documentation.md`

---

## 🛠 Tech Stack
* **Python 3.8+**
* **NumPy / SciPy** — Monte Carlo simulation, statistical testing, optimization
* **Pandas** — Position management, data pipeline
* **Matplotlib** — Risk visualization (light-themed, publication-quality)

---

## 📋 Regulatory Compliance
This engine generates documentation aligned with:
* **SR 11-7** (Federal Reserve) — Model Risk Management guidance
* **Basel Framework** — Market risk capital requirements, backtesting standards
* **OCC 2011-12** — Supervisory guidance on model risk management


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
