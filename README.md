# PRIP: Portfolio Risk Intelligence Platform

An institutional-style, buy-side ETF portfolio analytics workflow built in Python. PRIP pulls daily market data for a 10-ETF universe, validates it, builds a model portfolio, and writes an audit record for every run. Later phases add performance and risk analytics, ETF due diligence, rebalancing, holdings overlap and Power BI reporting.

> **Educational project.** PRIP is not a trading system and nothing in it is investment advice.

---

## What works today (Phase 1a: Data Foundation)

| Area | Result |
|---|---|
| Data source | Tiingo API, daily adjusted prices |
| Universe | 10 ETFs across US equity, international equity, fixed income, real estate and gold |
| Period | 2 January 2015 to 2 October 2026 |
| Observations | 29,550 ticker-day rows (2,955 per ETF) |
| Data quality | 0 duplicate ticker-date rows, 0 missing adjusted closes, all 10 tickers present |
| Returns | Daily returns per ticker (10 expected missing first-day returns) |
| Model portfolio | $100,000, equal-weight at inception, buy-and-hold |
| Ending value | $282,879.59 (cumulative return 182.88%) |
| Reconciliation | Portfolio value ties to the sum of holdings; maximum difference 1.11 × 10⁻¹⁵ |
| Audit trail | Every run writes a JSON metadata record: run ID, tickers, date range, row counts and validation results |

Full figures: [`docs/baselines/Phase_1a_Baseline.md`](docs/baselines/Phase_1a_Baseline.md)

### The ETF universe

| Ticker | Exposure |
|---|---|
| SPY | US large-cap equity (S&P 500) |
| QQQ | US large-cap growth / technology (Nasdaq-100) |
| IWM | US small-cap equity (Russell 2000) |
| EFA | Developed markets ex-US/Canada (MSCI EAFE) |
| EEM | Emerging markets equity (MSCI EM) |
| AGG | US investment-grade aggregate bonds |
| TLT | Long-duration US Treasuries (20+ years) |
| LQD | US investment-grade corporate bonds |
| VNQ | US real estate (REITs) |
| GLD | Physical gold |

The universe is defined in [`data/sample/etf_universe.csv`](data/sample/etf_universe.csv). Selection rationale: [`docs/ETF_Selection_Methodology.md`](docs/ETF_Selection_Methodology.md)

---

## Governance

PRIP treats data handling as a design decision, not an afterthought.

- **[ADR-001: Tiingo data retention and transient processing](docs/decisions/ADR-001_Tiingo_Data_Retention.md)** (accepted 3 October 2026). A review of Tiingo's Terms of Use found that Starter-plan users may not keep Tiingo data in persistent storage. PRIP will therefore fetch data, process it in memory and discard it at the end of each run. It will keep only configuration, code, synthetic test fixtures, run metadata without prices, and aggregate outputs that cannot be used to reconstruct the source data.
- **Implementation status.** The Phase 1a pipeline was built before this decision and still writes raw and processed price files locally. Those files are excluded from the repository. The transient-processing refactor is part of Phase 1a.5, and the Phase 1a baseline was recorded first so the refactored pipeline can be checked against it.
- **Secrets.** The Tiingo API key lives in a local `.env` file, excluded by `.gitignore` and never committed.

Each phase's write-up claims only what that phase produced. Later analysis is introduced in its own phase rather than retrofitted.

---

## Project structure

```
PRIP/
├── src/
│   └── portfolio_foundation.py   # Phase 1a pipeline: universe → Tiingo → clean → validate → returns → portfolio → metadata
├── data/
│   └── sample/etf_universe.csv   # ETF universe definition
├── docs/
│   ├── Project_Charter.md
│   ├── ETF_Selection_Methodology.md
│   ├── Research_References.md
│   ├── baselines/                # Phase 1a baseline figures
│   ├── decisions/                # Architecture decision records
│   └── roadmap/                  # Phase plans
├── sql/                          # SQL scripts (later phases)
├── notebooks/                    # Exploratory notebooks
├── requirements.txt
└── .env                          # Local only, never committed
```

---

## Getting started

**Requirements:** Python 3.12 and a free [Tiingo](https://www.tiingo.com/) API key. Developed on WSL Ubuntu with VS Code.

```bash
git clone <repo-url>
cd PRIP
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root (loaded automatically with python-dotenv):

```
TIINGO_API_KEY=your_key_here
```

Run the pipeline:

```bash
python src/portfolio_foundation.py
```

Optional: pin the end date so reruns use the same window.

```bash
export PRIP_END_DATE="20261002"
```

---

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| [1a](docs/roadmap/Phase_1a_Foundation.md) | Data Foundation: Tiingo pipeline, validation, returns, model portfolio, run metadata | ✅ Complete (Oct 2026) |
| [1a.5](docs/roadmap/Phase_1a5_DataOps_Devops.md) | DataOps & DevOps Foundation: transient processing per ADR-001, reusable validation functions, pytest tests on synthetic data, GitHub Actions CI, logging, pinned environment | 🔄 Next |
| 1b | Performance & Risk Analytics: volatility, drawdowns, tracking difference and tracking error | Planned |
| 1c | ETF Due Diligence: Efficiency–Tradability–Fit framework | Planned |
| 1d | Rebalancing Engine: weight drift and threshold rebalancing | Planned |
| 1e | Holdings Overlap Analyzer | Planned |
| 1f | Power BI Reporting | Planned |
| 2 | ETF Premium/Discount Monitoring | Planned |
| 3 | ETF Market Mechanics | Planned |

Scope and objectives: [`docs/Project_Charter.md`](docs/Project_Charter.md)

---

## Tech stack

Python (pandas, NumPy, matplotlib, requests, SQLAlchemy, python-dotenv) · SQL · Alteryx · Power BI · Git/GitHub · VS Code on WSL Ubuntu

---

## References

- Hill, J. M., Nadig, D., & Hougan, M. (2015). *A Comprehensive Guide to Exchange-Traded Funds (ETFs)*. CFA Institute Research Foundation.
- Hill, J. M., Kashner, E., & Nadig, D. (2025–2026). *A Comprehensive Guide to ETFs* (2nd ed.), Modules 1–2. CFA Institute Research Foundation.
- Preece, R., & Wilson, C.-A. (2026). *Understanding the Growth of Private Markets*. CFA Institute Research and Policy Center.

Full list: [`docs/Research_References.md`](docs/Research_References.md)

---

## Author

**Oluwasegun Chuks Akintajuwa**, Financial Analyst · [LinkedIn](https://www.linkedin.com/in/akintajuwao/)
