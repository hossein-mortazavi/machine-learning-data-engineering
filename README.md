# Machine Learning Data Engineering Pipeline

An end-to-end Machine Learning Data Engineering project focused on building reliable data pipelines for machine learning workflows.

This project demonstrates how raw data can be ingested, validated, transformed, and prepared for machine learning model training. It also includes data quality checks, model evaluation, pipeline monitoring, and data drift detection.

## Project Overview

Machine learning models depend on reliable and high-quality data. Incorrect, incomplete, or changing data can negatively affect model performance and pipeline reliability.

This project demonstrates a structured workflow to address these challenges through:

- Automated data generation and ingestion
- Data validation and quality checks
- Data transformation and feature engineering
- Machine learning model training and evaluation
- Data drift monitoring using Population Stability Index (PSI)
- Pipeline metadata and reporting

**Note:** This project uses synthetic data for demonstration and portfolio purposes. It does not represent a production deployment or verified business results.

## Architecture

```text
Synthetic Data Sources
        |
        v
Data Ingestion
        |
        v
Data Validation
        |
        v
Data Transformation
        |
        v
Feature Engineering
        |
        v
ML Model Training
        |
        v
Model Evaluation
        |
        v
Data Drift Monitoring
        |
        v
Reports & Artifacts
```

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Data Processing | Pandas, Apache Spark, PySpark |
| Machine Learning | Scikit-learn |
| Data Engineering | ETL, Data Validation, Feature Engineering |
| Orchestration | Apache Airflow |
| Cloud Template | Azure Data Factory |
| Containerization | Docker, Docker Compose |
| Testing | Pytest |
| CI/CD | GitHub Actions |
| Monitoring | Data Quality Checks, PSI Drift Detection |

## Project Structure

```text
ml-data-engineering-portfolio/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── artifacts/
│   └── model.joblib
│
├── config/
│   └── settings.yaml
│
├── data/
│   ├── raw/
│   │   └── customers.csv
│   └── processed/
│       └── features.csv
│
├── dags/
│   └── ml_data_pipeline.py
│
├── infra/
│   └── adf_pipeline_template.json
│
├── reports/
│   ├── metrics.json
│   ├── drift_report.json
│   └── run_metadata.json
│
├── src/
│   └── ml_pipeline/
│       ├── generate_data.py
│       ├── validation.py
│       ├── features.py
│       ├── train.py
│       ├── monitor.py
│       ├── pipeline.py
│       └── spark_transform.py
│
├── tests/
│   ├── test_validation.py
│   └── test_features.py
│
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── pyproject.toml
└── requirements.txt
```

## Pipeline Workflow

### 1. Data Generation and Ingestion

Generate synthetic customer data to simulate a real-world data source.

The generated data is used as the input for the data engineering pipeline.

### 2. Data Validation

Validate incoming data before processing.

The validation process includes:

- Checking required columns
- Detecting missing values
- Identifying invalid records
- Checking data types
- Validating data quality rules

### 3. Data Transformation

Clean and transform raw data into a structured format suitable for machine learning.

### 4. Feature Engineering

Create relevant features from the processed dataset to prepare the data for model training.

### 5. Model Training and Evaluation

Train a machine learning model using Scikit-learn.

Evaluate model performance using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC AUC

Actual evaluation results are stored in `reports/metrics.json`.

### 6. Data Drift Monitoring

Monitor changes in feature distributions using Population Stability Index (PSI).

The drift report helps identify potential changes between reference and current data distributions.

The results are stored in `reports/drift_report.json`.

## Generated Outputs

After running the pipeline, the following files are generated:

| File | Description |
|---|---|
| `data/processed/features.csv` | Processed dataset with engineered features |
| `artifacts/model.joblib` | Trained machine learning model |
| `reports/metrics.json` | Model evaluation metrics |
| `reports/drift_report.json` | Feature drift monitoring results |
| `reports/run_metadata.json` | Pipeline execution metadata |

## Installation and Execution

### Prerequisites

- Python 3.10 or later
- pip
- Git

Docker is optional if you want to run the project using containers.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

cd YOUR_REPOSITORY
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
pip install -e .
```

### 4. Run the Pipeline

```bash
python -m ml_pipeline.pipeline
```

After successful execution, check the `data/processed/`, `artifacts/`, and `reports/` directories for generated outputs.

## Run with Docker

Build and run the pipeline:

```bash
docker compose run --rm pipeline
```

Make sure Docker Desktop or Docker Engine is running before executing the command.

## Testing

Run the automated tests:

```bash
pytest
```

The tests cover data validation and feature engineering components.

## Additional Components

**Apache Airflow**

An example DAG is provided in `dags/ml_data_pipeline.py` to demonstrate workflow orchestration.

**Apache Spark / PySpark**

An optional Spark transformation example is included in `src/ml_pipeline/spark_transform.py`.

**Azure Data Factory**

A pipeline template is provided in `infra/adf_pipeline_template.json` as a starting point for cloud orchestration.

These components are examples and templates; they should not be considered deployed or production-verified integrations.

## Project Goals

This project demonstrates practical knowledge of:

- Building automated ETL pipelines
- Data ingestion and transformation
- Data quality and validation
- Feature engineering
- Machine learning data preparation
- Model training and evaluation
- Data drift monitoring
- Workflow orchestration
- Docker-based execution
- Automated testing and CI workflows

## Project Status

This repository is a portfolio project and a practical demonstration of Machine Learning Data Engineering concepts.

The data is synthetic, and the included integrations and templates have different levels of implementation. Review the individual components and execution results before treating them as production-ready.

---

**Author:** Hossein Mortazavi

**Focus:** Data Engineering · Python Engineering · Machine Learning Data Pipelines
