# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a server resource monitoring system built with Python that collects, stores, and visualizes system metrics (CPU, memory, disk I/O, network). The architecture follows an agent-collector-storage-visualization pattern:

- **Agent**: Python-based collector using psutil (runs on target servers)
- **Collector**: FastAPI server receiving metrics via HTTP/gRPC
- **Storage**: Prometheus or InfluxDB for time-series data
- **Visualization**: Grafana dashboards

## Technology Stack

- Python 3.8+
- psutil for system metrics collection
- FastAPI for API server
- Prometheus/InfluxDB for time-series storage
- Grafana for visualization
- Redis for real-time caching

## Development Commands

### Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt
```

### Running Tests
```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_metrics_collector.py

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test function
pytest tests/test_metrics_collector.py::test_cpu_metrics
```

### Running the Application
```bash
# Run metrics agent (on target server)
python -m src.agent.collector --config config/agent.yaml

# Run API server
python -m src.api.server --host 0.0.0.0 --port 8000

# Development mode with auto-reload
uvicorn src.api.server:app --reload
```

### Docker
```bash
# Build agent image
docker build -t monitoring-agent -f docker/Dockerfile.agent .

# Build API server image
docker build -t monitoring-api -f docker/Dockerfile.api .

# Run with docker-compose
docker-compose up -d
```

## Architecture

### Directory Structure
```
module_4/
├── src/
│   ├── agent/              # Metrics collection agent
│   │   ├── collectors/     # Individual metric collectors (CPU, memory, disk, network)
│   │   ├── exporters/      # Export to Prometheus/JSON format
│   │   └── buffer/         # Local buffering for network failures
│   ├── api/                # FastAPI server
│   │   ├── routes/         # API endpoints
│   │   ├── models/         # Pydantic models
│   │   └── middleware/     # Auth, logging middleware
│   ├── storage/            # Database adapters
│   │   ├── prometheus.py
│   │   └── influxdb.py
│   └── common/             # Shared utilities
│       ├── config.py
│       └── metrics.py
├── tests/                  # Unit and integration tests
├── config/                 # Configuration files
├── docker/                 # Dockerfiles
├── grafana/                # Grafana dashboard definitions
└── docs/                   # Documentation
```

### Data Flow
1. Agent collects metrics using psutil (every 5 seconds by default)
2. Agent sends metrics to Collector via POST /api/v1/metrics
3. Collector validates and forwards to time-series DB
4. Grafana queries DB and renders dashboards
5. Alertmanager triggers webhooks on threshold violations

## Metric Data Structure

All metrics follow this JSON schema:
```json
{
  "timestamp": "ISO8601 string",
  "hostname": "string",
  "metrics": {
    "cpu": {"usage_total": float, "usage_per_core": [float], "load_average": [float]},
    "memory": {"total": int, "used": int, "available": int, "usage_percent": float},
    "disk": {"<mount_point>": {"read_bytes_per_sec": int, "write_bytes_per_sec": int, ...}},
    "network": {"<interface>": {"bytes_sent": int, "bytes_recv": int, ...}}
  }
}
```

## Key Design Decisions

### Metric Collection
- Default interval: 5 seconds (configurable)
- Target overhead: <1% CPU usage
- Uses psutil for cross-platform compatibility
- Buffers metrics locally if collector is unreachable

### Performance Requirements
- Support 100+ concurrent servers
- Store minimum 30 days of data
- <100ms data storage latency
- 99.9% agent availability

### Security
- TLS encryption for metric transmission
- Bearer token authentication (Authorization header)
- Mask sensitive process arguments before collection

## API Endpoints

- `POST /api/v1/metrics` - Submit metrics (requires auth)
- `GET /api/v1/metrics` - Query metrics by hostname and time range
- `GET /health` - Health check

## Alert Thresholds (Default)

| Metric | Warning | Critical |
|--------|---------|----------|
| CPU usage | >80% for 5min | >95% for 1min |
| Memory usage | >90% | N/A |
| Disk usage | >85% | >95% |
| Network errors | >1% | N/A |

## Configuration

Configuration is loaded from YAML files in `config/`:
- `agent.yaml` - Agent settings (collection interval, collector URL, auth token)
- `api.yaml` - API server settings (port, database connection, TLS certs)
- `alerts.yaml` - Alert rules and thresholds

Environment variables override config file values.

## Testing Strategy

- Unit tests for each metric collector
- Integration tests for API endpoints
- Mock psutil calls to avoid system dependencies
- Test metric serialization/deserialization
- Test retry logic and buffering behavior

## Deployment

Phase-based rollout (see docs/README.md):
1. Basic CPU/memory collection
2. Disk/network metrics
3. API server and storage integration
4. Visualization and alerting
5. Production hardening

Use the provided installation script for agent deployment:
```bash
curl -sSL https://monitoring.example.com/install.sh | bash
```
