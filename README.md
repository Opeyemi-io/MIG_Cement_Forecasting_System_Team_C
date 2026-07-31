# 🏗️ Cement Demand Forecasting & Inventory Optimization

A time-series forecasting system that predicts cement demand across **Midlands Infrastructure Group (MIG)** construction sites up to 8 weeks ahead. It turns reactive, spreadsheet-driven ordering into proactive, data-driven stock planning, cutting stockouts and waste while keeping every site pour-ready.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![SQLite](https://img.shields.io/badge/SQLite-Storage-003B57.svg)
![statsmodels](https://img.shields.io/badge/statsmodels-SARIMAX-orange.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E.svg)
![Plotly Dash](https://img.shields.io/badge/Plotly-Dash-3F4F75.svg)
![Power BI](https://img.shields.io/badge/Power%20BI-Optional-F2C811.svg)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032.svg)

---

## 🎯 The Problem

MIG is a Tier-1 UK civil engineering firm running between 25 and 40 active construction sites nationwide. Cement is mission-critical for project delivery, but demand is highly volatile: pour schedules shift, weather disrupts setting times, and planning still leans on rolling 4-week schedules and manual estimator projections.

The result is a reactive supply chain with direct financial consequences:

- 🚧 **Stockouts and idle crews:** when cement runs out at a scheduled pour, crews and equipment stand idle, delaying projects and exposing MIG to penalty clauses.
- 📦 **Overstocking and tied-up capital:** excess inventory strains silo capacity, risks expiry on specialized grades, and locks up working capital.
- ⏱️ **Reactive ordering:** last-minute urgent deliveries carry premium pricing and erode the value of MIG's supplier framework agreements.
- 🔍 **Limited visibility:** planning lives in disparate spreadsheets, blocking site-level optimization or consolidated purchasing across sites.

## 💡 Why It Matters

- 💷 **Cost control:** aligning stock to real demand reduces waste, expiry, and premium logistics spend.
- ⚙️ **Operational continuity:** guaranteed pour-ready availability removes stockout-driven downtime.
- 🤝 **Client confidence:** predictable delivery protects timelines and contractual standing.
- 🌱 **Sustainability:** less material waste means lower embodied carbon, supporting MIG's environmental commitments.

## 🚀 Objectives

1. **Forecast accuracy:** achieve MAPE ≤ 15% for 8-week, site-level cement demand forecasts.
2. **Service level:** achieve ≥ 98% pour readiness (no stockouts at scheduled pours) across all sites.
3. **Inventory efficiency:** deliver a 20% improvement in silo utilization and a 30% reduction in material write-offs.
4. **Decision visibility:** ship an interactive dashboard (Plotly Dash, or Power BI as an alternative) giving operations managers real-time forecasts, reorder alerts, and silo metrics at site and aggregate levels.

## 🗂️ Dataset

The project centers on a single fact table, `Cement_Demand`, recorded at the **site / day / cement_type** grain.

**Primary key:** `(date, site_id, cement_type)`

| Column | Type | Description |
|---|---|---|
| `date` | DATE | Daily timestamp for the record |
| `site_id` | VARCHAR | Unique identifier for each construction site |
| `cement_type` | VARCHAR | Cement grade (e.g. CEM_I, CEM_II) |
| `consumed_tonnes` | FLOAT | Actual daily cement consumption |
| `planned_pour_tonnes` | FLOAT | Scheduled pour quantities |
| `opening_inventory_tonnes` | FLOAT | Start-of-day inventory position |
| `deliveries_tonnes` | FLOAT | Cement deliveries received |
| `closing_inventory_tonnes` | FLOAT | End-of-day inventory position |
| `rain_mm` | FLOAT | Daily rainfall in millimeters |
| `avg_temp_c` | FLOAT | Average daily temperature in Celsius |
| `silo_capacity` | FLOAT | Maximum site silo storage in tonnes |

**Data sources:** site-level weighbridge systems (consumption, deliveries), project management systems (pour schedules), inventory spreadsheets (stock positions), external weather APIs (rain, temperature), and supplier delivery logs.

**Integrity rules:**
- Primary key uniqueness prevents duplicate site-day-type records.
- Balance check: `closing_inventory = opening_inventory + deliveries - consumed`.
- Negative inventory or consumption entries are flagged and corrected.
- Schema stays consistent across all historical periods.

## 🔧 Workflow

| Step | Stage | What Happens |
|---|---|---|
| 1 | **Data Ingestion & Cleaning** | Load from SQLite into pandas, validate schema, handle missing values, fix negatives, and enforce the inventory balance equation. |
| 2 | **Exploratory Data Analysis** | Profile demand by site, cement type, and season. Test weather correlations, quantify pour-to-consumption impact, and surface outliers. |
| 3 | **Feature Engineering** | Build lag features, rolling aggregates, and interaction terms. Engineer weather-adjusted pour indicators and inventory turnover metrics. |
| 4 | **Model Development** | Baseline with SARIMAX plus external regressors. Benchmark against Random Forest with exogenous variables. Select on MAPE and RMSE. |
| 5 | **Inventory Simulation** | Project silo levels from forecast demand, deliveries, and opening stock. Set dynamic reorder points per site using lead times and silo capacity. |
| 6 | **Dashboard Application** | Build the dashboard (Plotly Dash, or Power BI connected to the SQLite outputs): forecasts, inventory projections, and reorder alerts with site drill-down and aggregate views. |
| 7 | **Validation & Deployment** | Validate on hold-out data, deploy the pipeline, and set up monitoring to trigger retraining when accuracy degrades. |

## 🧰 Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| **Database** | SQLite | Lightweight, versionable storage for historical and simulation data |
| **Data Processing** | Python (pandas, numpy) | Ingestion, cleaning, transformation, feature engineering |
| **Machine Learning** | scikit-learn, statsmodels | Time-series forecasting with external regressors, model evaluation |
| **Visualization & App** | Plotly, Dash (or Power BI) | Multi-page dashboards for forecasts, inventory, and reorder alerts. Power BI is an alternative front end connecting to the forecast outputs. |
| **Version Control** | Git | Source management, collaboration, and versioning |

## 📦 Inventory Optimization

Beyond the forecast, the system simulates silo behavior forward in time. Using predicted demand, scheduled deliveries, and opening positions, it projects daily silo levels and computes **dynamic reorder points** for each site. Reorder logic accounts for supplier lead times and silo capacity constraints, so alerts fire early enough to avoid stockouts without overfilling storage.

## 📊 Success Metrics

| Metric | Target | Why It Matters |
|---|---|---|
| **Forecast accuracy (MAPE)** | ≤ 15% | Reliable enough to drive confident procurement decisions |
| **Pour readiness** | ≥ 98% | No stockouts at scheduled pours, eliminating idle-crew downtime |
| **Silo utilization** | +20% | Better alignment of stock to demand and capacity |
| **Material write-offs** | -30% | Less expiry and waste, lower embodied carbon |
| **Forecast horizon** | 8 weeks | Enough lead time for proactive ordering |

## 📁 Project Structure

```
cement-forecasting/
├── data/
│   └── cement_demand.db          # SQLite database
├── notebooks/
│   ├── 01_eda.ipynb              # Exploratory analysis
│   └── 02_modeling.ipynb         # SARIMAX vs Random Forest
├── src/
│   ├── ingest.py                 # Load and clean from SQLite
│   ├── features.py               # Feature engineering
│   ├── model.py                  # Forecasting models + evaluation
│   └── inventory.py              # Silo simulation + reorder points
├── dashboard/
│   ├── app.py                    # Plotly Dash application
│   └── cement_forecast.pbix      # Power BI report (optional alternative)
├── requirements.txt
└── README.md
```

## 🏁 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/cement-forecasting.git
cd cement-forecasting

# Set up the environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Launch the dashboard
python dashboard/app.py
```

> **Power BI option:** instead of the Dash app, open `dashboard/cement_forecast.pbix` and point it at the SQLite database (or the exported forecast tables) to get the same forecast, inventory, and reorder-alert views in Power BI.

## 📄 License

Internal project for Midlands Infrastructure Group (MIG). All rights reserved.
