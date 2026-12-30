# Production Deploy Overview

## Target

- Droplet: Chat Platform Production
- Domains: `chat.mainecybertech.com` / `chat-api.mainecybertech.com`
- Environment: `production`

## Prerequisites

Same as development, plus:

1. Domain `mainecybertech.com` managed in DigitalOcean DNS
2. GitHub Environment `production` with required reviewers (recommended)

## Provisioning (One-Time) — manually gated and currently blocked

> **Blocker:** dev and prod currently share `chat-terraform-state` /
> `infra/terraform.tfstate` without a state lockfile. Do not run Terraform
> against live state until the owner-approved migration in
> [`infra/terraform/STATE-MIGRATION.md`](../../infra/terraform/STATE-MIGRATION.md)
> is complete and `CHAT_TERRAFORM_STATE_ISOLATED=true` is set. Terraform apply
> is never triggered by a push: use `workflow_dispatch` on
> `deploy-production.yml` with `apply_infrastructure=true` and
> `confirmation=APPLY-PRODUCTION`, under the protected `production` environment
> (required reviewer), after `SSH_ALLOWED_IPS` and the other environment secrets
> exist.

```bash
cd infra/terraform
cp terraform.tfvars.example terraform.tfvars
# Edit: do_token, environment="production", domain="mainecybertech.com",
#       ssh_allowed_ips, ci_ssh_key_fingerprint/ci_public_key
# Review STATE-MIGRATION.md before any init/plan/apply.
terraform init
terraform plan
terraform apply
```

## Post-Provision Setup (One-Time)

```bash
ssh root@<droplet-ip>
git clone <repo-url> /opt/chat
cd /opt/chat

cp infra/docker/.env.prod.example infra/docker/.env.prod
# Edit with production Supabase credentials

docker compose -f infra/docker/docker-compose.prod.yml up -d
```

## Deploy (manual infrastructure apply + app deploy)

- **Push to `main`** deploys the application only (after the protected
  `production` environment approval): it validates, builds/pushes images,
  resolves the existing production droplet IP via the DigitalOcean API, and
  deploys the containers. It **never touches Terraform state or applies
  infrastructure**.
- **Manual `workflow_dispatch`** of `deploy-production.yml` can run an
  app-only deploy (`apply_infrastructure=false`, default), or explicitly run
  Terraform with `apply_infrastructure=true` **and**
  `confirmation=APPLY-PRODUCTION` (plus protected environment approval and
  `CHAT_TERRAFORM_STATE_ISOLATED=true`). Terraform uses a saved plan and no
  `-auto-approve`.

GitHub Actions will:

1. Validate
2. Build and push images tagged `:latest` / commit SHA
3. Resolve/deploy to the production droplet
4. Health check against `https://chat-api.mainecybertech.com/healthz`

## Rollback

```bash
# SSH into droplet
ssh root@<droplet-ip>
cd /opt/chat

# Pull previous image tag
docker pull ghcr.io/<owner>/chat-api:<previous-sha>
docker pull ghcr.io/<owner>/chat-web:<previous-sha>

# Tag and restart
export API_IMAGE=ghcr.io/<owner>/chat/api:<previous-sha>
export WEB_IMAGE=ghcr.io/<owner>/chat/web:<previous-sha>
docker compose -f infra/docker/docker-compose.prod.yml up -d
```

## Monitoring

Check container health:

```bash
docker compose -f infra/docker/docker-compose.prod.yml ps
docker stats chat-api-prod chat-web-prod
```

View logs:

```bash
docker compose -f infra/docker/docker-compose.prod.yml logs -f --tail=100
```
