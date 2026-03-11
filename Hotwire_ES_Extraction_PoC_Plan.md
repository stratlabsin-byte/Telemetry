# Hotwire Elasticsearch Telemetry Data Extraction — PoC Plan

**Client:** Hotwire Communications (US-based Triple Play Provider)
**Date:** March 11, 2026
**Version:** 1.0
**Status:** Draft — Pending Team Approval

---

## 1. Executive Summary

Hotwire Communications, a US-based triple-play provider (Internet, TV, Phone), operates a high-volume Elasticsearch cluster that stores real-time telemetry data including subscriber sessions, network performance metrics, and device statistics. This Proof of Concept (PoC) delivers a lightweight, curl-based command-line toolkit that extracts telemetry data from Elasticsearch for selected date ranges and parameters, handles datasets exceeding 500,000 records using the Scroll API, and outputs results in both JSON and CSV formats. The toolkit requires only standard Unix tools (bash, curl, jq) and includes a fully self-contained local demo environment using Docker and synthetic data.

---

## 2. Objective

Build a production-ready extraction toolkit that enables Hotwire's engineering and analytics teams to:

- Extract subscriber/session telemetry data from Elasticsearch using curl
- Filter data by date ranges (start date / end date) and specific fields/parameters
- Handle large result sets (500K+ records) efficiently via paginated scroll queries
- Output data in JSON format (for programmatic consumption) and CSV format (for Excel/BI tools)
- Support multiple authentication methods (Basic Auth, API Key, No Auth)
- Provide a fully self-contained local demo with Docker-based Elasticsearch and realistic dummy data

---

## 3. Architecture Overview

### 3.1 Data Flow

1. User invokes `extract.sh` with date range, field selection, and output format flags
2. `extract.sh` reads `config.env` for Elasticsearch connection details (URL, auth, index)
3. `build_query.sh` constructs a JSON query body with range filter + `_source` field selection
4. `extract.sh` sends initial `POST /<index>/_search?scroll=5m` via curl
5. Elasticsearch returns first batch of results + a `scroll_id`
6. `extract.sh` loops: `POST /_search/scroll` with `scroll_id` to fetch subsequent batches
7. Each batch is appended to JSON output; `to_csv.sh` converts `_source` objects to CSV rows
8. When no more results remain, `extract.sh` sends `DELETE /_search/scroll` to release resources
9. Final JSON and/or CSV files are written to the `output/` directory

### 3.2 System Diagram

```
┌──────────────────────────────────────────────────────────┐
│                     User / Operator                      │
│                                                          │
│  $ bash extract.sh \                                     │
│      --start-date 2026-02-15 \                           │
│      --end-date 2026-03-01 \                             │
│      --fields subscriberId,bandwidth_mbps,status \       │
│      --output-format both                                │
└────────────────────────┬─────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────┐
│                    extract.sh                            │
│                                                          │
│  config.env ──► Auth + Connection Setup                 │
│  build_query.sh ──► JSON Query Construction             │
│  curl ──► Scroll API (paginated fetch)                  │
│  to_csv.sh ──► JSON → CSV Conversion                   │
└────────────────────────┬─────────────────────────────────┘
                         │ curl (HTTP/HTTPS)
                         ▼
┌──────────────────────────────────────────────────────────┐
│               Elasticsearch Cluster                      │
│                                                          │
│  Index: telemetry-*                                     │
│  Contains: Subscriber/session telemetry records          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Technology Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Database | Elasticsearch | 8.x | Stores telemetry data; provides search & scroll APIs |
| HTTP Client | curl | 7.x+ | Makes REST API calls to Elasticsearch |
| JSON Processor | jq | 1.6+ | Builds queries, extracts fields, converts JSON to CSV |
| Shell | Bash | 4.0+ | Script execution environment |
| Containerization | Docker + Compose | 24.x+ | Local Elasticsearch instance for PoC demo |
| OS | Linux / macOS | Any | Supported operating systems |

> **Note:** The toolkit has zero external dependencies beyond curl and jq. No Python, Node.js, or any SDK is required.

---

## 5. Elasticsearch Index Schema

### 5.1 Index Settings

| Setting | Value | Description |
|---------|-------|-------------|
| Index Name | `hotwire-telemetry` | Primary index for telemetry data |
| Index Pattern | `telemetry-*` | Pattern for time-based indices (if using ILM) |
| Number of Shards | 1 (PoC) / 5 (Prod) | Single shard for PoC; 5 for production scale |
| Number of Replicas | 0 (PoC) / 1 (Prod) | No replicas for PoC; 1 for production HA |
| Refresh Interval | 1s | Near real-time indexing |

### 5.2 Field Mappings

| Field Name | ES Type | Description | Sample Value |
|------------|---------|-------------|--------------|
| `subscriberId` | keyword | Unique subscriber identifier | `SUB-10001` |
| `sessionId` | keyword | Unique session identifier | `SESS-a1b2c3d4` |
| `macAddress` | keyword | Device MAC address | `AA:BB:CC:11:22:33` |
| `region` | keyword | Geographic region / service area | `FL`, `NC`, `GA`, `SC` |
| `planType` | keyword | Subscriber's service plan tier | `Basic`, `Standard`, `Premium`, `Enterprise` |
| `bandwidth_mbps` | float | Measured bandwidth in Mbps | `250.5` |
| `latency_ms` | float | Network latency in milliseconds | `12.3` |
| `packet_loss_pct` | float | Packet loss percentage | `0.02` |
| `session_start` | date | Session start timestamp (ISO 8601) | `2026-03-01T08:00:00Z` |
| `session_end` | date | Session end timestamp (ISO 8601) | `2026-03-01T10:30:00Z` |
| `@timestamp` | date | Record ingestion timestamp (ISO 8601) | `2026-03-01T08:00:01Z` |
| `status` | keyword | Current session status | `active`, `idle`, `disconnected` |
| `download_mbps` | float | Download speed measurement | `480.2` |
| `upload_mbps` | float | Upload speed measurement | `45.8` |
| `signal_strength_dbm` | float | Signal strength in dBm | `-42.5` |
| `device_type` | keyword | Type of connected device | `router`, `modem`, `ONT`, `STB` |
| `firmware_version` | keyword | Device firmware version | `v3.2.1` |
| `error_count` | integer | Number of errors in session | `0`, `3`, `12` |

### 5.3 Index Mapping (JSON)

```json
PUT /hotwire-telemetry
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "subscriberId":       { "type": "keyword" },
      "sessionId":          { "type": "keyword" },
      "macAddress":         { "type": "keyword" },
      "region":             { "type": "keyword" },
      "planType":           { "type": "keyword" },
      "bandwidth_mbps":     { "type": "float" },
      "latency_ms":         { "type": "float" },
      "packet_loss_pct":    { "type": "float" },
      "download_mbps":      { "type": "float" },
      "upload_mbps":        { "type": "float" },
      "signal_strength_dbm":{ "type": "float" },
      "session_start":      { "type": "date" },
      "session_end":        { "type": "date" },
      "@timestamp":         { "type": "date" },
      "status":             { "type": "keyword" },
      "device_type":        { "type": "keyword" },
      "firmware_version":   { "type": "keyword" },
      "error_count":        { "type": "integer" }
    }
  }
}
```

---

## 6. Dummy Data Specification

| Parameter | Value |
|-----------|-------|
| Total Records | ~10,000 |
| Date Range | Last 30 days from current date |
| Distribution | Uniform random across the date range |
| Subscriber IDs | SUB-10001 through SUB-10500 (500 unique subscribers) |
| Session IDs | Randomly generated UUIDs |
| Regions | FL (40%), NC (25%), GA (20%), SC (15%) |
| Plan Types | Basic (30%), Standard (35%), Premium (25%), Enterprise (10%) |
| Bandwidth | 25.0 – 1000.0 Mbps (varies by plan) |
| Latency | 1.0 – 150.0 ms (normal distribution, mean 15ms) |
| Packet Loss | 0.0 – 5.0% (exponential distribution, most near 0) |
| Status | active (70%), idle (20%), disconnected (10%) |
| Ingestion Method | Elasticsearch `_bulk` API for fast indexing |

---

## 7. Components & Deliverables

| File | Type | Description |
|------|------|-------------|
| `config.env.example` | Config | Template configuration file with all variables documented (no secrets) |
| `config.env.local` | Config | Pre-filled config for local Docker demo (localhost:9200, no auth) |
| `extract.sh` | Script | Main extraction script — handles CLI args, scroll pagination, output writing |
| `lib/build_query.sh` | Helper | Constructs ES JSON query body from CLI arguments |
| `lib/to_csv.sh` | Helper | Converts JSON `_source` objects to CSV format using jq |
| `setup/docker-compose.yml` | Infra | Docker Compose file for local single-node Elasticsearch 8.x |
| `setup/seed_data.sh` | Script | Generates ~10K dummy telemetry records and bulk-indexes them |
| `examples/sample_extract.sh` | Example | Ready-to-run example extraction with realistic parameters |
| `README.md` | Docs | Setup instructions, prerequisites, and complete usage guide |
| `.gitignore` | Config | Excludes output/, config.env (secrets), ES data volumes |

---

## 8. Extraction Script — CLI Reference

### Usage

```bash
bash extract.sh [OPTIONS]
```

### Flags

| Flag | Required | Default | Description |
|------|----------|---------|-------------|
| `--start-date` | Yes | — | Start of date range (ISO 8601, e.g. `2026-03-01`) |
| `--end-date` | Yes | — | End of date range (ISO 8601, e.g. `2026-03-10`) |
| `--date-field` | No | `@timestamp` | Elasticsearch field to apply date range filter on |
| `--fields` | No | All fields | Comma-separated list of fields to extract |
| `--query` | No | None | Additional raw JSON filter merged into `bool.must` |
| `--output-format` | No | `both` | Output format: `json`, `csv`, or `both` |
| `--output-dir` | No | `./output` | Directory for output files |
| `--config` | No | `./config.env` | Path to configuration file |
| `--dry-run` | No | false | Print generated query without executing |

### Examples

**Basic extraction with date range:**
```bash
bash extract.sh \
  --start-date 2026-02-15 \
  --end-date 2026-03-01
```

**Extract specific fields as CSV only:**
```bash
bash extract.sh \
  --start-date 2026-02-15 \
  --end-date 2026-03-01 \
  --fields subscriberId,bandwidth_mbps,latency_ms,status \
  --output-format csv
```

**Extract with additional filter (Florida region only):**
```bash
bash extract.sh \
  --start-date 2026-02-15 \
  --end-date 2026-03-01 \
  --fields subscriberId,bandwidth_mbps,status \
  --query '{"term":{"region":"FL"}}'
```

**Dry run (preview query without executing):**
```bash
bash extract.sh \
  --dry-run \
  --start-date 2026-02-15 \
  --end-date 2026-03-01 \
  --fields subscriberId,bandwidth_mbps
```

---

## 9. Query Building Logic

The `build_query.sh` helper constructs an Elasticsearch query using the bool query DSL.

### 9.1 Base Query Structure

```json
{
  "size": 5000,
  "_source": ["subscriberId", "bandwidth_mbps", "status"],
  "query": {
    "bool": {
      "must": [
        {
          "range": {
            "@timestamp": {
              "gte": "2026-02-15T00:00:00Z",
              "lte": "2026-03-01T23:59:59Z",
              "format": "strict_date_optional_time"
            }
          }
        }
      ]
    }
  },
  "sort": ["_doc"]
}
```

### 9.2 Query Composition Rules

- Date range filter is always present (`--start-date` and `--end-date` are required)
- If `--fields` is specified, `_source` is set to the list of fields; otherwise `_source` is omitted (all fields returned)
- If `--query` is specified, the raw JSON is appended to the `bool.must` array alongside the range filter
- `sort: ["_doc"]` is used for optimal scroll performance (no scoring needed)
- `size` is set from `SCROLL_SIZE` in config.env (default: 5000)

---

## 10. Scroll API Workflow

Elasticsearch's Scroll API is designed for retrieving large numbers of results from a single search request. It creates a consistent snapshot of the index at query time and paginates through results using a `scroll_id`.

### Step 1 — Initial Search Request

```bash
curl -s -X POST "${ES_HOST}/${ES_INDEX}/_search?scroll=${SCROLL_TTL}" \
  -H "Content-Type: application/json" \
  ${AUTH_HEADER} \
  -d '${QUERY_BODY}'
```

Returns: First batch of hits + `_scroll_id` for subsequent requests.

### Step 2 — Scroll Loop

```bash
while true; do
  RESPONSE=$(curl -s -X POST "${ES_HOST}/_search/scroll" \
    -H "Content-Type: application/json" \
    -d "{\"scroll\":\"${SCROLL_TTL}\",\"scroll_id\":\"${SCROLL_ID}\"}")

  HITS=$(echo "$RESPONSE" | jq ".hits.hits | length")
  if [ "$HITS" -eq 0 ]; then break; fi

  # Process batch...
  SCROLL_ID=$(echo "$RESPONSE" | jq -r "._scroll_id")
done
```

### Step 3 — Cleanup

```bash
curl -s -X DELETE "${ES_HOST}/_search/scroll" \
  -H "Content-Type: application/json" \
  -d "{\"scroll_id\":\"${SCROLL_ID}\"}"
```

> **Important:** Always clear the scroll context to free server-side resources. The script handles this even on errors via a trap handler.

---

## 11. Error Handling & Retry Strategy

| HTTP Status | Meaning | Action |
|-------------|---------|--------|
| 200 | Success | Process response normally |
| 400 | Bad Request | Log error details, exit (query syntax issue) |
| 401 | Unauthorized | Exit with auth error; check credentials in config.env |
| 403 | Forbidden | Exit with permissions error; check index access rights |
| 404 | Not Found | Exit with message; check index name in config.env |
| 408 | Request Timeout | Retry with exponential backoff (up to 4 retries) |
| 429 | Too Many Requests | Retry with exponential backoff: 2s, 4s, 8s, 16s |
| 500 | Internal Server Error | Retry with exponential backoff (up to 4 retries) |
| 502/503/504 | Gateway/Service errors | Retry with exponential backoff (up to 4 retries) |

### Retry Logic (Exponential Backoff)

```
Attempt 1: Immediate
Attempt 2: Wait 2 seconds
Attempt 3: Wait 4 seconds
Attempt 4: Wait 8 seconds
Attempt 5: Wait 16 seconds → Fail with error if still unsuccessful
```

---

## 12. Output Formats

### 12.1 JSON Output

```json
[
  {
    "subscriberId": "SUB-10042",
    "bandwidth_mbps": 250.5,
    "latency_ms": 12.3,
    "status": "active"
  },
  {
    "subscriberId": "SUB-10108",
    "bandwidth_mbps": 500.0,
    "latency_ms": 8.7,
    "status": "idle"
  }
]
```

File naming: `extract_<start-date>_to_<end-date>_<timestamp>.json`

### 12.2 CSV Output

```csv
subscriberId,bandwidth_mbps,latency_ms,status
SUB-10042,250.5,12.3,active
SUB-10108,500.0,8.7,idle
SUB-10203,100.0,45.2,disconnected
```

File naming: `extract_<start-date>_to_<end-date>_<timestamp>.csv`

> String values containing commas are quoted. Nested JSON fields are flattened using dot notation.

---

## 13. Project File Structure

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

## 14. How to Use the Tool — Step-by-Step Guide

### 14.1 Prerequisites

- Docker & Docker Compose installed (for local demo)
- curl installed (usually pre-installed on Linux/macOS)
- jq installed: `sudo apt install jq` (Ubuntu) or `brew install jq` (macOS)
- Bash 4.0+ (pre-installed on most systems)

### 14.2 Setup (Local Demo)

**Step 1: Clone the repository**
```bash
git clone <repository-url>
cd Telemetry
```

**Step 2: Start local Elasticsearch**
```bash
docker compose -f setup/docker-compose.yml up -d
```
Wait ~30 seconds for Elasticsearch to become ready.

**Step 3: Verify Elasticsearch is running**
```bash
curl -s http://localhost:9200 | jq .
```

**Step 4: Seed dummy data**
```bash
bash setup/seed_data.sh
```
This generates ~10,000 records and bulk-indexes them. Takes about 10-15 seconds.

**Step 5: Copy local config**
```bash
cp config.env.local config.env
```

### 14.3 Running Extractions

See Section 8 for full CLI reference and examples.

### 14.4 Setup (Production Cluster)

**Step 1: Copy and edit the configuration**
```bash
cp config.env.example config.env
# Edit config.env with your production ES details:
#   ES_HOST=https://your-es-cluster:9200
#   ES_INDEX=your-telemetry-index-*
#   ES_AUTH_TYPE=basic
#   ES_USERNAME=your-username
#   ES_PASSWORD=your-password
```

**Step 2:** Run extraction commands as shown in Section 8 — same commands work for any cluster.

### 14.5 Checking Results

```bash
ls -la output/
# extract_2026-02-15_to_2026-03-01_20260311_143022.json
# extract_2026-02-15_to_2026-03-01_20260311_143022.csv

# Check record count:
wc -l output/*.csv

# Preview first few records:
head -5 output/*.csv
cat output/*.json | jq '.[0:3]'
```

---

## 15. Verification & Test Plan

| # | Test Case | Command | Expected Result |
|---|-----------|---------|-----------------|
| 1 | ES cluster health | `curl localhost:9200/_cluster/health \| jq .` | status: green/yellow |
| 2 | Data seeded | `curl localhost:9200/hotwire-telemetry/_count \| jq .` | count: ~10000 |
| 3 | Dry run | `bash extract.sh --dry-run --start-date 2026-02-15 --end-date 2026-03-01` | Prints JSON query to stdout |
| 4 | JSON extract | `bash extract.sh --start-date ... --output-format json` | JSON file in output/ |
| 5 | CSV extract | `bash extract.sh ... --output-format csv --fields subscriberId,status` | CSV with 2 columns + header |
| 6 | Both formats | `bash extract.sh ... --output-format both` | Both JSON and CSV files |
| 7 | Custom filter | `bash extract.sh ... --query '{"term":{"region":"FL"}}'` | Only FL region records |
| 8 | Scroll pagination | Set `SCROLL_SIZE=100` in config, extract large range | Multiple batches logged |
| 9 | Record count match | Compare JSON array length vs CSV line count | Counts match |
| 10 | Error handling | Set `ES_HOST` to invalid URL | Clear error message, non-zero exit |

---

## 16. Next Steps (Post-Approval)

1. **Team Review & Approval:** Circulate this document for team review. Gather feedback on schema, output requirements, and any additional filters needed.
2. **Implementation:** Build all components listed in Section 7.
3. **Local Demo:** Run the full verification plan (Section 15) against local Docker ES with dummy data.
4. **Production Configuration:** Obtain Hotwire's ES cluster URL, credentials, and index names. Update config.env for production.
5. **Production Validation:** Run a small extraction against production (narrow date range) to validate connectivity, auth, and data format.
6. **Full Extraction:** Execute production extractions for the required date ranges and parameters.
