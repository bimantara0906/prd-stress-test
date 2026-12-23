# <PRD | Research Methodology> Audit Report: <Feature or Study Title>

> *Mode adaptations (delete this note in final output):*
> - **PRD Mode:** keep labels below (`PRD`, `PRD Owner`, `PM`, `S1`–`S11`, `R-xx`, `Testable?`, `Given/When/Then`).
> - **Research Methodology Mode:** use `Proposal`, `Researcher`, add `- **Audited Scope**: Strictly Metode Penelitian only (Pendahuluan, Dasar Teori / State of the Art, and Hasil Penelitian excluded — zero-touch)`, use the 9 methodology lens names from `references/research-methodology.md#b-9-methodology-audit-lenses` in §2, replace `PM` with `Researcher` in §4 & §7, use `M1`–`M10` in §5, and use the `M-ID / Type (PROC|DATA|CTRL|EVAL) / Brief Quote / Reproducible? (Yes/No) / Draft Replication Protocol (Input / Procedure / Verification)` columns in §6.

- **PRD**: <title / link / version>
- **PRD Owner**: <name>
- **Auditor**: <agent/name> · **Date**: <YYYY-MM-DD>
- **Calibration**: Tier `<Small/MVP | Standard | High-Risk/Regulated  OR  Undergraduate/Coursework | Standard Academic | High-Risk / Human-Subject / Clinical>` · Mode `<Full Audit | Early-Stage Triage | Early-Stage Method Outline>` · Feasibility `<Text-only | Text + Repo>`
- **Auditor Assumptions**: <list assumptions made due to missing context>

## 1. Verdict

**<Go | Conditional | No-Go | Ready to Draft PRD | Ready to Draft Full Methodology | Needs Clarification>** · Readiness <xx>% · Blocker <n> · Major <n> · Minor <n> · Nit <n>

<2–3 sentences: primary reason for the verdict and the top 3 items that must be fixed.>

## 2. Scorecard

| Lens | Score (0–2 / N/A) | Brief notes |
|------|-------------------|-------------|
| Clarity | | |
| Completeness | | |
| Consistency *(or Internal consistency)* | | |
| Testability *(or Reproducibility)* | | |
| Feasibility & dependencies *(or Feasibility & resource dependencies)* | | |
| NFRs *(or Validity & methodological controls)* | | |
| Success metrics *(or Evaluation & analysis rigor)* | | |
| Scope & priorities *(or Method scope & boundary conditions)* | | |
| Risk & abuse *(or Ethics, data integrity & failure risks)* | | |

## 3. Missing Sections

- [MISSING: ...]

## 4. Findings

| ID | Severity | Lens / Ref | Location / Quote | Issue | Impact | Suggestion / Question for PM |
|----|----------|------------|------------------|-------|--------|------------------------------|
| F-01 | Blocker | NFRs (R-04, S1) | §x "..." | | | |

## 5. Stress Scenarios *(skip in Early-Stage modes)*

| Code | Scenario | Covered in Document? (Yes/Partial/No/N/A) | Related Findings |
|------|----------|-------------------------------------------|------------------|
| S1 / M1 | <scenario name> | No | F-01 |

## 6. Traceability Matrix *(skip in Early-Stage modes)*

| R-ID | Type | Brief Quote | Priority | Testable? (Yes/No) | Draft Acceptance Criteria (Given/When/Then) |
|------|------|-------------|----------|--------------------|---------------------------------------------|
| R-01 | FR | | Must | Yes | Given ..., When ..., Then ... |

*(In Research Methodology Mode, replace §6 columns with: `| M-ID | Type (PROC/DATA/CTRL/EVAL) | Brief Quote | Reproducible? (Yes/No) | Draft Replication Protocol (Input / Procedure / Verification) |`.)*

## 7. Open Questions for PM

| # | Question | Related | Blocking? | Owner | Deadline |
|---|----------|---------|-----------|-------|----------|

## 8. Auditor Notes (Judgment, Not Document Facts)

- ...
