# Deployment Policy

## Tiers

### Dev (development)

- **Trigger**: Auto-deploy on push to `develop`
- **Approval**: None (CI must pass)
- **Environment**: chat.mainecybertech.us
- **Deploy Type**: `deploy-development.yml`

### RC (release candidate)

- **Trigger**: Manual `workflow_dispatch` on `develop`
- **Approval**: All status checks required (lint, typecheck, test, build, E2E)
- **Environment**: Staging (same droplet, separate compose project)
- **Validation**: Health check + smoke test required

### Production

- **Trigger**: Push to `main` deploys the application only; manual
  `workflow_dispatch` for production changes
- **Terraform apply**: Manual-only `workflow_dispatch` with
  `apply_infrastructure=true` and `confirmation=APPLY-PRODUCTION`; protected
  `production` environment with required reviewers; saved-plan apply with no
  `-auto-approve`; requires `CHAT_TERRAFORM_STATE_ISOLATED=true` after the
  `infra/terraform/STATE-MIGRATION.md` cutover. Push never applies Terraform.
- **Approval**: Environment approval required (`provision`/`build-images`/`deploy`
  use `environment: production`)
- **Environment**: chat.mainecybertech.com
- **Deploy Type**: `deploy-production.yml`
- **Rollback**: Supported via `rollback_sha` input

### Hotfix

- **Trigger**: Emergency manual `workflow_dispatch`
- **Approval**: Protected `production` environment approval remains required;
  requires post-deployment audit within 24 hours
- **Process**: Branch from `main`, minimal fix, PR review, deploy, notify #operations, schedule post-mortem

## Database Changes

Deploys ship application images only. Schema, RLS policies, functions, and seed
data are applied through versioned, reviewed channels — never from a deploy
workflow. See [Database Change & Deploy Governance](database-change-governance.md).
