# Project Brief
**Version:** 1.0 | **Updated:** 2026-03-10

## Mission

Deliver production-grade, multi-cloud infrastructure-as-code using Terraform, fully aligned to each cloud provider's Well-Architected Framework (WAF) and enforcing Zero Trust security principles at every layer.

## Scope

- **Clouds:** AWS, Azure, GCP (all three treated as peers — no primary cloud)
- **IaC Tool:** Terraform (via Terraform Enterprise — OpenTofu is not compatible with TFE Sentinel)
- **Target Environments:** `dev`, `staging`, `prod` per cloud
- **State:** TFE-native state management (encrypted, versioned, locked per-run; no external backends)
- **Policy-as-Code:** Sentinel (TFE, hard-mandatory in run pipeline) + checkov/tfsec (pre-commit) + Wiz (runtime CSPM)

## Goals

1. **Reuse first** — every new module must prove no existing module covers it
2. **Least privilege by default** — no `*` permissions, no public endpoints unless explicitly reviewed
3. **Auditability** — every resource tagged, every change logged, every decision documented
4. **Drift detection** — TFE scheduled speculative plans detect out-of-band changes nightly
5. **Zero Trust enforcement** — identity verification on every request, encrypted in-transit and at-rest, micro-segmentation for all workloads

## Out of Scope

- Application-layer code (this repo governs infrastructure only)
- Manual console changes (all changes must flow through Terraform)
- Single-cloud-only patterns (all patterns must be portable or have documented cloud-specific variants)

## Success Criteria

- All resources pass WAF compliance checks at `prod` promotion gate
- Zero HIGH/CRITICAL tfsec + checkov findings at pre-commit; all Sentinel hard-mandatory policies pass in TFE
- All secrets managed via provider-native secrets managers (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager) — no plaintext credentials in state or code
- MTTR for infrastructure incidents < 30 minutes (runbook + IaC)
