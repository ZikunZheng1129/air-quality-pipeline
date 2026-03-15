# US PM2.5 Air Quality Data Pipeline

An end-to-end data engineering project that ingests PM2.5 air quality observations from the OpenAQ API, stores curated records in PostgreSQL via Supabase, and serves an interactive Streamlit dashboard for monitoring spatial and temporal pollution patterns across the United States.

This project was built to demonstrate a practical analytics pipeline that combines automated ingestion, cloud-backed storage, and lightweight visualization in a reproducible workflow. It focuses on **PM2.5** because fine particulate matter is one of the most health-relevant air pollutants: its particles are small enough to penetrate deep into the lungs and bloodstream, and long-term exposure is strongly associated with respiratory and cardiovascular risk.

---

## Overview

The pipeline supports both **historical backfill** and **scheduled incremental ingestion** of PM2.5 measurements. It is designed around a simple but production-oriented architecture:

- **OpenAQ API** for source air quality observations
- **Apache Airflow** for orchestration and scheduling
- **PostgreSQL (Supabase)** for centralized storage
- **Streamlit** for interactive exploration and monitoring

The current version prioritizes **PM2.5-only ingestion**, location-based fetching, duplicate-safe database writes, and a dashboard optimized for filtering by date and monitoring site.

---

## Architecture

```text
┌─────────────────┐
│   OpenAQ API    │  ← Source air quality observations
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│  Apache Airflow │  ← Scheduled orchestration
│   (Scheduler)   │     • Daily ingestion
└────────┬────────┘     • PM2.5 filtering
         │              • Incremental updates
         ↓
┌─────────────────┐
│   PostgreSQL    │  ← Centralized storage
│   (Supabase)    │     • Clean sensor-level records
└────────┬────────┘     • Duplicate-safe inserts
         │
         ↓
┌─────────────────┐
│   Streamlit     │  ← Interactive dashboard
│   Dashboard     │     • Map visualization
└─────────────────┘     • Filters and summary metrics
```

---

## Core Components

### 1. Data Ingestion

The project supports two ingestion paths:

- **Manual historical fetch**  
  `src/fetch_data/main.py`  
  Used for initial backfill or one-time refreshes.

- **Automated Airflow pipeline**  
  Used for scheduled daily ingestion and incremental updates.

### 2. Data Storage

Air quality measurements are stored in PostgreSQL in a single primary table:

- `sensor_data` — PM2.5 observations with timestamps, summary statistics, and coordinates

### 3. Dashboard

The Streamlit application provides:

- geospatial visualization of PM2.5 measurements
- date range and location-level filtering
- high-level summary metrics
- monitoring site exploration

---

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Python 3.11+
- OpenAQ API key
- Supabase account

---

### 1. Clone the Repository

```bash
git clone https://github.com/ZikunZheng1129/air-quality-pipeline.git
cd air-quality-pipeline
```

---

### 2. Set Up the Supabase Database

#### Create a Supabase project

1. Create a project in Supabase.
2. Wait for the database instance to finish provisioning.
3. Open the project dashboard.

#### Get the connection details

From `Connect` → `Connection String` → `Session Pooler`, record:

- `Host`
- `Port`
- `Database name`
- `User`
- `Password`

#### Create the schema

In the Supabase SQL Editor, run the contents of:

```text
init_db/01_create_tables.sql
```

---

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```bash
# OpenAQ
OPENAQ_API_KEY=your_openaq_api_key_here
OPENAQ_DEFAULT_START_DATE=2024-01-01T00:00:00Z

# PostgreSQL / Supabase
POSTGRES_HOST=db.xxxxxxxxxxxxx.supabase.com
POSTGRES_PORT=5432
POSTGRES_DB=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_database_password_here
POSTGRES_SSLMODE=require

# pgAdmin
PGADMIN_EMAIL=admin@airquality.com
PGADMIN_PASSWORD=admin
```

#### OpenAQ API key

You can create a free key by registering on OpenAQ and generating credentials from your account settings.

---

### 4. Create a Python Environment

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

On Windows:

```bash
venv\Scripts\activate
```

---

### 5. Run the Initial Historical Fetch

Before launching the full stack, load an initial batch of data:

```bash
source venv/bin/activate
python src/fetch_data/main.py
```

This script:

- loads the configured US location list
- identifies PM2.5 sensors only
- fetches historical measurements
- writes records into PostgreSQL

---

### 6. Start the Services

```bash
docker compose up -d
docker compose ps
```

Expected services:

- `airflow_scheduler`
- `airflow_webserver`
- `streamlit_frontend`
- `pgadmin_airquality` (optional)

---

### 7. Access the Applications

#### Streamlit Dashboard

- URL: `http://localhost:8501`

#### Airflow Web UI

- URL: `http://localhost:8080`
- Username: `admin`
- Password: `admin`

#### pgAdmin

- URL: `http://localhost:5050`
- Email: `admin@airquality.com`
- Password: `admin`

---

## Data Pipeline Design

### Data Sources

The pipeline relies on US monitoring locations defined in:

- `src/frontend/sensor_locations/states_codes.csv`
- `src/frontend/sensor_locations/openaq_us_locations_enriched.csv`

These files provide the location IDs, names, and coordinates used during ingestion and dashboard display.

### Fetching Strategy

The ingestion logic follows a location-based workflow:

1. iterate through configured monitoring locations
2. retrieve sensors for each location
3. filter to **PM2.5** sensors only
4. fetch measurement records
5. enrich records with location coordinates
6. write cleaned rows into PostgreSQL

This design keeps the ingestion logic transparent and makes the dashboard easier to maintain.

---

## Database Schema

Primary table:

```sql
CREATE TABLE sensor_data (
    id SERIAL PRIMARY KEY,
    sensor_id INTEGER NOT NULL,
    parameter VARCHAR(50) NOT NULL,
    datetime_utc TIMESTAMP NOT NULL,
    datetime_local TIMESTAMP NOT NULL,
    value NUMERIC,
    units VARCHAR(20),
    coverage_percent NUMERIC,
    min NUMERIC,
    max NUMERIC,
    median NUMERIC,
    latitude NUMERIC,
    longitude NUMERIC,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(sensor_id, parameter, datetime_utc)
);
```

### Notes

- `parameter` is expected to be `pm25` in this project
- duplicate writes are prevented using the unique constraint
- coordinates are attached for downstream geospatial visualization

---

## Airflow Orchestration

### DAG

- **DAG name:** `supabase_init_pipeline`
- **Schedule:** daily at midnight UTC
- **Catchup:** disabled

### Main tasks

1. `test_postgres_connection`
2. `create_tables`
3. `prepare_location_list`
4. `fetch_location_data`
5. `write_sensor_data`

This workflow allows the project to support automated refreshes after the initial historical backfill.

---

## Dashboard Features

### Visualization

The Streamlit dashboard includes:

- interactive PM2.5 map display
- location-based filtering
- date range filtering
- summary KPIs for selected records

### PM2.5 Severity Bands

The dashboard uses intuitive PM2.5 ranges for interpretability:

- **0–12 µg/m³** — Good
- **12–35 µg/m³** — Moderate
- **35–55 µg/m³** — Unhealthy for Sensitive Groups
- **55–150 µg/m³** — Unhealthy
- **150+ µg/m³** — Very Unhealthy

### Key Metrics

- number of active monitoring locations
- average PM2.5 concentration
- peak PM2.5 concentration
- total records in the filtered view

---

## Project Structure

```text
air-quality-pipeline/
├── airflow/
│   └── dags/
│       ├── dag_us_api.py
│       └── modules/
│           └── aq_utils.py
├── src/
│   ├── fetch_data/
│   │   ├── main.py
│   │   └── fetch_data_modules/
│   │       └── fetch_data_to_db.py
│   └── frontend/
│       ├── app.py
│       ├── utils/
│       │   └── db_loader.py
│       └── sensor_locations/
│           ├── states_codes.csv
│           └── openaq_us_locations_enriched.csv
├── init_db/
│   └── 01_create_tables.sql
├── docker-compose.yaml
├── requirements.txt
├── .env
└── README.md
```

---

## Maintenance and Troubleshooting

### View Logs

```bash
docker logs airflow_scheduler
docker logs airflow_webserver
docker logs streamlit_frontend
```

### Restart Services

```bash
docker compose down
docker compose up -d
```

### Remove Volumes and Start Fresh

```bash
docker compose down -v
docker compose up -d
```

### Clear the Database and Re-ingest

```bash
source venv/bin/activate
python clear_database.py
python src/fetch_data/main.py
```

### Common Issues

#### No PM2.5 data in PostgreSQL

Run:

```bash
python src/fetch_data/main.py
```

#### Airflow DAG not visible

Check scheduler logs for import or dependency errors:

```bash
docker logs airflow_scheduler
```

#### Dashboard map shows no points

Verify coordinates exist in the database:

```sql
SELECT COUNT(*) FROM sensor_data WHERE latitude IS NOT NULL;
```

#### Containers keep restarting

Check whether ports `8080`, `8501`, or `5050` are already in use on your machine.

---

## Design Notes

- This project currently focuses on **PM2.5 only**
- inserts are **idempotent** at the sensor/timestamp level
- historical fetch and scheduled refresh are intentionally separated
- the current architecture is lightweight, reproducible, and suitable for portfolio demonstration or extension into a larger environmental monitoring platform

---

## Future Improvements

Potential extensions include:

- support for additional pollutants such as PM10, ozone, or NO2
- data quality validation and anomaly checks
- richer time-series analytics and trend summaries
- deployment to a cloud-hosted environment
- alerting for threshold exceedance events