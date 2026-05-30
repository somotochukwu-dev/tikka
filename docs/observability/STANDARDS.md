# Observability Standards

## Metric Naming Conventions

### Namespace

All Tikka metrics follow the pattern:

```
tikka_<service>_<name>_<unit>
```

- **service**: One of `backend`, `indexer`, `oracle`, or `db` (cross-cutting).
- **name**: snake_case description of what is being measured.
- **unit** (optional): `_total` for counters, `_seconds` for durations, `_bytes` for memory, `_stroops` for fee amounts.

### Metric Types

| Type      | Suffix       | Example                                |
| --------- | ------------ | -------------------------------------- |
| Counter   | `_total`     | `tikka_indexer_events_processed_total` |
| Gauge     | *(descriptive)* | `tikka_indexer_lag_ledgers`         |
| Histogram | `_seconds`   | `tikka_indexer_poll_duration_seconds`  |
| Histogram | `_bytes`     | `tikka_indexer_memory_usage_bytes`     |

### Approved Metric Names

#### Cross-Service (`tikka_db_*`)

| Metric                              | Type      | Labels      | Description                    |
| ----------------------------------- | --------- | ----------- | ------------------------------ |
| `tikka_db_query_duration_seconds`   | Histogram | `query_hash`| DB query latency               |
| `tikka_db_slow_query_total`         | Counter   | `query_hash`| Slow query count (> threshold) |

#### Indexer (`tikka_indexer_*`)

| Metric                                  | Type      | Labels            | Description                              |
| --------------------------------------- | --------- | ----------------- | ---------------------------------------- |
| `tikka_indexer_events_processed_total`  | Counter   | `event_type`      | Events processed by type                 |
| `tikka_indexer_errors_total`            | Counter   | *(none)*          | Processing errors                        |
| `tikka_indexer_reorg_detected_total`    | Counter   | *(none)*          | Ledger reorgs detected                   |
| `tikka_indexer_lag_ledgers`             | Gauge     | *(none)*          | Current ledger lag                       |
| `tikka_indexer_poll_duration_seconds`   | Histogram | *(none)*          | Ledger poll cycle duration               |
| `tikka_indexer_memory_usage_bytes`      | Gauge     | *(none)*          | Heap usage                               |

#### Oracle (`tikka_oracle_*`)

| Metric                                | Type      | Labels                          | Description                            |
| ------------------------------------- | --------- | ------------------------------- | -------------------------------------- |
| `tikka_oracle_estimated_fee_stroops`  | Gauge     | `network`, `method`             | Estimated next-submission fee (stroops)|
| `tikka_oracle_actual_fee_total_stroops`| Counter  | `network`, `method`             | Total fees paid (stroops)              |
| `tikka_oracle_submission_outcome_total`| Counter  | `outcome`, `network`, `method`  | Submission results by outcome          |
| `tikka_oracle_memory_usage_bytes`     | Gauge     | *(none)*                        | Heap usage                             |

#### Backend (`tikka_backend_*`)

_Migration target — currently uses in-process counters (see Endpoint Map below). New backend metrics must follow this schema._

| Metric                                | Type      | Labels            | Description                    |
| ------------------------------------- | --------- | ----------------- | ------------------------------ |
| `tikka_backend_metadata_cache_hits_total` | Counter | *(none)*      | Metadata cache hits            |
| `tikka_backend_http_request_duration_seconds` | Histogram | `method`, `path`, `status_code` | HTTP request latency |

#### Shared / Standard (`tikka_*`)

| Metric                                | Type      | Labels            | Description                    |
| ------------------------------------- | --------- | ----------------- | ------------------------------ |
| `tikka_memory_usage_bytes`           | Gauge     | `service`         | Heap usage per service         |

## Log Field Taxonomy

All structured log fields use **camelCase** keys. The following table defines the canonical set that every service MUST use when logging the corresponding entity.

| Field            | Type     | Applies To                           | Description                              |
| ---------------- | -------- | ------------------------------------ | ---------------------------------------- |
| `requestId`      | `string` | All (HTTP / background)              | Unique request correlation ID            |
| `raffleId`       | `number` | Raffle operations                    | Raffle entity primary key                |
| `txHash`         | `string` | Blockchain transactions              | Stellar transaction hash                 |
| `ledger`         | `number` | Ledger/block operations              | Stellar ledger sequence number           |
| `jobId`          | `string` | Oracle queue/rescue                  | Randomness job unique ID                 |
| `eventType`      | `string` | Event processing                     | Event type discriminator                 |
| `network`        | `string` | Oracle / multi-network               | Stellar network passphrase               |
| `outcome`        | `string` | Transaction / job results            | Terminal status of operation             |
| `method`         | `string` | Oracle submisssion                   | Cryptographic method (VRF/PRNG)          |
| `queryHash`      | `string` | Database operations                  | Hash of normalized query for grouping    |
| `durationMs`     | `number` | All operations                       | Elapsed time in milliseconds             |
| `statusCode`     | `number` | HTTP responses                       | HTTP response status code                |
| `ip`             | `string` | Request processing                   | Client IP (geo middleware)               |
| `countryCode`    | `string` | Geo resolution                       | ISO 3166-1 alpha-2 country code          |

### Migration Notes

- `raffle_id` (snake_case) appears in DB columns — these are NOT log fields. Log fields use `raffleId`.
- `event_type` (snake_case) is used as a metric label — this is correct per Prometheus convention. Log fields use `eventType`.

## Label Taxonomy

### Approved Labels

| Label           | Cardinality | Used On                                              |
| --------------- | ----------- | ---------------------------------------------------- |
| `event_type`    | Low (~10)   | `tikka_indexer_events_processed_total`               |
| `query_hash`    | Medium      | `tikka_db_query_duration_seconds`, `tikka_db_slow_query_total` |
| `network`       | Low (~3)    | Oracle fee/outcome metrics                           |
| `method`        | Low (~5)    | Oracle fee/outcome metrics                           |
| `outcome`       | Low (~5)    | `tikka_oracle_submission_outcome_total`              |
| `service`       | Low (~3)    | Shared metrics (`tikka_memory_usage_bytes`)          |

### Labels to Avoid

| Label           | Reason                                              |
| --------------- | --------------------------------------------------- |
| `raffleId`      | High cardinality; grows unbounded with every raffle  |
| `userId`        | High cardinality; grows unbounded with every user   |
| `address`       | High cardinality; unique per user wallet             |
| `txHash`        | High cardinality; unique per transaction             |
| `ip`            | High cardinality; also PII                           |

### Existing Cardinality Review

The oracle's `recordActualFee` is called with `raffleId` but the value is intentionally **not** attached as a label — only `network` and `method` are used. This pattern is correct.

## Metrics Endpoint Map

| Service  | Path          | Format             | Library                           |
| -------- | ------------- | ------------------ | --------------------------------- |
| Indexer  | `GET /metrics` | Prometheus text    | OpenTelemetry + PrometheusExporter|
| Oracle   | `GET /metrics` | Prometheus text    | OpenTelemetry + PrometheusExporter|
| Backend  | `GET /metrics` | JSON               | Custom in-process counters        |

### Migration Plan for Backend

1. Backend should adopt OpenTelemetry SDK (matching indexer/oracle).
2. Replace `MetadataCacheMetricsService` with a proper Counter `tikka_backend_metadata_cache_hits_total`.
3. Add HTTP request duration histogram `tikka_backend_http_request_duration_seconds` with labels `method`, `path`, `status_code`.
4. Remove JSON format endpoint; serve Prometheus text format from `GET /metrics`.

## Grafana Dashboard Map

### Existing Dashboards

| File                                   | Title                     | UID                   | Service  |
| -------------------------------------- | ------------------------- | --------------------- | -------- |
| `indexer/grafana/dashboard.json`       | Tikka Indexer Dashboard   | `tikka-indexer`       | Indexer  |
| `indexer/grafana/indexer-dashboard.json`| Tikka Indexer Monitoring  | `tikka-indexer-health`| Indexer  |

### Recommended Cross-Service Panels

When backend and oracle dashboards are created, add the following panels to enable correlation:

1. **Memory Usage (All Services)** — overlay `tikka_memory_usage_bytes{service="indexer"}`, `{service="oracle"}`, `{service="backend"}`.
2. **DB Query Latency** — query `tikka_db_query_duration_seconds` (emitted by indexer; add to backend/oracle when they adopt DB instrumentation).
3. **Transaction Outcomes (Oracle)** — `rate(tikka_oracle_submission_outcome_total[5m])` by `outcome`.
4. **Event Processing Rate (Indexer)** — `rate(tikka_indexer_events_processed_total[5m])` by `event_type`.
5. **Alert annotations** — link `tikka-indexer-health` alerts into all dashboards via Grafana cross-dashboard annotation links.

### Alerting Rules

| File                                   | Rule                        | Condition                              |
| -------------------------------------- | --------------------------- | -------------------------------------- |
| `indexer/prometheus/alerts.rules.yml`  | `IndexerFallingBehind`      | `tikka_indexer_lag_ledgers > 20` for 5m|
| `indexer/prometheus/alerts.rules.yml`  | `IndexerHighLatency`        | avg poll duration > 10s for 10m        |
| `indexer/prometheus/alerts.rules.yml`  | `IndexerErrors`             | `rate(tikka_indexer_errors_total[5m]) > 0.1` for 2m|

## High-Cardinality Prevention

1. **Never** use entity IDs (`raffleId`, `userId`, `txHash`, etc.) as metric labels.
2. Use `query_hash` (a hash of the normalized query text) instead of raw SQL as a DB label.
3. Pre-aggregate where possible — use counters with low-cardinality labels rather than recording each event individually.
4. For cardinality reviews, consult the table in [Label Taxonomy](#label-taxonomy) above.
