# Test task: changes in this fork

This repository is a fork of [remast/gobuff_realworld_example_app](https://github.com/remast/gobuff_realworld_example_app), a Buffalo (Go) implementation of the RealWorld app.

The application code is unchanged. The fork changes only the CI/CD pipeline and the runtime configuration, so the service can be built into a container image, pushed to Amazon ECR and deployed through a GitOps repository with ArgoCD.

Upstream baseline: `1d23654` ("removed renovate"). Every commit after it belongs to this fork.

## Summary of changes

| File | Change |
|---|---|
| `.github/workflows/main.yml` | **Removed.** The upstream workflow published to `ghcr.io/remast/...` with a personal token. |
| `.github/workflows/release.yml` | **Added.** Versions the build, runs the tests, builds the image, pushes it to ECR and triggers the deploy. |
| `.github/workflows/deploy.yml` | **Added.** A reusable workflow that you can also run by hand. It deploys a given image version through the GitOps repo and syncs ArgoCD. |
| `Dockerfile` | Sets `GO_ENV` through a build argument. The default is `test`. |
| `database.yml` | The `test` environment now reads its connection settings from separate `DB_*` variables. A new `testci` environment is added for the CI tests. |

## CI/CD pipeline

```
push to main / manual run
        │
        ▼
   ┌─────────┐    ┌──────────┐
   │ version │    │   test   │  (continue-on-error)
   └────┬────┘    └────┬─────┘
        └──────┬───────┘
               ▼
        ┌─────────────┐
        │    build    │  docker build → push to ECR
        └──────┬──────┘
               ▼
        ┌─────────────┐
        │   deploy    │  → deploy.yml
        └─────────────┘
               │
               ├─ Update gitops  (akokshar/test-task-gitops: deploy.yml)
               └─ Sync ArgoCD app (akokshar/test-task-gitops: app-status.yml)
```

### `release.yml` (workflow name: "Build")

- **Triggers:** a push to `main`, or a manual run (`workflow_dispatch`).
- **Concurrency:** one run per ref. Runs that are already in progress are not cancelled.
- **`version` job:** sets the version to `<VERSION_MAJOR_MINOR>.<run_number>`, for example `0.1.42`, and also records the short commit SHA. Both are written to the run summary.
- **`test` job:**
  - Starts a `postgres:16` service container and loads `migrations/schema.sql` with `psql`.
  - Runs `go test -v ./...` with `GO_ENV=testci`, so the tests use the `testci` database settings, which point at this service container.
  - The job is marked `continue-on-error: true`. The upstream tests fail, and passing them is outside the scope of this task.
- **`build` job:**
  - Authenticates to AWS through GitHub OIDC by assuming the role `arn:aws:iam::777394163166:role/ConrainerImageBuilder` in `us-east-1`. No long-lived AWS keys are stored.
  - Logs in to ECR and builds with Buildx, using the GitHub Actions cache.
  - Pushes `test-task-service` with three tags: `<version>`, `<sha_short>` and `latest`.
  - Adds the OCI labels `version`, `revision` and `source`.
- **`deploy` job:** calls `deploy.yml` with the computed version. Secrets are passed with `secrets: inherit`.

### `deploy.yml` (workflow name: "Deploy")

- **Triggers:**
  - `workflow_call`, from `release.yml`.
  - `workflow_dispatch`, to deploy any existing image version by hand. Use this for a rollback or a redeploy.
- **Input:** `version`, the image tag to deploy.
- **Jobs:**
  1. **Update gitops:** calls `akokshar/test-task-gitops/.github/workflows/deploy.yml@main` with `service_name: test-task-service` and the version. That workflow updates the image tag in the GitOps repo.
  2. **Sync ArgoCD app:** calls `akokshar/test-task-gitops/.github/workflows/app-status.yml@main` for the app `services-test-task-service` with `sync: "true"`. It syncs the ArgoCD application and waits until the app reports its status.
- **Required repository secrets:**

  | Secret | Purpose |
  |---|---|
  | `GITOPS_REPO_TOKEN` | Write access to the GitOps repo. It is passed to that repo's workflow as `GITOPS_TOKEN`. |
  | `ARGOCD_CI_TOKEN` | Authenticates to the ArgoCD API to sync the app and check its status. |
