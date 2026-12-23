# Research Methodology Stress Test Checklist

## Scope Boundary — Methodology Only (Zero-Touch)

- **Audit ONLY the Research Methodology (*Metode Penelitian*) section/chapter** (e.g., Bab III / *Methods* / *Materials and Methods* / *Experimental Setup*).
- **STRICTLY OUT OF BOUNDS (Zero-Touch):**
  1. **Introduction (*Pendahuluan*)** — background, problem formulation, research questions/objectives, benefits, or chapter-1 scope limits.
  2. **Theoretical Background / Literature Review / State of the Art (*Dasar Teori / Tinjauan Pustaka / Related Work*)** — novelty claims, prior literature synthesis, or theoretical framing.
  3. **Results, Discussion & Conclusion (*Hasil Penelitian, Pembahasan & Kesimpulan*)** — empirical findings, tables/plots of outcomes, or interpretations.
- **Enforcement rules:**
  - If given a full proposal document, locate the *Metode Penelitian* section first and ignore all other chapters.
  - Do **not** extract `M-xx` items, quote text, raise findings (`F-xx`), flag `[MISSING: ...]`, or run cross-chapter consistency checks against out-of-bounds chapters.
  - If the provided document does not contain a Research Methodology section, **stop** and ask the user to supply the Methodology section before auditing.

## A. Canonical Sections

| # | Section | Required? | What to look for |
|---|---------|-----------|------------------|
| 1 | Research design & workflow | Yes | Study type/paradigm (experimental, quasi-experimental, observational, qualitative, DSR/ML) and end-to-end step order |
| 2 | Data / population & sampling | Yes | Data source or target population, inclusion/exclusion criteria, sampling technique, sample size ($n$) justification / power analysis, or train/val/test split strategy |
| 3 | Variables / features & operational definitions | Yes | Independent, dependent, control/moderator variables (or model inputs, targets, features), operational definitions, measurement scales/labels |
| 4 | Instruments / apparatus & data collection | Yes | Validated instruments/sensors/tools, acquisition protocol, annotation guidelines, inter-rater reliability (if human-labeled) |
| 5 | Preprocessing & data quality control | Recommended | Handling of missing values, outliers, duplicates, normalization/encoding, and anti-leakage ordering |
| 6 | Experimental procedure / modeling / intervention | Yes | Step-by-step protocol, algorithm/architecture configuration, control group or baselines, controlled conditions / hyperparameter tuning policy |
| 7 | Evaluation metrics & analysis plan | Yes | Primary/secondary metrics with formulas, statistical significance tests ($\alpha$, assumptions, multiple-testing correction, effect size) or qualitative coding/triangulation plan |
| 8 | Internal/external validity & bias controls | Yes | Confounder mitigation, randomization/blinding, cross-validation/random seeds, replication runs, validity threats |
| 9 | Compute / lab resources & execution schedule | Recommended | Hardware/lab specs, compute/fieldwork time & budget constraints, methodology stage schedule |
| 10 | Ethics, privacy & reproducibility | Yes | Ethics/IRB approval, informed consent, PII anonymization/retention, code/data/protocol availability |

**Proposal Tier Calibration**
- `Undergraduate/Coursework` (skripsi S1, capstone, course proposal): `Recommended` sections, formal statistical power analysis, and IRB clearance (when strictly using public non-human/anonymized secondary datasets) may be marked `N/A` with a stated reason.
- `Standard Academic` (master's thesis / S2, doctoral dissertation / S3, journal/conference pre-registration, standard grant): follow the table above.
- `High-Risk / Human-Subject / Clinical` (human participants, clinical/medical intervention, sensitive PII, vulnerable groups, hazardous fieldwork): all 10 sections are required, with strict scrutiny on IRB/ethics approval, informed consent, sample size justification, and safety/stop rules.
- `Early-Stage Method Outline` (1–2 page draft methodology sketch): focus on sections 1–3 and 6–7; evaluate only lenses 1 (Clarity), 3 (Internal Consistency), 4 (Reproducibility), and 7 (Evaluation & Analysis Rigor); mark remaining 5 lenses `N/A`; and skip Steps 5 and 6 unless requested.

## B. 9 Methodology Audit Lenses

1. **Clarity** — Does every methodological step state what is done, to which data/subjects, using what parameters/criteria? Are technical abbreviations defined? Are there ambiguous red-flag words (Section C)?
2. **Completeness** — Is the end-to-end pipeline specified from raw data/participant recruitment through preprocessing, core treatment/modeling, and final analysis without unexplained "black-box" jumps?
3. **Internal consistency** — Do subsections **within** *Metode Penelitian* align with each other (e.g., flowchart vs. prose steps, sample size/split numbers vs. validation folds, variable scale/distribution vs. chosen statistical test or loss/metric)? *(Never check cross-chapter consistency with Introduction, SOTA, or Results.)*
4. **Reproducibility** — Could an independent researcher replicate the data collection, filtering, treatment/modeling, and analysis solely from this section without guessing parameters, thresholds, random seeds, or formulas?
5. **Feasibility & resource dependencies** — Is required data/participant access realistic and authorized? Are third-party datasets, lab equipment, APIs, compute budgets (GPU/VRAM/runtime), and collection timelines achievable? (If the proposal sits inside a repo with experiment code/configs, verify methodology claims against them; otherwise evaluate from the Methodology text alone.)
6. **Validity & methodological controls** — Are internal and external validity threats controlled (fair baselines/control groups, strict train/val/test isolation against data leakage, confounder control, instrument validity/reliability, variance across seeds/replicates)?
7. **Evaluation & analysis rigor** — Are metrics appropriate for the data structure (e.g., skewed distributions, class imbalance)? Are statistical test assumptions, decision thresholds ($\alpha$), confidence intervals/effect sizes (or qualitative trustworthiness/triangulation criteria) explicitly defined?
8. **Method scope & boundary conditions** — Are operational boundaries inside the method explicit (inclusion/exclusion rules, environmental/system constraints, convergence or stopping criteria), without hidden procedural scope creep (`"dan metode lain bila perlu"`, `"etc."`)?
9. **Ethics, data integrity & failure risks** — Are human-subject ethics/IRB, informed consent, PII anonymization, labeling/measurement bias, sample attrition, and experimental failure fallbacks addressed?

## C. Ambiguous Red-Flag Words

optimal, appropriate, sufficient, representative (without sampling rule/formula), random (without randomization mechanism or seed), standard / default (without version, citation, or parameter values), properly cleaned, high-quality, significant (without test and $\alpha$), accurate, fast, robust, scalable, several, many, few, sufficient amount, as needed, if necessary, etc., automatically (without rule/trigger), TBD, later.

*(Indonesian equivalents: secara optimal, secukupnya, beberapa, banyak, sedikit, cukup besar, representatif [tanpa rumus/kriteria], acak [tanpa prosedur/seed], standar/umum [tanpa parameter], sesuai kebutuhan, bila diperlukan, dll./dsb., bersih, akurat, signifikan [tanpa uji & $\alpha$], akan ditentukan kemudian.)*

Every occurrence in a methodological step → ask for a concrete parameter, formula, protocol, or decision rule.

## D. Methodology Stress Scenarios

For each relevant scenario, ask: "How does the proposed Research Methodology handle or prevent this?"

| Code | Scenario |
|------|----------|
| M1 | Sample insufficiency or attrition: participant dropout, low response rate, failed specimen/run, or underpowered sample size ($n$) |
| M2 | Missing, noisy, or corrupted data: missing fields, sensor faults, extreme outliers, duplicates, or malformed records |
| M3 | Sampling / selection bias & imbalance: non-representative sample, survivorship/self-selection bias, or severe class/group imbalance |
| M4 | Data leakage or group contamination: preprocessing/feature selection fit before train-test split, temporal leakage, or spillover between treatment and control groups |
| M5 | Uncontrolled confounders: lurking variables, batch effects, or environmental/temporal drift distorting cause-effect or model comparison |
| M6 | Assumption violation or non-convergence: non-normality, heteroscedasticity, non-independent observations, or model overfitting/divergence |
| M7 | Unfair baseline or asymmetric tuning: missing control group/baseline, weak strawman comparator, or tuning effort applied only to the proposed method |
| M8 | Measurement or annotation unreliability: unvalidated questionnaire/sensor, subjective manual labeling without inter-rater reliability, or observer bias |
| M9 | Compute, equipment, or data-access failure: GPU/API budget exceeded, lab hardware unavailable, fieldwork blocked, or external dataset revoked/rate-limited |
| M10 | Ethical, privacy, or compliance breach: PII exposure in datasets/prompts, missing IRB/ethics clearance or informed consent, or participant harm |

## E. Severity, Scoring, and Gate

**Finding Severity**

| Level | Definition |
|-------|------------|
| Blocker | Research execution cannot validly proceed or results will be scientifically invalid/irreproducible without fixing this (e.g., data leakage, core procedure unspecified, internal contradiction in method, invalid statistical test/metric for the data type, unaddressed human-subject ethics/PII risk). |
| Major | Research can start, but faces a high risk of biased results, thesis defense / peer-review rejection, or costly re-collection / re-running of experiments (e.g., unjustified sample size, missing confounder or missing-data handling, asymmetric baseline tuning). |
| Minor | Local methodological detail needs clarification; small impact on core validity. |
| Nit | Terminology consistency, notation, or formatting inside the Methodology section. |

**Per-Lens Score**: `0` = missing/very weak, `1` = partial, `2` = adequate, `N/A` = not applicable for this study design/tier (must state reason).
Readiness score = total score / (2 × active lens count) × 100% (default 9 active lenses → denominator 18).

**Gate Verdict (Full Methodology Audit)**

- **Go**: 0 open Blockers, Major ≤ 3 and every Major already has a documented mitigation/contingency stated inside the Methodology section (auditor must not invent owners, mitigations, or schedules), readiness ≥ 75%.
- **Conditional**: 0 open Blockers and readiness ≥ 50%, but Major > 3, any Major lacks a documented mitigation inside the Methodology section, or readiness is 50–74%. Preliminary prep may start on unaffected steps.
- **No-Go**: any open Blocker or readiness < 50%.

**Gate Verdict (Early-Stage Method Outline)**

- **Ready to Draft Full Methodology**: 0 open Blockers and active-lens readiness ≥ 75%.
- **Needs Clarification**: any open Blocker or active-lens readiness < 75%.
