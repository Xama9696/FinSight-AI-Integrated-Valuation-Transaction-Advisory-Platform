# FinSight AI — Integrated Valuation & Transaction Advisory Platform

> AI-powered financial intelligence platform automating business valuation, securities analysis, exit-readiness assessment, and sector-specific financial modelling.

---

## Overview

FinSight AI is a full-stack financial analytics platform that brings institutional-grade valuation workflows to a single intelligent interface. The platform automates DCF modelling, comparable company analysis, Monte Carlo simulation, and exit-readiness scoring — and wraps them with LLM-powered analyst workflows that generate investment memoranda, valuation reports, and strategic recommendations on demand.

Built as a capstone project at BITS Goa, FinSight mirrors the core analytical stack used by M&A advisory and transaction services teams at firms like EY, Deloitte, and Goldman Sachs.

---

## Features

- **DCF Valuation Engine** — multi-scenario discounted cash flow models with configurable discount rates, terminal growth assumptions, and Opex/Capex projections
- **Comparable Company Analysis** — live EV/Revenue, EV/EBITDA, and P/E benchmarking across peer sets using financial data APIs
- **Monte Carlo Simulation** — probabilistic valuation outputs across 10,000+ iterations for risk-adjusted investment attractiveness scoring
- **Three-Statement Modelling** — integrated P&L, balance sheet, and cash flow modelling with dynamic assumption inputs
- **Exit Readiness Assessment** — structured scoring framework evaluating financial health, market positioning, and transaction readiness across weighted dimensions
- **Sector Model Library** — pre-built financial models for BFSI, SaaS, logistics, and manufacturing verticals
- **LLM Analyst Layer** — Groq-powered natural language workflows generating investment memoranda, valuation summaries, and strategic recommendations
- **Executive Dashboards** — Power BI-style interactive dashboards with KPI tracking, scenario toggles, and exportable outputs

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Streamlit |
| Backend | Python, FastAPI |
| Financial Modelling | Pandas, NumPy, SciPy |
| Machine Learning | Scikit-learn |
| LLM Integration | Groq API (LLaMA 3) |
| Data Feeds | yFinance, Alpha Vantage API |
| Visualisation | Plotly, Matplotlib |
| Database | SQLite |
| Deployment | Hugging Face Spaces |

---

## Project Structure

```
finsight-ai/
├── app.py                  # Streamlit entry point
├── core/
│   ├── dcf.py              # DCF valuation engine
│   ├── comps.py            # Comparable company analysis
│   ├── monte_carlo.py      # Monte Carlo simulation module
│   ├── three_statement.py  # Integrated financial model
│   └── exit_readiness.py   # Exit scoring framework
├── llm/
│   ├── analyst.py          # Groq LLM analyst workflows
│   └── prompts.py          # System and task prompts
├── data/
│   ├── feeds.py            # yFinance + Alpha Vantage connectors
│   └── sector_models/      # Pre-built sector model templates
├── dashboard/
│   └── components.py       # Plotly dashboard components
├── utils/
│   └── helpers.py
├── requirements.txt
└── README.md
```

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/yourusername/finsight-ai.git
cd finsight-ai

# Install dependencies
pip install -r requirements.txt

# Set environment variables
cp .env.example .env
# Add your GROQ_API_KEY and ALPHA_VANTAGE_API_KEY

# Run the app
streamlit run app.py
```

---

## Environment Variables

```
GROQ_API_KEY=your_groq_api_key
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_key
```

---

## Use Cases

- **Investment analysts** running rapid pre-screening valuations on target companies
- **Founders** preparing for Series A/B fundraises needing defensible valuation ranges
- **M&A teams** needing exit readiness assessments and transaction feasibility analysis
- **Students & researchers** learning financial modelling through an interactive platform

---

## Key Methodologies

- Discounted Cash Flow (DCF) with WACC-based discount rate calculation
- Comparable Company Analysis (EV/Revenue, EV/EBITDA multiples)
- Precedent Transaction Analysis
- Monte Carlo simulation for probabilistic valuation ranges
- Sensitivity and scenario analysis (bear / base / bull)
- Porter's Five Forces and competitive moat scoring for exit readiness

---

## Author

**Mohammad Zaman Asif**
B.E. Chemical Engineering + M.Sc. Biological Science, BITS Pilani Goa Campus
[f20221530@goa.bits-pilani.ac.in](mailto:f20221530@goa.bits-pilani.ac.in)

---

## Disclaimer

This platform is built for educational and analytical purposes. Outputs should not be construed as financial advice or investment recommendations.
