---
name: prd-stress-test
description: >-
  Stress-tests and adversarially audits a PRD (Product Requirements Document):
  breaks requirements into IDs, evaluates 9 audit lenses (clarity, completeness,
  consistency, testability, feasibility, NFRs, metrics, scope, risk), runs
  "what-if" stress scenarios, and produces a severity-ranked report with a
  Go / Conditional / No-Go verdict. Use when the user asks to audit, review,
  stress-test, red-team, or check engineering readiness of a PRD or product
  spec. Do not use for code reviews or technical design specs.
---

# PRD Stress Test / Audit

Goal: find gaps in a PRD **before** it becomes code. Output is an audit report, not a rewritten PRD.

## Core Rules

- Every finding must quote the PRD (`"..."` + section) or be marked `[MISSING: <section>]`.
- **1 root cause = 1 finding `F-xx`** (do not duplicate the same issue across lenses/scenarios; reference all related lenses, `R-xx`, or `S-xx` under a single `F-xx`).
- Separate **facts** (what the PRD states) from **judgment** (auditor opinion).
- Never invent requirements, owners, or deadlines. Write fixes as suggestions or questions for the PM.
- Do not rewrite the PRD unless the user asks.
- Write the report in the language used by the user (adapt template headings to match).

## Steps

1. **Intake & calibration.** Read the entire PRD (md/pdf/docx/text). Record title, version, owner,
   date, and assign a PRD tier (`Small/MVP`, `Standard`, or `High-Risk/Regulated`). If key context
   is missing (target users, constraints, deadline), list it under auditor assumptions.
   *Early-draft guard:* if the document is still a raw pitch or 1-pager, run **Early-Stage Triage**
   — evaluate only lenses 1 (Clarity), 3 (Consistency), 7 (Success Metrics), and 8 (Scope &
   Priorities); mark the other 5 lenses `N/A`; and skip Steps 5 and 6 (as well as report Sections 5
   and 6) unless the user requests a full audit.
2. **Structure inventory.** Map PRD content to the canonical sections in
   [checklist.md](references/checklist.md#a-canonical-sections) according to its tier. Flag missing
   sections.
3. **Requirement extraction.** Assign IDs `R-01, R-02, ...` to each requirement, classify as `FR`
   (functional) or `NFR`, and keep the source quote.
4. **9-lens audit.** Run the questions for each lens in
   [checklist.md](references/checklist.md#b-9-audit-lenses), including the ambiguous-word scan
   (Section C). Mark a lens `N/A` (with a reason) if it does not apply to the tier/feature.
   For Lens 5, verify technical claims and dependencies against the codebase/architecture docs if
   the PRD lives in a repo; otherwise audit from the PRD alone and note the limitation.
5. **Stress scenarios.** For each scenario in
   [checklist.md](references/checklist.md#d-stress-scenarios), rate `Yes / Partial / No / N/A`.
   If `No` or `Partial`, create a new finding or link to an existing `F-xx`. *(Skip in Early-Stage
   Triage.)*
6. **Testability.** For each `R-xx`, attempt to write Given/When/Then acceptance criteria.
   If you cannot do so without guessing, mark `Testable?: No` and create or link a finding. *(Skip
   in Early-Stage Triage.)*
7. **Scoring & verdict.** Assign severity to each finding and score each lens using the rubric in
   [checklist.md](references/checklist.md#e-severity-scoring-and-gate). Determine the verdict
   (`Go / Conditional / No-Go` for Full Audit, or `Ready to Draft PRD / Needs Clarification` for
   Early-Stage Triage).
8. **Write the report** using [report-template.md](references/report-template.md). If the PRD comes
   from a file in a repo or workspace, save the report as `prd-audit-<feature-name>-<YYYYMMDD>.md`
   (using the audit date) in the PRD's directory (or `docs/<feature>/`); if the PRD is pasted in
   chat or no workspace is active, output the report directly in chat unless the user asks to save
   it to a file.

Large PRDs (>15 pages): Step 4 may be run in parallel via subagents (1 subagent per 2–3 lenses),
then merged and deduplicated under the 1 root cause = 1 `F-xx` rule.

## Pre-Delivery Verification

- [ ] Every `F-xx` has a quote/`[MISSING]`, severity, and a suggested fix or question.
- [ ] No duplicate `F-xx` entries for the same root cause.
- [ ] Every `R-xx` appears in the traceability matrix (skipped in Early-Stage Triage).
- [ ] Readiness score denominator matches the count of active lenses (excluding `N/A`).
- [ ] Blocker/Major counts in the summary match the findings table.
- [ ] Verdict matches the gate rules, and no owner or deadline was invented by the auditor.
