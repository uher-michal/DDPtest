[README.md](https://github.com/user-attachments/files/29615892/README.md)
# PostgreSQL Data Warehouse Platform

Enterprise-ready **Docker-based PostgreSQL Data Warehouse** platform
designed for small and medium analytical environments.

## Features

-   PostgreSQL 16
-   Docker Compose deployment
-   Layered Data Warehouse architecture
-   ETL-ready (Python / R / SQL)
-   REST API (FastAPI)
-   Role-based security
-   Audit-friendly logging
-   Backup ready
-   Monitoring ready

------------------------------------------------------------------------

# Architecture

``` text
                Source Systems
         CSV / API / SQL / Files
                    │
                    ▼
              ETL Pipelines
            (Python / R / SQL)
                    │
                    ▼
┌────────────────────────────────────────────┐
│              PostgreSQL DWH                │
│                                            │
│ landing                                    │
│    ↓                                       │
│ staging                                    │
│    ↓                                       │
│ core                                       │
│    ↓                                       │
│ mart                                       │
│    ↓                                       │
│ api                                        │
│                                            │
│ metadata                                   │
│ audit                                      │
│ sandbox                                    │
└────────────────────────────────────────────┘
           │                     │
           ▼                     ▼
     Analysts               REST API
```

## Repository Structure

``` text
.
├── docker-compose.yml
├── .env
├── README.md
├── config/
├── init/
├── api/
├── etl/
├── backup/
├── data/
├── logs/
├── prometheus/
└── grafana/
```

## Data Warehouse Layers

  Schema     Purpose
  ---------- --------------------------------
  landing    Raw imported data
  staging    Validation and transformation
  core       Integrated warehouse model
  mart       Analytics and reporting
  api        Views exposed through REST API
  metadata   Technical metadata
  audit      Audit and ETL logs
  sandbox    Analyst workspace

## User Roles

  Role               Description
  ------------------ ------------------------
  postgres           PostgreSQL superuser
  dwh_admin          Platform administrator
  dwh_etl            ETL processes
  dwh_api            REST API
  dwh_analyst_read   Read-only analysts
  dwh_auditor        Audit access

## Quick Start

### Clone

``` bash
git clone https://github.com/your-org/postgresql-dwh.git
cd postgresql-dwh
```

### Configure

``` bash
cp .env.example .env
```

Edit passwords.

### Start

``` bash
docker compose up -d --build
```

### Verify

``` bash
docker ps
```

## Services

  Service      URL
  ------------ ----------------------------
  PostgreSQL   localhost:5432
  pgAdmin      http://localhost:5050
  API          http://localhost:8080
  Swagger      http://localhost:8080/docs

## Logging

The platform logs:

-   User login/logout
-   DDL changes
-   Permission changes
-   ETL executions
-   API requests
-   Errors
-   Long-running queries

It intentionally does **not** log every SELECT statement.

## Backups

Current implementation:

-   pg_dump

Recommended production deployment:

-   pgBackRest
-   WAL archive
-   Point-in-time recovery (PITR)

## Security

-   SCRAM authentication
-   Principle of least privilege
-   Schema isolation
-   Read-only analyst role
-   Read-only API role

## Recommended Workflow

``` text
Import
  ↓
Landing
  ↓
Validation
  ↓
Staging
  ↓
Core
  ↓
Mart
  ↓
API
```

## Technology Stack

  Component        Version
  ---------------- -----------
  Ubuntu           22.04 LTS
  PostgreSQL       16
  Docker           Latest
  Docker Compose   v2
  Python           3.12
  FastAPI          Latest

## Roadmap

-   pgBackRest
-   Prometheus
-   Grafana
-   pgAudit
-   TLS
-   Airflow
-   dbt
-   Vault
-   Streaming Replication

## License

MIT
