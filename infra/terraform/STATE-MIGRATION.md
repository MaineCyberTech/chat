# Chat Terraform State Isolation & Locking Migration (BLOCKER)

**Status: BLOCKED — do not run `terraform init`/`plan`/`apply` against the shared
production state until this migration is owner-approved and completed.**

## Current state (audited metadata only)

- Backend: S3-compatible DigitalOcean Spaces `sfo3`, bucket
  `chat-terraform-state`, key `infra/terraform.tfstate`.
- The same bucket **and key** are used by both development
  (`infra-development.yml`) and production (`deploy-production.yml`), so a prod
  plan/apply can mutate or replace the dev state (and vice versa).
- `use_lockfile` is **not enabled** and bucket versioning has not been verified.
  `infra-dev` and prod jobs also have independent concurrency groups, so two
  different workflows can race the same state object.
- Existing workflows still hard-code bucket `chat-terraform-state` and/or rely
  on the static backend in `versions.tf`.
- The state bucket `chat-terraform-state-development` appears in the Spaces
  inventory but is not referenced by the current config; it is **legacy/unverified**
  and must not be assumed to contain current state or deleted without owner
  approval.
- No Terraform state was read, copied, or changed during the P0 audit/CI work.
  `versions.tf` was intentionally left unchanged so nothing can orphan/lose
  state automatically.
- Repository safety guards:
  - Both `deploy-production.yml` (manual `apply_infrastructure=true`) and
    `infra-development.yml` (`apply=true`) refuse Terraform apply/import unless
    repository variable `CHAT_TERRAFORM_STATE_ISOLATED=true` is set.
  - Push to `main` only resolves the existing droplet IP through the
    DigitalOcean API and deploys the app; it never runs Terraform.

## Exact migration plan (owner-operated; no live apply here)

Perform every read-only step before any write. Use a least-privilege Spaces key
with read/list on the state buckets first; retain a separate backup copy outside
git/CI artifacts. Never print state contents or commit state/tfvars.

1. **Inventory and verify current objects (read-only).**
   - Confirm which environment(s) the single key currently represents by listing
     object metadata/versioning (not contents) with `aws s3api
list-object-versions` / `head-object` using the S3 endpoint
     `https://sfo3.digitaloceanspaces.com`.
   - Check whether `chat-terraform-state` versioning is enabled and record the
     current object version IDs. Confirm whether
     `chat-terraform-state-development` is legacy (no current object/state).
   - If versioning is disabled or no backup copy can be made, create a snapshot
     copy of the object (owner-approved bucket/key) **before** enabling or
     changing anything. Keep the previous version/object retained for rollback.

2. **Choose isolated state coordinates (owner decision).**
   - Recommended:
     - dev: bucket `chat-terraform-state-development` (or a new dedicated
       owner-approved bucket) with key `infra/dev/terraform.tfstate`
     - prod: a separate bucket/key (for example
       `chat-terraform-state-production` if owner creates it) with key
       `infra/prod/terraform.tfstate`
   - Do **not** reuse the same bucket+key for both environments. Do not copy
     dev state into the prod key; production state must be built/imported from
     verified prod resources only.

3. **Copy and verify state (no live infra changes).**
   - Enable/confirm versioning on the source and destination buckets.
   - Copy the current source object version to the chosen dev key using a
     server-side `aws s3api copy-object` (or copy to a new bucket), recording
     source version ID and destination version ID.
   - Download both objects to a root-only temporary location and compare
     SHA-256 hashes and state metadata (`terraform state list -state=<copy>` or
     JSON inspection of resource addresses/serial/lineage) — do not print or
     commit contents.
   - Verify with a `terraform init -reconfigure` against the **new dev backend
     only** in an isolated admin workspace; scan a plan for unexpected
     destroy/replace actions and resolve drift separately. Do not apply.
   - For production, start from an empty prod backend only after confirming
     which prod resources actually exist; build an explicit import plan in the
     isolated backend and review it. Do not import dev state.

4. **Enable locking and update config/workflows together (owner cutover).**
   - Only after destination buckets are confirmed versioned and state is copied
     and verified, change `versions.tf`/workflow backend config to the isolated
     per-environment coordinates (prefer `env/backend.dev.hcl` /
     `env/backend.prod.hcl` or `-backend-config` per environment) and add
     `use_lockfile = true` (requires Terraform >= 1.10; repo currently pins
     `~1.10` / `~1.15`).
   - Update `infra-development.yml` and the manual apply path of
     `deploy-production.yml` to use the matching env backend config. Do not
     enable lockfile on the old shared key as a substitute for splitting state.
   - Run `terraform init -reconfigure` + read-only plan in the isolated admin
     workspace and verify lock acquisition/release against a throwaway object or
     documented lock test. Confirm no `.tflock` remains after plan.

5. **Owner cutover and rollback.**
   - Retain the old bucket/key and object versions (no delete) for at least the
     owner-approved retention window; record the source/destination bucket,
     keys, version IDs, and verification commands in the root-only operational
     record.
   - After cutover and a green plan-only verification, set repository variable
     `CHAT_TERRAFORM_STATE_ISOLATED=true` only when both dev and prod paths have
     verified isolated backends, versioning, and locking.
   - Rollback: restore the previous object version or repoint the backend to the
     retained copy; do not run apply until a plan shows the expected shape.

## Required operator inputs still open

- Least-privilege read-only Spaces listing key to verify existing objects and
  legacy buckets.
- Owner decision on bucket names/keys (and whether to create a dedicated prod
  bucket), versioning retention, and cutover approval.
- Required workflow secrets: `SSH_ALLOWED_IPS` (observed missing from secret
  names), `DO_API_TOKEN`, `CF_ZONE_ID`, `CF_API_TOKEN`, `AWS_ACCESS_KEY_ID`,
  `AWS_SECRET_ACCESS_KEY`, `CI_SSH_PUBLIC_KEY`, `CI_SSH_PRIVATE_KEY`,
  `CI_SSH_FINGERPRINT`, and the production environment's values.
