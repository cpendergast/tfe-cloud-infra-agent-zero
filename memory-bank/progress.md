# Progress
**Version:** 1.0 | **Updated:** 2026-03-10

## Done ✅

- Memory Bank initialized with multi-cloud Terraform + Zero Trust baseline

---

## In Progress 🟡

*(none)*

---

## Backlog 📋

Prioritized order — complete top-to-bottom unless reprioritized.

### Phase 0 — Foundation (Bootstrap)

- [ ] **State backend bootstrap** — Chicken-and-egg: provision state buckets/containers manually or via a bootstrap script before any Terraform runs
  - AWS: S3 + DynamoDB (with KMS)
  - Azure: Storage Account + Container (with CMK)
  - GCP: GCS bucket (with CMEK)
- [ ] **TFE workspace setup** — Create TFE projects + workspaces per cloud/env; configure VCS integration and auto-apply rules
- [ ] **TFE Dynamic Provider Credentials** — Bootstrap OIDC trust for AWS, Azure, GCP (bootstrap/ scripts)
- [ ] **TFE Variable Sets** — `aws-credentials`, `azure-credentials`, `gcp-credentials` with OIDC config
- [ ] **Sentinel policies** — `global/` and `prod-only/` policy sets attached to TFE projects; `wiz-findings-gate.sentinel` policy parameters set
- [ ] **Pre-commit hooks** — `.pre-commit-config.yaml` with tfsec, checkov, terraform_docs

### Phase 1 — Networking Modules

- [ ] `modules/aws/networking/vpc` — VPC, subnets (public/private/intra), IGW, NAT GW, route tables, VPC Flow Logs
- [ ] `modules/aws/networking/sg` — Zero Trust security group (deny-all base + rule resources)
- [ ] `modules/azure/networking/vnet` — VNet, subnets, NSG association, DDoS protection plan
- [ ] `modules/azure/networking/nsg` — NSG with default-deny, diagnostic settings
- [ ] `modules/gcp/networking/vpc` — Shared VPC, private Google access, VPC Flow Logs
- [ ] `modules/gcp/networking/firewall` — Firewall rules with logging, deny-all base

### Phase 2 — IAM Modules

- [ ] `modules/aws/iam/role` — Assume-role with OIDC conditions, permission boundary attachment
- [ ] `modules/aws/iam/policy` — Least-privilege policy with resource ARN constraints
- [ ] `modules/azure/iam/managed-identity` — User-assigned managed identity + role assignment with ABAC
- [ ] `modules/gcp/iam/service-account` — SA with Workload Identity binding, no key creation

### Phase 3 — Compute Modules

- [ ] `modules/aws/compute/eks` — EKS with private API, managed node groups, IRSA, KMS secrets encryption
- [ ] `modules/azure/compute/aks` — AKS with private cluster, Workload Identity, Azure CNI
- [ ] `modules/gcp/compute/gke` — GKE Autopilot preferred; Standard with private nodes, Workload Identity, Binary Authorization

### Phase 4 — Storage Modules

- [ ] `modules/aws/storage/s3` — Private bucket, KMS, versioning, access logs, public access block, lifecycle rules
- [ ] `modules/azure/storage/blob` — Storage Account with CMK, private endpoint, blob versioning, soft delete
- [ ] `modules/gcp/storage/gcs` — GCS with CMEK, uniform bucket-level access, retention policy, audit logs

### Phase 5 — Secrets & Key Management

- [ ] `modules/aws/security/kms` — CMK with rotation, key policy with least privilege
- [ ] `modules/aws/security/secrets-manager` — Secret with KMS, rotation lambda
- [ ] `modules/azure/security/key-vault` — Key Vault Premium, private endpoint, RBAC auth (not access policies), purge protection
- [ ] `modules/gcp/security/kms` — Key Ring + Crypto Key with rotation, CMEK bindings

### Phase 6 — Observability & Compliance

- [ ] AWS: CloudTrail (org-level, all regions), Config Rules (CIS benchmark), GuardDuty
- [ ] Azure: Diagnostic Settings module, Azure Monitor, Azure Policy Assignments
- [ ] GCP: Org-level Audit Logs, Log Sinks to centralized bucket
- [ ] **Wiz connectors** — `modules/wiz/aws-connector`, `modules/wiz/azure-connector`, `modules/wiz/gcp-connector` (IAM roles/SPs/SAs with read-only posture permissions, no static keys)
- [ ] **Wiz findings gate script** — `scripts/wiz-findings-gate.sh` integrated into staging→prod promotion workflow
- [ ] **Wiz IaC scan** — `wizcli/wiz-action` added to PR workflow for shift-left policy enforcement

### Phase 7 — Environments

- [ ] `environments/aws/dev` — Wired with Phase 1-5 modules
- [ ] `environments/azure/dev`
- [ ] `environments/gcp/dev`
- [ ] `staging` environments (copy dev, tighten policies)
- [ ] `prod` environments (full WAF gates required)

---

## Blocked ❌

*(none)*
