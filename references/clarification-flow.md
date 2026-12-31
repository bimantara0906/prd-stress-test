# Post-Audit Clarification & Fix Recommendations

Use this guide in **Step 9** immediately after delivering the audit report (or directly when the user asks to clarify/resolve an existing audit report) to turn open audit gaps into fast, high-signal multiple-choice decisions with concrete fix recommendations.

## 1. Trigger & Skip Rules

- **Run immediately in the same turn** right after Step 8 outputs or links the audit report.
- **Skip only if** the verdict is `Go` (or `Ready to Draft PRD` / `Ready to Draft Full Methodology`) **and** there are `0` `Blocker` findings, `0` `Major` findings, and `0` unresolved items in `§7 Open Questions`.
- **Language:** Match the language used by the user (adapt headings and labels naturally; keep `(Recommended)` prefix on the first option when required by an interactive question UI tool).

## 2. Deduplication, Ordering & Batching

1. **1 root cause = 1 question:** Merge any overlapping `§7 Open Questions` into their parent `F-xx` finding so the user never answers the same question twice. Include standalone `§7` items only if not already covered by an `F-xx`.
2. **Strict priority order:** `Blocker` → `Major` → standalone `§7 Open Questions` → `Minor` / `Nit`.
3. **Batch size (3–5 items max per round)** to avoid decision fatigue:
   - **Batch 1 (presented immediately after Step 8):** All `Blocker` findings (up to 5; split across batches if >5). If `0` Blockers exist, present the top 3–5 `Major` findings.
   - **Subsequent batches:** Remaining `Major` findings (3–5 per round) and any standalone `§7` items.
   - **Minor / Nit tail:** Group all `Minor` and `Nit` items into **one** closing confirmation (*"Apply all recommended Minor/Nit fixes, select specific ones, or skip?"*) rather than asking item-by-item.
4. Always include a 1-line progress header (e.g., `Batch 1/3 — 3 Blockers (5 Majors remaining)`).

## 3. Crafting Options & Fix Recommendations

- **Anchor every question** to its exact ID, severity, and affected item/section: `[F-xx · <Severity> · <R-xx/M-xx or §section>]`.
- **Provide 2–4 concrete, self-contained options** per question. Never ask bare `"Yes / No"` questions if picking `"Yes"` still leaves thresholds, queue/variable mappings, or fallback rules undefined.
  - **Option 1 — `(Recommended)` (always first):** Propose the clearest, lowest-risk path to make the document execution-ready, calibrated to its tier:
    - `Small/MVP`, `Undergraduate/Coursework`, or `Early-Stage`: favor cutting non-core scope or choosing simple deterministic defaults.
    - `Standard` / `Standard Academic`: favor explicit numeric targets/thresholds, graceful degraded-mode fallbacks, and fair baselines/guardrails.
    - `High-Risk/Regulated` / `High-Risk / Human-Subject / Clinical`: favor fail-closed safety, strict RBAC/PII isolation, IRB/informed-consent compliance, and explicit rollback/stop rules.
  - **Options 2–3 (Trade-off alternatives):** Offer distinct, realistic directions — e.g., *(a)* retain full scope by adding explicit thresholds/controls, *(b)* narrow scope to a safe subset, or *(c)* cut/defer the item to `v2` / Non-Goals / Future Work.
  - **Missing numeric targets** (e.g., p95 latency, timeout, retry cap, sample size $n$, $\alpha$, confidence threshold): offer tier-appropriate numeric presets across the options instead of inventing them silently, and remind the user they can supply custom numbers via `Other`.
- **State how to fix it ("Recommended Fix / Cara Perbaikan"):** For every question in the current batch, explain in 1–2 concise lines:
  1. **Exact edit:** Which section or `R-xx` / `M-xx` to change and the concrete rule/criteria to add or remove.
  2. **Why recommended:** Why this option resolves the risk fastest or cleanest for the target timeline/tier.
- **Research Methodology Mode — Zero-Touch Guardrail:** Every question, option, and recommended fix must stay strictly inside *Metode Penelitian*. Never propose edits or cross-checks touching *Pendahuluan* (Introduction), *Dasar Teori / State of the Art*, or *Hasil Penelitian* (Results & Discussion).

## 4. Presentation Format

### Step A — Compact Fix Brief in Chat
Keep chat text concise (2–3 lines per item in the active batch; **never** re-dump the full audit report):

```markdown
### Post-Audit Clarification — Batch <k>/<total> (<e.g., 3 Blockers>)

1. **[F-01 · Blocker · R-04 / §4 vs §5]** <1-line summary of contradiction or gap>
   - **Recommended fix**: <exact change in PRD/Methodology + brief rationale>.
```

### Step B — Selectable Multiple-Choice Options
- **When an interactive question tool is available (e.g., `ask_question`):**
  Invoke it immediately in the same turn for the active batch (3–5 questions):
  - `question`: `[F-xx · <Severity>] <clear decision question>`
  - `options`: Put `(Recommended) <decision — concrete fix summary>` **first**, followed by 1–3 distinct alternatives (unnumbered and without `"Other"` when the UI adds both automatically).
- **When no interactive question tool is available (Markdown fallback):**
  Render lettered choices beneath each item in the brief and invite shorthand answers (e.g., `1A, 2B, 3A`):
  ```markdown
     - **A. (Recommended)** <decision> — *Fix:* <concrete edit to apply>
     - **B.** <alternative decision> — *Fix:* <concrete edit to apply>
     - **C.** <cut/defer or stricter alternative> — *Fix:* <concrete edit to apply>
     - **D.** Other (specify custom rule or threshold)
  ```

## 5. Resolution Loop & Document Revision Gate

1. **Iterate batches:** Record the user's selections for the current batch. If a choice leaves a sub-parameter open, ask at most 1 targeted follow-up option. Advance through remaining `Blocker` / `Major` batches (and the grouped `Minor`/`Nit` check) unless the user asks to stop early.
2. **Output a Decision & Fix Plan:** Once batches complete, present a compact table mapping each resolved `F-xx` → `Chosen Decision` → `Exact Document Edit (Section & Text/Rule)`.
3. **Confirm before editing source files:** Respect the non-rewrite guardrail — ask a 1-line confirmation before patching the source PRD / Methodology file (or generating revised sections in chat if the input was pasted). Never modify the source document without explicit user confirmation.
