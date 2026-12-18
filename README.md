<h1 align="center">Cihan Mert Deniz</h1>

<h3 align="center">Quantitative Developer & Researcher | Systems Engineer</h3>

<p align="center">
  Algorithmic trading · Quantitative development · Systems engineering
</p>

<p align="center">
  <a href="https://cmdeniz.dev"><img src="https://img.shields.io/badge/Website-cmdeniz.dev-5b5bd6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://linkedin.com/in/cihanmertdeniz"><img src="https://img.shields.io/badge/LinkedIn-cihanmertdeniz-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:contact@cmdeniz.dev"><img src="https://img.shields.io/badge/Email-contact%40cmdeniz.dev-101a2e?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
</p>

---

I research, validate and automate systematic trading strategies for futures markets, and build the research, backtesting and execution software behind them.

| 900+ | 32 |
|:---:|:---:|
| documented research studies | strategies taken through full validation |

---

## Approach

| Stage | What happens |
|---|---|
| **01 · Research** | Every idea starts as a measurable question: order flow and microstructure, intraday seasonality, academic paper replication, alpha decay and capacity. |
| **02 · Validation** | A backtest is only a claim until it survives the tests built to break it: walk-forward, Deflated Sharpe Ratio & PBO, an automatic lookahead-bias guard, Monte Carlo and fill-price audits. |
| **03 · Execution** | What survives goes live, fully automated: a multi-strategy portfolio on futures, with my own execution add-ons and portfolio-level risk control. Live executions are compared with the backtest. |

---

## Trading systems

- **Automated Multi-Strategy Trading System**
  Live, fully automated multi-strategy portfolio on futures. Python strategy engine, custom C# execution add-ons, portfolio-level risk-based sizing, and a kill switch that stops new trades when results leave their expected range.

- **Quant Research & Backtesting Platform**
  Desktop research platform: strategy backtesting and job queue, results analytics, risk reports, a trade journal and live market data connections.

- **Charting Engine & Market Replay**
  Custom charting engine with tick, second and time-based charts, drawing tools, indicators, and market replay that steps through tick data inside any timeframe with a simulated account.

- **Strategy Validation Framework**
  The checks applied to every strategy: walk-forward, an automatic lookahead-bias guard (truncation and scrambled-future tests), Deflated Sharpe Ratio, PBO, Monte Carlo resampling and fill-price audits.

- **Order Flow & Microstructure Tools**
  Tick and Level 2 recording for futures, FX and crypto, with depth heat maps, footprint and volume profile, gap repair and back-adjusted continuous contracts.

- **Drawdown-Constrained Risk Simulator**
  Historical and Monte Carlo simulation of a portfolio under trailing-drawdown, daily-loss and cost constraints. Compiled with Numba: 5x faster, identical results.

> Trading code and strategy research are private.

---

## Quant skills

| Area | Skills |
|---|---|
| **Research & Statistics** | Backtesting (tick / second level) · walk-forward / out-of-sample validation · Deflated Sharpe Ratio, PBO · lookahead / data-leakage detection · Monte Carlo / bootstrapping · hypothesis testing · alpha decay & capacity analysis · academic paper replication |
| **Markets & Microstructure** | Order flow (footprint, delta, Level 2 depth) · volume profile · intraday seasonality · futures contract mechanics · options flow & dealer gamma exposure |
| **Execution & Trading Systems** | Automated execution & order management · broker platform integration (NinjaTrader, MetaTrader) · fill realism & slippage measurement · live vs. backtest comparison |
| **Risk & Portfolio** | Risk-based position sizing · multi-strategy portfolios · correlation control · drawdown control & kill switch |
| **Data & Performance** | Tick & Level 2 recording · Parquet / Arrow · Numba · multiprocessing · CUDA |

---

## Engineering & security

- **[DocFind](https://pypi.org/project/docfind/)**: cross-platform document indexing & search engine (SQLite FTS5, multi-format parsing, CLI + PyQt5 GUI). Published on PyPI.
- **Lightweight Virtualized Sandbox**: Linux sandbox on Windows hosts using hardware-assisted virtualization (KVM / QEMU).
- **USB Security Tool**: real-time monitoring of USB devices with policy enforcement (Qt, cross-platform).
- **Encrypted File Vault**: cross-platform desktop application for encrypting and managing sensitive files locally (AES-256, PBKDF2).
- **Encrypted LAN Messaging**: peer-to-peer messaging on the local network, without a server (C#, .NET 6).
- **Network Privacy Application** (prototype): proxy chaining with a connection kill switch (C++, Qt).
- **Real-Time Vulnerability Assistant** (prototype): editor extension that detects vulnerable code in real time and recommends fixes (TypeScript).
- **Security Intelligence Aggregator**: CVE ingestion and enrichment from NVD / MITRE.

**Security (defensive):** detection engineering · network defense & traffic analysis · secure systems design & privacy hardening · reverse engineering (IDA Pro, Ghidra, x64dbg)

---

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Numba](https://img.shields.io/badge/Numba-00A3E0?style=for-the-badge&logo=numba&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Apache Arrow](https://img.shields.io/badge/Parquet_%2F_Arrow-50ABF1?style=for-the-badge&logo=apacheparquet&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
