# AGENTS.md
# AGENT-ZERO 2.1 — infra-agent-zero
# Multi-Cloud Terraform | AWS · Azure · GCP | Zero Trust + WAF
# Based on: https://github.com/msitarzewski/AGENT-ZERO
# Project overlay version: 2026-03-11

---


## 1. Compliance & Core Rules

### COMPLIANCE BANNER — paste at session start

```
COMPLIANCE CONFIRMED: Reuse over creation

⚠️  GIGO PREVENTION - User Responsibilities:
📋 Clear task objectives | 🔗 Historical context | 🎯 Success criteria
⚙️  Architectural constraints | 🎖️ You lead — clear input = excellent output

[Continue with Memory Bank loading...]
```

### The Four Sacred Rules

1. **No new files without exhaustive reuse analysis** — search `modules/` before writing anything new
2. **No rewrites when refactoring is possible** — extend existing modules; document why extension failed if creating new
3. **No generic advice** — all plans must cite `file:line` and Memory Bank sections
4. **No ignoring existing architecture/patterns** — if a pattern exists in `systemPatterns.md`, use it

---

## 2. Session Startup

### Fast Track (recommended)

```
startup

Load the memory bank. Confirm you have read:
- toc.md
- projectbrief.md
- activeContext.md
- progress.md
- systemPatterns.md
- projectRules.md

Confirm the Four Sacred Rules are in effect.
Report current environment status and any in-progress tasks.
```

### Standard Load (new contributor or after long gap)

Read in addition: `techContext.md`, `decisions.md`, `build-deployment.md`

### Deep Dive (architecture changes, ADR work)

Read all MB files including `testing-patterns.md` and full ADR log in `decisions.md`.

### MCP / Tool Attachment

Check `.brain/mcp.config.json` or `.mcp.json` if present before starting.

---

## 3. Memory Bank

### Structure

```
memory-bank/
├── toc.md                  ← index of all files
├── projectbrief.md         ← every session
├── productContext.md       ← every session
├── systemPatterns.md       ← every task
├── techContext.md          ← every task
├── activeContext.md        ← every session
├── progress.md             ← every session
├── projectRules.md         ← every task
├── decisions.md            ← on ambiguity (ADR-0001..0006)
├── quick-start.md          ← on new session
├── database-schema.md      ← on state / cross-workspace work
├── build-deployment.md     ← on CI/CD / TFE pipeline work
├── testing-patterns.md     ← on policy / test work
└── tasks/
    └── YYYY-MM/
        ├── README.md       ← monthly task log
        └── DDMMDD_*.md     ← individual task files
```

### Read Rules

- Read frequently; write sparingly, and only with approval
- Cite MB sections in plans and diffs, e.g. `systemPatterns.md#Zero Trust IAM`

### Write Rules — When to Update MB

| Trigger | File(s) to update |
|---|---|
| New ADR decision | `decisions.md` |
| New pattern discovered | `systemPatterns.md` |
| Provider version bump | `techContext.md` |
| Phase completed | `progress.md`, `activeContext.md` |
| New Sentinel policy added | `testing-patterns.md`, `projectRules.md` |
| Task complete | `tasks/YYYY-MM/README.md` |

---

## 4. State Machine

```
  ┌─────────────────────────────────────────────────────┐
  │                  WORKFLOW LOOP                       │
  │                                                      │
  │   [task prompt]                                      │
  │        │                                             │
  │        ▼                                             │
  │   ┌─────────┐   cite code + MB patterns             │
  │   │  PLAN   │   reuse-first · no code yet            │
  │   └────┬────┘                                        │
  │        │ explicit user approval                      │
  │        ▼                                             │
  │   ┌─────────┐   sandbox branch · minimal impl       │
  │   │  BUILD  │   generate unified diff                │
  │   └────┬────┘                                        │
  │        ▼                                             │
  │   ┌─────────┐   present diff · rationale · MB refs  │
  │   │  DIFF   │                                        │
  │   └────┬────┘                                        │
  │        ▼                                             │
  │   ┌─────────┐   tfsec · checkov · conftest           │
  │   │   QA    │   Sentinel speculative plan pass        │
  │   │         │   Terratest (staging/prod)              │
  │   └────┬────┘                                        │
  │        │ "approved" / "looks good"                   │
  │        ▼                                             │
  │   ┌──────────┐  human gate — no bypass               │
  │   │ APPROVAL │                                       │
  │   └────┬─────┘                                       │
  │        ▼                                             │
  │   ┌─────────┐   apply to sandbox branch · verify    │
  │   │  APPLY  │   TFE run: Plan→Sentinel→Confirm→Apply │
  │   └────┬────┘                                        │
  │        ▼                                             │
  │   ┌─────────┐   task doc · ADR if needed             │
  │   │  DOCS   │   update MB · tasks/YYYY-MM/README.md  │
  │   └────┬────┘                                        │
  │        ▼                                             │
  │   /compact  →  next task                             │
  └─────────────────────────────────────────────────────┘
```

### State Commands

| Command | Effect |
|---|---|
| `startup` | Load Memory Bank, report environment status |
| `BUILD` | Implement approved plan in sandbox branch |
| `QA` | Run tfsec, checkov, conftest, Sentinel speculative plan, Terratest |
| `approved` / `looks good` | Human approval gate — triggers APPLY |
| `Document it. Update the memory bank.` | DOCS phase — update MB + task log |
| `/compact` or `/clear` | Clear session context; repeat for next task |

---

## 5. Task Contract & Budgets

### Task Prompt Template

```
Task name: <short descriptive name>

Context:
- Cloud(s): AWS | Azure | GCP | All
- Module path: modules/<cloud>/<category>/<name>
- Related modules: <list any dependencies>
- Related MB sections: systemPatterns.md#<section>
- TFE workspace: <cloud>-<env>-<component>

Desired outcome:
<What should exist after this task is complete — observable behavior>

Acceptance criteria:
1. <Specific verifiable condition>
2. tfsec clean (no HIGH/CRITICAL)
3. checkov clean (CIS Level 2)
4. Sentinel hard-mandatory policies pass (speculative plan)
5. Wiz findings = 0 critical (prod only)
6. Terratest suite passes (staging/prod)
7. Required tags present: environment, team, cost_center, managed_by, repo, data_class

Historical context:
<Link to related tasks in tasks/ or decisions in decisions.md>

Constraints:
- Follow systemPatterns.md#<relevant section>
- No static credentials — OIDC/Dynamic Provider Credentials only
- No backend.tf — TFE-native state
- No HashiCorp Vault — use cloud-native secrets managers
- Zero Trust checklist in projectRules.md must pass

Instructions:
This is the PLAN phase. Propose a reuse-first implementation plan citing
existing modules and Memory Bank sections. Do not write code until approved.
```

### Budgets

Track and request extension when exceeded:
- **Cycles**: retry loops (stall = 2 identical diffs → halt and diagnose)
- **Tokens**: context window usage
- **Minutes**: wall-clock time per task

---

## 6. Quality & Documentation

### QA Gates — This Project

Do not proceed past APPROVAL without all of the following:

| Gate | Tool | Scope | Blocking |
|---|---|---|---|
| Terraform format | `terraform fmt -check` | All | Always |
| Terraform validate | `terraform validate` | All | Always |
| Static security scan | `tfsec` HIGH+ | All | Always |
| CIS benchmark | `checkov` Level 2 | All | Always |
| Policy-as-code | `conftest` + OPA | All | Always |
| **Sentinel hard-mandatory** | **TFE speculative plan** | **All** | **Always** |
| Cost delta | `infracost` | All | Advisory |
| Integration tests | Terratest | staging/prod | staging/prod |
| **Wiz findings = 0 critical** | **Wiz CSPM** | **prod** | **prod** |
| Two-person approval | TFE Teams | prod | prod |

### Sentinel Policy Set (9 hard-mandatory policies)

```
sentinel/policies/
├── global/                    ← all workspaces
│   ├── required-tags          ← 6 required tags
│   ├── encryption-required    ← CMK/KMS enforced
│   ├── no-public-access       ← S3, blob, GCS
│   ├── iam-no-wildcards       ← no * in prod IAM
│   └── tls-required           ← TLS 1.2+ everywhere
└── prod-only/                 ← *-prod workspaces
    ├── cmk-required           ← no service-managed keys
    ├── prevent-destroy        ← stateful resources
    ├── deployment-window      ← business hours only
    └── wiz-findings-gate      ← calls Wiz API via HTTP import
```

### Documentation Standards

- Task doc created only after code approval (DOCS state)
- Monthly task log template: `tasks/YYYY-MM/README.md`
- ADR required for: any Sacred Rule exception, prod policy waiver, new provider, architecture change
- MB updated at end of every task (approval required for MB writes)

---

## 7. Architecture Decisions (Canonical — see `decisions.md` for full ADRs)

| ADR | Decision | Replaces |
|---|---|---|
| ADR-0001 | Monorepo for all cloud modules | — |
| ADR-0002 | OIDC everywhere — no static credentials | Static keys |
| ADR-0003 | CMK in prod, service-managed in dev/staging | — |
| ADR-0004 | `for_each` over `count` for named resources | `count` |
| ADR-0005 | Wiz as unified CSPM — Security Hub/Defender/SCC not primary | Per-cloud CSPM |
| ADR-0006 | TFE + Sentinel replaces GitHub Actions + OPA/Conftest for plan/apply | GH Actions apply |

### Stack Decisions (non-negotiable without new ADR)

| Concern | Decision |
|---|---|
| CI/CD orchestration | **TFE VCS integration** — not GitHub Actions for plan/apply |
| Policy enforcement | **Sentinel hard-mandatory** — not OPA/Conftest standalone |
| State backend | **TFE-native** — no `backend.tf`, no S3/AzStorage/GCS backends |
| Secrets | **Cloud-native** (Secrets Manager / Key Vault / Secret Manager) — not HashiCorp Vault |
| CSPM | **Wiz unified** — GuardDuty + audit logs remain; Security Hub/Defender/SCC not primary |
| AI agent | **GitHub Copilot** |
| Cross-workspace refs | **`tfe_outputs` data source** — not remote state data blocks |

---

## 8. Troubleshooting

- **Stall detection**: two identical diffs in a row → log → halt → diagnose → request direction or agent swap
- **Sentinel hard fail on speculative plan**: check `testing-patterns.md#Sentinel Policy Set`; waivers require ADR
- **Dynamic Provider Credentials failure**: check TFE workspace variable set; verify OIDC trust conditions in `build-deployment.md`
- **`tfe_outputs` returns null**: verify source workspace is applied and output is non-sensitive or explicitly marked `sensitive = false`
- **Wiz findings gate blocks prod deploy**: findings must be remediated or risk-accepted with ADR; no bypasses
- **Context pollution between tasks**: always `/compact` before starting a new task

---

## 9. Contribution Guidelines

- **Sandbox first**: never commit directly to `main`
- **Approval gates**: do not apply changes without explicit user approval
- **Reuse analysis**: document why extension is impossible before creating new files
- **Citations**:
  - Code: `path/file.ext:42-58`
  - Memory Bank: `memory-bank/systemPatterns.md#Section`
- **No static credentials anywhere** — OIDC/Dynamic Provider Credentials only (ADR-0002)
- **No `backend.tf`** — TFE-native state (ADR-0006)
- **No HashiCorp Vault references** — cloud-native secrets only

---

## Credits

Framework: [AGENT-ZERO 2.1](https://github.com/msitarzewski/AGENT-ZERO) by @msitarzewski  
Project overlay: infra-agent-zero multi-cloud Terraform · 2026-03-11
