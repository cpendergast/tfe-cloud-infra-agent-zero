# Tech Context
**Version:** 2.0 | **Updated:** 2026-03-10

## Terraform Stack

| Component | Version | Notes |
|---|---|---|
| Terraform Enterprise | `>= v202501-1` | Self-hosted or HCP Terraform Plus; required for Sentinel |
| Terraform CLI | `>= 1.9.0` | Must match TFE-supported version; OpenTofu not compatible with TFE Sentinel |
| AWS Provider | `~> 5.0` | `hashicorp/aws` |
| AzureRM Provider | `~> 4.0` | `hashicorp/azurerm` |
| AzureAD Provider | `~> 3.0` | `hashicorp/azuread` |
| Google Provider | `~> 6.0` | `hashicorp/google` |
| Kubernetes Provider | `~> 2.0` | for EKS/AKS/GKE post-provisioning |
| Helm Provider | `~> 2.0` | for cluster bootstrapping |
| Random Provider | `~> 3.0` | for suffix generation |
| Null Provider | `~> 3.0` | avoid where possible |
| Wiz Provider | `~> 1.0` | `wiz-sec/wiz` — for Wiz project/policy config |

### versions.tf Template
```hcl
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
  }
}
```

---

## Terraform Enterprise Architecture

All plan and apply operations run inside TFE. Local `terraform apply` is blocked for `staging` and `prod` by Sentinel policy. TFE is the single control plane for all three clouds.

```
TFE Organization: <org-name>
├── Projects
│   ├── aws-dev        → Workspaces: aws-dev-networking, aws-dev-eks, ...
│   ├── aws-staging
│   ├── aws-prod
│   ├── azure-dev
│   ├── azure-staging
│   ├── azure-prod
│   ├── gcp-dev
│   ├── gcp-staging
│   └── gcp-prod
├── Policy Sets (Sentinel)
│   ├── global         → Attached to ALL workspaces
│   ├── prod-only      → Attached to *-prod projects only
│   └── wiz-gate       → Calls Wiz API; hard-mandatory; prod only
└── Variable Sets
    ├── aws-credentials  → Dynamic provider credential config (OIDC)
    ├── azure-credentials
    └── gcp-credentials
```

### Workspace Naming
```
<cloud>-<env>-<component>
```
Examples: `aws-prod-networking`, `azure-staging-aks`, `gcp-dev-gke`

### Workspace Settings (all workspaces)
- **Execution mode:** Remote (TFE agents) — never Local
- **Auto-apply:** `dev` only; `staging` and `prod` require human confirmation in TFE UI
- **Terraform version:** Pinned to match `required_version` in `versions.tf`
- **Remote state sharing:** Enabled within the same TFE Project; cross-project sharing requires explicit config

---

## TFE Run Pipeline

Every workspace run follows this fixed sequence. Sentinel executes between Plan and Apply and cannot be bypassed without a recorded override in the audit log.

```
VCS Push / API Trigger / Manual Run
  │
  ▼
[1] Fetch & Clone         — TFE clones repo at commit SHA
  │
  ▼
[2] terraform init        — installs providers from TFE Private Registry
  │
  ▼
[3] terraform plan        — generates plan with dynamic cloud credentials
  │
  ▼
[4] Cost Estimation       — TFE native cost delta (advisory; shown in UI)
  │
  ▼
[5] Sentinel Policy Check — ALL policies evaluated; hard-mandatory blocks apply
  │   ├── global/required-tags.sentinel        [hard-mandatory]
  │   ├── global/encryption-required.sentinel  [hard-mandatory]
  │   ├── global/no-public-access.sentinel     [hard-mandatory]
  │   ├── global/iam-no-wildcards.sentinel     [hard-mandatory]
  │   ├── global/tls-required.sentinel         [hard-mandatory]
  │   ├── prod-only/cmk-required.sentinel      [hard-mandatory]
  │   ├── prod-only/prevent-destroy.sentinel   [hard-mandatory]
  │   └── prod-only/wiz-findings-gate.sentinel [hard-mandatory]
  │
  ▼
[6] Human Confirmation    — required for staging + prod; dev auto-applies
  │
  ▼
[7] terraform apply
  │
  ▼
[8] Run Tasks (Post-apply) — Terratest webhook; Wiz re-scan notification
```

---

## Authentication — Dynamic Provider Credentials (Zero Trust, No Static Keys)

TFE mints short-lived OIDC tokens for each run. No cloud credentials are stored as static workspace variables anywhere.

### AWS
```hcl
# TFE Variable Set: aws-credentials
# TFC_AWS_PROVIDER_AUTH = true
# TFC_AWS_RUN_ROLE_ARN  = arn:aws:iam::<account>:role/tfe-run-<env>

provider "aws" {
  region = var.region
  # Credentials injected automatically by TFE per-run
}

# IAM trust policy for TFE dynamic credentials
data "aws_iam_policy_document" "tfe_assume" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.tfe.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "app.terraform.io:aud"
      values   = ["aws.workload.identity"]
    }
    condition {
      test     = "StringLike"
      variable = "app.terraform.io:sub"
      # Scoped to specific org + project + workspace + run phase
      values   = ["organization:${var.tfe_org}:project:${var.tfe_project}:workspace:${var.tfe_workspace}:run_phase:*"]
    }
  }
}
```

### Azure
```hcl
# TFE Variable Set: azure-credentials
# TFC_AZURE_PROVIDER_AUTH = true
# TFC_AZURE_CLIENT_ID     = <app-registration-client-id>
# ARM_SUBSCRIPTION_ID, ARM_TENANT_ID

provider "azurerm" {
  features {}
  use_oidc = true
  # Credentials injected automatically by TFE per-run
}
```

### GCP
```hcl
# TFE Variable Set: gcp-credentials
# TFC_GCP_PROVIDER_AUTH             = true
# TFC_GCP_RUN_SERVICE_ACCOUNT_EMAIL = tfe-run-<env>@<project>.iam.gserviceaccount.com
# TFC_GCP_WORKLOAD_PROVIDER_NAME    = projects/<n>/locations/global/workloadIdentityPools/<pool>/providers/<p>

provider "google" {
  project = var.project_id
  region  = var.region
  # Credentials injected automatically by TFE per-run
}
```

### Local Dev (read-only, dev environment only)
```bash
# Engineers use cloud SSO for local inspection only — never local apply on staging/prod
aws sso login --profile dev-readonly
az login --tenant <tenant-id>
gcloud auth application-default login

# TFE CLI for speculative plans only
# TFE_TOKEN: generate a user/team token in TFE UI → User Settings → Tokens
export TFE_TOKEN=<your-tfe-user-token>
terraform login app.terraform.io
terraform plan   # speculative — shows output but does not queue an apply
```

---

## State Management — TFE Native

TFE manages all Terraform state. No external S3/Azure Storage/GCS state backends are used for workspace state.

| Feature | TFE Behavior |
|---|---|
| Encryption | AES-256 at rest, TLS 1.3 in transit |
| Versioning | Full state version history with rollback in UI |
| Locking | Automatic run-based locking — no DynamoDB/blob leases needed |
| Access control | Team-based RBAC at workspace level |
| Audit log | All state reads/writes logged in TFE audit trail |
| Cross-workspace | `tfe_outputs` data source |

```hcl
# Cross-workspace state reference
data "tfe_outputs" "networking" {
  organization = var.tfe_org
  workspace    = "${var.cloud}-${var.environment}-networking"
}

locals {
  vpc_id     = data.tfe_outputs.networking.values.vpc_id
  subnet_ids = data.tfe_outputs.networking.values.private_subnet_ids
}
```

---

## Private Module Registry

All approved modules are published to the TFE Private Module Registry. Application teams consume modules only from the registry.

```hcl
# Registry module source
module "vpc" {
  source  = "app.terraform.io/<org>/vpc/aws"
  version = "~> 2.0"
}
module "vnet" {
  source  = "app.terraform.io/<org>/vnet/azurerm"
  version = "~> 1.0"
}
module "gcp_vpc" {
  source  = "app.terraform.io/<org>/vpc/google"
  version = "~> 1.0"
}
```

Publishing a new module version triggers a TFE webhook that runs module validation and Sentinel checks before the version is listed as available.

---

## Toolchain

| Tool | Purpose | Run When |
|---|---|---|
| `checkov` | Static analysis — CIS/WAF/NIST checks | Pre-commit |
| `tfsec` | Terraform-specific security scanning | Pre-commit |
| `terraform validate` | Syntax + provider schema validation | Pre-commit |
| `terraform fmt -check` | Formatting enforcement | Pre-commit |
| **Sentinel** | Policy-as-code — enforced in TFE run pipeline | Every TFE plan |
| TFE Cost Estimation | Cost delta display | Every TFE plan |
| `terratest` | Integration tests (Go) | TFE Run Task (post-apply) |
| `terraform-docs` | Auto-generate README from module | Pre-commit |
| `trivy` | Container + IaC vulnerability scanning | Pre-commit |
| `tflint` | Provider-specific linting | Pre-commit |
| Wiz IaC scan (`wizcli`) | Shift-left IaC policy enforcement | Pre-commit + VCS CI |
| Wiz findings gate | Runtime CSPM gate — all clouds | Sentinel (prod) |

### Pre-commit Config (`.pre-commit-config.yaml`)
```yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.96.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
      - id: terraform_tfsec
      - id: terraform_checkov
      - id: terraform_docs
        args:
          - --hook-config=--path-to-file=README.md
          - --hook-config=--add-to-existing-file=true
```

---

## AWS WAF Alignment

| Pillar | Key Controls |
|---|---|
| Operational Excellence | CloudTrail in all regions, Config rules, SSM for patching |
| Security | IAM Analyzer, Wiz CSPM (CIS benchmark), GuardDuty, Macie |
| Reliability | Multi-AZ by default, Circuit breakers, Health checks |
| Performance Efficiency | Right-sizing tags, Compute Optimizer integration |
| Cost Optimization | Cost allocation tags required, TFE cost estimation, Budgets alerts |
| Sustainability | Graviton instance preference, S3 Intelligent-Tiering |

## Azure WAF Alignment

| Pillar | Key Controls |
|---|---|
| Reliability | Availability Zones, paired regions for DR, health probes |
| Security | Wiz CSPM, Private Endpoints, Azure Policy |
| Cost Optimization | Tags for cost center, TFE cost estimation, Advisor integration |
| Operational Excellence | Azure Monitor, Diagnostic settings on all resources |
| Performance Efficiency | Autoscale policies, proximity placement groups for latency-sensitive |

## GCP WAF Alignment

| Pillar | Key Controls |
|---|---|
| Operational Excellence | Cloud Operations Suite, Error Reporting, Trace |
| Security | Wiz CSPM, VPC-SC, CMEK everywhere |
| Reliability | Regional resources by default, SLO monitoring via Cloud Monitoring |
| Performance Efficiency | Sole-tenant nodes where isolation required |
| Cost Optimization | Labels on all resources, TFE cost estimation, committed-use discounts |

---

## Wiz Integration

Wiz is the single CSPM/CNAPP platform across all three clouds. The Wiz findings gate runs inside a Sentinel policy at the prod promotion gate — not as a separate CI script.

See `techContext.md` Wiz connector module patterns under each cloud section in `systemPatterns.md`, and the full Sentinel policy implementation in `testing-patterns.md#wiz-findings-gate.sentinel`.

---

## Secrets Management

```
Per-cloud native secrets engines (primary):
├── AWS:   AWS Secrets Manager (not Parameter Store for secrets)
├── Azure: Azure Key Vault (Premium SKU in prod for HSM-backed keys)
└── GCP:   GCP Secret Manager (with CMEK and automatic replication)

TFE integration: cloud-native secrets referenced at runtime via
  data sources — never stored as plaintext in TFE workspace variables.
  All TFE sensitive variables marked sensitive=true and never logged.

Rule: Terraform outputs must never expose secret values.
      Use data sources to reference secrets at runtime, not in state.
```
