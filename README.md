# infra-agent-zero

> Multi-cloud Terraform governance for AWS, Azure, and GCP — powered by the [AGENT-ZERO](https://github.com/msitarzewski/AGENT-ZERO) operational framework with Terraform Enterprise, Sentinel policy-as-code, Zero Trust principles, and Wiz CSPM.

This repository contains two things that work together:

1. **`AGENTS.md`** — the AGENT-ZERO 2.1 operational contract that tells any AI coding agent exactly how to behave: a state machine (PLAN → BUILD → DIFF → QA → APPROVAL → APPLY → DOCS), four sacred rules, approval gates, and a structured workflow that prevents the agent from making changes without your explicit sign-off.

2. **`memory-bank/`** — a pre-built Memory Bank tuned for multi-cloud Terraform platform engineering. It encodes everything the agent needs to know: canonical HCL patterns, Zero Trust enforcement, Sentinel policy structure, TFE architecture, Wiz integration, WAF alignment for all three clouds, naming conventions, ADR history, and a prioritized build backlog.

Together they give any AI agent in VS Code (or any AGENTS.md-compatible tool) a shared brain and a strict operating contract for your infrastructure work.

---

## What's Inside

```
infra-agent-zero/
├── AGENTS.md                        # AGENT-ZERO 2.1 operational contract (from msitarzewski/AGENT-ZERO)
├── README.md                        # This file
└── memory-bank/
    ├── toc.md                       # Index of all Memory Bank files
    ├── projectbrief.md              # Mission, scope, success criteria
    ├── productContext.md            # Business drivers, stakeholders, user journeys
    ├── systemPatterns.md            # Canonical HCL patterns — Zero Trust, IAM, networking, encryption
    ├── techContext.md               # TFE architecture, provider versions, toolchain, WAF alignment
    ├── projectRules.md              # Hard rules, Sentinel governance, Zero Trust checklist
    ├── activeContext.md             # Current WIP — update this each session
    ├── progress.md                  # Build backlog (Phases 0–7)
    ├── quick-start.md               # Session startup prompt + task template
    ├── decisions.md                 # ADR log (6 seed decisions documented)
    ├── database-schema.md           # TFE state + cross-workspace reference patterns
    ├── build-deployment.md          # TFE run pipeline, Dynamic Provider Credentials, promotion gates
    ├── testing-patterns.md          # Sentinel policies (full source), Terratest, checkov, Wiz gate
    └── tasks/
        └── 2026-03/
            └── README.md            # Task log (MB-2026-03-01 init · 02 Wiz · 03 TFE+Sentinel)
```

### Stack This Memory Bank Covers

| Layer | Technology |
|---|---|
| IaC | Terraform (via Terraform Enterprise) |
| Policy enforcement | Sentinel (hard-mandatory, embedded in TFE run pipeline) |
| Clouds | AWS, Azure, GCP — all three as peers |
| Security posture | Wiz (unified CSPM/CNAPP across all clouds) |
| Secrets | AWS Secrets Manager, Azure Key Vault, GCP Secret Manager |
| Auth (CI) | TFE Dynamic Provider Credentials (OIDC per-run, no static keys) |
| WAF alignment | AWS WAF, Azure WAF, GCP Architecture Framework |
| Zero Trust | NIST SP 800-207 — enforced via Sentinel + network patterns |

---

## Prerequisites

Before you start, you need:

- **VS Code** — [download here](https://code.visualstudio.com/)
- **GitHub Copilot** extension (supports `AGENTS.md`)
- **Git** — [download here](https://git-scm.com/)
- A terminal (the built-in VS Code terminal is fine)

You do **not** need Terraform, TFE, or any cloud tools installed to get started — the agent will guide you through what's needed as you work through the build backlog.

---

## Step 1 — Get the Repo

### Option A: Clone it (if it's already on GitHub)

Open your terminal and run:

```bash
git clone https://github.com/YOUR-ORG/infra-agent-zero.git
cd infra-agent-zero
```

### Option B: Create it fresh

```bash
mkdir infra-agent-zero
cd infra-agent-zero
git init
```

Then copy the files from this repository into the folder.

---

## Step 2 — Open in VS Code

```bash
code .
```

That's it. VS Code will open with the full folder structure visible in the Explorer panel on the left.

You should see `AGENTS.md` and `memory-bank/` at the root.

---

## Step 3 — Install Your AI Agent Extension

Install **GitHub Copilot** — it reads `AGENTS.md` natively and works directly inside VS Code.

1. Open the **Extensions** panel in VS Code (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **GitHub Copilot**
3. Click **Install**
4. Sign in with your GitHub account when prompted
5. Also install **GitHub Copilot Chat** from the same panel

To open Copilot Chat: click the chat bubble icon in the left sidebar, or press `Ctrl+Shift+I` / `Cmd+Shift+I`.

---

## Step 4 — Understand the File Layout (2 minutes)

Before talking to the agent, take 2 minutes to look at two files:

**Open `AGENTS.md`** — Read the Quick Start section at the top. This is the contract the agent will follow. Key things to know:
- The agent works in **states**: PLAN → BUILD → DIFF → QA → APPROVAL → APPLY → DOCS
- The agent **will not make changes** without your explicit approval
- Type `startup` to begin any session
- Type `BUILD` to move from plan to code
- Type `approved` to apply changes

**Open `memory-bank/quick-start.md`** — This has the startup prompt you'll paste at the beginning of every session, the task template you'll use to give the agent work, and the 6-step bootstrap sequence for your first real run.

---

## Step 5 — Your First Session

### Steps

1. Open Copilot Chat (`Ctrl+Shift+I` / `Cmd+Shift+I`)
2. Make sure you're in **Agent mode** — click the dropdown next to the send button and select **Agent**
3. Paste this startup prompt:

```
startup

Load the memory bank from the memory-bank/ folder in this repo. Confirm you have read:
- memory-bank/toc.md
- memory-bank/projectbrief.md
- memory-bank/activeContext.md
- memory-bank/progress.md
- memory-bank/systemPatterns.md
- memory-bank/projectRules.md

Confirm the Four Sacred Rules from AGENTS.md are in effect.
Report current environment status from activeContext.md and list the Phase 0 tasks from progress.md.
```

4. The agent will confirm it has loaded the Memory Bank and report the current build status.

---

## Step 6 — Give the Agent a Task

Use the task template from `memory-bank/quick-start.md`. Here's a filled-in example for the first real task (Phase 0 bootstrap):

```
Task name: TFE workspace setup and Dynamic Provider Credentials bootstrap

Context:
- Cloud(s): AWS
- Module path: bootstrap/aws/
- Related MB sections: techContext.md#TFE-Dynamic-Provider-Credentials, build-deployment.md#Bootstrap

Desired outcome:
Terraform code that creates the AWS OIDC provider trust and IAM roles needed
for TFE Dynamic Provider Credentials, so TFE workspaces can authenticate to
AWS without any static credentials.

Acceptance criteria:
1. OIDC provider resource created for app.terraform.io
2. IAM role per workspace with trust policy scoped to specific TFE org/project/workspace
3. Permissions boundary attached to all TFE run roles
4. tfsec clean (no HIGH/CRITICAL)
5. checkov clean (CIS Level 2)
6. All Sentinel hard-mandatory policies pass in speculative plan
7. README.md generated by terraform-docs

Historical context: None — this is the first task.

Constraints:
- Follow systemPatterns.md#Zero-Trust-Patterns (OIDC, no static keys)
- Follow projectRules.md#Security-Hard-Rules
- No wildcards in IAM actions (enforced by Sentinel iam-no-wildcards)

Instructions:
This is the PLAN phase. Propose a reuse-first implementation plan citing
Memory Bank sections. Do not write code until this plan is approved.
```

---

## Step 7 — The Workflow Loop

Every task follows this loop. You stay in control at every gate.

```
You type a task prompt in PLAN format
         ↓
Agent produces a plan (no code yet)
         ↓
You review it → type "approved" or give feedback
         ↓
You type: BUILD
         ↓
Agent writes the Terraform code + diff
         ↓
You review the diff → type "approved" or give feedback
         ↓
You type: QA
         ↓
Agent runs tfsec, checkov, terraform validate, reports results
         ↓
You type: approved
         ↓
Agent applies to sandbox branch
         ↓
You type: Document it. Update the memory bank.
         ↓
Agent updates memory-bank/activeContext.md, progress.md, decisions.md, and tasks/
         ↓
You type: /compact
         ↓
Start next task
```

**The agent will never apply changes without you typing `approved`.** This is enforced by AGENTS.md.

---

## Keeping the Memory Bank Current

The Memory Bank only stays useful if it reflects reality. After every task:

1. The agent will update `activeContext.md`, `progress.md`, and `tasks/` when you say *"Document it. Update the memory bank."*
2. When you make an architectural decision that isn't covered by the existing ADRs, ask the agent: *"Add an ADR for this decision."* It will append to `decisions.md`.
3. After you've built new modules, ask the agent to update the module inventory table in `activeContext.md`.

**Do not edit the Memory Bank manually mid-task.** Make changes at the DOCS phase so the agent's context stays coherent.

---

## How AGENTS.md and the Memory Bank Work Together

`AGENTS.md` is the **operating contract** — it tells the agent how to behave, what states to work in, when to ask for approval, and how to handle errors.

`memory-bank/` is the **context** — it tells the agent what this specific project is, what patterns to follow, what decisions have been made, and what work is left to do.

When you type `startup`, the agent reads both. `AGENTS.md` shapes how it acts; the Memory Bank shapes what it knows.

```
AGENTS.md          → How the agent operates
memory-bank/       → What the agent knows about this project
Your task prompt   → What the agent does next
```

If you work across multiple sessions (which you will — infrastructure projects take weeks), the Memory Bank is what prevents the agent from forgetting context. It picks up exactly where you left off.

---

## What Each Memory Bank File Is For

| File | Open it when... |
|---|---|
| `toc.md` | You want a map of everything |
| `projectbrief.md` | You need to remind the agent of scope and goals |
| `systemPatterns.md` | You're about to write a new module — check patterns first |
| `techContext.md` | You need TFE config details, provider versions, or WAF tables |
| `projectRules.md` | You want to check what's hard-mandatory vs advisory |
| `activeContext.md` | You want to see current WIP and module status |
| `progress.md` | You want to pick the next task from the backlog |
| `quick-start.md` | You're starting a new session and need the startup prompt |
| `decisions.md` | You hit a decision point and want to see what's already been decided (ADR-0001–0006) |
| `build-deployment.md` | You're setting up the TFE pipeline or adding a new workspace |
| `testing-patterns.md` | You're writing a new Sentinel policy or Terratest suite |
| `database-schema.md` | You need TFE state patterns or cross-workspace references |

---

## Troubleshooting

**The agent seems to have forgotten the project context.**
This happens after long sessions. Start a new Copilot Chat and paste the startup prompt again — the Memory Bank will reload everything.

**The agent is writing code without showing a plan first.**
Remind it: *"Stop. We are in PLAN phase. Do not write code until I approve the plan."* The Four Sacred Rules in `AGENTS.md` apply — the agent should self-correct.

**The agent created a new file when it should have extended an existing one.**
This violates Sacred Rule #1. Tell it: *"Check the TFE Private Registry and modules/ folder for existing coverage. Show me your reuse analysis before creating anything new."*

**The agent gave generic advice without citing files.**
This violates Sacred Rule #3. Tell it: *"Cite the specific file and line in the Memory Bank or module that supports this recommendation."*

**I don't know what to work on next.**
Open `memory-bank/progress.md`. The backlog is phased and prioritized. Phase 0 must be complete before Phase 1, and so on.

**The Sentinel policy examples look different from what TFE expects.**
Full policy source is in `memory-bank/testing-patterns.md`. The `sentinel.hcl` config structure and all policy examples there are ready to copy into your `sentinel/` directory.

---

## Credits

- **AGENT-ZERO operational framework** by [@msitarzewski](https://github.com/msitarzewski) — [github.com/msitarzewski/AGENT-ZERO](https://github.com/msitarzewski/AGENT-ZERO)
- Memory Bank patterns by your platform engineering team, built on top of AGENT-ZERO 2.1

The `AGENTS.md` file in this repo is sourced directly from the AGENT-ZERO project and is covered by its [Unlicense](https://github.com/msitarzewski/AGENT-ZERO/blob/main/LICENSE). The Memory Bank files are original work for this project.

---

## License

The Memory Bank files in this repository are released under the [Unlicense](https://unlicense.org/). Do whatever you want with them. Attribution appreciated but not required.
