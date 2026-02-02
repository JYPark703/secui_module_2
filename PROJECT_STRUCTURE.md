# Project Structure

```
module_4/
├── CLAUDE.md                      # Guidance for Claude Code
├── PROJECT_STRUCTURE.md           # This file
├── .gitignore                     # Git ignore patterns
├── requirements.txt               # Python dependencies
├── requirements-dev.txt           # Development dependencies
├── docker-compose.yml             # Docker orchestration
│
├── docs/
│   └── README.md                  # Product Requirements Document (PRD)
│
├── src/
│   ├── __init__.py
│   ├── agent/                     # Metrics collection agent
│   │   ├── __init__.py
│   │   ├── collectors/            # CPU, memory, disk, network collectors
│   │   ├── exporters/             # Prometheus/JSON format exporters
│   │   └── buffer/                # Local buffering for offline mode
│   ├── api/                       # FastAPI server
│   │   ├── __init__.py
│   │   ├── routes/                # API endpoints
│   │   ├── models/                # Pydantic data models
│   │   └── middleware/            # Auth, logging, etc.
│   ├── storage/                   # Database adapters
│   │   ├── __init__.py
│   │   ├── prometheus.py          # (to be implemented)
│   │   └── influxdb.py            # (to be implemented)
│   └── common/                    # Shared utilities
│       ├── __init__.py
│       ├── config.py              # (to be implemented)
│       └── metrics.py             # (to be implemented)
│
├── tests/                         # Unit and integration tests
│   ├── test_metrics_collector.py  # (to be implemented)
│   ├── test_api.py                # (to be implemented)
│   └── test_storage.py            # (to be implemented)
│
├── config/                        # Configuration files
│   ├── agent.yaml.example         # Agent config template
│   └── api.yaml.example           # API server config template
│
├── docker/                        # Docker images
│   ├── Dockerfile.agent           # Agent container
│   └── Dockerfile.api             # API server container
│
└── grafana/                       # Grafana dashboards
    ├── dashboards/                # Dashboard JSON definitions
    └── datasources/               # Datasource configurations
```

## Quick Start

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Create config files**:
   ```bash
   cp config/agent.yaml.example config/agent.yaml
   cp config/api.yaml.example config/api.yaml
   # Edit config files with your settings
   ```

3. **Run with Docker**:
   ```bash
   docker-compose up -d
   ```

4. **Access services**:
   - API Server: http://localhost:8000
   - Prometheus: http://localhost:9090
   - Grafana: http://localhost:3000 (admin/admin)

## Development Phases

See `docs/README.md` for detailed implementation phases:
- Phase 1: Basic CPU/Memory metrics (Week 1-2)
- Phase 2: Disk/Network metrics (Week 3)
- Phase 3: API Server & Storage (Week 4)
- Phase 4: Visualization & Alerts (Week 5-6)
- Phase 5: Production Ready (Week 7-8)
