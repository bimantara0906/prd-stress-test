# PRD Stress Test Checklist

## A. Canonical Sections

| # | Section | Required? | What to look for |
|---|---------|-----------|------------------|
| 1 | Problem statement | Yes | Whose problem, evidence (data/research), why now |
| 2 | Goals & success metrics | Yes | Measurable metrics: baseline, target, timeframe, guardrails |
| 3 | Users / personas | Yes | Segments, scale, usage context |
| 4 | Scope & non-goals | Yes | What is explicitly **out of scope**, MVP cut |
| 5 | Requirements / user stories | Yes | FRs with priority (MoSCoW) |
| 6 | Non-functional requirements | Yes | Performance, scale, availability, security, privacy, a11y |
| 7 | UX / flows | Recommended | Happy path, error, empty, loading states |
| 8 | Data & integrations | Recommended | Data sources, third-party APIs, data lifecycle |
| 9 | Dependencies & assumptions | Yes | Other teams/systems, unvalidated assumptions |
| 10 | Risks & mitigations | Yes | Product, technical, legal risks |
| 11 | Rollout & rollback | Recommended | Feature flags, phased rollout, rollback criteria |
| 12 | Analytics / telemetry | Recommended | Tracked events to measure success metrics |
| 13 | Open questions | Yes | Questions + owner + deadline |

**PRD Tier Calibration**
- `Small/MVP` (small feature, experiment, internal tool): `Recommended` sections and heavy NFR sub-items (e.g., RPO/RTO, formal compliance) may be marked `N/A` if irrelevant.
- `Standard`: follow the table above.
- `High-Risk/Regulated` (payments, regulated PII/health, auth, core migrations): all 13 sections are required.
- `Early-Stage Triage` (raw pitch / 1-pager): focus on sections 1–4 and 13; mark lenses outside Clarity, Consistency, Success Metrics, and Scope as `N/A`.

## B. 9 Audit Lenses

1. **Clarity** — Does every sentence have an actor, action, and object? Are any terms undefined?
   Are there ambiguous words (Section C)?
2. **Completeness** — Are error states, empty states, permissions/roles, input limits, data
   lifecycle (create/update/delete/archive), notifications, i18n, accessibility, and analytics
   specified?
3. **Consistency** — Are there contradictions across sections? Do metrics match scope? Do
   priorities conflict? Is the same term used for different concepts?
4. **Testability** — Can acceptance tests be written without guessing? Are thresholds and numbers
   explicit?
5. **Feasibility & dependencies** — Are there major technical unknowns? Is required data available?
   Do third-party dependencies have SLAs? Is the timeline realistic for the scope? (If the PRD is
   in a code repo or has architecture docs, verify technical claims and dependencies against them;
   otherwise evaluate from the PRD alone.)
6. **NFRs** — Concrete targets for latency (p95/p99), throughput, data volume, availability (SLO),
   RPO/RTO, security (authn/authz, encryption), privacy & compliance (GDPR, CCPA, or local privacy
   laws when relevant), observability, and cost budget.
7. **Success metrics** — Measurable, with baseline & target, timeframe, guardrail metrics, and
   telemetry events to measure them?
8. **Scope & priorities** — Explicit non-goals? Clear MVP? Any hidden scope creep ("and also…",
   "later we can…")?
9. **Risk & abuse** — Misuse/abuse cases, failure modes, blast radius on other systems, rollback
   plan, legal/reputational risks.

## C. Ambiguous Red-Flag Words

fast, easy, intuitive, user-friendly, simple, seamless, secure, real-time (without numbers),
robust, scalable, flexible, optimal, etc., should, may, might, as needed, if possible, support
(vague), approximately, many, few, often, ASAP, soon, automatically (without trigger), TBD, later.

*(For non-English PRDs, apply equivalent vague terms in the PRD's language.)*

Every occurrence in a requirement → ask for a concrete number, condition, or definition.

## D. Stress Scenarios

For each relevant scenario, ask: "What is the expected behavior according to the PRD?"

| Code | Scenario |
|------|----------|
| S1 | 10x normal load or sudden traffic spike |
| S2 | External dependency (API, payment, LLM) is down or slow |
| S3 | Empty, oversized, malformed, or unusual input (emoji/RTL/special chars) |
| S4 | Malicious user: spam, scraping, privilege escalation, prompt injection (if AI) |
| S5 | Concurrent actions: two users editing the same record, double submit |
| S6 | Partial failure: mid-process crash, retries, idempotency |
| S7 | Edge personas: new user with no data, power user, user with disabilities, slow network |
| S8 | Sensitive data: deletion request, cross-tenant access, audit logging |
| S9 | Migration: legacy data, existing users, version compatibility |
| S10 | Rollback: feature must be disabled in production — what is the impact? |
| S11 | AI/ML features: wrong output/hallucination, drift, model unavailable, cost per request |

## E. Severity, Scoring, and Gate

**Finding Severity**

| Level | Definition |
|-------|------------|
| Blocker | Engineering cannot start or will build the wrong thing without an answer (ambiguous core requirement, contradiction, legal/security risk). |
| Major | Can start, but risks heavy rework or production bugs (important edge case, NFR without numbers). |
| Minor | Needs clarification; local/small impact. |
| Nit | Wording/formatting. |

**Per-Lens Score**: `0` = missing/very weak, `1` = partial, `2` = adequate, `N/A` = not applicable for this tier/feature (must state reason).
Readiness score = total score / (2 × active lens count) × 100% (default 9 active lenses → denominator 18).

**Gate Verdict (Full Audit)**

- **Go**: 0 open Blockers, Major ≤ 3 and every Major already has an owner + deadline **stated in the PRD** (auditor must not invent them), readiness ≥ 75%.
- **Conditional**: 0 open Blockers and readiness ≥ 50%, but Major > 3, any Major lacks an owner + deadline in the PRD, or readiness is 50–74%. Engineering may start on unaffected areas.
- **No-Go**: any open Blocker or readiness < 50%.

**Gate Verdict (Early-Stage Triage)**

- **Ready to Draft PRD**: 0 open Blockers and active-lens readiness ≥ 75%.
- **Needs Clarification**: any open Blocker or active-lens readiness < 75%.
