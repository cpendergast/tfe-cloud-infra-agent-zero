# State Backend Schemas & Remote State Structure
**Version:** 1.0 | **Updated:** 2026-03-10

## State Key Convention

```
<cloud>/<environment>/<module-or-component>.tfstate
```

Examples:
```
aws/dev/networking.tfstate
aws/dev/eks-cluster.tfstate
aws/prod/networking.tfstate
azure/staging/vnet.tfstate
gcp/prod/gke-platform.tfstate
```

---

## AWS Backend

### Infrastructure
```hcl
# S3 Bucket (one per environment)
# Name: <org>-tfstate-<account-id>-<region>
resource "aws_s3_bucket" "tfstate" {
  bucket = "${var.org}-tfstate-${data.aws_caller_identity.current.account_id}-${data.aws_region.current.name}"
  tags   = local.common_tags
}
resource "aws_s3_bucket_versioning" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  versioning_configuration { status = "Enabled" }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.tfstate.arn
    }
    bucket_key_enabled = true
  }
}
resource "aws_s3_bucket_public_access_block" "tfstate" {
  bucket                  = aws_s3_bucket.tfstate.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# DynamoDB Lock Table (one per region)
resource "aws_dynamodb_table" "tfstate_lock" {
  name         = "${var.org}-tfstate-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  attribute {
    name = "LockID"
    type = "S"
  }
  server_side_encryption {
    enabled     = true
    kms_key_arn = aws_kms_key.tfstate.arn
  }
  tags = local.common_tags
}
```

### Backend Config (partial — injected at `terraform init`)
```hcl
terraform {
  backend "s3" {
    encrypt = true
    # bucket, key, region, dynamodb_table, kms_key_id via -backend-config
  }
}
```

### init command
```bash
terraform init \
  -backend-config="bucket=${TF_STATE_BUCKET}" \
  -backend-config="key=${TF_STATE_KEY}" \
  -backend-config="region=${AWS_REGION}" \
  -backend-config="dynamodb_table=${TF_LOCK_TABLE}" \
  -backend-config="kms_key_id=${TF_KMS_KEY_ARN}" \
  -backend-config="encrypt=true"
```

---

## Azure Backend

### Infrastructure
```hcl
# Storage Account
resource "azurerm_storage_account" "tfstate" {
  name                     = "${var.org}tfstate${var.environment}"
  resource_group_name      = var.rg_name
  location                 = var.location
  account_tier             = "Standard"
  account_replication_type = var.environment == "prod" ? "ZRS" : "LRS"
  min_tls_version          = "TLS1_2"
  enable_https_traffic_only = true
  blob_properties {
    versioning_enabled = true
    delete_retention_policy { days = 90 }
    container_delete_retention_policy { days = 90 }
  }
  identity { type = "SystemAssigned" }
  tags = local.common_tags
}
resource "azurerm_storage_account_customer_managed_key" "tfstate" {
  count              = var.environment == "prod" ? 1 : 0
  storage_account_id = azurerm_storage_account.tfstate.id
  key_vault_id       = var.key_vault_id
  key_name           = var.cmk_key_name
}

# Container
resource "azurerm_storage_container" "tfstate" {
  name                 = "tfstate"
  storage_account_name = azurerm_storage_account.tfstate.name
  container_access_type = "private"
}
```

### Backend Config
```hcl
terraform {
  backend "azurerm" {
    # storage_account_name, container_name, key, subscription_id, tenant_id via -backend-config
    use_oidc = true
  }
}
```

### init command
```bash
terraform init \
  -backend-config="storage_account_name=${TF_STATE_SA}" \
  -backend-config="container_name=tfstate" \
  -backend-config="key=${TF_STATE_KEY}" \
  -backend-config="subscription_id=${ARM_SUBSCRIPTION_ID}" \
  -backend-config="tenant_id=${ARM_TENANT_ID}" \
  -backend-config="use_oidc=true"
```

---

## GCP Backend

### Infrastructure
```hcl
resource "google_storage_bucket" "tfstate" {
  name          = "${var.org}-tfstate-${var.project_id}"
  location      = var.region
  project       = var.project_id
  force_destroy = false
  uniform_bucket_level_access = true
  versioning { enabled = true }
  retention_policy {
    retention_period = 31536000 # 365 days
  }
  encryption {
    default_kms_key_name = var.cmek_key_name
  }
  logging {
    log_bucket = var.log_bucket
  }
  labels = local.common_labels
}
resource "google_storage_bucket_iam_binding" "tfstate_admin" {
  bucket  = google_storage_bucket.tfstate.name
  role    = "roles/storage.objectAdmin"
  members = [var.terraform_sa_member]
  condition {
    title      = "terraform-ci-only"
    expression = "resource.name.startsWith(\"projects/_/buckets/${google_storage_bucket.tfstate.name}\")"
  }
}
```

### Backend Config
```hcl
terraform {
  backend "gcs" {
    # bucket, prefix via -backend-config
  }
}
```

### init command
```bash
terraform init \
  -backend-config="bucket=${TF_STATE_BUCKET}" \
  -backend-config="prefix=${TF_STATE_PREFIX}"
```

---

## Remote State References (Cross-Module)

```hcl
# Read outputs from another state file within the same cloud/env
data "terraform_remote_state" "networking" {
  backend = "s3"  # or "azurerm" / "gcs"
  config = {
    bucket = var.tf_state_bucket
    key    = "${var.cloud}/${var.environment}/networking.tfstate"
    region = var.region  # AWS only
  }
}

locals {
  vpc_id     = data.terraform_remote_state.networking.outputs.vpc_id
  subnet_ids = data.terraform_remote_state.networking.outputs.private_subnet_ids
}
```

**Rule:** Always prefer remote state data sources over hardcoded IDs. Module outputs are the contract.
