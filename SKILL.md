---
name: prd-stress-test
description: >-
  Stress-tests and adversarially audits either (1) a PRD (Product Requirements
  Document) / product spec before engineering, or (2) an academic research
  proposal strictly on its Research Methodology (Metode Penelitian) section:
  breaks requirements or method steps into IDs, evaluates 9 audit lenses, runs
  "what-if" stress scenarios, checks testability/reproducibility, produces a
  severity-ranked report with a Go / Conditional / No-Go verdict, and
  immediately follows up with prioritized multiple-choice clarifications and
  recommended fixes. Use when the user asks to audit, review, stress-test,
  red-team, check readiness of, or resolve audit findings for a PRD, product
  spec, or academic research proposal methodology. Do not use for code reviews,
  low-level technical design specs, or non-methodology chapters of an academic
  proposal/paper (Introduction, Literature Review / State of the Art, or
  Results).
---

# PRD & Research Methodology Stress Test / Audit

Goal: find gaps in a **PRD** (before it becomes code) or in an **Academic Research Proposal's Methodology section** (before data collection / experiments begin), then immediately guide resolution through prioritized multiple-choice clarifications and recommended fixes. Output is an audit report plus interactive clarification choices — not an unsolicited rewrite.

## Core Rules

- **Select domain mode first (progressive disclosure):**
  - **PRD Mode** (product specs / PRDs) → load [checklist.md](references/checklist.md) (do **not** load [research-methodology.md](references/research-methodology.md)).
  - **Research Methodology Mode** (academic proposals: skripsi, tesis, disertasi, grant, pre-registration) → load [research-methodology.md](references/research-methodology.md) (do **not** load [checklist.md](references/checklist.md)).
- **Research Methodology Mode — Strict Zero-Touch Boundary:** Audit **ONLY** the Research Methodology (*Metode Penelitian*) chapter/section. **NEVER** read, quote, extract, critique, flag `[MISSING]`, or cross-check **Introduction (*Pendahuluan*)**, **Theoretical Background / Literature Review / *State of the Art* (*Dasar Teori / Tinjauan Pustaka*)**, or **Results & Discussion (*Hasil Penelitian & Pembahasan*)**. If the input contains no Methodology section, stop and ask the user to provide it.
- Every finding must quote the audited text (`"..."` + section) or be marked `[MISSING: <section>]`.
- **1 root cause = 1 finding `F-xx`** (do not duplicate the same issue across lenses/scenarios; reference all related lenses, `R-xx`/`M-xx`, or `S-xx`/`M-xx` scenarios under a single `F-xx`).
- Separate **facts** (what the document states) from **judgment** (auditor opinion).
- Never invent requirements, methodological parameters, owners, or deadlines. Write fixes as suggestions or questions for the PM / Researcher.
- Do not rewrite the PRD or Methodology unless the user asks (or explicitly confirms applying chosen fixes after Step 9).
- Write the report in the language used by the user (adapt template headings to match).

## Steps

1. **Intake & calibration.** Detect domain mode (`PRD` vs `Research Methodology`):
   - *PRD Mode:* Read the entire PRD (md/pdf/docx/text). Record title, version, owner, date, and assign a PRD tier (`Small/MVP`, `Standard`, or `High-Risk/Regulated`).
   - *Research Methodology Mode:* Locate **only** the *Metode Penelitian* section (skip *Pendahuluan*, *Dasar Teori / State of the Art*, and *Hasil Penelitian* completely) and read that section in full. For multi-page `.pdf`/`.docx` proposals, locate the *Metode Penelitian* page range via the Table of Contents or headings first, then read only those pages in full (paginating past default page windows if the section spans further). Record title/author/date if present in document metadata, and assign a research tier (`Undergraduate/Coursework`, `Standard Academic`, or `High-Risk / Human-Subject / Clinical`) per [research-methodology.md](references/research-methodology.md#a-canonical-sections).
   - List missing operational/study context under auditor assumptions.
   - *Early-draft guard:*
     - *PRD (raw pitch / 1-pager)* → run **Early-Stage Triage**: evaluate only lenses 1 (Clarity), 3 (Consistency), 7 (Success Metrics), and 8 (Scope & Priorities); mark the other 5 `N/A`; skip Steps 5 and 6.
     - *Research Methodology (1–2 page draft method outline)* → run **Early-Stage Method Outline**: evaluate only lenses 1 (Clarity), 3 (Internal Consistency), 4 (Reproducibility), and 7 (Evaluation & Analysis Rigor); mark the other 5 `N/A`; skip Steps 5 and 6.
2. **Structure inventory.** Map audited content to Section A of the active rubric ([checklist.md](references/checklist.md#a-canonical-sections) for PRD; [research-methodology.md](references/research-methodology.md#a-canonical-sections) for Research Methodology) according to its tier. Flag missing canonical sections (in Research Methodology Mode, flag **only** missing methodology components).
3. **Item extraction.**
   - *PRD Mode:* Assign IDs `R-01, R-02, ...` to each requirement, classify as `FR` or `NFR`, and keep the source quote.
   - *Research Methodology Mode:* Assign IDs `M-01, M-02, ...` to each methodological specification/step **inside *Metode Penelitian***, classify as `PROC` (procedure/workflow), `DATA` (population/sample/dataset/instrument), `CTRL` (validity/baseline/ethics control), or `EVAL` (metric/statistical or qualitative analysis), and keep the source quote.
4. **9-lens audit.** Run the 9 lenses and ambiguous-word scan (Sections B & C of the active rubric). Mark a lens `N/A` (with a reason) if it does not apply to the tier/feature/study design. For Lens 5, verify technical/experimental claims against the repo codebase/scripts if present; otherwise audit from the text alone and note the limitation. *(In Research Methodology Mode, Lens 3 checks consistency strictly within Metode Penelitian.)*
5. **Stress scenarios.** For each scenario in Section D of the active rubric (`S1`–`S11` for PRD; `M1`–`M10` for Research Methodology), rate `Yes / Partial / No / N/A`. If `No` or `Partial`, create a new finding or link to an existing `F-xx`. *(Skip in Early-Stage Triage / Outline.)*
6. **Testability / Reproducibility.**
   - *PRD Mode:* For each `R-xx`, attempt to write `Given / When / Then` acceptance criteria. If you cannot do so without guessing, mark `Testable?: No` and create or link a finding.
   - *Research Methodology Mode:* For each `M-xx`, attempt to write a deterministic replication protocol (`Input / Procedure / Verification`). If you cannot do so without guessing parameters, thresholds, seeds, or formulas, mark `Reproducible?: No` and create or link a finding.
   *(Skip in Early-Stage Triage / Outline.)*
7. **Scoring & verdict.** Assign severity to each finding and score each lens using Section E of the active rubric. Determine the verdict (`Go / Conditional / No-Go` for Full Audit, `Ready to Draft PRD / Needs Clarification` for PRD Early-Stage Triage, or `Ready to Draft Full Methodology / Needs Clarification` for Early-Stage Method Outline).
8. **Write the report** using [report-template.md](references/report-template.md). If the audited document comes from a file in a repo or workspace, save the report as `prd-audit-<feature-name>-<YYYYMMDD>.md` (PRD Mode) or `method-audit-<topic-slug>-<YYYYMMDD>.md` (Research Methodology Mode) in the source document's directory (or `docs/<name>/`); if pasted in chat or no workspace is active, output the report directly in chat unless the user asks to save it to a file.
9. **Immediate post-audit clarification & recommended fixes.** Unless the verdict is `Go` (or `Ready to Draft PRD` / `Ready to Draft Full Methodology`) with `0` `Blocker`/`Major` findings and `0` unresolved `§7 Open Questions`, load [clarification-flow.md](references/clarification-flow.md) and **immediately in the same turn** present Batch 1 of prioritized clarifications (`Blocker` items first, 3–5 items per batch) as multiple-choice options with a `(Recommended)` option and concrete fix guidance (using an interactive question tool such as `ask_question` when available, or lettered Markdown options otherwise). *(If invoked on an existing audit report, jump directly to Step 9.)* Once batches are answered, output a Decision & Fix Plan table and ask for confirmation before patching the source document.

Large documents (>15 pages of audited scope): Step 4 may be run in parallel via subagents (1 subagent per 2–3 lenses), then merged and deduplicated under the 1 root cause = 1 `F-xx` rule.

## Pre-Delivery Verification

- [ ] Every `F-xx` has a quote/`[MISSING]`, severity, and a suggested fix or question.
- [ ] No duplicate `F-xx` entries for the same root cause.
- [ ] Every `R-xx` / `M-xx` appears in the traceability matrix (skipped in Early-Stage modes).
- [ ] Readiness score denominator matches the count of active lenses (excluding `N/A`).
- [ ] Blocker/Major counts in the summary match the findings table.
- [ ] Verdict matches the gate rules, and no owner, mitigation, parameter, or deadline was invented by the auditor.
- [ ] *(Research Methodology Mode only)* Zero quotes, findings, `[MISSING]` flags, or cross-checks reference *Pendahuluan* (Introduction), *Dasar Teori / Tinjauan Pustaka / State of the Art*, or *Hasil Penelitian* (Results & Discussion).
- [ ] If any open `Blocker`, `Major`, or `§7 Open Question` exists, Step 9 immediately presents Batch 1 multiple-choice clarifications with a `(Recommended)` option and concrete fix guidance.
