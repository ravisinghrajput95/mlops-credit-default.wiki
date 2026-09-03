# Local Development

```bash
make setup    # dependencies + pre-commit hooks
make up       # the whole stack
make help     # every workflow, with descriptions
make check    # lint, types, tests -- everything CI runs
make down     # stop the stack
```

## Ports

| Service | URL | Note |
| --- | --- | --- |
| API docs | http://localhost:8000/docs | |
| MLflow | http://localhost:5001 | **not 5000** — see below |
| Grafana | http://localhost:3000 | `admin` / `admin` |
| Prometheus | http://localhost:9090 | |
| Prefect | http://localhost:4200 | |

**MLflow is on 5001 because macOS binds 5000 to the AirPlay Receiver**, which
accepts the TCP connection and then resets it — so the failure looks like a
flaky server rather than a port conflict.

## Bringing up only part of the stack

Most tasks do not need all seven containers. Publishing a model, for instance,
only needs MLflow and its database:

```bash
docker compose up -d postgres mlflow
```

## Health checks

The API separates the two probe questions, and they answer differently while a
model is still loading:

```bash
curl -s localhost:8000/health   # liveness: 200 while the process can answer
curl -s localhost:8000/ready    # readiness: 503 until the model is loaded
```

`/health` reports `loading` before the model arrives and `degraded` if the load
failed — one resolves itself, the other never will.

## Authentication locally

Off by default so a clean clone runs with no setup, and never silently: the API
logs a warning on every unauthenticated boot.

```bash
export API_KEYS="local:$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
export REQUIRE_AUTH=true
make up
```

Then `/predict` and `/model-info` need `Authorization: Bearer <secret>`, while
`/health`, `/ready` and `/metrics` stay open — probes and Prometheus scrape them.

## Type checking scope

`mypy` is configured over `packages = ["credit_default"]` only. `flows/` and
`scripts/` sit outside that scope and carry errors; that is a **scope boundary,
not a regression**. `make check` is the source of truth for what CI enforces.
