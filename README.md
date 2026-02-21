# Airflow Lab 1 — Wine Dataset Clustering DAG

This repository contains a small Apache Airflow DAG that demonstrates a simple machine learning workflow:

- Load the Wine dataset
- Preprocess data using MinMax scaling
- Train KMeans models across a range of K values to compute SSE (inertia) and determine the elbow point
- Save scaler and model artifacts under `dags/model/` within the Docker-based Airflow environment

The pipeline uses a JSON-safe XCom pattern (base64-encoded pickled payloads) to allow complex Python objects to be passed between `PythonOperator` tasks.

---

## Project Structure

```
dags/
  airflow.py        # DAG definition and task wiring
  src/
    lab.py          # Load, preprocess, train, and predict functions
  model/            # Runtime artifacts (created during execution)

config/
  airflow.cfg       # Local Airflow configuration
```

### Directory Overview

- `dags/` — Airflow DAG definition and helper code
- `dags/src/` — Python implementations for DAG tasks
- `dags/model/` — Output location for scaler and model artifacts created during runtime
- `config/airflow.cfg` — Airflow configuration used for local development

---

## Setup (macOS / zsh)

### 1. Install Docker

This project runs Airflow using Docker Compose.

Docker installation guide:  
https://docs.docker.com/engine/install/

---

### 2. Create a Python Virtual Environment (Recommended)

From the repository root:

```bash
python3 -m venv mlops-airflow-lab1
source mlops-airflow-lab1/bin/activate
```

---

### 3. Install Python Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

### 4. Start Airflow Using Docker Compose

```bash
docker compose up -d
```

Wait until the Airflow webserver and scheduler are fully initialized.

---

## Running the Pipeline via Airflow

### Access Airflow Web UI

Open:

http://localhost:8080

Credentials:

- Username: `airflow2`
- Password: `airflow2`

---

### DAG Name

`wine_dataset_clustering_airflow`

---

### Running the DAG

1. Locate `wine_dataset_clustering_airflow` in the DAGs list.
2. Enable or trigger the DAG.
3. Open Graph View or Tree View to inspect task execution.
4. Click individual task instances to view logs.

Tasks included in the workflow:

- `load_data_task`
- `data_preprocessing_task`
- `build_save_model_task`
- `load_model_task`

Logs and task outputs are available through **View Log** in the Airflow UI.

---

## Shutdown

After the pipeline completes:

```bash
docker compose down
```

This command stops and removes the containers started by Docker Compose.
