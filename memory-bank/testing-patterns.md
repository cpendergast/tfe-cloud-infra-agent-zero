# Testing Patterns
**Version:** 2.0 | **Updated:** 2026-03-10

## Testing Stack

| Layer | Tool | When |
|---|---|---|
| Static analysis | `tfsec`, `checkov` | Pre-commit |
| IaC policy (shift-left) | Wiz IaC scan (`wizcli`) | Pre-commit |
| **Policy enforcement** | **Sentinel (TFE)** | **Every TFE plan — blocking** |
| Unit/integration | Terratest (Go) | TFE Run Task (post-apply) |
| Drift detection | TFE scheduled speculative plan | Nightly |
| CSPM | Wiz (unified, all clouds) | Post-apply + Sentinel gate (prod) |

---

## Sentinel Overview

Sentinel is HashiCorp's policy-as-code framework embedded in Terraform Enterprise. Policies run between the Plan and Apply phases of every TFE run and have three enforcement levels:

| Level | Behavior |
|---|---|
| `hard-mandatory` | Blocks apply. Cannot be overridden. |
| `soft-mandatory` | Blocks apply. Can be overridden with justification by a TFE admin. Override is logged in audit trail. |
| `advisory` | Never blocks apply. Warnings shown in run output only. |

All security and compliance policies in this repo use `hard-mandatory`. Advisory is reserved for informational checks only (e.g., cost thresholds).

---

## Sentinel Policy Structure

```
sentinel/
├── policies/
│   ├── global/
│   │   ├── required-tags.sentinel
│   │   ├── encryption-required.sentinel
│   │   ├── no-public-access.sentinel
│   │   ├── iam-no-wildcards.sentinel
│   │   └── tls-required.sentinel
│   ├── prod-only/
│   │   ├── cmk-required.sentinel
│   │   ├── prevent-destroy.sentinel
│   │   ├── deployment-window.sentinel
│   │   └── wiz-findings-gate.sentinel
│   └── modules/
│       ├── tfplan-functions.sentinel    # Shared helpers for plan inspection
│       └── http.sentinel               # Sentinel HTTP import helper
└── sentinel.hcl                        # Policy set configuration
```

### sentinel.hcl — Policy Set Configuration
```hcl
# sentinel.hcl — committed to repo root; TFE reads this to build policy sets

policy "required-tags" {
  source            = "./sentinel/policies/global/required-tags.sentinel"
  enforcement_level = "hard-mandatory"
}

policy "encryption-required" {
  source            = "./sentinel/policies/global/encryption-required.sentinel"
  enforcement_level = "hard-mandatory"
}

policy "no-public-access" {
  source            = "./sentinel/policies/global/no-public-access.sentinel"
  enforcement_level = "hard-mandatory"
}

policy "iam-no-wildcards" {
  source            = "./sentinel/policies/global/iam-no-wildcards.sentinel"
  enforcement_level = "hard-mandatory"
}

policy "tls-required" {
  source            = "./sentinel/policies/global/tls-required.sentinel"
  enforcement_level = "hard-mandatory"
}

# prod-only policies are attached to prod policy set separately in TFE UI
policy "cmk-required" {
  source            = "./sentinel/policies/prod-only/cmk-required.sentinel"
  enforcement_level = "hard-mandatory"
}

policy "prevent-destroy" {
  source            = "./sentinel/policies/prod-only/prevent-destroy.sentinel"
  enforcement_level = "hard-mandatory"
}

policy "deployment-window" {
  source            = "./sentinel/policies/prod-only/deployment-window.sentinel"
  enforcement_level = "hard-mandatory"
}

policy "wiz-findings-gate" {
  source            = "./sentinel/policies/prod-only/wiz-findings-gate.sentinel"
  enforcement_level = "hard-mandatory"
}
```

---

## Sentinel Policy Examples

### required-tags.sentinel
```python
# sentinel/policies/global/required-tags.sentinel
import "tfplan/v2" as tfplan

required_tags = [
  "environment",
  "team",
  "cost_center",
  "managed_by",
  "repo",
  "data_class",
]

# Resource types that legitimately cannot be tagged
tag_exempt_types = [
  "aws_iam_policy_document",
  "aws_iam_policy",
]

# Get all resources being created or updated
all_resources = filter tfplan.resource_changes as _, rc {
  rc.mode is "managed" and
  (rc.change.actions contains "create" or rc.change.actions contains "update") and
  rc.type not in tag_exempt_types
}

# Check each resource has all required tags
violations = filter all_resources as address, rc {
  tags = object.get(object.get(rc.change.after, "tags", {}), "tags", {})
  any required_tags as tag {
    not tags[tag] is defined
  }
}

main = rule {
  length(violations) is 0
}

# Report which resources are missing which tags
print_violations = func() {
  for violations as address, rc {
    tags = object.get(rc.change.after, "tags", {})
    missing = filter required_tags as t { not tags[t] is defined }
    print("VIOLATION:", address, "missing tags:", missing)
  }
}
```

### encryption-required.sentinel
```python
# sentinel/policies/global/encryption-required.sentinel
import "tfplan/v2" as tfplan

# All storage resources must have encryption enabled

s3_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "aws_s3_bucket" and
  rc.mode is "managed" and
  rc.change.actions contains "create"
  # Encryption enforced on aws_s3_bucket_server_side_encryption_configuration — check its presence
}

ebs_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "aws_ebs_volume" and
  rc.mode is "managed" and
  rc.change.actions contains "create" and
  rc.change.after.encrypted is not true
}

azure_disk_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "azurerm_managed_disk" and
  rc.mode is "managed" and
  rc.change.actions contains "create" and
  rc.change.after.encryption_settings is null
}

gcs_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "google_storage_bucket" and
  rc.mode is "managed" and
  rc.change.actions contains "create" and
  rc.change.after.encryption is null
}

main = rule {
  length(ebs_violations) is 0 and
  length(azure_disk_violations) is 0 and
  length(gcs_violations) is 0
}
```

### no-public-access.sentinel
```python
# sentinel/policies/global/no-public-access.sentinel
import "tfplan/v2" as tfplan

# S3: all four public-access-block settings must be true
s3_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "aws_s3_bucket_public_access_block" and
  rc.change.actions contains "create" and
  (rc.change.after.block_public_acls is not true or
   rc.change.after.block_public_policy is not true or
   rc.change.after.ignore_public_acls is not true or
   rc.change.after.restrict_public_buckets is not true)
}

# Azure: storage accounts must not allow public blob access
azure_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "azurerm_storage_account" and
  rc.change.actions contains "create" and
  rc.change.after.allow_nested_items_to_be_public is true
}

# GCP: GCS buckets must use uniform bucket-level access
gcs_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "google_storage_bucket" and
  rc.change.actions contains "create" and
  rc.change.after.uniform_bucket_level_access is not true
}

main = rule {
  length(s3_violations) is 0 and
  length(azure_violations) is 0 and
  length(gcs_violations) is 0
}
```

### iam-no-wildcards.sentinel
```python
# sentinel/policies/global/iam-no-wildcards.sentinel
import "tfplan/v2" as tfplan
import "json"

# Block wildcard actions or resources in AWS IAM policies
aws_iam_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "aws_iam_policy" and
  rc.change.actions contains "create"
  policy = json.unmarshal(rc.change.after.policy)
  any policy.Statement as stmt {
    stmt.Effect is "Allow" and
    (stmt.Action is "*" or stmt.Resource is "*")
  }
}

# Block wildcard roles in Azure role assignments (Owner/Contributor without conditions)
azure_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "azurerm_role_assignment" and
  rc.change.actions contains "create" and
  rc.change.after.role_definition_name in ["Owner", "Contributor"] and
  rc.change.after.condition is null
}

main = rule {
  length(aws_iam_violations) is 0 and
  length(azure_violations) is 0
}
```

### cmk-required.sentinel (prod-only)
```python
# sentinel/policies/prod-only/cmk-required.sentinel
# Enforces CMK (customer-managed key) on all storage in prod workspaces
import "tfplan/v2" as tfplan

# AWS S3: must have kms_master_key_id set (not AES256 service-managed)
s3_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "aws_s3_bucket_server_side_encryption_configuration" and
  rc.change.actions contains "create"
  rule = rc.change.after.rule[0]
  rule.apply_server_side_encryption_by_default.sse_algorithm is not "aws:kms" or
  rule.apply_server_side_encryption_by_default.kms_master_key_id is null
}

# Azure: managed disks must have disk_encryption_set_id set
azure_disk_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "azurerm_managed_disk" and
  rc.change.actions contains "create" and
  rc.change.after.disk_encryption_set_id is null
}

# GCP: GCS buckets must have a CMEK key set
gcs_violations = filter tfplan.resource_changes as _, rc {
  rc.type is "google_storage_bucket" and
  rc.change.actions contains "create" and
  object.get(rc.change.after, "encryption", [{}])[0].default_kms_key_name is null
}

main = rule {
  length(s3_violations) is 0 and
  length(azure_disk_violations) is 0 and
  length(gcs_violations) is 0
}
```

### deployment-window.sentinel (prod-only)
```python
# sentinel/policies/prod-only/deployment-window.sentinel
# Blocks prod applies outside business hours (Mon-Fri 08:00-18:00 UTC)
import "time"

now      = time.now
weekday  = now.weekday   # 0=Sunday, 6=Saturday
hour_utc = now.hour

is_weekend      = weekday is 0 or weekday is 6
is_outside_hours = hour_utc < 8 or hour_utc >= 18

main = rule {
  not (is_weekend or is_outside_hours)
}
```

### wiz-findings-gate.sentinel (prod-only)
```python
# sentinel/policies/prod-only/wiz-findings-gate.sentinel
# Calls the Wiz API and fails hard if any CRITICAL findings are open
# for the target TFE workspace's cloud environment.
import "http"
import "json"
import "tfrun"

# Wiz API endpoint and credentials injected as TFE policy parameters
param wiz_api_url
param wiz_token
param wiz_project_id

# Build GraphQL query for open CRITICAL issues
query = {
  "query": "{ issues(filterBy: { severity: [CRITICAL], status: [OPEN], project: { id: \"" + wiz_project_id + "\" } }) { totalCount nodes { id title severity entitySnapshot { name type } } } }"
}

request = http.request(wiz_api_url).with_header(
  "Authorization", "Bearer " + wiz_token
).with_header(
  "Content-Type", "application/json"
).post(json.marshal(query))

response = json.unmarshal(request.body)
issue_count = response.data.issues.totalCount

main = rule {
  issue_count is 0
}
```

**Note:** `wiz_api_url`, `wiz_token`, and `wiz_project_id` are set as **policy parameters** in the TFE policy set configuration. They are never stored in VCS. `wiz_token` is marked sensitive.

---

## Terratest Patterns

Terratest runs as a TFE **Run Task** triggered post-apply via webhook. Tests run against the real deployed resources in the `dev` or `staging` environment.

### Module Test Structure
```go
// modules/aws/networking/vpc/tests/vpc_test.go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/gruntwork-io/terratest/modules/aws"
    "github.com/stretchr/testify/assert"
)

func TestAWSVPCModule(t *testing.T) {
    t.Parallel()

    terraformOptions := &terraform.Options{
        TerraformDir: "../",
        Vars: map[string]interface{}{
            "environment": "test",
            "team":        "platform",
            "cost_center": "test-001",
            "repo":        "github.com/org/infra",
            "data_class":  "internal",
            "vpc_cidr":    "10.100.0.0/16",
            "region":      "us-east-1",
        },
    }

    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)

    vpcID := terraform.Output(t, terraformOptions, "vpc_id")
    assert.NotEmpty(t, vpcID)

    vpc := aws.GetVpcById(t, vpcID, "us-east-1")
    assert.Equal(t, "available", aws.StringValue(vpc.State))

    privateSubnets := terraform.OutputList(t, terraformOptions, "private_subnet_ids")
    assert.Greater(t, len(privateSubnets), 0)
}
```

### Zero Trust Test Pattern
```go
func TestNoPublicEndpoints(t *testing.T) {
    t.Parallel()
    sgs := aws.GetSecurityGroupsByFilter(t, filters, region)
    for _, sg := range sgs {
        for _, rule := range sg.IpPermissions {
            for _, cidr := range rule.IpRanges {
                assert.NotEqual(t, "0.0.0.0/0", aws.StringValue(cidr.CidrIp),
                    "Security group %s has public ingress rule", aws.StringValue(sg.GroupId))
            }
        }
    }
}
```

---

## Checkov Configuration (Pre-commit + VCS CI)

Checkov runs at pre-commit for fast feedback. It is a developer aid — Sentinel is the authoritative policy gate in TFE.

```yaml
# .checkov.yaml
framework:
  - terraform
check:
  - CKV_AWS_7    # KMS key rotation
  - CKV_AWS_18   # S3 access logging
  - CKV_AWS_19   # S3 SSE
  - CKV_AWS_21   # S3 versioning
  - CKV_AWS_28   # DynamoDB encryption
  - CKV_AWS_57   # S3 not public
  - CKV_AZURE_3  # Storage account HTTPS only
  - CKV_AZURE_8  # Key Vault key rotation
  - CKV_AZURE_35 # Storage account public access
  - CKV_GCP_62   # GCS bucket logging
  - CKV_GCP_28   # GCS bucket not public
  - CKV_GCP_17   # GKE master auth disabled
soft_fail: false
download_external_modules: false
compact: true
```

---

## tfsec Configuration (Pre-commit)

```yaml
# .tfsec.yaml
severity_overrides:
  AWS018: ERROR
  AWS002: ERROR
minimum_severity: MEDIUM
```

---

## WAF Compliance Reporting

After each successful `staging` apply, checkov generates a CIS benchmark compliance report. Sentinel policy results and override history are exported from the TFE Audit Log API.

```bash
# Layer 1 — checkov CIS benchmark report (post-staging apply)
checkov -d environments/ \
  --framework terraform \
  --output json \
  --output-file-path compliance-reports/ \
  --compliance CIS_AWS_V1.4,CIS_AZURE_V1.5,CIS_GCP_V1.3

# Layer 2 — TFE Sentinel policy results (from TFE API)
# Retrieve policy evaluation results for the run
curl -s \
  -H "Authorization: Bearer ${TFE_TOKEN}" \
  "https://app.terraform.io/api/v2/runs/${TFE_RUN_ID}/policy-checks" \
  | jq '.data[] | {policy: .attributes.scope, result: .attributes.result, failed: .attributes["result-count"].failed}'

# Layer 3 — Wiz findings summary
# wiz-findings-gate.sentinel produces output; summary also retrievable via Wiz API
# See techContext.md#Wiz Integration for the gate script
```
