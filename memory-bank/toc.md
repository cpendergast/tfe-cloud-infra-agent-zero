# Memory Bank — Table of Contents
**Version:** 1.0 | **Updated:** 2026-03-10 | **Framework:** AGENT-ZERO 2.1

## Core Documents

| File | Purpose | Read Frequency |
|---|---|---|
| `projectbrief.md` | Scope, goals, guiding principles | Every session |
| `productContext.md` | Why this exists, business drivers | Every session |
| `systemPatterns.md` | Reusable Terraform patterns & conventions | Every task |
| `techContext.md` | Stack, toolchain, provider versions | Every task |
| `activeContext.md` | Current work in progress | Every session |
| `progress.md` | Done / in-progress / backlog | Every session |
| `projectRules.md` | Hard constraints and non-negotiables | Every task |
| `decisions.md` | ADR log — architecture decisions | On ambiguity |
| `quick-start.md` | Bootstrap commands for a new session | On new session |

## Reference Documents

| File | Purpose |
|---|---|
| `database-schema.md` | Terraform state backend schemas & remote state structure |
| `build-deployment.md` | CI/CD pipeline patterns, plan/apply gates |
| `testing-patterns.md` | Sentinel policies, Terratest, checkov, tfsec patterns |

## Task Log

```
tasks/
└── 2026-03/
    └── README.md
```

## Cloud-Specific WAF Alignment

All patterns in this Memory Bank are aligned to:
- **AWS** — Well-Architected Framework (6 pillars) + Wiz CSPM
- **Azure** — Azure Well-Architected Framework + Wiz CSPM
- **GCP** — Google Cloud Architecture Framework + Wiz CSPM
- **Cross-Cloud** — Zero Trust Architecture (NIST SP 800-207) enforced via Sentinel (TFE) + Wiz unified findings
