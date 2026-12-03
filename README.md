# End-to-End Machine Learning Data Engineering Platform

A reproducible portfolio project demonstrating how to build and operate a machine-learning data pipeline: synthetic source data → validation → feature engineering → model training → prediction-ready artifacts → data/drift monitoring.

> **Portfolio integrity:** this repository generates synthetic data. Any performance figures in the résumé bullets are personal claims and are **not** represented here as measured results. Run the benchmark and tests yourself, then publish only measurements you can reproduce.

## What this project demonstrates

- **Data engineering:** ingestion, schema checks, data quality rules, transformation, feature pipelines and reproducible outputs.
- **ML engineering interface:** train/test split, model training, evaluation, serialized model and feature contract.
- **Operational thinking:** run metadata, structured logs, drift monitoring, failure-on-invalid-data behavior and automated tests.
- **Orchestration:** an Apache Airflow DAG is included as an integration example.
- **Distributed processing:** an optional PySpark implementation is included for larger input volumes.
- **Cloud orchestration:** an Azure Data Factory pipeline template is included as a starting point; configure linked services and credentials in your own Azure subscription before deployment.

## Architecture

```text
Synthetic source generator
          |
          v
data/raw/customers.csv
          |
          v
Ingestion + schema / quality validation
          |
          v
Cleaned dataset (data/processed/)
          |
          v
Feature engineering + feature contract
          |
          +--------------------+
          |                    |
          v                    v
Model training           Drift monitoring
          |                    |
          v                    v
artifacts/model.joblib   reports/drift_report.json
          |
          v
Evaluation + run metadata
```

## Repository layout

```text
.
├── config/
│   └── settings.yaml
├── data/
│   ├── raw/.gitkeep
│   └── processed/.gitkeep
├── dags/
│   └── ml_data_pipeline.py
├── infra/
│   └── adf_pipeline_template.json
├── reports/.gitkeep
├── artifacts/.gitkeep
├── src/ml_pipeline/
│   ├── __init__.py
│   ├── generate_data.py
│   ├── validation.py
│   ├── features.py
│   ├── train.py
│   ├── monitor.py
│   ├── pipeline.py
│   └── spark_transform.py
├── tests/
│   ├── test_validation.py
│   └── test_features.py
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── requirements.txt
└── .github/workflows/ci.yml
```

## Run locally (recommended first run)

Requirements: Docker Desktop + Docker Compose, or Python 3.11+.

### Option A — Docker

```bash
docker compose build
docker compose run --rm pipeline
```

The pipeline creates:
- `data/raw/customers.csv`
- `data/processed/features.csv`
- `artifacts/model.joblib`
- `reports/metrics.json`
- `reports/drift_report.json`
- `reports/run_metadata.json`

### Option B — Python virtual environment

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
pip install -e .
python -m ml_pipeline.pipeline
pytest -q
```

## Pipeline stages

1. **Generate source data:** deterministic synthetic customer churn-like data with a configurable seed.
2. **Validate:** required columns, nulls, duplicate identifiers, numeric ranges and target values. Invalid input fails fast.
3. **Engineer features:** derive tenure bands and usage ratios; encode categorical columns; persist the exact feature column contract.
4. **Train and evaluate:** stratified split, preprocessing pipeline, Random Forest classifier and standard classification metrics.
5. **Monitor:** compare current feature distributions with a reference sample using Population Stability Index (PSI). PSI is a practical alert signal, not proof of model degradation.
6. **Record run metadata:** timestamp, row count, feature count and evaluation metrics.

## Quality and testing

```bash
pytest -q
```

The tests cover schema/data-quality failures and deterministic feature engineering. The GitHub Actions workflow runs tests on pushes and pull requests.

## Airflow

`dags/ml_data_pipeline.py` shows a three-task orchestration pattern. It expects the project package and dependencies to be installed in the Airflow worker environment. For a production deployment, use a pinned Airflow image, a secrets backend, remote artifact storage, retries, alerting and idempotent task boundaries.

## PySpark

`src/ml_pipeline/spark_transform.py` provides an optional distributed transformation example. Install the `spark` extra (`pip install -e ".[spark]"`) and run it with a Spark installation:

```bash
spark-submit src/ml_pipeline/spark_transform.py \
  --input data/raw/customers.csv \
  --output data/processed/spark_features
```

The main Docker quick-start deliberately uses the lightweight pandas path so it is easy to reproduce on a laptop.

## Azure Data Factory

`infra/adf_pipeline_template.json` is a **template**, not a deploy-ready Azure resource. In Azure Data Factory Studio:
1. Create and configure linked services for your storage and compute.
2. Replace all `REPLACE_*` placeholders.
3. Configure dataset paths and authentication using managed identity where possible.
4. Validate, debug and publish in a non-production resource group first.

Never commit account keys, passwords, SAS tokens or other secrets.

## Benchmarking honestly

To investigate throughput, run the same transformation on increasing row counts and record:
- input rows and file size
- wall-clock duration
- machine CPU/RAM and Python/Spark versions
- number of runs and median duration

Do not claim a 5× speedup unless you compare a defined baseline and optimized implementation under the same conditions. Likewise, do not copy the résumé percentages into this README as project outcomes unless your own experiments support them.

## Production hardening roadmap

- Store raw and curated data in object storage with partitioning and retention policies.
- Add a data catalog, schema-version compatibility and lineage.
- Add unit, integration, contract and end-to-end tests.
- Add model registry, model validation gates and rollback.
- Persist monitoring history and alert on sustained drift.
- Use secrets management, least-privilege identity, encryption and audit logs.
- Add backfills, late-arriving data handling, retries and dead-letter/quarantine paths.
- Deploy infrastructure through Terraform/Bicep and promote dev → staging → production.

## Suggested GitHub repository description

`End-to-end ML data engineering pipeline with data validation, feature engineering, model training, drift monitoring, Airflow orchestration, optional PySpark and Azure Data Factory template.`

## Suggested LinkedIn/GitHub project summary

Built a reproducible machine-learning data pipeline that generates source data, validates data quality, engineers features, trains and evaluates a model, and monitors feature drift. Included automated tests, Docker-based execution, an Airflow DAG example, optional PySpark processing and an Azure Data Factory template. Synthetic data is used so the workflow can be reproduced without access to private customer data.
