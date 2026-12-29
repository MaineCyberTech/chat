# Terraform — DigitalOcean Droplet Provisioning

## Overview

Provisions a single Ubuntu 24.04 droplet with Docker pre-installed via cloud-init,
registers an SSH key, creates DNS A records, configures a fail-closed firewall (SSH
restricted to `ssh_allowed_ips`, Cloudflare-only 80/443, LiveKit TCP/5349 + UDP/3478

- UDP/7882-7892), and optionally creates DigitalOcean monitoring alerts.

## BLOCKER — do not init/plan/apply yet

The backend currently uses **one shared bucket and key for both dev and prod**
(`chat-terraform-state` / `infra/terraform.tfstate`), has no `use_lockfile`
setting, and bucket versioning is unverified. A plan/apply from either workflow
can read/write the other environment's state. Do not run `terraform init`,
`plan`, or `apply` against this backend until the owner-approved copy/verify +
cutover in [`STATE-MIGRATION.md`](STATE-MIGRATION.md) is complete and repository
variable `CHAT_TERRAFORM_STATE_ISOLATED=true` is set. `versions.tf` is
intentionally unchanged until that cutover so nothing can orphan/lose state.

Other prerequisites/blockers observed in the audit:

- Required `SSH_ALLOWED_IPS` secret was not present in the observed repository/
  environment secret names; the variable is **required** and fail-closed (it is
  never defaulted to `0.0.0.0/0`). Populate it with trusted operator CIDRs.
- Production has no live droplet in the latest inventory; the manual production
  workflow resolves the existing droplet via the DO API on push/app-only runs
  and fails clearly if none exists. Use the explicit manual apply path only
  after state isolation and environment approval.
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (Spaces state backend) and other
  CI secrets must exist in the environment the job attaches; do not commit real
  tfvars/state.

## Variables

| Variable                 | Description                                                         | Example                 |
| ------------------------ | ------------------------------------------------------------------- | ----------------------- |
| `do_token`               | DigitalOcean API token (sensitive)                                  | env secret              |
| `environment`            | `development` or `production`                                       | `development`           |
| `region`                 | DO region                                                           | `nyc3`                  |
| `droplet_size`           | Droplet size                                                        | `s-1vcpu-512mb-10gb`    |
| `domain`                 | Base domain                                                         | `mainecybertech.us`     |
| `cloudflare_zone_id`     | Cloudflare Zone ID                                                  | env secret              |
| `cloudflare_api_token`   | Cloudflare API token (sensitive)                                    | env secret              |
| `alert_email`            | Email for DO monitoring alerts (`""` disables)                      | `ops@mainecybertech.us` |
| `ci_public_key`          | CI SSH public key (cloud-init)                                      | `ssh-ed25519 ...`       |
| `ci_ssh_key_fingerprint` | CI SSH key fingerprint (md5)                                        | env secret              |
| `ssh_allowed_ips`        | Required comma-separated operator CIDRs for SSH; rejects world-open | `203.0.113.0/24`        |

> DigitalOcean CPU/memory/disk alerts are only created when `alert_email` is
> set (`main.tf`). Leave it empty and those alerts are skipped.

## Validation (safe; no state/secrets)

PR and manual syntax validation runs in `.github/workflows/terraform-validate.yml`:
`terraform fmt -check -recursive`, `terraform init -backend=false -input=false
-lockfile=readonly`, and `terraform validate`. It uses no backend, credentials,
state, or secrets and never plans/applies. Local equivalent (safe):

```bash
cd infra/terraform
terraform fmt -check -recursive
# In an isolated workspace with no backend/credentials:
terraform init -backend=false -input=false -lockfile=readonly
terraform validate
```

Do not run local `init`/`plan`/`apply` against the shared backend until the state
migration is done.

## CI workflows

- **`terraform-validate.yml`** — PR/manual fmt + `-backend=false` validate only.
- **`deploy-production.yml`** — **app deploy on push `main`** resolves the
  existing production droplet through the DigitalOcean API and never touches
  Terraform state. **Terraform apply is manual-only**:
  `workflow_dispatch` with `apply_infrastructure=true` and input
  `confirmation=APPLY-PRODUCTION`, under the protected `production` environment
  (required reviewer approval). It refuses unless
  `CHAT_TERRAFORM_STATE_ISOLATED=true`, imports existing resources without
  best-effort `|| true`, creates a local saved plan (`terraform plan -out=tfplan`
  on the runner only; never uploaded because it embeds secrets), and applies it
  with `terraform apply -input=false tfplan` (no `-auto-approve`).
- **`infra-development.yml`** — manual-only; defaults to read-only plan. A
  no-secret `validate` job runs fmt/validate with `-backend=false` first.
  Imports and apply require explicit `apply=true`, the protected `development`
  environment, and `CHAT_TERRAFORM_STATE_ISOLATED=true`; apply uses a saved plan
  file without `-auto-approve`. Plan-only runs do not import/mutate state.

## Secrets used by CI

| Secret                                        | Maps to / purpose                                    |
| --------------------------------------------- | ---------------------------------------------------- |
| `DO_API_TOKEN`                                | `TF_VAR_do_token`; DO API lookup for app-only deploy |
| `CF_API_TOKEN`                                | `TF_VAR_cloudflare_api_token`                        |
| `CF_ZONE_ID`                                  | `TF_VAR_cloudflare_zone_id`                          |
| `SSH_ALLOWED_IPS`                             | `TF_VAR_ssh_allowed_ips` (required, fail-closed)     |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | Terraform Spaces state backend                       |
| `CI_SSH_PUBLIC_KEY` / `CI_SSH_FINGERPRINT`    | Droplet SSH key / fingerprint                        |
| `CI_SSH_PRIVATE_KEY`                          | SSH readiness check / deploy                         |
| `ALERT_EMAIL`                                 | Optional monitoring alert email                      |

## Resources Created

- `digitalocean_droplet` — Ubuntu 24.04 with Docker via cloud-init
- `digitalocean_firewall` — SSH restricted to `ssh_allowed_ips`, HTTP/HTTPS
  restricted to Cloudflare ranges, LiveKit TCP/5349 + UDP/3478 + UDP/7882-7892
- `cloudflare_dns_record` (×2) — A records for `chat` and `chat-api`
- optional `digitalocean_monitor_alert` (×3) when `alert_email` is non-empty

## Environments

- **development**: `chat.mainecybertech.us` / `chat-api.mainecybertech.us`
- **production**: `chat.mainecybertech.com` / `chat-api.mainecybertech.com`

## Outputs

| Output         | Description            |
| -------------- | ---------------------- |
| `droplet_id`   | Droplet ID             |
| `droplet_ip`   | Public IPv4 address    |
| `frontend_url` | Frontend HTTPS URL     |
| `api_url`      | API HTTPS URL          |
| `domain`       | Registered domain name |
