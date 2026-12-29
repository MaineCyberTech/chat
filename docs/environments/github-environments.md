# GitHub Environments

The repository uses GitHub Environments for deployment gating.

## Defined Environments

### `development`

- **Trigger**: Push to `develop` branch or manual dispatch
- **Domain**: `chat.mainecybertech.us`
- **Workflow**: `deploy-development.yml`

### `production`

- **Trigger**: Push to `main` branch (application deploy only; resolves the
  existing droplet IP via the DO API) or manual `workflow_dispatch`
- **Terraform apply**: Manual `workflow_dispatch` only with
  `apply_infrastructure=true` + `confirmation=APPLY-PRODUCTION`, after state
  migration (`CHAT_TERRAFORM_STATE_ISOLATED=true`)
- **Domain**: `chat.mainecybertech.com`
- **Workflow**: `deploy-production.yml`

## Setup

1. In GitHub repo Settings → Environments, create both `development` and `production`
2. Add required reviewers for `production` (recommended)
3. Configure environment secrets (DO token, SSH keys, etc.) per environment

## Branch Strategy

```
main      → production app deploy on push (no Terraform apply)
develop   → development app deploy on push
feature/* → CI only (no deploy)
```
