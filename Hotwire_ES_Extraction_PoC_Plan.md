# Hotwire Elasticsearch Telemetry Data Extraction — PoC Plan

**Client:** Hotwire (US-based Triple Play Provider)
**Date:** March 11, 2026
**Status:** Draft — Pending Team Approval

---

## 1. Objective

Build a **curl-based extraction toolkit** to pull subscriber/session telemetry data from Hotwire's Elasticsearch cluster. The PoC must demonstrate:

- Querying ES for **selected date ranges** and **selected parameters/fields**
- Handling **large result sets (500K+ records)** efficiently via the Scroll API
- Producing output in both **JSON** and **CSV** formats
- A fully self-contained local demo using Docker + dummy data

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    User / Operator                       │
│                                                         │
│  bash extract.sh \                                      │
│    --start-date 2026-02-15 \                            │
│    --end-date 2026-03-01 \                              │
│    --fields subscriberId,bandwidth_mbps,status \        │
│    --output-format both                                 │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   extract.sh                            │
│                                                         │
│  1. Reads config.env (ES URL, auth, index)             │
│  2. Builds ES query (date range + field filters)       │
│  3. Calls ES Scroll API via curl (paginated batches)   │
│  4. Writes JSON + CSV to output/                       │
└────────────────────────┬────────────────────────────────┘
                         │ curl (HTTPS)
                         ▼
┌─────────────────────────────────────────────────────────┐
│              Elasticsearch Cluster                       │
│                                                         │
│  Index: telemetry-*                                     │
│  Fields: subscriberId, sessionId, macAddress, region,  │
│          planType, bandwidth_mbps, latency_ms,          │
│          packet_loss_pct, session_start, session_end,  │
│          @timestamp, status                             │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Components & Deliverables

### 3.1 Configuration (`config.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `ES_HOST` | Elasticsearch cluster URL | `https://es.hotwire.example.com:9200` |
| `ES_INDEX` | Index or index pattern | `telemetry-*` |
| `ES_AUTH_TYPE` | Auth method: `basic` / `apikey` / `none` | `basic` |
| `ES_USERNAME` | Username (basic auth) | `elastic` |
| `ES_PASSWORD` | Password (basic auth) | `********` |
| `ES_API_KEY` | API key (apikey auth) | `VnVh...==` |
| `SCROLL_SIZE` | Records per scroll batch | `5000` |
| `SCROLL_TTL` | Scroll context time-to-live | `5m` |

A `config.env.example` (no secrets) will be committed. A `config.env.local` pre-filled for the local Docker demo will also be provided.

### 3.2 Main Extraction Script (`extract.sh`)

**CLI Arguments:**

| Flag | Required | Description |
|------|----------|-------------|
| `--start-date` | Yes | Start of date range (ISO 8601, e.g. `2026-03-01`) |
| `--end-date` | Yes | End of date range (ISO 8601, e.g. `2026-03-10`) |
| `--date-field` | No | ES timestamp field (default: `@timestamp`) |
| `--fields` | No | Comma-separated fields to extract (default: all) |
| `--query` | No | Additional raw JSON filter (e.g. `{"term":{"region":"FL"}}`) |
| `--output-format` | No | `json` / `csv` / `both` (default: `both`) |
| `--output-dir` | No | Output directory (default: `./output`) |
| `--dry-run` | No | Print generated query without executing |

**How It Works:**

1. **Reads** `config.env` for connection details
2. **Builds** an Elasticsearch query with:
   - `range` filter on the date field for the specified date range
   - `_source` filtering to return only selected fields (reduces payload)
   - Optional additional filters merged via `bool.must`
3. **Executes** the Scroll API workflow:
   - `POST /<index>/_search?scroll=5m` — initial request, returns `_scroll_id` + first batch
   - `POST /_search/scroll` — loop with `_scroll_id` until `hits.hits` is empty
   - `DELETE /_search/scroll` — cleans up scroll context when done
4. **Writes** output files to the output directory
5. **Logs** progress (batch number, cumulative records, elapsed time)

**Error Handling:**
- Checks HTTP status code on every curl call
- Retries on `429` (rate limit) and `5xx` errors with exponential backoff (2s, 4s, 8s, 16s)
- Exits with clear error message on auth failures (401/403)

### 3.3 Helper Scripts

| Script | Purpose |
|--------|---------|
| `lib/build_query.sh` | Constructs the ES JSON query body from CLI arguments |
| `lib/to_csv.sh` | Converts `_source` JSON objects to CSV using `jq` (handles nested fields with dot-notation headers) |

### 3.4 Local Demo Setup (`setup/`)

| File | Purpose |
|------|---------|
| `setup/docker-compose.yml` | Runs a single-node Elasticsearch 8.x container locally |
| `setup/seed_data.sh` | Generates ~10,000 realistic dummy telemetry records and bulk-indexes them |

**Dummy Data Fields:**

| Field | Type | Example Values |
|-------|------|----------------|
| `subscriberId` | string | `SUB-10001` |
| `sessionId` | string | `SESS-a1b2c3d4` |
| `macAddress` | string | `AA:BB:CC:DD:EE:FF` |
| `region` | keyword | `FL`, `NC`, `GA`, `SC` |
| `planType` | keyword | `Basic`, `Standard`, `Premium`, `Enterprise` |
| `bandwidth_mbps` | float | `25.0`, `100.0`, `500.0`, `1000.0` |
| `latency_ms` | float | `1.2` — `150.5` |
| `packet_loss_pct` | float | `0.0` — `5.0` |
| `session_start` | date | ISO 8601 timestamp |
| `session_end` | date | ISO 8601 timestamp |
| `@timestamp` | date | ISO 8601 timestamp |
| `status` | keyword | `active`, `idle`, `disconnected` |

Data is spread across the last 30 days to allow meaningful date-range queries.

### 3.5 Example & Documentation

- `examples/sample_extract.sh` — Ready-to-run demo extraction command
- `README.md` — Setup instructions, prerequisites, and usage guide

---

## 4. File Structure

```
Telemetry/
├── config.env.example        # Template config (no secrets)
├── config.env.local          # Pre-filled for local Docker demo
├── extract.sh                # Main extraction script
├── lib/
│   ├── build_query.sh        # Query builder helper
│   └── to_csv.sh             # JSON → CSV converter
├── setup/
│   ├── docker-compose.yml    # Local single-node Elasticsearch
│   └── seed_data.sh          # Dummy data generator + indexer
├── examples/
│   └── sample_extract.sh     # Example invocation
├── output/                   # Default output dir (gitignored)
├── README.md                 # Usage documentation
└── .gitignore
```

---

## 5. Technical Decisions

| Concern | Decision | Rationale |
|---------|----------|-----------|
| **Large volumes (500K+)** | ES Scroll API with configurable batch size (default 5000) | Standard ES approach for deep pagination; avoids `from/size` 10K limit |
| **Auth flexibility** | Support basic auth, API key, and no-auth | Covers common ES deployment configurations |
| **Dependencies** | Only `curl` + `jq` | Minimal footprint; both are standard CLI tools available everywhere |
| **Output formats** | JSON (raw) + CSV (via jq) | JSON for programmatic use, CSV for Excel/analysis |
| **Date filtering** | ES `range` query on configurable timestamp field | Flexible; works with any date field in the index |
| **Field selection** | ES `_source` filtering | Reduces network payload and output file size |
| **Error handling** | Retry with exponential backoff on 429/5xx | Handles rate limiting and transient ES issues |

---

## 6. Prerequisites

- **Docker & Docker Compose** — for local ES demo
- **curl** — HTTP client for ES API calls
- **jq** — JSON processor for query building and CSV conversion
- **bash** — shell (v4+)

---

## 7. Verification Plan (Local Demo)

| Step | Command | Expected Result |
|------|---------|-----------------|
| 1. Start ES | `docker compose -f setup/docker-compose.yml up -d` | ES running at `localhost:9200` |
| 2. Seed data | `bash setup/seed_data.sh` | ~10K records indexed, confirmation message |
| 3. Dry run | `bash extract.sh --dry-run --start-date 2026-02-15 --end-date 2026-03-01 --fields subscriberId,bandwidth_mbps,status` | Prints generated query JSON to stdout |
| 4. Extract | `bash extract.sh --start-date 2026-02-15 --end-date 2026-03-01 --fields subscriberId,bandwidth_mbps,latency_ms,status --output-format both` | JSON + CSV files in `output/` |
| 5. Validate | Check file sizes, row counts, CSV headers | Records match expected count for date range |

---

## 8. Next Steps (Post-Approval)

1. Team reviews and approves this plan
2. We implement all components listed above
3. Run the local demo end-to-end
4. Adapt `config.env` to point to Hotwire's actual ES cluster for real data extraction
