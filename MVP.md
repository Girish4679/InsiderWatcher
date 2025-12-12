# 📈 Insider Watcher Portfolio: Tech Stack & Architecture

This document outlines the clean, practical tech stack and architecture for the Insider Watcher Portfolio. The design prioritizes simplicity, rapid prototyping, and scalability using industry-standard tools for financial automation.

## 🌟 Core Stack

| Component | Technology | Rationale |
| :--- | :--- | :--- |
| **Language** | **Python** | The industry standard for data, finance, and automation. Provides extensive libraries for data ingestion, financial analysis (Pandas/NumPy), scheduling, and backtesting. |
| **Database** | **SQLite** (Initial) | Minimal overhead, simple file-based storage. Perfect for a working prototype. |
| **Database** | **PostgreSQL** (Scale) | Robust, structured, and scalable relational database for production-grade needs. |
| **Scheduler** | **Local Cron** (Initial) | Easiest to implement for daily automation. |
| **Scheduler** | **AWS Lambda / EventBridge** | Robust, serverless solution for reliable, portable, and scheduled execution. |

## 📥 Data Ingestion Layer

### 1. Email Ingestion (Insider Signals)

| Tool | Purpose | Python Libraries | Workflow |
| :--- | :--- | :--- | :--- |
| **Gmail API** | Poll the designated inbox daily for insider alert emails. | `google-api-python-client`, `google-auth` | 1. Authenticate via OAuth. 2. Poll Gmail for messages matching criteria (e.g., `"subject:ceowatcher"`). 3. Parse the email body to extract tickers and transaction specifics. |

### 2. Financial & Company Data APIs

This layer provides essential metadata and pricing for strategy logic and performance tracking.

* **Real-time / Delayed Price:** Needed for PnL tracking and trade execution.
* **Market Cap:** Essential filter for trade signal quality.
* **Data Providers:**
    * **Finnhub, Alpha Vantage, Polygon.io:** Reliable, structured, and feature-rich paid options.
    * **yfinance (Yahoo Finance):** Free, useful for quick prototyping, but less reliable.
    * **SEC EDGAR API:** Free, for raw insider filings (Form 4) if deeper data integrity is needed.

## 🧠 Portfolio & Logic Layer

All core logic is implemented in **Python**.

### Portfolio State Storage

The persistent store (`Portfolio.db`) will track the following:

* **Holdings** & **Cost Basis**
* **Trade History**
* **Parsed Insider Activity** (The source of all signals)
* **Daily PnL** and system state

### Strategy & Logic Execution

The daily job executes the strategy:

1.  **Signal Generation:** Parse insider buys/sells, filtering for key actors (**CEO, CFO, 10% Owners**).
2.  **Quality Filters:** Filter by **Minimum transaction size**, **Company Market Cap**, and **Repeated purchases**.
3.  **Position Management:** Add new, valid signals to the "dummy portfolio" as new positions.
4.  **Exit Strategy:** Apply clear sell conditions: X% gain/loss, time-based (30-90 days), or weakening insider signals.
5.  **Tracking:** Track and log daily Profit and Loss (PnL).

## 🛠️ Backtesting & Model Improvement

The structured data storage enables powerful offline analysis.

| Capability | Tool/Library | Description |
| :--- | :--- | :--- |
| **Core Analysis** | **Pandas, NumPy** | Data manipulation and statistical analysis on historical signals and trades. |
| **Backtesting** | **backtesting.py** | Lightweight framework for quick strategy validation. |
| **Advanced Features** | **Python Logic** | Feature engineering on insider activity (e.g., clustering insiders by aggressiveness, weighting trades by dollar value, building multi-day wave signals). |

## 🖥️ Optional UI Layer (Dashboard)

A front-end is recommended for visualizing performance and portfolio state.

* **Streamlit:** **Fastest path** to a functional, interactive dashboard using only Python. Ideal for internal monitoring.
* **Dash:** Provides more granular control over layout and complexity.
* **React + FastAPI:** The choice for building a full, production-ready web application/product.

---

## 🏗️ Suggested Minimal but Solid Architecture (MVP)

This configuration achieves full functionality in the shortest development time.

* **Backend:** Python Script / Lightweight **FastAPI** (if endpoints are later needed)
* **Scheduler:** Local **Cron Job** (or simple cloud-based EventBridge/Scheduler)
* **Database:** **SQLite** (`Portfolio.db`)
* **Data Sources:** **Gmail API** + **yfinance/Polygon**
* **Frontend:** **Streamlit** dashboard for PnL, positions, and charts.