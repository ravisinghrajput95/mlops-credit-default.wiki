# Cloud Runbook

Everything targets GCP's always-free tier. `terraform destroy` is the intended
steady state, so the normal lifecycle is up → demonstrate → down.

## Bringing it up from a torn-down state

Order matters. Steps 1–2 are the ones people skip and then spend an hour on.

### 1. Undelete the Workload Identity pool, then its provider

`terraform destroy` does not fully delete either. Both go into a **30-day
soft-delete, separately**, and undeleting the pool does not bring the provider
back with it.

```bash
PROJECT=<your project id>

gcloud iam workload-identity-pools undelete github-pool \
  --location=global --project="$PROJECT"

# Only NOW can the provider be listed. While the pool is deleted this returns
# NOT_FOUND -- the resource easiest to forget is the one you cannot see.
gcloud iam workload-identity-pools providers list \
  --location=global --workload-identity-pool=github-pool \
  --project="$PROJECT" --show-deleted

gcloud iam workload-identity-pools providers undelete github-provider \
  --location=global --workload-identity-pool=github-pool --project="$PROJECT"
```

Check the deadline before assuming this will work:

```bash
gcloud iam workload-identity-pools list --location=global \
  --project="$PROJECT" --show-deleted --format='value(name,state,expireTime)'
```

Past `expireTime` the resources are gone for good and the config recreates them
cleanly — no import needed, but the GitHub Actions variable for the provider
changes and must be updated.

### 2. Import both before applying

Skipping this makes the apply fail with `ALREADY_EXISTS` against resources
nothing can show you.

```bash
make cloud-init

cd infra/gcp
terraform import -var-file=terraform.tfvars \
  google_iam_workload_identity_pool.github \
  "projects/$PROJECT/locations/global/workloadIdentityPools/github-pool"

terraform import -var-file=terraform.tfvars \
  google_iam_workload_identity_pool_provider.github \
  "projects/$PROJECT/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
```

### 3. Apply — twice, and that is not a mistake

`var.image` defaults to a hello-world placeholder, because Artifact Registry does
not exist yet and there is nowhere to push a real image to. So the first apply
necessarily ships the placeholder:

```bash
make cloud-plan     # sanity-check before anything billable
make cloud-up
```

The billing budget is created before any resource that can spend money, enforced
with an explicit `depends_on` rather than left to Terraform's scheduler.

### 4. Publish the champion model

Cloud Run loads the model from GCS; there is no MLflow server in the cloud.

```bash
GCS_MODEL_URI="gs://<artifacts bucket>/models/champion" make publish-model
```

This resolves the `@champion` alias through the **local** MLflow, so the compose
stack has to be up. See [[Local Development]].

### 5. Wire up CI/CD and let it deploy the real image

`terraform output github_actions_variables` prints exactly what the workflows
need. Set them as repository variables:

```bash
cd infra/gcp
terraform output -json github_actions_variables \
  | python -c 'import json,sys,subprocess
for k,v in json.load(sys.stdin).items():
    subprocess.run(["gh","variable","set",k,"--body",v],check=True)'
```

The CD job is guarded by `if: vars.GCP_PROJECT_ID != ''`, so it skips silently
until these exist — which is why the workflow does not sit red on a repository
that has never been deployed.

Then trigger it. CD builds on an amd64 runner, so it handles the architecture
problem for you:

```bash
gh workflow run cd.yml --ref main
```

## Tearing it down

```bash
make cloud-down
```

Then remove the Actions variables, or the next push to `main` fires CD against
infrastructure that no longer exists and goes red:

```bash
for v in GCP_DEPLOY_SA GCP_PROJECT_ID GCP_REGION GCP_WIF_PROVIDER \
         GCS_MODEL_URI GCS_PREDICTION_PREFIX; do gh variable delete "$v"; done
```

Mark any live deployment inactive too, so the repository stops advertising a
production environment that is gone:

```bash
gh api repos/<owner>/<repo>/deployments -q '.[].id' | while read id; do
  gh api -X POST "repos/<owner>/<repo>/deployments/$id/statuses" \
    -f state=inactive -f description="Infrastructure destroyed."
done
```

### Verifying it is really gone

```bash
cd infra/gcp && terraform state list | grep -v '^data\.'   # expect nothing
gcloud storage ls                                          # expect no buckets
gcloud run services list --region <region>                 # expect nothing
```

## Building an image by hand

Only needed if you are bypassing CD. This is an arm64 Mac; Cloud Run is amd64. A
native build pushes and deploys without complaint and then fails to start.

```bash
docker build --platform linux/amd64 -f docker/Dockerfile -t <tag> .
```
