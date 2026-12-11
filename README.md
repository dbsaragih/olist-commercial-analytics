# E-commerce Commercial Performance & Customer Value Analysis

**End-to-end analytics project on the Olist Brazilian e-commerce dataset: from raw data to business recommendations.**

> **Status:** complete: pipeline, analysis (BQ1–BQ6), Power BI dashboard and recommendations deck.

---

## Dashboard preview

![Overview page of the Olist Power BI dashboard](reports/figures/dashboard_overview.png)

| Growth (BQ1) | Customers (BQ2) |
|---|---|
| ![Growth page](reports/figures/dashboard_growth.png) | ![Customers page](reports/figures/dashboard_customers.png) |
| **Delivery (BQ3)** | **Sellers (BQ4)** |
| ![Delivery page](reports/figures/dashboard_delivery.png) | ![Sellers page](reports/figures/dashboard_sellers.png) |
| **Freight (BQ5)** | |
| ![Freight page](reports/figures/dashboard_freight.png) | |

Full report, all pages including the reconciliation page: [docs/Olist_Dashboard.pdf](docs/Olist_Dashboard.pdf). Power BI project files: [`powerbi/`](powerbi/).

### Statistical models (BQ6)

| Demand forecast (SARIMA) | Drivers of a 1–2★ review (logistic regression) |
|---|---|
| ![SARIMA forecast vs actual daily orders](reports/figures/bq6_forecast.png) | ![Odds ratios of a 1-2 star review](reports/figures/bq6_review_odds.png) |
| **Time to second purchase (survival analysis)** | |
| ![Kaplan-Meier return curves](reports/figures/bq6_return_curves.png) | |

## 1. Business context

Olist is a Brazilian marketplace connecting small sellers to major e-commerce channels. Leadership wants to understand commercial performance and decide where to focus next year.

The project answers six business questions, each tied to a stakeholder and a decision:

| # | Business question | Stakeholder | Decision it informs |
|---|---|---|---|
| BQ1 | Which product categories drove GMV growth, and was growth driven by more orders or higher spend per order? | Chief Commercial Officer | Where to focus assortment and marketing; acquisition vs. basket size |
| BQ2 | What share of customers buy a second time, how long do they take, and what do they buy? | Chief Commercial Officer | Whether retention programmes justify investment |
| BQ3 | Where do late deliveries originate (seller vs. carrier), and how much do they lower review scores? | Chief Operating Officer | Seller SLAs vs. carrier contracts and routing |
| BQ4 | Which sellers generate the most GMV, and does their service quality keep up? | Head of Marketplace | Which sellers to support vs. which need intervention |
| BQ5 | How does freight cost burden vary by category and region, and does it affect reviews? | Chief Commercial Officer | Shipping rate rules and targeted freight subsidies |
| BQ6 | Do statistical models confirm the findings: how predictable is demand, how much does lateness raise the odds of a bad review, and does a poor first experience slow repeat buying? | COO and CCO | Priority of delivery reliability, shipment consolidation, weekday capacity planning |

Full definitions, hypotheses and scope: [docs/01_problem_statement.md](docs/01_problem_statement.md). Findings: [docs/05_findings.md](docs/05_findings.md).

## 2. Dataset

- **Source:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (attribution, non-commercial, share-alike). This project is a non-commercial portfolio analysis; all credit for the data goes to Olist.
- **Size:** ~99k orders across 9 related tables (orders, order items, payments, reviews, customers, sellers, products, geolocation, category translation)
- **Analysis period:** Jan 2017 – Aug 2018 (2016 is incomplete; Sep–Oct 2018 is the extract cut-off, confirmed during profiling; 22–31 Aug 2018 is also incomplete, see T10)
- Raw data is **not** stored in this repo. See *How to run* below.

## 3. ETL pipeline

A reproducible ETL pipeline (ELT pattern) loads 1.55 million rows from 9 source files into PostgreSQL and transforms them through three layers:

| Layer | Contents | Built by |
|---|---|---|
| `raw` | Exact copy of the 9 source files, validated by row counts | `src/load_raw.py` |
| `staging` | 8 views: correct types, consistent names, data-quality flags | `sql/staging/` |
| `mart` | Star schema (4 dimensions, 2 fact tables) plus 2 analysis tables (`customer_value`, `seller_value`); enforced primary and foreign keys | `sql/marts/` |

One command (`py run_pipeline.py`) rebuilds every layer in dependency order and runs 39 automated checks against independently verified numbers, stopping with a clear message if any step or check fails.
Details: [docs/04_etl_pipeline.md](docs/04_etl_pipeline.md)

## 4. Progress

| Stage | Output | Status |
|---|---|---|
| 1. Project setup | Folder structure, `.gitignore`, `requirements.txt`, virtual environment | ✅ Done |
| 2. Version control | Git history on GitHub | ✅ Done |
| 3. Problem framing | [docs/01_problem_statement.md](docs/01_problem_statement.md) | ✅ Done |
| 4. Raw data load | `src/load_raw.py` → `raw` schema in PostgreSQL | ✅ Done |
| 5. Data profiling | `sql/01–03_profile_*.sql` | ✅ Done |
| 6. Data quality findings | [docs/02_data_quality_findings.md](docs/02_data_quality_findings.md) | ✅ Done |
| 7. Data model | [docs/03_data_model.md](docs/03_data_model.md) (star schema design) | ✅ Done |
| 8. Staging layer | 8 views in `sql/staging/`, with tests | ✅ Done |
| 9. Mart layer | 4 dimensions, 2 fact tables and 2 analysis tables in `sql/marts/`, with tests | ✅ Done |
| 10. Pipeline automation | `run_pipeline.py`: one command rebuilds all layers and runs 39 checks | ✅ Done |
| 11. Analysis | SQL + Python analysis answering BQ1–BQ5 | ✅ Done |
| 12. Dashboard | Power BI report: 6 analysis pages + reconciliation page ([PDF](docs/Olist_Dashboard.pdf)) | ✅ Done |
| 13. Recommendations | Findings, recommendations and presentation deck | ✅ Done |
| 14. Statistical models (BQ6) | SARIMA forecast, logistic regression and survival analysis; results in the `model` schema for Power BI | ✅ Done |

## 5. Documentation

| Document | Contents |
|---|---|
| [01 Problem statement](docs/01_problem_statement.md) | Business questions, hypotheses, definitions |
| [02 Data quality findings](docs/02_data_quality_findings.md) | Profiling results and decision log |
| [03 Data model](docs/03_data_model.md) | Star schema design |
| [04 ETL pipeline](docs/04_etl_pipeline.md) | Layers, data quality controls, how to run |
| [05 Findings](docs/05_findings.md) | Executive summary and findings for BQ1–BQ6 |
| [RFM and CLV notebook](notebooks/01_rfm_clv.ipynb) | Python customer segmentation and lifetime value |
| [Statistical models notebook (BQ6)](notebooks/02_bq6_statistical_models.ipynb) | SARIMA demand forecast, logistic regression for 1–2★ reviews, survival analysis of repeat purchase |
| [Dashboard (PDF)](docs/Olist_Dashboard.pdf) | All Power BI pages, including the reconciliation page |
| [ETL process map (PDF)](docs/Olist_ETL_Process_Map.pdf) | Visual map of the pipeline, code, tools and fixes |
| [Recommendations deck (PDF)](deck/Olist_Growth_Recommendations.pdf) | 12-slide storyline: findings, five levers and three 90-day tests |

## 6. Repository structure

```
olist-commercial-analytics/
├── run_pipeline.py      # one command: load, build, check
├── src/                 # Python raw-data loader (load_raw.py)
├── sql/
│   ├── 01–03_profile_*  # data profiling queries
│   ├── staging/         # 8 staging views
│   ├── marts/           # star schema (4 dims, 2 facts) + customer/seller value tables
│   └── analysis/        # BQ1–BQ5 analysis queries
├── tests/               # layer tests and the 39 pipeline checks
├── notebooks/           # Python: RFM and CLV (01); statistical models for BQ6 (02)
├── powerbi/             # Power BI project (.pbip) and theme
├── reports/figures/     # exported charts and dashboard images
├── docs/                # problem statement, data quality, model, pipeline, findings, PDFs
├── deck/                # recommendations deck (PDF)
├── requirements.txt
└── README.md
```

Raw data (`data/`), credentials (`.env`) and the Power BI data cache are excluded from Git.

## 7. How to run

1. Clone this repo and create a virtual environment: run `py -m venv .venv`, then `.venv\Scripts\activate`, then `pip install -r requirements.txt`.
2. Download the dataset from the Kaggle link above and place the 9 CSV files in `data/raw/`.
3. Create a `.env` file with your PostgreSQL connection details (not included in the repo).
4. Run the pipeline with the virtual environment active: `py run_pipeline.py`. This loads the raw data, builds the staging views, the star schema and the analysis tables, and runs 39 automated checks. It ends with `PIPELINE OK`, or names the step or check that failed.
5. To rebuild only the SQL layers after changing a query, run `py run_pipeline.py --skip-load`.
6. For the statistical models (BQ6), open `notebooks/02_bq6_statistical_models.ipynb` and run all cells. It reads the mart, checks the control totals, and writes 8 result tables to a `model` schema. Rerun it after rebuilding the pipeline.
7. To view the dashboard, open `powerbi/olist_dashboard.pbip` in Power BI Desktop and click **Refresh** (it connects to your local PostgreSQL database).

## 8. Tools

Python (pandas, NumPy, matplotlib, SQLAlchemy, Jupyter) · statsmodels (SARIMA, logistic regression, survival analysis) · scikit-learn · PostgreSQL · SQL · Power BI (DAX) · Git & GitHub

---

**Author:** Daniel Saragih, data and risk analytics professional with 20+ years in banking and lending.
[LinkedIn](https://www.linkedin.com/in/danielsaragih-8a82a528)