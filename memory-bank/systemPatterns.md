# System Patterns
**Version:** 1.0 | **Updated:** 2026-03-10

All patterns below are canonical. When implementing, cite this file and section (e.g., `systemPatterns.md#Module Structure`). Do not deviate without an ADR entry.

---

## Module Structure

Every Terraform module follows this exact layout:

```
modules/<cloud>/<category>/<module-name>/
├── main.tf          # Primary resources only
├── variables.tf     # All inputs with type constraints and validation
├── outputs.tf       # All outputs — never expose secrets
├── versions.tf      # Required providers + version constraints
├── README.md        # Usage, inputs, outputs, compliance notes
└── tests/
    └── <module>_test.go   # Terratest suite
```

**Rules:**
- `main.tf` must not exceed 150 lines; split into `<resource>.tf` if needed
- All variables must have `type`, `description`, and `validation` blocks where applicable
- Sensitive outputs must use `sensitive = true`
- No `count` on resources where `for_each` is applicable (avoids index churn)

---

## Root Module Structure

```
environments/
├── aws/
│   ├── dev/
│   ├── staging/
│   └── prod/
├── azure/
│   ├── dev/
│   ├── staging/
│   └── prod/
└── gcp/
    ├── dev/
    ├── staging/
    └── prod/

Each environment dir:
├── main.tf          # Module calls only — no inline resources
├── variables.tf
├── outputs.tf
├── backend.tf       # Remote state config (no inline values — use partial config)
├── providers.tf     # Provider config with assume_role / workload identity
└── terraform.tfvars.example
```

**Rule:** Root modules call child modules. They do not define resources inline.

---

## Naming Convention

```
<cloud>-<env>-<region-short>-<resource-type>-<purpose>
```

Examples:
- `aws-prod-use1-sg-api-ingress`
- `az-staging-eus2-vnet-platform`
- `gcp-dev-uc1-subnet-private-services`

Region short codes:
| Cloud | Region | Short |
|---|---|---|
| AWS | us-east-1 | use1 |
| AWS | us-west-2 | usw2 |
| Azure | eastus2 | eus2 |
| Azure | westus2 | wus2 |
| GCP | us-central1 | uc1 |
| GCP | us-east1 | ue1 |

---

## Required Tags / Labels

All resources must carry these tags (enforced by Sentinel `global/required-tags.sentinel` — hard-mandatory):

```hcl
# AWS / GCP labels / Azure tags — same keys everywhere
locals {
  common_tags = {
    environment   = var.environment        # dev | staging | prod
    team          = var.team               # platform | data | apps | security
    cost_center   = var.cost_center        # FinOps allocation code
    managed_by    = "terraform"
    repo          = var.repo               # github.com/org/repo
    data_class    = var.data_class         # public | internal | confidential | restricted
  }
}
```

**Note:** `data_class` drives encryption and access control policy automatically in all modules.

---

## Zero Trust Patterns

### Identity — No Implicit Trust

```hcl
# AWS — always use IAM roles with conditions, never long-lived keys
data "aws_iam_policy_document" "assume" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [var.oidc_provider_arn]
    }
    condition {
      test     = "StringEquals"
      variable = "${var.oidc_issuer}:sub"
      values   = [var.service_account_subject]
    }
  }
}

# Azure — use managed identity, never service principal secrets
resource "azurerm_user_assigned_identity" "workload" {
  name                = "${local.prefix}-mid-${var.purpose}"
  resource_group_name = var.resource_group_name
  location            = var.location
  tags                = local.common_tags
}

# GCP — use Workload Identity Federation, never service account keys
resource "google_service_account" "workload" {
  account_id   = "${local.prefix}-sa-${var.purpose}"
  display_name = "${var.purpose} workload identity"
  project      = var.project_id
}
resource "google_service_account_iam_binding" "wi_binding" {
  service_account_id = google_service_account.workload.name
  role               = "roles/iam.workloadIdentityUser"
  members            = [var.k8s_service_account_member]
}
```

### Network — Deny by Default

```hcl
# AWS Security Group — deny all, allow explicit only
resource "aws_security_group" "zero_trust" {
  name        = "${local.prefix}-sg-${var.purpose}"
  description = var.purpose
  vpc_id      = var.vpc_id
  tags        = local.common_tags
  # No inline ingress/egress — use aws_security_group_rule resources
  # This prevents rule drift and enables for_each on rules
}
# Always explicit; never 0.0.0.0/0 on ingress without WAF in front

# Azure NSG — default deny built into subnet association
resource "azurerm_network_security_group" "zero_trust" {
  name                = "${local.prefix}-nsg-${var.purpose}"
  location            = var.location
  resource_group_name = var.resource_group_name
  tags                = local.common_tags
  security_rule {
    name                       = "deny-all-inbound"
    priority                   = 4096
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

# GCP — VPC Firewall default deny (implied), explicit allow only
resource "google_compute_firewall" "allow_internal" {
  name    = "${local.prefix}-fw-allow-internal"
  network = var.network_name
  project = var.project_id
  allow {
    protocol = "tcp"
    ports    = var.allowed_ports
  }
  source_ranges = [var.internal_cidr]
  target_tags   = [var.target_tag]
}
```

### Encryption — Always, Everywhere

```hcl
# AWS — KMS CMK for all storage
resource "aws_kms_key" "cmk" {
  description             = "${var.purpose} CMK"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  policy                  = data.aws_iam_policy_document.kms_policy.json
  tags                    = local.common_tags
}
# Rule: deletion_window_in_days >= 30; enable_key_rotation = true always

# Azure — customer-managed key via Key Vault
resource "azurerm_key_vault_key" "cmk" {
  name         = "${local.prefix}-cmk-${var.purpose}"
  key_vault_id = var.key_vault_id
  key_type     = "RSA"
  key_size     = 4096
  key_opts     = ["decrypt", "encrypt", "sign", "unwrapKey", "verify", "wrapKey"]
  rotation_policy {
    automatic {
      time_before_expiry = "P30D"
    }
    expire_after         = "P365D"
    notify_before_expiry = "P29D"
  }
}

# GCP — CMEK via Cloud KMS
resource "google_kms_crypto_key" "cmek" {
  name            = "${local.prefix}-cmek-${var.purpose}"
  key_ring        = var.key_ring_id
  rotation_period = "7776000s" # 90 days
  lifecycle {
    prevent_destroy = true
  }
}
```

---

## IAM Least Privilege Pattern

```hcl
# AWS — conditions required on all cross-account / cross-service trust
# Never: actions = ["*"] or resources = ["*"] without explicit waiver ADR

# Azure — use built-in roles where possible; custom roles only with ADR
resource "azurerm_role_assignment" "example" {
  scope                = var.scope
  role_definition_name = var.role_definition_name  # never "Owner" in prod
  principal_id         = var.principal_id
  condition            = var.abac_condition         # Always define ABAC conditions
  condition_version    = "2.0"
}

# GCP — prefer predefined roles; custom roles only with ADR
# Org policy: constraints/iam.disableServiceAccountCreation on non-platform projects
```

---

## Remote State Pattern

TFE manages all workspace state natively. Root modules do **not** include a `backend` block — TFE injects the remote backend automatically when the workspace is connected to a VCS repo.

```hcl
# No backend.tf needed in workspace root modules.
# TFE handles state storage, encryption, versioning, and locking.

# Cross-workspace state reference (replaces terraform_remote_state data source)
data "tfe_outputs" "networking" {
  organization = var.tfe_org
  workspace    = "${var.cloud}-${var.environment}-networking"
}

locals {
  vpc_id     = data.tfe_outputs.networking.values.vpc_id
  subnet_ids = data.tfe_outputs.networking.values.private_subnet_ids
}
```

**Rules:**
- Never add a `backend` block to workspace root modules — TFE manages this
- Use `tfe_outputs` data source for all cross-workspace references — never hardcode resource IDs
- State access is controlled by TFE Team permissions (not bucket policies)
- State encryption, versioning, and audit logging are handled by TFE automatically

---

## Lifecycle Rules

```hcl
# Production resources that should never be accidentally destroyed
lifecycle {
  prevent_destroy = true
}

# Zero-downtime replacement pattern
lifecycle {
  create_before_destroy = true
}

# Ignore tag drift from external systems (e.g., cost tools)
lifecycle {
  ignore_changes = [tags["LastModified"]]
}
```

---

## Data Sources Over Hardcoding

```hcl
# Always look up, never hardcode
data "aws_caller_identity" "current" {}
data "aws_region" "current" {}
data "azurerm_client_config" "current" {}
data "google_project" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id
  region     = data.aws_region.current.name
}
```

---

## Cross-Cloud Pattern: Private Connectivity

All inter-cloud traffic uses private connectivity — never the public internet:
- **AWS ↔ Azure:** ExpressRoute + Direct Connect (dedicated circuit pair)
- **AWS ↔ GCP:** Dedicated Interconnect + Direct Connect
- **Azure ↔ GCP:** Cloud Interconnect + ExpressRoute

Terraform modules for interconnects are in `modules/connectivity/`.
