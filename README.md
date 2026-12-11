# Watchtower

**CLI-first UEBA platform for closed-network enterprise environments.**

Watchtower monitors internal user and entity behavior, learns baselines, scores
candidate anomalies with deterministic engines, and produces explainable alert
cases or silent findings depending on the operating mode.

It is designed for private LAN deployments where telemetry comes from file
logs, identity systems, Elasticsearch, Wazuh, application audit trails, or the
included `server-stack/` closed-lab replay environment.

```text
connectors -> raw events -> normalization -> candidate events
           -> policy / baseline / feedback / correlation / severity
           -> LangGraph mode routing
           -> silent finding | alert case | controlled learning update
```

## Key Capabilities

- Ingests read-only telemetry via `file_jsonl`, `elasticsearch`, `wazuh`, `server_stack`, and `mock` connectors.
- Normalizes raw records into a unified event schema with an unknown-schema queue.
- Extracts candidate behavior events mapped to the 81-feature Watchtower taxonomy (`watchtower/config/feature_taxonomy.yml`).
- Learns user, department, role, asset, and time-window baselines (45-day default window).
- Evaluates candidates using deterministic policy, baseline, feedback, correlation, and severity engines.
- Routes execution through `learn`, `run`, and `hybrid` operating modes via LangGraph with durable SQLite checkpointing.
- Supports full operator case management (`wt cases`), alert lifecycle (`wt alerts`), silent findings (`wt findings`), feedback approval (`wt rules`), and natural-language query (`wt query`).
- Integrates optional LLM providers (`openai`, `anthropic`, `gemini`, `ollama`, `custom_openai_compatible`) strictly for explanation, schema mapping, summary, and draft tasks with fail-open behavior.

## Design Guardrails

Watchtower is intentionally conservative:

- LLMs never decide whether an event is an alert or alter severity scores.
- LangGraph orchestrates workflow routing and interrupts; deterministic engines own scoring.
- Operator feedback never modifies behavior directly: it follows `pending_rule -> approve -> stable`.
- `policy-rule` features are protected against silent normalization.
- Connectors are strictly read-only; Watchtower observes, explains, and alerts without auto-remediation, blocking, host quarantine, or user lockout.

## Operating Modes

| Mode | Alerting | Learning | Use Case |
|------|----------|----------|----------|
| `learn` | No external alerts | Yes | Build baselines quietly without noisy alerting |
| `run` | Yes | No | Production monitoring against approved rules and baselines |
| `hybrid` | Yes | Controlled | Monitor in production while tracking approved drift |

## Architecture

```mermaid
flowchart LR
    S[Read-only sources] --> C[Connectors]
    C --> R[Raw event store]
    R --> N[Normalization]
    N --> U[Unknown schema queue]
    N --> E[Candidate extraction]
    E --> D[Deterministic decision engines]
    D --> G[LangGraph orchestration]
    G --> F[Silent findings]
    G --> A[Alert cases]
    G --> L[Controlled learning]
    A --> Q[CLI operator & case workflow]
    Q --> P[Feedback pending rules]
    P --> O[Approval]
    O --> W[Stable scoped rules]
    G -. explanation only .-> M[LLM gateway]
```

## Tech Stack

- **Language & Packaging**: Python 3.11+, `pyproject.toml`, `uv.lock`
- **CLI & Config**: Typer (`wt` entrypoint), Pydantic v2, `pydantic-settings`, PyYAML
- **Orchestration & State**: LangGraph, `langgraph-checkpoint-sqlite`, SQLite with SQL migrations (`001`–`012`)
- **Testing & Packaging**: Pytest, Docker, Docker Compose

## Project Structure

```text
watchtower-demo/
  watchtower/          Main Python package (cli, connectors, daemon, decision, graph, llm, storage, ...)
  tests/               Unit, integration, graph, LLM, E2E, load, and production tests
  docs/                Installation, operations, and production readiness documentation
  scripts/             Install, upgrade, soak, Docker entrypoint, and taxonomy scripts
  reports/watchtower/  Recorded acceptance and E2E summary artifacts
  server-stack/        Closed-network replay lab used as validation target
  skills/              Internal engineering workflow skills
  Dockerfile           Container image definition (python:3.12-slim-bookworm)
  docker-compose.yml   Single-service Compose deployment with /data and /backups volumes
  pyproject.toml       Package metadata, dependencies, and `wt` script entrypoint
  .env.example         Environment configuration template
```

`server-stack/` is the replay and evidence lab used to validate Watchtower against 81 features and 83 scenarios rather than product runtime code.

## Getting Started

### Bare Metal

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

cp .env.example .env
./scripts/fresh_install.sh

wt status
wt health
```

### Docker

```bash
cp .env.example .env
docker compose config
docker compose build
docker compose run --rm watchtower wt bootstrap -u admin -e admin@corp.local
docker compose up -d
docker compose exec watchtower wt health --json
```

### Key Environment Variables

All runtime settings use the `WATCHTOWER_` prefix (see `.env.example` and `watchtower/config/settings.py`):

- `WATCHTOWER_DATABASE_PATH`: SQLite database path (default `/data/watchtower.db` in container, `./data/watchtower.db` locally).
- `WATCHTOWER_BACKUP_DIR`: Directory for SQLite backups.
- `WATCHTOWER_DEFAULT_MODE`: Initial operating mode (`learn`, `run`, or `hybrid`).
- `WATCHTOWER_LLM_PROVIDER_CHAIN`: Comma-separated LLM fallback order (`openai,anthropic,gemini,ollama,custom_openai_compatible`).
- `WATCHTOWER_DAEMON_INGEST_INTERVAL_SECONDS`: Daemon loop interval in seconds (default `60`).
- `WATCHTOWER_GRAPH_CHECKPOINT_PATH`: Separate SQLite file for durable LangGraph checkpoints.
- `WATCHTOWER_GRAPH_CHECKPOINT_USE_MEMORY`: Set to `true` only for in-process `MemorySaver` during dev/tests.

## CLI Usage

### Bootstrap, Modes, and Sources

```bash
wt bootstrap -u admin -e admin@corp.local
wt status

wt modes get
wt modes set learn
wt modes set run
wt modes set hybrid

wt sources register -t file_jsonl -n "AD JSONL" -c '{"file_path":"/data/ad.jsonl"}'
wt sources list
wt sources health
wt ingest once --source <source-id>
```

### Daemon Pipeline

```bash
# Single ingest -> normalize -> candidate -> graph iteration
wt daemon run --once

# Continuous loop using WATCHTOWER_DAEMON_INGEST_INTERVAL_SECONDS
wt daemon run
```

### Alerts, Cases, Findings, and Feedback Rules

```bash
wt alerts list
wt alerts show <alert-id> [--explain]
wt alerts ack <alert-id>
wt alerts close <alert-id> --outcome true_positive
wt alerts suppress <alert-id> --duration 7d

wt cases list
wt cases show <case-id> [--explain]
wt cases assign <case-id> <assignee>
wt cases comment <case-id> "Investigating host activity"
wt cases link-ticket <case-id> INC-123
wt cases timeline <case-id>
wt cases export <case-id> --format md -o report.md

wt findings silent --last 7d
wt baseline user <user-id>
wt baseline department <department-id>

wt rules pending
wt rules approve <pending-rule-id>
wt rules reject <pending-rule-id> --comment "too broad"

wt query "critical backend alerts in the last 24 hours"
```

### Graph Checkpoints

```bash
wt graph interrupted
wt graph resume --thread-id <thread-id> --decision approved --approver-id sec-1
wt graph checkpoint-prune --retention-days 30
```

## LLM Providers

LLM providers are optional; Watchtower continues operating fail-open if all providers are unavailable.

Supported adapters: `openai`, `anthropic`, `gemini`, `ollama`, and `custom_openai_compatible`.

```bash
wt providers list
wt providers set-chain gemini,ollama
wt providers clear-chain
```

Provider API keys live in `.env` and must never be committed. LLM outputs are schema-validated and limited to explanation, mapping, summary, and draft generation.

## Operations & Maintenance

```bash
# Health & runtime metrics
wt health
wt health --json
wt health readiness -o reports/soak/readiness.json
wt metrics [--json]

# Migrations
wt migrate status
wt migrate upgrade

# Backup and restore
wt backup create
wt backup list
wt backup restore /backups/watchtower-YYYYMMDDTHHMMSS.db --yes

# Data retention
wt retention apply --dry-run
wt retention apply

# Soak runs
./scripts/soak_short.sh
SOAK_HOURS=24 ./scripts/soak_24h.sh
```

## Tests and Verification

Run the product test suite:

```bash
pytest tests/ -q
```

Run production and load gates:

```bash
pytest tests/production tests/load -v
docker compose config
./scripts/fresh_install.sh
./scripts/upgrade.sh
```

Run closed-lab validation:

```bash
cd server-stack
make test-all
make test-real-all
```

Recorded acceptance artifacts in the repository:

| Gate / Report | Location | Recorded Scope |
|---------------|----------|----------------|
| E2E coverage summary | `reports/watchtower/e2e_summary.json` | 81/81 features, 83/83 scenarios |
| Production readiness | `reports/watchtower/production_readiness.json` | Faz 11 gates (`454 passed`) |
| Final acceptance | `reports/watchtower/final_acceptance_report.md` | Faz 0–11 acceptance |
| Hardening acceptance | `reports/watchtower/final_hardening_acceptance_report.md` | Faz 12–16 (`499 passed, 1 skipped`) |

## Production Notes

- Run `learn` mode first to build baseline confidence before operational alerting.
- Review generated taxonomy classifications before a production cutover.
- Keep `.env` outside git; `.env.example` is the committed template.
- Run `./scripts/soak_24h.sh` (`SOAK_HOURS=24`) before initial closed-network deployment.
- Graph checkpointing defaults to durable SQLite (`WATCHTOWER_GRAPH_CHECKPOINT_PATH`); set `WATCHTOWER_GRAPH_CHECKPOINT_USE_MEMORY=true` for in-process `MemorySaver` only in development or tests.

## Documentation

- [Install guide](docs/install.md)
- [Operations guide](docs/operations.md)
- [Production readiness report](docs/production-readiness-report.md)
- [Final acceptance report](reports/watchtower/final_acceptance_report.md)
- [Final hardening acceptance report](reports/watchtower/final_hardening_acceptance_report.md)
