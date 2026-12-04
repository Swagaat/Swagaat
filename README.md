# Hi, I'm Swagat Neupane

I build applied machine learning and full-stack software, with a focus on turning messy data and real problems into tools people can use.

**Looking for:** AI/ML Engineer · Forward Deployed Engineer · Software Engineer (AI) roles

🌐 [swagaat.github.io](https://swagaat.github.io/) · 📄 [Resume](https://swagaat.github.io/assets/Swagat_Neupane_Resume.pdf)

## What I'm building now

- **[Jutti AI](https://github.com/sushanthum616/Jutti.ai)** (four-person team capstone, **demo at the SFBU expo on December 5, 2026**): a restaurant assistant that answers questions about sales, stock and forecasts in plain English. I own the machine-learning work:
  - A Random Forest that forecasts each menu item's daily orders. It cut test error by about 25% against a previous-week baseline, with chronological splits and features built only from past data.
  - A 7-day-ahead forecast for 39 menu items: test MAE 1.94 vs. 2.52 for a same-weekday-last-week baseline, about 23% lower (historical 2019 test period; a research model).

  For the expo demo I also wrote merged code across the stack: a one-command demo database setup, demo-only FastAPI sales and stock routes, a React daily-sales chart and top-dishes table, and agent tools that turn the forecast into ingredient shortages. The demo replays a real takeaway's 2015–2019 history and is labelled as demo data.
- **[DocsQA](https://github.com/Swagaat/Docsqa)**: a retrieval-augmented (RAG) assistant that answers questions about the scikit-learn and pandas docs and cites the exact section it used. The ingestion pipeline (docs parser and chunker, with tests) is done; retrieval, the LLM answer step and evaluation are next.

## Featured projects

| Project | What it shows | Stack | Status |
| --- | --- | --- | --- |
| [Jutti AI](https://github.com/sushanthum616/Jutti.ai) (team capstone) | Demand forecasting on 194k order lines (data reconciliation, lag features, baseline comparison, hash-verified model artifact), plus demo backend routes, a dashboard chart and agent tools | pandas, scikit-learn, joblib, FastAPI, React | Expo demo, Dec 5, 2026 |
| [DocsQA](https://github.com/Swagaat/Docsqa) | RAG pipeline design: document parsing, chunking with overlap, citation URLs, tested with pytest | Python, pytest, ruff | In progress |
| [Bay Area environmental analysis](https://github.com/Swagaat/App_2201) | Data cleaning, EDA, and Random Forest / Gradient Boosting regression on pollution and asthma indicators, with an honest write-up of its limits | pandas, scikit-learn, GeoPandas | Academic prototype |
| [Portfolio website](https://github.com/Swagaat/Swagaat.github.io) | Accessible static site with light/dark themes, case studies and interactive demos | HTML, CSS, JavaScript | Live |

## Tech I work with

**Languages:** Python · C++ · C · JavaScript · SQL · HTML/CSS  
**ML & data:** pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter  
**Web:** FastAPI · React · Node.js/Express  
**Tools:** Git · GitHub · pytest · ruff

## How I work

I write down the decisions, limitations and next steps behind each project, so a reader can see what works today and what doesn't yet.

---

My other repositories are coursework (data structures, algorithms, databases, C/C++) that show how I got here. The projects above are the best place to start.
