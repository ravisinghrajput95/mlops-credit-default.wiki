# Credit Default Prediction — operator's wiki

A production-shaped ML system for predicting credit-card default: data contract,
MLflow registry with gated promotion, FastAPI serving, drift monitoring,
delayed-label loop, Terraform on GCP, CI/CD.

## The README is canonical. This wiki is not.

**Every design decision and every measured number lives in
[the README](https://github.com/ravisinghrajput95/mlops-credit-default#readme).**
Nothing here restates a metric, a threshold, a resource count or a benchmark —
duplicating a derived number is how it goes stale, and this project has already
been bitten twice by exactly that (a threshold table that outlived the model it
was computed against, and a registry version pinned in prose that moved on
without it).

So the split is deliberate:

| | Where |
| --- | --- |
| Why a decision went the way it did, and what it cost | README |
| Any number produced by running something | README |
| What to type, in what order, to operate the thing | here |

If the two ever disagree, the README wins and this page is wrong.

## Pages

- **[[Cloud Runbook]]** — bringing GCP up and tearing it down, and the traps that
  only appear on a real apply.
- **[[Local Development]]** — the compose stack, ports, and day-to-day commands.
- **[[Troubleshooting]]** — symptom → cause → fix.

## The one thing to know before touching the cloud

`terraform destroy` is the intended steady state. The stack is torn down between
demos and costs nothing while it is down. It is *not* a permanently running
service, and no URL in this project is expected to answer.
