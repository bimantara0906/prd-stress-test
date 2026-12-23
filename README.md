# prd-stress-test

An agent skill that adversarially audits and stress-tests Product Requirements Documents (PRDs) **before** they reach engineering.

Instead of rewriting your PRD or giving vague feedback, it breaks requirements into IDs, audits them across 9 lenses, runs 11 "what-if" failure scenarios, checks acceptance testability, and outputs a severity-ranked report with an explicit readiness verdict.

## What It Does

- **Calibrates to your document's stage and risk:** Supports `Small/MVP`, `Standard`, and `High-Risk/Regulated` tiers, plus an **Early-Stage Triage** guard for raw pitches and 1-pagers.
- **Extracts and tracks requirements:** Assigns `R-01, R-02, ...` IDs (`FR` / `NFR`) with source quotes and a Given/When/Then traceability matrix.
- **Audits across 9 lenses:** Clarity (including ambiguous red-flag words), Completeness, Consistency, Testability, Feasibility & Dependencies (cross-checked against the repo when available), NFRs, Success Metrics, Scope & Priorities, and Risk & Abuse.
- **Runs 11 stress scenarios (`S1`–`S11`):** 10x load spikes, external dependency outages, malformed inputs, malicious users/prompt injection, concurrency, partial failures, edge personas, sensitive data/multi-tenancy, migrations, rollbacks, and AI/ML failure modes.
- **Enforces strict grounding:** Every finding (`F-xx`) must quote the PRD or flag `[MISSING: <section>]`, deduplicates by root cause (`1 root cause = 1 F-xx`), separates facts from auditor judgment, and never invents requirements, owners, or deadlines.
- **Produces a clear gate verdict:**
  - **Full Audit:** `Go`, `Conditional`, or `No-Go`
  - **Early-Stage Triage:** `Ready to Draft PRD` or `Needs Clarification`

## Repository Structure

```text
prd-stress-test/
├── SKILL.md                       # Main skill instructions and workflow
├── references/
│   ├── checklist.md               # Canonical sections, 9 lenses, red-flag words, S1–S11, scoring & gate rules
│   └── report-template.md         # Structured audit report template
└── examples/
    ├── sample-prd-ai-ticket-triage.md          # Realistic v0.9 B2B SaaS PRD with intentional gaps
    └── prd-audit-ai-ticket-triage-20261223.md  # Full end-to-end audit report output
```

## Example Output

See [`examples/`](examples/) for a complete end-to-end run:
- **Input PRD:** [`examples/sample-prd-ai-ticket-triage.md`](examples/sample-prd-ai-ticket-triage.md) — a realistic B2B AI support-triage PRD containing subtle scope contradictions, RAG PII/RBAC leaks, vague NFRs, and missing fallback flows.
- **Audit Report:** [`examples/prd-audit-ai-ticket-triage-20261223.md`](examples/prd-audit-ai-ticket-triage-20261223.md) — the resulting severity-ranked report (**No-Go · 22% Readiness · 3 Blockers · 8 Majors · 1 Minor**), complete with stress scenarios and a Given/When/Then traceability matrix.

## Installation

### Antigravity

Clone or copy this folder into either your workspace skills directory (project-scoped) or global skills directory:

- **Workspace (shared with your team via Git):**
  ```bash
  git clone https://github.com/<your-username>/prd-stress-test.git .agents/skills/prd-stress-test
  ```
- **Global (available across all projects):**
  ```bash
  git clone https://github.com/<your-username>/prd-stress-test.git ~/.gemini/config/skills/prd-stress-test
  ```

### Other Agent Skills–Compatible Tools

This skill uses the standard `SKILL.md` + `references/` layout with no tool-specific lock-in. You can copy or clone it into your agent's skills directory (for example, `.claude/skills/prd-stress-test` or `~/.codex/skills/prd-stress-test`).

## Usage

Once installed, ask your agent to audit or stress-test a PRD. It will activate automatically based on the skill description.

### Example Prompts

- **Audit a PRD file in your repo:**
  > Stress-test `docs/checkout-v2/prd.md` before we hand it off to engineering.
- **Audit a pasted PRD in chat:**
  > Audit this PRD and tell me if it's ready to build: `<paste PRD>`
- **High-risk / regulated feature:**
  > Red-team this payments PRD as a High-Risk/Regulated spec: `@docs/billing-prd.md`
- **Early-stage pitch or 1-pager:**
  > Do an early-stage triage on this 1-pager before I expand it into a full PRD.

### Output

- **If the PRD is a file in a workspace/repo:** The report is saved as `prd-audit-<feature-name>-<YYYYMMDD>.md` in the PRD's folder (or `docs/<feature>/`).
- **If the PRD is pasted in chat or no workspace is active:** The report is returned directly in chat (unless you ask to save it to a file).
- **Language:** The report is written in the same language you use in your prompt.

## When Not to Use

This skill is designed for product specs and PRDs. Do not use it for code reviews or low-level technical design docs.
