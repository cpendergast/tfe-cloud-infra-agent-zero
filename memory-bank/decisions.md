# Architecture Decision Records (ADR Log)
**Version:** 1.0 | **Updated:** 2026-03-10

## Template

```
### ADR-NNNN: <Title>
- **Date:** YYYY-MM-DD
- **Status:** Proposed | Accepted | Superseded | Deprecated
- **Deciders:** <names/roles>
- **Context:** <Why does this decision need to be made?>
- **Options Considered:**
  1. Option A — pros/cons
  2. Option B — pros/cons
- **Decision:** <What was decided and why>
- **Consequences:** <What does this change? What becomes easier/harder?>
- **WAF Impact:** <Which pillars does this affect?>
- **Zero Trust Impact:** <How does this affect the ZT posture?>
```

---

## ADR-0001: Monorepo for All Cloud Modules
- **Date:** 2026-03-10
- **Status:** Accepted
- **Deciders:** Platform Engineering
- **Context:** Decision needed on whether to use separate repos per cloud or a single monorepo for all Terraform modules.
- **Options Considered:**
  1. Separate repos per cloud — isolation, independent versioning; harder to share cross-cloud patterns
  2. Monorepo — single source of truth, easier cross-cloud pattern reuse, unified CI/CD; requires discipline to avoid coupling
- **Decision:** Monorepo with strict directory structure (`modules/<cloud>/`, `environments/<cloud>/`). Cross-cloud shared modules in `modules/shared/`.
- **Consequences:** Single CI pipeline to maintain. PR reviews must consider cross-cloud impact. Module paths are stable references.
- **WAF Impact:** Operational Excellence — single pane of glass for all IaC
- **Zero Trust Impact:** Unified policy enforcement across all clouds in one pipeline

---

## ADR-0002: OIDC Everywhere — No Static Credentials
- **Date:** 2026-03-10
- **Status:** Accepted
- **Deciders:** Platform Engineering + Security
- **Context:** CI/CD systems need cloud credentials. Options are static API keys/secrets vs OIDC federated identity.
- **Options Considered:**
  1. Static keys rotated on schedule — simple; rotation failures create outages; keys in secret store are still a target
  2. OIDC/Workload Identity Federation — no long-lived secrets; token lifetime minutes; cannot be leaked from secret store
- **Decision:** OIDC everywhere. AWS: GitHub OIDC provider + `sts:AssumeRoleWithWebIdentity`. Azure: Federated credentials on App Registration. GCP: Workload Identity Pool.
- **Consequences:** Slightly more complex initial setup. Eliminates entire credential-leak attack vector. Required for SOC 2.
- **WAF Impact:** Security (all clouds) — eliminates credential exposure risk
- **Zero Trust Impact:** Enforces short-lived, verified identity for every CI/CD action

---

## ADR-0003: Customer-Managed Keys in Prod, Service-Managed in Dev/Staging
- **Date:** 2026-03-10
- **Status:** Accepted
- **Deciders:** Platform Engineering + Security
- **Context:** KMS CMKs add operational complexity (key management, rotation, cross-account access). Service-managed keys are simpler.
- **Options Considered:**
  1. CMK everywhere — maximum control; higher operational burden; risk of lockout if key policy misconfigured
  2. CMK in prod only — balances security/compliance requirements with operational practicality in lower environments
  3. Service-managed everywhere — simplest; does not meet compliance requirements for prod
- **Decision:** CMK in `prod`. Service-managed keys acceptable in `dev` and `staging`. All CMKs must have rotation enabled and a documented key policy.
- **Consequences:** `prod` modules must accept `kms_key_id` as a required variable. Dev/staging can use `null` (service-managed).
- **WAF Impact:** Security — encryption control; Cost Optimization — CMKs have a per-key cost
- **Zero Trust Impact:** Data classification enforcement via encryption key ownership

---

## ADR-0004: for_each Over count for All Named Resources
- **Date:** 2026-03-10
- **Status:** Accepted
- **Deciders:** Platform Engineering
- **Context:** `count` causes index-based resource addressing. Removing an item from a list causes Terraform to destroy and recreate subsequent resources.
- **Decision:** Use `for_each` with a map or `toset()` for all resources where multiple instances are created by name. `count` is only acceptable for boolean enable/disable patterns (0 or 1).
- **Consequences:** Slightly more verbose HCL. Eliminates accidental destroy-recreate on list reorder.
- **WAF Impact:** Reliability — prevents unintended resource replacement in prod
- **Zero Trust Impact:** None direct

---

## ADR-0005: Wiz as Unified CSPM/CNAPP Across All Clouds
- **Date:** 2026-03-10
- **Status:** Accepted
- **Deciders:** Platform Engineering + Security
- **Context:** With three cloud providers, per-cloud native security posture tools (AWS Security Hub, Microsoft Defender for Cloud, GCP Security Command Center) each have separate dashboards, APIs, finding schemas, and alert pipelines. Security engineering would need to maintain three separate integrations and three separate reporting workflows.
- **Options Considered:**
  1. Per-cloud native tools — no additional cost; deeply integrated with each cloud; three separate schemas, APIs, and alert channels to maintain; no unified risk view across clouds
  2. Wiz (unified CNAPP) — single findings surface, single API, single policy set, single risk graph across all clouds; agentless scanning; supports IaC shift-left scanning; additional cost
- **Decision:** Wiz is the sole CSPM/CNAPP platform. Per-cloud native posture tools (Security Hub, Defender, SCC) are not enabled. GuardDuty (AWS threat detection) and cloud-native audit logs remain in place as they serve different purposes (threat detection and audit trail, not posture management). Wiz connectors are provisioned via Terraform modules in `modules/wiz/`.
- **Consequences:** Single promotion gate script (`wiz-findings-gate.sh`) covers all three clouds. Wiz IaC scanning added to PR workflow. Wiz API token stored in AWS Secrets Manager / Azure Key Vault / GCP Secret Manager (per deployment); rotated quarterly. All cloud connector IAM roles/SPs/SAs use Workload Identity / OIDC federation — no static credentials.
- **WAF Impact:** Security (all clouds) — unified posture; Operational Excellence — single pane of glass
- **Zero Trust Impact:** Wiz's agentless graph-based analysis covers lateral movement and identity attack paths across all clouds without requiring agent credentials

---

## ADR-0006: Terraform Enterprise + Sentinel for Policy Enforcement (Replaces OPA/Conftest + GitHub Actions)
- **Date:** 2026-03-10
- **Status:** Accepted
- **Deciders:** Platform Engineering + Security
- **Context:** Policy enforcement was previously planned using OPA/Conftest in GitHub Actions CI/CD. This approach places policy checks in a separate pipeline from the Terraform run, meaning a determined engineer could bypass CI by running `terraform apply` locally. Additionally, managing a separate GitHub Actions pipeline alongside Terraform introduces split ownership and two places to maintain credentials and run configs.
- **Options Considered:**
  1. OPA/Conftest in GitHub Actions — flexible, open-source, no additional cost; policies run in CI, not in the Terraform run itself; `terraform apply` from local can bypass; two systems to maintain (CI + Terraform)
  2. Sentinel in TFE — policies are embedded in the Terraform run pipeline between Plan and Apply; hard-mandatory policies literally cannot be bypassed without a recorded override; single control plane for runs, state, policy, and audit; Sentinel language is purpose-built for Terraform plan data; TFE Dynamic Provider Credentials eliminate the need for CI-managed cloud credentials entirely
- **Decision:** Terraform Enterprise with Sentinel replaces GitHub Actions CI/CD for plan/apply orchestration and OPA/Conftest for policy enforcement. GitHub Actions is retained only for pre-commit checks (tfsec, checkov, terraform-docs) that run before code is pushed. All plan/apply/policy runs execute exclusively in TFE.
- **Consequences:** TFE license required (Plus tier for Sentinel). GitHub Actions CI is simplified to pre-commit hooks only — no cloud credentials needed in GitHub. Sentinel policies must be written in Sentinel language (not Rego). Policy override audit trail is built into TFE. TFE becomes the single pane of glass for all IaC operations.
- **WAF Impact:** Security (all clouds) — policy enforcement is now inescapable; Operational Excellence — single control plane
- **Zero Trust Impact:** TFE Dynamic Provider Credentials mean no static cloud credentials exist anywhere; each run receives a short-lived scoped token

---

*Add new ADRs above this line, incrementing ADR number.*
