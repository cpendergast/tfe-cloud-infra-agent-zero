# Product Context
**Version:** 1.0 | **Updated:** 2026-03-10

## Why This Exists

Cloud sprawl, inconsistent security postures, and undocumented manual changes are the primary sources of production incidents and compliance failures in multi-cloud environments. This Memory Bank and the Terraform codebase it supports exist to eliminate those failure modes by encoding best practices as enforceable, version-controlled infrastructure.

## Business Drivers

| Driver | Requirement |
|---|---|
| Compliance | SOC 2 Type II, ISO 27001, CIS Benchmarks per cloud |
| Cost governance | Tagging enforcement, budget alerts, idle resource cleanup |
| Security posture | Zero Trust, no implicit trust between services or clouds |
| Operational velocity | Self-service infrastructure via modules; no tickets for standard patterns |
| Auditability | Full change history in Git + provider-native audit logs |

## Stakeholders

- **Platform Engineering** — owns this repo and all modules
- **Security / GRC** — defines policy-as-code rules and WAF alignment gates
- **Application Teams** — consume modules as consumers; do not write root modules
- **FinOps** — reviews cost attribution tags and budget thresholds

## User Journeys

### Application Team — New Service
1. Copy a standard root-module template
2. Reference approved child modules (networking, compute, IAM)
3. Open PR → automated plan + policy scan
4. Platform Engineering approves → CI applies to `dev`
5. Promotion to `staging` → `prod` requires WAF gate pass

### Platform Engineer — New Module
1. Search TFE Private Module Registry for existing coverage (reuse first)
2. Write module following `systemPatterns.md#Module Structure`
3. Write Terratest suite and Sentinel policy tests
4. PR includes compliance evidence (checkov clean, tfsec clean); Sentinel passes in speculative plan

### Security — Policy Update
1. Update Sentinel policy in `sentinel/policies/`
2. Policy set version incremented; TFE automatically applies new policy version to all attached workspaces
3. All in-flight runs re-evaluated; failures block apply
4. Policy overrides require Platform Lead approval and ADR entry within 24 hours

## Non-Negotiables

- No `terraform apply` from local workstations in `staging` or `prod`
- No hardcoded credentials, regions, or account IDs anywhere in code
- No resources without required tags (enforced by Sentinel `global/required-tags.sentinel` — hard-mandatory)
- No public S3 buckets, public storage blobs, or public GCS buckets (enforced by Sentinel `global/no-public-access.sentinel` — hard-mandatory)
