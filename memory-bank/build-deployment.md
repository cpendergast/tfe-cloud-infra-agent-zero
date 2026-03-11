# Build & Deployment
**Version:** 2.0 | **Updated:** 2026-03-10

## CI/CD Philosophy

All infrastructure changes flow through Terraform Enterprise. TFE is the authoritative control plane — it owns the plan/apply lifecycle, policy enforcement (Sentinel), state, and audit trail.

- `dev` workspaces — auto-apply on VCS push to `main`
- `staging` workspaces — plan on VCS push; apply requires human confirmation in TFE UI
- `prod` workspaces — plan on release tag; apply requires two-person confirmation (platform lead + security)

**No `terraform apply` from local workstations for `staging` or `prod`.** Sentinel policy `prod-only/prevent-local-apply.sentinel` enforces this.

---

## VCS Integration

TFE connects directly to the VCS provider (GitHub/GitLab/Bitbucket). Push events trigger workspace runs automatically based on workspace-to-directory mapping.

```
Repo structure → TFE workspace mapping:
  environments/aws/dev/        → workspace: aws-dev-<component>
  environments/aws/staging/    → workspace: aws-staging-<component>
  environments/aws/prod/       → workspace: aws-prod-<component>
  environments/azure/dev/      → workspace: azure-dev-<component>
  environments/azure/staging/  → workspace: azure-staging-<component>
  environments/azure/prod/     → workspace: azure-prod-<component>
  environments/gcp/dev/        → workspace: gcp-dev-<component>
  environments/gcp/staging/    → workspace: gcp-staging-<component>
  environments/gcp/prod/       → workspace: gcp-prod-<component>

Each workspace is configured with:
  - Working directory: environments/<cloud>/<env>/
  - Trigger: only on changes to that directory or modules/
  - Auto-apply: true (dev only)
```

---

## Pull Request Speculative Plans

When a PR is opened, TFE automatically runs a **speculative plan** for every workspace whose working directory is affected by the changed files. Speculative plans:
- Show the full `terraform plan` output in the PR as a VCS status check
- Do NOT queue an apply — they are read-only
- Evaluate Sentinel policies and report pass/fail in the PR status check
- Show TFE cost estimation delta as a PR comment

```
PR Opened / Updated
  │
  ▼
TFE Speculative Plan (per affected workspace)
  ├── terraform plan (read-only)
  ├── Sentinel policy checks (all policy sets)
  │   └── Fails → PR status check fails → merge blocked
  ├── Cost estimation comment on PR
  └── Plan output posted as PR status check
```

Pre-commit hooks also run locally before push (see `techContext.md#Toolchain`):
- `terraform fmt -check`
- `terraform validate`
- `tflint`, `tfsec`, `checkov`
- `terraform-docs`

---

## Apply Workflow

### Dev (auto-apply)
```
Push to main → TFE detects change → queues run → plan → Sentinel → auto-apply
```

### Staging (manual confirmation)
```
Push to main → TFE queues run → plan → Sentinel → awaits confirmation in TFE UI
                                                  → Platform Engineer confirms → apply
```

### Prod (release tag + two-person)
```
Git tag vX.Y.Z → TFE queues run → plan → Sentinel (incl. Wiz gate) → awaits confirmation
                                                                      → Platform Lead confirms
                                                                      → Security confirms
                                                                      → apply
```

TFE enforces the two-person rule via **Team-based confirmation**: the prod workspace requires confirmation from a member of both the `platform-leads` and `security-team` TFE teams before apply proceeds.

---

## TFE Dynamic Provider Credentials — Bootstrap

Before any workspace can run, TFE's OIDC trust must be established in each cloud. This is a one-time bootstrap per environment.

### AWS Bootstrap
```hcl
# bootstrap/aws/main.tf — run locally ONCE with admin credentials
resource "aws_iam_openid_connect_provider" "tfe" {
  url             = "https://app.terraform.io"
  client_id_list  = ["aws.workload.identity"]
  thumbprint_list = [var.tfe_thumbprint]
}

resource "aws_iam_role" "tfe_run" {
  for_each           = var.workspaces  # map of workspace → env
  name               = "tfe-run-${each.key}"
  assume_role_policy = data.aws_iam_policy_document.tfe_assume[each.key].json
  permissions_boundary = aws_iam_policy.tfe_boundary.arn
  tags               = local.common_tags
}

data "aws_iam_policy_document" "tfe_assume" {
  for_each = var.workspaces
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
      values   = ["organization:${var.tfe_org}:project:${each.value.project}:workspace:${each.key}:run_phase:*"]
    }
  }
}
```

### Azure Bootstrap
```hcl
# bootstrap/azure/main.tf
resource "azuread_application" "tfe_run" {
  for_each     = var.workspaces
  display_name = "tfe-run-${each.key}"
}
resource "azuread_application_federated_identity_credential" "tfe" {
  for_each       = var.workspaces
  application_id = azuread_application.tfe_run[each.key].id
  display_name   = "tfe-${each.key}"
  audiences      = ["api://AzureADTokenExchange"]
  issuer         = "https://app.terraform.io"
  subject        = "organization:${var.tfe_org}:project:${each.value.project}:workspace:${each.key}:run_phase:apply"
}
resource "azurerm_role_assignment" "tfe_contributor" {
  for_each             = var.workspaces
  scope                = each.value.subscription_id
  role_definition_name = "Contributor"
  principal_id         = azuread_service_principal.tfe_run[each.key].object_id
}
```

### GCP Bootstrap
```hcl
# bootstrap/gcp/main.tf
resource "google_iam_workload_identity_pool" "tfe" {
  workload_identity_pool_id = "tfe-pool"
  project                   = var.project_id
}
resource "google_iam_workload_identity_pool_provider" "tfe" {
  workload_identity_pool_id          = google_iam_workload_identity_pool.tfe.workload_identity_pool_id
  workload_identity_pool_provider_id = "tfe-provider"
  project                            = var.project_id
  attribute_mapping = {
    "google.subject"            = "assertion.sub"
    "attribute.terraform_workspace" = "assertion.terraform_workspace_name"
    "attribute.terraform_org"       = "assertion.terraform_organization_name"
  }
  attribute_condition = "assertion.terraform_organization_name == '${var.tfe_org}'"
  oidc {
    issuer_uri = "https://app.terraform.io"
  }
}
resource "google_service_account_iam_binding" "tfe_wi" {
  for_each           = var.workspaces
  service_account_id = google_service_account.tfe_run[each.key].name
  role               = "roles/iam.workloadIdentityUser"
  members = [
    "principalSet://iam.googleapis.com/${google_iam_workload_identity_pool.tfe.name}/attribute.terraform_workspace/${each.key}"
  ]
}
```

---

## Promotion Gates

### Dev → Staging
1. Speculative plan Sentinel checks pass (all global policies)
2. PR reviewed and approved by platform engineer
3. Dev workspace apply succeeds (auto-apply)
4. No tfsec HIGH/CRITICAL on pre-commit scan

### Staging → Prod
All of the above, plus:
1. Staging workspace apply succeeds with human confirmation
2. Terratest suite passes (triggered via TFE Run Task post-apply webhook)
3. Wiz findings gate Sentinel policy passes (0 CRITICAL findings in Wiz for target environment)
4. WAF compliance checkov report generated and attached to release PR
5. Two-person TFE confirmation (platform lead + security team member)
6. Deployment window: business hours only (enforced by Sentinel `prod-only/deployment-window.sentinel`)
7. Rollback plan documented in release PR

---

## Drift Detection

TFE supports scheduled runs natively. Configure each workspace with a **speculative schedule** to detect drift daily without applying changes.

```
TFE Workspace Settings → "Auto apply" OFF + "Speculative plan schedule" ON
Schedule: 0 6 * * *   (daily 06:00 UTC)

TFE will:
  1. Run a speculative plan
  2. If plan shows changes → create a notification (Slack/email/webhook)
  3. Platform engineer reviews and remediates
```

For programmatic drift alerting, use the TFE Notifications webhook to post to Slack when a scheduled plan detects drift:
```json
{
  "destination_type": "slack",
  "enabled": true,
  "name": "drift-alert",
  "triggers": ["run:needs_attention"],
  "url": "https://hooks.slack.com/services/..."
}
```

---

## TFE Audit Log

TFE maintains a full audit trail of all runs, applies, policy overrides, and state access. Forward audit logs to SIEM:

```hcl
# TFE audit log forwarding (TFE admin config)
# Supported targets: Splunk, Datadog, generic HTTP endpoint
# Configured in TFE Admin → Audit Logging settings
# All Sentinel policy overrides are explicitly recorded with approver identity
```

Policy override events include: workspace, run ID, policy name, override reason, and the TFE user who approved the override.
