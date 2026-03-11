# Quick Start
**Version:** 2.0 | **Updated:** 2026-03-10

## Every Session — Boot Sequence

```
1. Load Memory Bank (type): startup

2. Review active context: activeContext.md
   Review progress: progress.md

3. Pick a task from progress.md backlog

4. Submit task in PLAN format (see below)

5. After PLAN approval: BUILD
   After BUILD diff review: QA
   After QA pass: approved
   After apply: Document it. Update the memory bank.

6. Clear context: /compact
```

---

## Startup Prompt

Paste this at the start of each session after loading the agent:

```
startup

Load the memory bank. Confirm you have read:
- toc.md
- projectbrief.md
- activeContext.md
- progress.md
- systemPatterns.md
- projectRules.md

Confirm the Four Sacred Rules are in effect.
Report current environment status and any in-progress tasks.
```

---

## Task Prompt Template

```
Task name: <short descriptive name>

Context:
- Cloud(s): AWS | Azure | GCP | All
- Module path: modules/<cloud>/<category>/<name>  (or TFE registry)
- Related modules: <list any dependencies>
- Related MB sections: systemPatterns.md#<section>

Desired outcome:
<What should exist after this task is complete — observable behavior>

Acceptance criteria:
1. <Specific verifiable condition>
2. <Specific verifiable condition>
3. tfsec clean (no HIGH/CRITICAL) at pre-commit
4. checkov clean (CIS Level 2) at pre-commit
5. All Sentinel hard-mandatory policies pass in TFE speculative plan
6. Terratest suite passes (TFE Run Task post-apply)
7. Wiz findings gate passes (prod promotion only)

Historical context:
<Link to related tasks in tasks/ or prior decisions in decisions.md>

Constraints:
- Follow systemPatterns.md#<relevant section>
- <Any do/don't specific to this task>
- Zero Trust checklist in projectRules.md must pass
- Module must be published to TFE Private Registry before consumed by root modules

Instructions:
This is the PLAN phase. Propose a reuse-first implementation plan citing TFE registry modules and Memory Bank sections. Do not write code until this plan is approved.
```

---

## Common Commands

| Command | Effect |
|---|---|
| `startup` | Load Memory Bank, report status |
| `BUILD` | Implement approved plan in sandbox branch |
| `QA` | Run tfsec, checkov, terraform validate; confirm Sentinel passes in speculative plan |
| `approved` | Apply via TFE (confirm in TFE UI for staging/prod) |
| `Document it. Update the memory bank.` | DOCS phase — update MB and task log |
| `/compact` or `/clear` | Clear session context, prepare for next task |

---

## Bootstrap (First Run Only)

TFE itself must be set up before any workspace can run. One-time bootstrap steps:

### Step 1 — TFE Organization & Projects
```bash
# Create TFE org and projects via TFE API or UI
# Projects: aws-dev, aws-staging, aws-prod, azure-*, gcp-*
```

### Step 2 — Dynamic Provider Credentials (per cloud, per environment)
```bash
# AWS: bootstrap/aws/ — creates OIDC provider + IAM roles for each TFE workspace
cd bootstrap/aws
terraform init && terraform apply -var="tfe_org=<org>"

# Azure: bootstrap/azure/ — creates App Registrations with federated credentials
cd bootstrap/azure
terraform init && terraform apply -var="tfe_org=<org>"

# GCP: bootstrap/gcp/ — creates Workload Identity Pool + SA bindings
cd bootstrap/gcp
terraform init && terraform apply -var="tfe_org=<org>"
```

### Step 3 — TFE Variable Sets
Create Variable Sets in TFE UI with the OIDC config outputs from Step 2:
- `aws-credentials` → `TFC_AWS_PROVIDER_AUTH=true`, `TFC_AWS_RUN_ROLE_ARN=<arn>` per workspace
- `azure-credentials` → `TFC_AZURE_PROVIDER_AUTH=true`, `TFC_AZURE_CLIENT_ID=<id>` per workspace
- `gcp-credentials` → `TFC_GCP_PROVIDER_AUTH=true`, `TFC_GCP_RUN_SERVICE_ACCOUNT_EMAIL=<email>` per workspace

### Step 4 — Sentinel Policy Sets
Attach policy sets to TFE projects in TFE UI:
- `global` policy set → All projects
- `prod-only` policy set → `aws-prod`, `azure-prod`, `gcp-prod` projects
- Configure `wiz-findings-gate` policy parameters (`wiz_api_url`, `wiz_token`, `wiz_project_id`) as sensitive policy set parameters

### Step 5 — VCS Integration
Connect each TFE workspace to the VCS repo with the correct working directory:
```
aws-dev-networking → environments/aws/dev/ (trigger on changes)
aws-staging-networking → environments/aws/staging/
...etc
```

### Step 6 — Publish Seed Modules
```bash
# Tag and push first module versions to trigger TFE registry publishing
git tag modules/aws/networking/vpc/v1.0.0
git push origin modules/aws/networking/vpc/v1.0.0
```
