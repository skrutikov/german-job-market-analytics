# Job Market

![Find Jobs UI](docs/images/find-jobs-ui.png)

Job Market is an end-to-end data-engineering project for collecting, processing, searching, and analysing job advertisements from the Bundesagentur für Arbeit.

The project implements a scheduled ETL pipeline that stores raw source data, transforms and enriches job advertisements, loads them into PostgreSQL, and maintains an Elasticsearch index for full-text search. A FastAPI backend exposes the processed data to a Dash frontend for job search, geographic exploration, and statistical analysis.

The application stack runs locally through Docker Compose. Airflow orchestrates the daily ingestion workflow, while Prometheus, Pushgateway, Grafana, and Alertmanager provide operational monitoring. The repository also includes Terraform and Ansible configuration to provision a Proxmox VM and install a single-node k3s cluster; Kubernetes application deployment is a separate stage.

## Features

- Collection of job advertisements from the Bundesagentur für Arbeit API
- Timestamped preservation of raw source data
- ETL pipeline with transformation, geocoding, and job classification
- PostgreSQL storage with update and freshness tracking
- Elasticsearch full-text search with relevance ranking
- FastAPI REST API with Swagger documentation
- Dash frontend with search, job details, maps, and statistics
- Daily orchestration with Apache Airflow
- Docker Compose deployment
- Nginx reverse proxy as the single application entry point
- Monitoring with Prometheus, Pushgateway, Grafana, and Alertmanager

## Architecture

![Project Overview](docs/images/project-overview.png)

The data pipeline retrieves advertisements from the Bundesagentur für Arbeit, stores timestamped raw responses, transforms and enriches the records, and loads them into PostgreSQL. PostgreSQL is the authoritative data store. Elasticsearch contains a rebuildable search representation used for full-text queries.

FastAPI provides the application API, which is consumed by the Dash frontend. Nginx is the browser-facing application gateway: `/` is proxied to Dash and `/api/` to FastAPI, so the backend and frontend containers do not publish their ports directly to the host. The recurring ETL workflow is orchestrated by Airflow. Prometheus collects application and ETL metrics, which are visualised in Grafana.

### Docker Compose deployment

![Docker Compose deployment architecture](docs/images/docker-deployment.png)

The diagram shows the container topology, internal service ports, Nginx request routing, Airflow's scheduled ETL workflow, and the flow of metrics between the application and the monitoring services. For the Kubernetes-based deployment, see the [deployment guide](deployment/README.md).

## Technology Stack

| Area | Technology |
|---|---|
| Data source | Bundesagentur für Arbeit API |
| ETL | Python, pandas |
| Database | PostgreSQL, SQLAlchemy |
| Search | Elasticsearch |
| Backend | FastAPI, Pydantic |
| Frontend | Dash, Folium |
| Orchestration | Apache Airflow |
| Deployment | Docker, Docker Compose |
| Reverse proxy | Nginx |
| Monitoring | Prometheus, Pushgateway, Grafana, Alertmanager |

## Project Folder Structure

```text
.
├── airflow/          Airflow DAG and container configuration
├── data/             Generated raw and processed data
├── grafana/          Grafana dashboards and provisioning
├── deployment/       Proxmox, Terraform, Ansible, Kubernetes, GitOps, operations
│   ├── terraform/
│   ├── ansible/
│   ├── kubernetes/
│   ├── argocd/
│   ├── nginx/       Nginx reverse-proxy configuration
│   ├── dr/
│   └── scripts/
├── prometheus/       Prometheus and Alertmanager configuration
├── src/
│   └── job_market/
│       ├── backend/       FastAPI backend
│       ├── frontend/      Dash frontend
│       ├── etl/           ETL, database access, enrichment and classification
│       ├── elasticsearch/
│       ├── monitoring/
│       └── config/
├── tests/
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

## Infrastructure deployment

See the [deployment guide](deployment/README.md) for architecture, automated Proxmox/k3s provisioning, GitOps, monitoring, security and operations. For advanced procedures, see [Dev-to-production promotion](docs/dev-to-prod-promotion.md) and [Disaster recovery](docs/disaster-recovery.md).

For an infrastructure-only Ubuntu k3s VM, see [application bootstrap](deployment/README.md#deploying-development-and-production) and [Airflow initialization](deployment/README.md#initializing-airflow-and-etl). Ordinary deployments bootstrap the application automatically.

After deployment, run `./deployment/scripts/open_access_to_vm.sh dev start` from the workstation to open private browser access. Stop it with `./deployment/scripts/open_access_to_vm.sh dev stop`. See [application access](deployment/README.md#accessing-the-application).

## Usage

> **Note:** Every command in this section is assumed to be run from the project root directory.

### Populate or update the job database

Run:

```sh
./docker_update_data.sh --keyword "Data Engineer" --keyword "Data Analyst" --keyword "AI Engineer"
```

You can replace these search terms or add more --keyword arguments. If no `--keyword` arguments are provided, the default search terms configured in `src/job_market/config/settings.py` are used.

> **Note:** You can alternatively use `./docker_update_data.sh --simulate` to reset and populate the database with predefined sample data, for example if the Bundesagentur für Arbeit API is unavailable.

### Start the application with Docker

Start the application:

```sh
./docker_start.sh
```

### Open in your browser

**Swagger (Backend, via Nginx):** http://127.0.0.1/api/docs

**Dash (Frontend, via Nginx):** http://127.0.0.1

**Airflow:** http://127.0.0.1:8080

**Prometheus:** http://127.0.0.1:9090

**Prometheus-Alertmanager:** http://127.0.0.1:9093

**Grafana:** http://127.0.0.1:3000

### Reverse Proxy

In the Docker deployment, Nginx is the only host-published entry point for the application itself:

- `/` proxies to the Dash frontend.
- `/api/` proxies to FastAPI.
- FastAPI and Dash are reachable only through the internal Docker network.
- API traffic is rate-limited per client IP.
- Nginx adds basic browser security headers and hides its version.
- Administrative services such as Airflow, Prometheus, Grafana, Elasticsearch, and Alertmanager remain bound to localhost rather than being routed through the public application gateway.

This is reverse-proxy hardening, not user authentication or TLS termination. Authentication and HTTPS can be added later without changing the backend/frontend container topology.

### Local Development

#### Setup Python

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

The editable install exposes the `job_market` package from the `src/` directory while keeping the source tree as the code being executed.

> **Note:** If on Windows, run `.venv\Scripts\Activate.ps1` instead of `source .venv\bin\activate`.

#### Start PostgreSQL

> **Note:** Make sure no other containers from this project (aside from PostgreSQL) are running. If necessary, stop the full Docker deployment with `docker compose down` before running the next command.

```sh
docker compose up -d postgres
```

#### Start the backend API

```sh
python -m uvicorn job_market.backend.main:api --reload
```

#### Start the Dash frontend

```sh
python -m job_market.frontend.app
```

## Report

[Project report](docs/job-market-report.pdf)


---

> Project is based on the [Cookiecutter Data Science project template](https://drivendata.github.io/cookiecutter-data-science/). #cookiecutterdatascience
