# AgriIntel-Scraper

## Overview
A high-integrity data ingestion pipeline designed for **Project Ingenium**. This tool scrapes and cleans specialty livestock market data to identify niche ranching opportunities (Dairy, Fiber, and Meat) outside of traditional "Big Ag" markets.

## 🛠️ Technical Re-Engineering (The War Story)
This project originated from an IBM Data Science curriculum lab that failed to execute in a modern local environment. I performed a full system audit and re-engineered the logic to handle the following:

* **Library Deprecation:** Resolved `pd.read_html` string errors by implementing `io.StringIO` to satisfy Pandas 2.0+ requirements.
* **Anti-Bot Mitigation:** Bypassed Wikipedia's automated request blocking by implementing custom HTTP `User-Agent` headers to emulate a standard browser.
* **Parser Robustness:** Developed a dual-parser fallback system that attempts high-fidelity parsing with `html5lib` before falling back to `lxml` to ensure environmental compatibility.
* **Dynamic Data Mapping:** Replaced brittle index-based loops with dynamic column renaming to ensure the script remains functional even if the source table schema changes.

## 📈 Intelligence Insights
* **Market Partitioning:** Used Boolean masking to separate saturated meat markets from high-margin dairy and fiber assets.
* **Data Validation:** Implemented `notna()` filters to distinguish between missing source data and non-target breeds.

## 🚀 Setup
1. Clone the repo.
2. Install dependencies: `pip install pandas requests beautifulsoup4 html5lib lxml`.
3. Run `notebooks/01_breed_intelligence.ipynb`.


## 💹 Phase 2: Commodity Intelligence & Input Cost Analysis
This module transitions from unstructured web data to structured financial APIs. Using the `yfinance` library, I've architected a monitoring system for **Project Ingenium** to track the "Spread" between agricultural inputs and livestock outputs.

* **PARA Project Integration:** Real-time tracking of Lumber (`LBS=F`) and Feed (`ZC=F`, `ZO=F`) to determine live ROI for infrastructure projects like the "Wood Shed Lean-to."
* **Data Resilience:** Implemented multi-ticker validation and fallback logic to handle delisted commodities (e.g., transitioning from `FC=F` to `LE=F`).
* **Volatility Analysis:** Engineered a daily change calculator to identify market spikes before procuring physical materials.