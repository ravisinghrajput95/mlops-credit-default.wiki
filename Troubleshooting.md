# Troubleshooting

Symptom → cause → fix. Most of these cost real time at least once.

## Local stack

| Symptom | Cause | Fix |
| --- | --- | --- |
| MLflow or Postgres suddenly unreachable | Docker Desktop stops on its own | `open -a Docker`, wait, then `make up` |
| An image build dies with `DeadlineExceeded` | Same — the daemon went away mid-build | Restart Docker and rebuild; it is not a repo defect |
| Port 5000 connects then resets | macOS AirPlay Receiver holds it | MLflow is published on 5001 |
| MLflow returns 403 to in-container calls | MLflow 3 rejects unrecognised `Host` headers as a DNS-rebinding defence | The service name is in `--allowed-hosts` |
| MLflow hands clients its own artifact path | Missing `--serve-artifacts` | Already set in compose |
| `publish_model.py` fails on `localhost:5001` | It resolves `@champion` through local MLflow | Bring up `postgres` and `mlflow` first |

## Container and image

| Symptom | Cause | Fix |
| --- | --- | --- |
| Image size gate disagrees between laptop and CI | `docker image inspect` reports *compressed* size under Docker Desktop's containerd snapshotter and *uncompressed* under overlay2 on a runner | The gate measures compressed bytes, which is also what a registry bills |
| mypy/pytest/ruff end up in the runtime image | `uv sync` installs the default dependency-group unless you pass `--no-dev` | Already passed in the Dockerfile |
| Dependencies resolve differently than tested | An older `uv` reading a newer `uv.lock` resolves differently instead of failing | `uv` is pinned in the Dockerfile to the version that wrote the lock |
| Image is ~290 MB larger than expected | The `xgboost` PyPI wheel bundles CUDA libraries a CPU container cannot use | Use `xgboost-cpu` |
| Container deploys then will not start on Cloud Run | Built natively on arm64 | `docker build --platform linux/amd64` |

## Cloud Run

| Symptom | Cause | Fix |
| --- | --- | --- |
| Revision produces **no logs at all** | The runtime service account lacks `roles/logging.logWriter`; Cloud Run writes stdout as the runtime identity | Granted in `infra/gcp/iam.tf`. Note this never bites the default compute SA, which has `roles/editor` |
| Deploy fails `ERROR_CONNECTION_FAILED` with nothing in the logs | The port is not open yet — anything loading a model on the FastAPI startup path keeps the socket closed, because uvicorn binds only after lifespan returns | The model loads on a worker thread; `/ready` reports 503 meanwhile |
| Startup is extraordinarily slow | `cpu_idle = true` throttles CPU outside a request, and container startup counts as outside | `startup_cpu_boost = true`, which applies only to the startup window |
| A deploy silently disables authentication | `gcloud run deploy --set-env-vars` **replaces the whole environment**, wiping what Terraform set. `REQUIRE_AUTH` then defaults to `false`, so it does not fail closed | Use `--update-env-vars`. Terraform owns the service config; the workflow owns only the image |
| A post-deploy smoke test passes against a wide-open service | It probed `/health`, which is public by design and answers 200 either way | Assert a *protected* endpoint returns 401 to an anonymous caller |

## Terraform

| Symptom | Cause | Fix |
| --- | --- | --- |
| `accessNotConfigured` creating a service account | `iam.googleapis.com` not enabled | It is in the enabled-services list |
| Budget fails while billable resources succeed | The Billing Budgets API rejects user ADC without an attached quota project — the exact inverse of "budget first" | `billing_project` + `user_project_override` on the provider |
| Billable resources created despite a failed budget | Ordering was left to Terraform's scheduler | They `depends_on` the budget explicitly |
| `ALREADY_EXISTS` on the Workload Identity pool or provider | Soft-deleted from a previous `destroy`, not gone | Undelete and import both — see [[Cloud Runbook]] |
| Provider list returns `NOT_FOUND` | Its pool is soft-deleted; providers cannot be listed under a deleted pool | Undelete the pool first, then list |
| Cloud Run plan output is fully redacted | `api_keys` is marked sensitive, so Terraform redacts the whole env block | Expected. Reviewability traded for keeping the key out of CI logs |

## CI/CD

| Symptom | Cause | Fix |
| --- | --- | --- |
| CD does nothing on push | Guarded by `if: vars.GCP_PROJECT_ID != ''` | Intentional — it skips rather than sitting red on a repo that was never deployed |
| CD goes red after a teardown | The Actions variables still point at destroyed infrastructure | Delete them — see [[Cloud Runbook]] |
| A workflow smoke test passes without asserting anything | Waiting for the first 200 from `/health` now succeeds immediately, since the port opens before the model loads | Wait for a terminal status (`ok` or `degraded`), not the first response |

## GitHub repository

| Symptom | Cause | Fix |
| --- | --- | --- |
| `GH006: Cannot force-push to this branch` on `main` | `allow_force_pushes` is false. `enforce_admins: false` exempts admins from required checks and reviews, but **not** from the force-push block | Relax, push, restore — see below |
| A merged PR's commits vanish from `git log main` after a history rewrite | The rewrite changed every descendant SHA, orphaning the old merge commits | Harmless. GitHub retains PR commits, so the PR still renders with its diff; they are simply no longer reachable from `main` |

### Force-pushing to `main`

Only for a deliberate history rewrite. `main` is unprotected between steps 1 and
3, so run 3 even if 2 fails — restoring protection matters more than landing the
push.

```bash
REPO=ravisinghrajput95/mlops-credit-default

# 0. Back up the current config, and the branch tip, before anything.
gh api "repos/$REPO/branches/main/protection" > /tmp/protection-backup.json
git branch backup/pre-rewrite

# 1. Relax. NOTE: the GET response above is NOT a valid PUT body -- it wraps
#    booleans in {"enabled": ...} objects and omits required_pull_request_reviews
#    and restrictions, which the PUT demands explicitly as null. Write the body
#    by hand, mirroring the backup, with allow_force_pushes true.
gh api -X PUT "repos/$REPO/branches/main/protection" --input protect-force-on.json

# 2. Push.
git push --force-with-lease origin main

# 3. Restore, with allow_force_pushes back to false.
gh api -X PUT "repos/$REPO/branches/main/protection" --input protect-restore.json
```

The push reports `Bypassed rule violations ... 3 of 3 required status checks are
expected` — the checks did not run against the new SHAs. Confirm CI goes green on
`main` afterwards rather than assuming the pre-rewrite runs still apply.
