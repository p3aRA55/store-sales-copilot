# Store Sales Copilot

A project for analyzing and forecasting store sales and building an AI assistant that answers business questions using verified historical data and recorded forecasts.

> **Current status:** The repository is in its initial scaffold stage. The folder structure and basic configuration files are in place, but the data and model pipelines, database, assistant, and dashboard still need to be implemented. Evaluation results and final product specifications will be added as the project progresses.

## Table of Contents

- [Project Goal and Deliverables](#project-goal-and-deliverables)
- [Data](#data)
- [Team Responsibilities](#team-responsibilities)
- [Proposed Architecture](#proposed-architecture)
- [Forecast Data Contract](#forecast-data-contract)
- [Repository Structure](#repository-structure)
- [Environment Setup](#environment-setup)
- [Development Workflow](#development-workflow)
- [Project Roadmap](#project-roadmap)
- [Evaluation and Acceptance Criteria](#evaluation-and-acceptance-criteria)
- [Limitations and Considerations](#limitations-and-considerations)

## Project Goal and Deliverables

The project is based on Kaggle's [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) competition dataset. The goal is to build an integrated sales analytics product that brings together:

1. Exploratory sales analysis and data preparation.
2. Feature engineering and a time-series forecasting model.
3. A database for historical sales and forecasts.
4. A dashboard for business metrics and forecasts.
5. A question-answering assistant grounded in verified data.
6. Automated forecast runs, experiment tracking, and model monitoring.

## Data

Download the competition data separately from Kaggle and place the raw files in `data/raw/`. Raw and processed data files are intentionally excluded from Git.

The dataset includes daily sales by store and product family, store information, holidays and events, oil prices, and transactions. During exploratory analysis, the team will assess data quality, date coverage, missing values, store closures, and anomalies. Findings will be documented in `docs/` and `notebooks/`.

Suggested layout for local data:

```text
data/
├── raw/        # Original files downloaded from Kaggle
└── processed/ # Database and processed or sample data
```

Parallel development will begin with mock data that follows the same forecast output contract. This allows work on the assistant and dashboard to proceed before the forecasting model is ready.

## Team Responsibilities

| Area | Parsa | Mahan |
| --- | --- | --- |
| Data Science | — | Exploratory analysis, data quality, error analysis, and findings |
| ML Engineering | — | Feature engineering, training, time-based validation, inference, and model versioning |
| AI Engineering | Assistant design and implementation, data tools, response grounding, and evaluation | — |
| MLOps | 70%: scheduling, CI/CD, integration, monitoring, and alerts | 30%: experiment tracking, model versioning, and error thresholds |
| Dashboard and Product | 70%: UI, chatbot, and integration | 30%: business KPI definitions and validation of metrics |

The overall workload is intended to be split equally, 50/50. Specific responsibilities may be adjusted by mutual agreement as the project evolves.

## Proposed Architecture

```text
Kaggle CSV files
       │
       ▼
Data validation and feature pipeline ──► MLflow (experiments and model versions)
       │                                             │
       ▼                                             ▼
Historical sales ──► DuckDB / SQLite ◄──── Forecast inference pipeline
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
          Streamlit dashboard     AI assistant tools
                 │                     │
                 └──────────┬──────────┘
                            ▼
                 Data-grounded answers
```

This diagram describes the target architecture, not functionality that is already implemented. The final database (DuckDB or SQLite), assistant framework, LLM provider, and scheduler will be selected after requirements are evaluated. The proposed stack includes Python, Pandas, DuckDB, MLflow, LightGBM, Streamlit, and an assistant framework with tool-calling support. The project is designed to run without a GPU.

## Forecast Data Contract

The following is an initial contract for coordinating development. It must be validated with a mock output and the data owners before integration:

| Column | Proposed type | Description |
| --- | --- | --- |
| `date` | Date | Date for which sales are forecast |
| `store_nbr` | Integer | Store identifier |
| `family` | String | Product family |
| `predicted_sales` | Number | Forecast sales value |
| `model_version` | String | Version of the model that generated the forecast |

Additional fields, such as forecast generation time, run ID, or prediction intervals, may be added if needed. The final column names and types must be documented and kept consistent across the model, database, assistant, and dashboard.

## Repository Structure

```text
store-sales-copilot/
├── data/
│   ├── raw/              # Local raw files; excluded from Git
│   └── processed/        # Local database and processed data; excluded from Git
├── docs/                 # Data contract, EDA report, and assistant architecture
├── notebooks/            # Data analysis notebooks
├── src/
│   ├── db/               # Database access and persistence
│   ├── ml/               # Features, training, and inference (lead: Mahan)
│   ├── ai/               # AI assistant and tools (lead: Parsa)
│   └── app/              # Streamlit dashboard (lead: Parsa)
├── tests/                # Automated tests
├── .env.example          # Environment variable template
├── .gitignore
├── README.md
└── requirements.txt
```

## Environment Setup

### Prerequisites

- Python 3.10 or later
- Access to the competition data to run analysis and modeling
- Git

### Install dependencies

From the repository root in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell's execution policy prevents activating the virtual environment, you can invoke its Python executable directly:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Configure environment and data

```powershell
Copy-Item .env.example .env
```

Set the required values in `.env`. Keep API keys local and never commit them or include them in shared files. Follow Kaggle's terms when obtaining the dataset, and place the downloaded files in `data/raw/`.

> There are currently no commands for training the model, running the assistant, or launching the dashboard. Exact run instructions will be added here when those entry points are implemented.

## Development Workflow

- Track tasks as GitHub Issues and assign each to an owner.
- Make changes on separate branches and submit them through Pull Requests for review.
- Coordinate changes to the data contract or database schema with the owners of dependent components.
- Use mock data that follows the agreed contract until the real model output is integrated.
- Hold two short sync meetings per week to review progress, contract changes, and blockers.
- Do not commit raw data, databases, `.env` files, or local model artifacts.

## Project Roadmap

### Phase 1 — Infrastructure, EDA, and Data Contract (Week 1)

- **Mahan:** Analyze trends and seasonality; investigate holidays, stores, and data quality; define the forecast output contract; and generate mock data.
- **Parsa:** Prepare the repository and development environment; design the database layer for historical sales and forecasts; explore MLflow setup; and design initial assistant tools.
- **Deliverables:** EDA report, approved data contract, mock data, and initial development infrastructure.

### Phase 2 — Time-Series Model and Assistant Core (Weeks 2–3)

- **Mahan:** Build leakage-safe lag, rolling, calendar, and holiday features; implement time-based validation; train a baseline and LightGBM model; tune parameters; and log experiments to MLflow.
- **Parsa:** Build safe data-query tools; ground responses in verified sources and avoid guessing when data is missing; support follow-up questions; and evaluate business questions.
- **Deliverables:** An evaluated model pipeline and an assistant tested with mock and available data.

### Phase 3 — Integration, Dashboard, and Automation (Week 4)

- **Mahan:** Package inference to generate forecasts and store them in the `forecasts` table; define error thresholds; and review KPIs.
- **Parsa:** Replace mock data with model output; build the Streamlit dashboard; connect the assistant to real forecasts; and schedule recurring forecast runs.
- **Deliverables:** An integrated dashboard with historical sales, forecasts, and an assistant connected to the database.

### Phase 4 — Monitoring, Final Testing, and Documentation (Week 5)

- **Mahan:** Perform error analysis and backtesting across multiple time ranges, and complete the model documentation.
- **Parsa:** Complete monitoring and alerting, Docker Compose, and CI/CD; document the architecture; and prepare a demo.
- **Deliverables:** A documented, presentable project with automated tests and clear run instructions.

## Evaluation and Acceptance Criteria

- Evaluate the model with time-based validation. Future data must not leak into historical features or training.
- RMSLE is the proposed primary forecasting metric. The final score, split method, evaluation periods, and results will be recorded here after experiments are run.
- The assistant must retrieve numerical answers from verified data or forecast outputs, make the source and date range clear, and avoid guessing when data is unavailable.
- Maintain and run a set of standard business questions to verify calculations, filters, and assistant responses.
- The dashboard should provide store and product-family filters, actual-versus-forecast comparisons, validated KPIs, and model status.
- Run automated tests and validate the integration workflow before release.

### Model Results

No model training or evaluation results have been recorded yet. After the model is complete, this section will include the data and model versions, evaluation method, RMSLE score, and error analysis.

## Limitations and Considerations

- Forecasts are estimates and must not be presented as guaranteed sales, especially without communicating uncertainty.
- The assistant is limited to available, verified data and is not a substitute for business decision-making.
- The final database, AI framework, LLM provider, and scheduler have not yet been selected.
- Local data files, models, and API keys must not be committed. `.gitignore` is configured to help prevent accidental inclusion.
