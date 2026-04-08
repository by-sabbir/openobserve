# Docker Compose Guide

This document explains every service defined in [`docker-compose.yml`](docker-compose.yml) and how they wire together.

---

## Quick Start

```bash
# Standalone — everything in one container
docker compose up -d

# HA cluster — full multi-node setup
docker compose --profile ha up -d

# Build from source (uses deploy/build/Dockerfile)
docker compose --profile build up -d --build
```

Default login: `root@example.com` / `Complexpass#123`

---

## Deployment Modes

The compose file uses **profiles** to switch between modes. Services with no profile (or the `standalone` profile) start by default. Services tagged with `ha` only start when you pass `--profile ha`. The `build` profile swaps the pre-built image for a local source build.

```
┌─────────────────────────────────────────────────────────────────┐
│  Standalone (default)                                           │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  openobserve                                              │  │
│  │  (all roles, local disk, SQLite)                          │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  HA mode (--profile ha)                                         │
│                                                                 │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  NATS     │  │  PostgreSQL  │  │  MinIO (S3)              │  │
│  │  :4222    │  │  :5432       │  │  :9000 API / :9001 UI    │  │
│  └────┬─────┘  └──────┬───────┘  └────────────┬─────────────┘  │
│       │               │                       │                 │
│  ┌────┴───────────────┴───────────────────────┴──────────────┐  │
│  │  openobserve-router    (:5086 / :5087)                    │  │
│  │  openobserve-ingester  (:5082 / :5083)                    │  │
│  │  openobserve-querier   (:5084 / :5085)                    │  │
│  │  openobserve-compactor (internal only)                    │  │
│  │  openobserve-alert-manager (internal only)                │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Services

### `openobserve` — Standalone Node

| | |
|---|---|
| **Profile** | `""` (default), `standalone` |
| **Image** | `public.ecr.aws/zinclabs/openobserve:latest` |
| **Ports** | `5080` (HTTP + Web UI), `5081` (gRPC) |
| **Volume** | `openobserve-data` → `/data` |

The simplest deployment. Runs **all roles** (ingester, querier, compactor, alert manager) in a single process. Data is stored on local disk with SQLite as the metadata database. This is what you get when you just run `docker compose up -d`.

**Key environment variables:**

| Variable | Value | Purpose |
|----------|-------|---------|
| `ZO_LOCAL_MODE` | `true` | Enables single-node mode (no external coordination) |
| `ZO_LOCAL_MODE_STORAGE` | `disk` | Store Parquet files on local filesystem |
| `ZO_DATA_DIR` | `/data` | Root directory for all data (WAL, DB, cache, streams) |

---

### `openobserve-build` — Build from Source

| | |
|---|---|
| **Profile** | `build` |
| **Dockerfile** | `deploy/build/Dockerfile` |
| **Ports** | `5080`, `5081` |

Identical to the standalone node, but **builds the binary from source** using the project's multi-stage Dockerfile. The build process:

1. **Stage 1** (`webbuilder`): Installs npm dependencies and builds the Vue frontend
2. **Stage 2** (`builder`): Compiles the Rust binary with `cargo build --release`
3. **Stage 3** (`runtime`): Copies the binary into a minimal Debian image

> **Note:** The first build takes a long time (15–40 min depending on hardware) since it compiles the entire Rust project. Subsequent builds benefit from Docker layer caching.

---

### `nats` — Cluster Coordinator

| | |
|---|---|
| **Profile** | `ha` |
| **Image** | `nats:latest` |
| **Ports** | `4222` (client), `8222` (HTTP monitoring) |
| **Volume** | `nats-data` → `/data` |

[NATS](https://nats.io/) with **JetStream** enabled (`-js` flag) provides two functions:

1. **Cluster coordination** — Node discovery, leader election, and distributed key-value store for metadata synchronization between OpenObserve nodes.
2. **Event bus** — Propagates events like schema changes, config updates, and cache invalidation across all nodes in the cluster.

OpenObserve nodes connect using `ZO_NATS_ADDR=nats://nats:4222`. The `-sd /data` flag enables persistent storage so cluster state survives restarts.

---

### `postgres` — Metadata Database

| | |
|---|---|
| **Profile** | `ha` |
| **Image** | `postgres:17-alpine` |
| **Ports** | `5432` |
| **Volume** | `postgres-data` → `/var/lib/postgresql/data` |

PostgreSQL stores all **metadata** for the cluster:

- Stream schemas and settings
- User accounts, roles, and sessions
- Alert definitions, templates, and destinations
- Dashboard configurations
- Pipeline definitions
- File list (catalog of all Parquet files in object storage)
- Trigger/scheduler state
- Enrichment table metadata

All OpenObserve nodes connect via `ZO_META_POSTGRES_DSN`. The schema is managed automatically via SeaORM migrations on startup.

> In standalone mode, SQLite is used instead and stored inside `ZO_DATA_DIR`.

---

### `openobserve-ingester` — Data Ingestion

| | |
|---|---|
| **Profile** | `ha` |
| **Ports** | `5082` (HTTP), `5083` (gRPC) |
| **Volume** | `ingester-data` → `/data` |
| **Role** | `ZO_NODE_ROLE=ingester` |

Handles all incoming data. The ingestion pipeline:

```
Client data → HTTP/gRPC endpoint
  → Pipeline processing (VRL/JS functions, if configured)
  → Schema detection & evolution
  → Write to WAL (Write-Ahead Log) on local disk
  → Accumulate in MemTable (in-memory)
  → Flush to Parquet files
  → Upload Parquet to MinIO/S3
  → Register files in PostgreSQL catalog
```

Accepts data via:
- **OTLP** (OpenTelemetry): logs, metrics, traces
- **Elasticsearch-compatible**: `_bulk`, `_json`, `_multi`
- **Prometheus Remote Write**
- **Loki Push API**
- **HEC** (Splunk-compatible)

The local volume (`ingester-data`) is used for the WAL and temporary Parquet files before they're uploaded to object storage.

---

### `openobserve-querier` — Search & Query

| | |
|---|---|
| **Profile** | `ha` |
| **Ports** | `5084` (HTTP + Web UI), `5085` (gRPC) |
| **Volume** | `querier-data` → `/data` |
| **Role** | `ZO_NODE_ROLE=querier` |

Handles all search and query requests. This is the node you point your **browser** and **API clients** at. It serves:

- The **Vue.js Web UI** (embedded in the binary)
- **SQL queries** against logs and traces via Apache DataFusion
- **PromQL queries** against metrics
- **Dashboard rendering** and saved views
- **Full-text search** via Tantivy inverted index
- **Distributed search** fan-out to other querier nodes

The query execution flow:
```
Query request
  → SQL/PromQL parsing
  → Partition pruning (time-based + bloom filter)
  → Check disk/memory cache
  → Fetch Parquet files from MinIO/S3 (on cache miss)
  → Execute via Apache DataFusion
  → Return results
```

The local volume is used for disk caching of frequently accessed Parquet files.

---

### `openobserve-router` — Ingestion Load Balancer

| | |
|---|---|
| **Profile** | `ha` |
| **Ports** | `5086` (HTTP), `5087` (gRPC) |
| **Role** | `ZO_NODE_ROLE=router` |

A lightweight routing node that acts as a **gRPC proxy** for OTLP ingestion. When you have multiple ingester nodes, the router distributes incoming telemetry data across them using consistent hashing.

The router only exposes OTLP gRPC services:
- `LogsServiceServer` — OpenTelemetry log ingestion
- `MetricsServiceServer` — OpenTelemetry metrics ingestion
- `TraceServiceServer` — OpenTelemetry trace ingestion

It does **not** store any data locally and does **not** need S3 access. Point your OpenTelemetry collectors at `router:5087` for gRPC or `router:5086` for HTTP.

---

### `openobserve-compactor` — File Compaction

| | |
|---|---|
| **Profile** | `ha` |
| **Ports** | None exposed |
| **Volume** | `compactor-data` → `/data` |
| **Role** | `ZO_NODE_ROLE=compactor` |

A background worker that runs **compaction jobs** on a schedule:

1. **File merging** — Combines many small Parquet files (produced by ingesters) into fewer, larger files for better query performance.
2. **Retention enforcement** — Deletes data older than the configured retention period for each stream.
3. **Flatten compaction** — Processes flattened data structures for optimized querying.
4. **File list dump** — Periodically dumps the Parquet file catalog for consistency.

The compactor reads from and writes to object storage (MinIO/S3). It has no external-facing ports since it operates purely as a background process.

---

### `openobserve-alert-manager` — Alerting & Incidents

| | |
|---|---|
| **Profile** | `ha` |
| **Ports** | None exposed |
| **Volume** | `alert-manager-data` → `/data` |
| **Role** | `ZO_NODE_ROLE=alert_manager` |

Runs the **alert evaluation loop** on a scheduler:

- Evaluates alert rules (SQL and PromQL-based conditions) at configured intervals
- Triggers notifications via configured destinations (Slack, email, webhook, SNS, etc.)
- Manages **incidents** — groups related alert firings
- Runs **anomaly detection** schedulers (Enterprise feature)
- Executes **report generation** (scheduled dashboard snapshots via headless Chrome)
- Handles **pipeline scheduling** (Enterprise feature)

Only one alert manager node should run per cluster (leader election via NATS).

---

### `minio` — Object Storage

| | |
|---|---|
| **Profile** | `ha` |
| **Image** | `minio/minio:latest` |
| **Ports** | `9000` (S3 API), `9001` (MinIO Console UI) |
| **Volume** | `minio-data` → `/data` |

[MinIO](https://min.io/) provides **S3-compatible object storage** for the HA cluster. This is where all Parquet data files are stored permanently.

In production, you'd replace MinIO with actual AWS S3, GCS, or Azure Blob Storage by changing the `ZO_S3_*` environment variables:

```bash
# AWS S3
ZO_S3_SERVER_URL=          # leave empty for real S3
ZO_S3_ACCESS_KEY=AKIA...
ZO_S3_SECRET_KEY=...
ZO_S3_BUCKET_NAME=my-openobserve-bucket
ZO_S3_REGION_NAME=us-east-1
```

MinIO Console is accessible at [http://localhost:9001](http://localhost:9001) with the default credentials (`minioadmin`/`minioadmin`).

---

### `minio-init` — Bucket Initialization

| | |
|---|---|
| **Profile** | `ha` |
| **Image** | `minio/mc:latest` |

A one-shot init container that runs the MinIO client (`mc`) to create the `openobserve` bucket if it doesn't already exist. It exits after completion. This ensures the bucket is ready before any OpenObserve node tries to write data.

---

## Volumes

| Volume | Used By | Contents |
|--------|---------|----------|
| `openobserve-data` | standalone, build | All data (WAL, SQLite DB, Parquet cache, streams) |
| `nats-data` | nats | JetStream state, KV store |
| `postgres-data` | postgres | Metadata database |
| `minio-data` | minio | Parquet files (object storage) |
| `ingester-data` | ingester | WAL, temporary Parquet files before S3 upload |
| `querier-data` | querier | Disk cache of frequently accessed Parquet files |
| `compactor-data` | compactor | Temporary working space for compaction |
| `alert-manager-data` | alert-manager | Local working data |

---

## Environment Variables

### Core Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `ZO_ROOT_USER_EMAIL` | `root@example.com` | Admin login email |
| `ZO_ROOT_USER_PASSWORD` | `Complexpass#123` | Admin login password |
| `RUST_LOG` | `info` | Log level (`debug`, `info`, `warn`, `error`) |
| `ZO_TELEMETRY_ENABLED` | `true` | Send anonymous usage telemetry |

### Networking

| Variable | Default | Description |
|----------|---------|-------------|
| `ZO_HTTP_PORT` | `5080` | Host port for HTTP API + Web UI |
| `ZO_GRPC_PORT` | `5081` | Host port for gRPC |

### HA Mode

| Variable | Default | Description |
|----------|---------|-------------|
| `ZO_LOCAL_MODE` | `true` | `false` enables cluster mode |
| `ZO_NODE_ROLE` | `all` | Node role: `ingester`, `querier`, `compactor`, `router`, `alert_manager` |
| `ZO_CLUSTER_COORDINATOR` | `nats` | Cluster coordination backend |
| `ZO_NATS_ADDR` | — | NATS server address |
| `ZO_META_STORE` | `sqlite` | Metadata store: `sqlite` or `postgres` |
| `ZO_META_POSTGRES_DSN` | — | PostgreSQL connection string |

### Object Storage

| Variable | Default | Description |
|----------|---------|-------------|
| `ZO_S3_SERVER_URL` | `http://minio:9000` | S3 endpoint (leave empty for AWS S3) |
| `ZO_S3_ACCESS_KEY` | `minioadmin` | S3 access key |
| `ZO_S3_SECRET_KEY` | `minioadmin` | S3 secret key |
| `ZO_S3_BUCKET_NAME` | `openobserve` | S3 bucket name |
| `ZO_S3_REGION_NAME` | `us-east-1` | S3 region |

### PostgreSQL

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_DB` | `openobserve` | Database name |
| `POSTGRES_USER` | `openobserve` | Database user |
| `POSTGRES_PASSWORD` | `openobserve-secret` | Database password |
| `POSTGRES_PORT` | `5432` | Host port for PostgreSQL |

---

## Port Map

| Service | HTTP (Host) | gRPC (Host) | Internal HTTP | Internal gRPC |
|---------|:-----------:|:-----------:|:-------------:|:-------------:|
| standalone | 5080 | 5081 | 5080 | 5081 |
| ingester | 5082 | 5083 | 5080 | 5081 |
| querier | 5084 | 5085 | 5080 | 5081 |
| router | 5086 | 5087 | 5080 | 5081 |
| compactor | — | — | 5080 | 5081 |
| alert-manager | — | — | 5080 | 5081 |
| nats | — | — | 4222 | — |
| postgres | — | — | 5432 | — |
| minio | 9000 | — | 9000 | — |
| minio console | 9001 | — | 9001 | — |

> All OpenObserve nodes listen on `5080`/`5081` internally. Different host ports are used to avoid collisions when running multiple nodes on a single machine.

---

## Common Operations

```bash
# View logs from all services
docker compose --profile ha logs -f

# View logs from a specific node
docker compose --profile ha logs -f openobserve-ingester

# Scale ingesters (requires removing container_name first)
docker compose --profile ha up -d --scale openobserve-ingester=3

# Stop everything but keep volumes
docker compose --profile ha down

# Stop everything and delete all data
docker compose --profile ha down -v

# Restart a single service
docker compose --profile ha restart openobserve-querier
```
