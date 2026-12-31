# prd-stress-test

An agent skill that adversarially audits and stress-tests:
1. **Product Requirements Documents (PRDs)** **before** they reach engineering, or
2. **Academic Research Proposals** — **strictly on the Research Methodology (*Metode Penelitian*) section** before data collection or experiments begin.

Instead of rewriting your document or giving vague feedback, it extracts requirements/method steps into IDs, audits them across 9 domain-calibrated lenses, runs "what-if" failure scenarios, checks acceptance testability or scientific reproducibility, and outputs a severity-ranked report with an explicit readiness verdict.

## What It Does

- **Progressive-disclosure dual-domain routing:** Loads **only** [`references/checklist.md`](references/checklist.md) for PRDs or **only** [`references/research-methodology.md`](references/research-methodology.md) for academic proposals so domain rubrics never bloat each other's token context.
- **Strict Zero-Touch boundary for academic proposals:** In Research Methodology Mode, the auditor evaluates **only** *Metode Penelitian* and is explicitly forbidden from reading, quoting, critiquing, or cross-checking *Pendahuluan* (Introduction), *Dasar Teori / Tinjauan Pustaka / State of the Art*, or *Hasil Penelitian* (Results & Discussion).
- **Calibrates to stage and risk:**
  - *PRD tiers:* `Small/MVP`, `Standard`, `High-Risk/Regulated`, plus **Early-Stage Triage** for raw pitches/1-pagers.
  - *Research tiers:* `Undergraduate/Coursework` (S1/capstone), `Standard Academic` (S2/S3/grant/journal), `High-Risk / Human-Subject / Clinical`, plus **Early-Stage Method Outline**.
- **Extracts and tracks items:** Assigns `R-01, R-02, ...` (`FR`/`NFR` + `Given/When/Then` matrix) for PRDs, or `M-01, M-02, ...` (`PROC`/`DATA`/`CTRL`/`EVAL` + `Input / Procedure / Verification` replication matrix) for research methodology.
- **Audits across 9 lenses:** Clarity (including ambiguous red-flag words), Completeness, Consistency (strictly internal to Methodology for academic proposals), Testability / Reproducibility, Feasibility & Dependencies (cross-checked against repo code/configs when available), NFRs / Validity & Methodological Controls, Success Metrics / Evaluation & Analysis Rigor, Scope & Priorities / Method Boundary Conditions, and Risk & Abuse / Ethics & Data Integrity.
- **Runs domain stress scenarios:** `S1`–`S11` for PRDs (10x load, outages, prompt injection, concurrency, rollbacks, AI drift) or `M1`–`M10` for research methodology (sample attrition/underpowering, missing/noisy data, selection bias/imbalance, data leakage/contamination, uncontrolled confounders, statistical assumption violations, unfair baselines, annotation unreliability, compute/equipment failure, ethics/PII breaches).
- **Enforces strict grounding:** Every finding (`F-xx`) must quote the audited text or flag `[MISSING: <section>]`, deduplicates by root cause (`1 root cause = 1 F-xx`), separates facts from auditor judgment, and never invents requirements, parameters, owners, or deadlines.
- **Produces a clear gate verdict:**
  - **Full Audit:** `Go`, `Conditional`, or `No-Go`
  - **Early-Stage Mode:** `Ready to Draft PRD` / `Ready to Draft Full Methodology` or `Needs Clarification`
- **Follows up immediately with multiple-choice clarifications & recommended fixes:** Right after the audit report comes out, converts open `Blocker`/`Major` findings and `§7 Open Questions` into prioritized batches (3–5 questions at a time) of concrete multiple-choice options with a `(Recommended)` path and exact fix guidance — using interactive UI choices (e.g., `ask_question`) when available or lettered Markdown choices otherwise, then compiles a Decision & Fix Plan before optionally patching the document.

## Repository Structure

```text
prd-stress-test/
├── SKILL.md                             # Main skill instructions, mode routing, and zero-touch rules
├── references/
│   ├── checklist.md                     # PRD rubric: canonical sections, 9 lenses, S1–S11, gate rules
│   ├── research-methodology.md          # Research Methodology rubric: zero-touch guardrails, 9 lenses, M1–M10, gate rules
│   ├── report-template.md               # Structured audit report template (PRD & Research Methodology)
│   └── clarification-flow.md            # Post-audit multiple-choice clarification & recommended fix workflow
└── examples/
    ├── sample-prd-ai-ticket-triage.md               # Realistic v0.9 B2B SaaS PRD with intentional gaps
    ├── prd-audit-ai-ticket-triage-20261223.md       # Full end-to-end PRD audit report output
    ├── sample-proposal-diabetic-retinopathy.md      # Full 4-chapter academic proposal with chapter honeypots & method flaws
    └── method-audit-diabetic-retinopathy-20261224.md # Full Zero-Touch Research Methodology audit report output
```

## Example Output

See [`examples/`](examples/) for complete end-to-end runs in both modes:
- **PRD Mode:**
  - **Input PRD:** [`examples/sample-prd-ai-ticket-triage.md`](examples/sample-prd-ai-ticket-triage.md) — a realistic B2B AI support-triage PRD containing subtle scope contradictions, RAG PII/RBAC leaks, vague NFRs, and missing fallback flows.
  - **Audit Report:** [`examples/prd-audit-ai-ticket-triage-20261223.md`](examples/prd-audit-ai-ticket-triage-20261223.md) — the resulting severity-ranked report (**No-Go · 22% Readiness · 3 Blockers · 8 Majors · 1 Minor**).
- **Research Methodology Mode (Zero-Touch):**
  - **Input Proposal:** [`examples/sample-proposal-diabetic-retinopathy.md`](examples/sample-proposal-diabetic-retinopathy.md) — a 4-chapter Master's thesis proposal containing deliberate honeypot traps in Chapters I, II, and IV plus realistic methodology flaws in Chapter III (pre-split augmentation & patient-level data leakage, raw DICOM PII on shared Google Drive without IRB clearance, 80/20 vs. 5-fold CV contradiction, asymmetric baseline tuning, and invalid CV paired t-test).
  - **Audit Report:** [`examples/method-audit-diabetic-retinopathy-20261224.md`](examples/method-audit-diabetic-retinopathy-20261224.md) — the resulting blind-tested report (**No-Go · 11% Readiness · 5 Blockers · 5 Majors · 1 Minor · 1 Nit**), isolating 100% of findings to Chapter III *Metode Penelitian*.

## Installation

### Antigravity

Clone or copy this folder into either your workspace skills directory (project-scoped) or global skills directory:

- **Workspace (shared with your team via Git):**
  ```bash
  git clone https://github.com/bimantara0906/prd-stress-test.git .agents/skills/prd-stress-test
  ```
- **Global (available across all projects):**
  ```bash
  git clone https://github.com/bimantara0906/prd-stress-test.git ~/.gemini/config/skills/prd-stress-test
  ```

### Other Agent Skills–Compatible Tools

This skill uses the standard `SKILL.md` + `references/` layout with no tool-specific lock-in. You can copy or clone it into your agent's skills directory (for example, `.claude/skills/prd-stress-test` or `~/.codex/skills/prd-stress-test`).

## Usage

Once installed, ask your agent to audit or stress-test a PRD or an academic research proposal's methodology section. It will activate automatically based on the skill description and load only the matching domain rubric.

### Example Prompts

- **Audit a PRD file in your repo:**
  > Stress-test `docs/checkout-v2/prd.md` before we hand it off to engineering.
- **Audit a pasted PRD in chat:**
  > Audit this PRD and tell me if it's ready to build: `<paste PRD>`
- **High-risk / regulated feature:**
  > Red-team this payments PRD as a High-Risk/Regulated spec: `@docs/billing-prd.md`
- **Early-stage pitch or 1-pager:**
  > Do an early-stage triage on this 1-pager before I expand it into a full PRD.
- **Audit an academic research proposal (Methodology only):**
  > Audit dan stress-test bagian Metode Penelitian pada `proposal-tesis.pdf` (jangan sentuh Pendahuluan, Tinjauan Pustaka/State of the Art, atau Hasil).

### Output

- **If the source document is a file in a workspace/repo:** Saved as `prd-audit-<feature-name>-<YYYYMMDD>.md` (PRD Mode) or `method-audit-<topic-slug>-<YYYYMMDD>.md` (Research Methodology Mode) in the document's folder (or `docs/<name>/`).
- **If pasted in chat or no workspace is active:** Returned directly in chat (unless you ask to save it to a file).
- **Immediate post-audit clarifications:** Whenever open `Blocker`/`Major` findings or `§7 Open Questions` exist, immediately presents prioritized multiple-choice options (`(Recommended)` first + concrete fix instructions) in batches of 3–5, followed by a Decision & Fix Plan table once answered.
- **Language:** Written in the same language you use in your prompt.

## When Not to Use

Do not use this skill for:
- Code reviews or low-level software technical design docs.
- Non-methodology sections of an academic proposal or paper (**Introduction / *Pendahuluan***, **Literature Review / *Dasar Teori* / *State of the Art***, or **Results & Discussion / *Hasil Penelitian***).
