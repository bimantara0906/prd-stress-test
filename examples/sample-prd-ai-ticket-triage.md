# PRD: AI Ticket Triage & Reply Drafts

- **Version**: v0.9 (Draft for Engineering Review)
- **Owner**: Maya Lin (PM, Core Support)
- **Date**: 2026-12-15
- **Target Release**: Q1 2027

---

## 1. Problem Statement

Support agents at our mid-market B2B customers (50–300 seats, ~1,400 active workspaces) spend an average of **4.2 minutes per incoming ticket** manually reading, tagging category and priority, routing to the right queue, and typing repetitive first replies.

Currently, median First Response Time (FRT) across mid-market workspaces is **38 minutes**. In Q3–Q4 churn interviews, **24% of detractors** cited slow initial ticket routing and inconsistent answers to common questions as a top reason for evaluating competitors.

## 2. Goals & Success Metrics

- **Primary Goal**: Reduce median First Response Time (FRT) from **38 minutes to < 15 minutes** within 60 days of general availability.
- **Adoption Goal**: Reach **≥ 60% agent adoption** of AI reply drafts within 30 days of launch.
- **Routing Accuracy**: AI category tags should be accurate enough that agents rarely override them.

## 3. Target Users & Personas

1. **Tier-1 Support Agents (Primary)** — ~65,000 active seats; handle 40–80 inbound tickets per shift in the web inbox. Need quick context without searching 3 different tabs.
2. **Support Leads / Queue Managers (Secondary)** — ~4,200 seats; configure queue routing rules and monitor SLA breaches.

## 4. Scope & Non-Goals

### In Scope (MVP)
- Automatic category and priority tagging for new inbound **email and web-form** tickets.
- Automatic queue routing based on predicted category.
- Generating an editable **English** draft reply inside the agent ticket composer.
- Thumbs-up / thumbs-down agent feedback on generated drafts.

### Out of Scope (Non-Goals)
- **Auto-sending replies to end-customers without an explicit human click.**
- Live chat, SMS, and WhatsApp channels (v2).
- Non-English reply drafts (deferred to Q2).
- Custom per-workspace fine-tuned models.

## 5. Functional Requirements

- **FR-1 (Must — Auto-Triage & Routing)**: When a new ticket is created, the system automatically classifies its category (`Billing`, `Technical`, `Account`, `Other`) and priority (`P1`, `P2`, `P3`, `P4`), applies the tags, and moves the ticket into the corresponding team queue.
- **FR-2 (Must — Grounded Draft Generation)**: For each new ticket, the system generates a contextual draft reply grounded in the workspace's public Help Center articles and **past resolved tickets**, and pre-populates it as a draft card in the agent composer.
- **FR-3 (Must — Composer Controls)**: Agents can insert, edit, regenerate, or dismiss the AI draft easily in the composer. Thumbs-up/down feedback is recorded when clicked.
- **FR-4 (Should — Low-Risk Billing Auto-Reply)**: For simple, low-risk `Billing` FAQ tickets (e.g., invoice download steps), if AI confidence is high and no agent opens the ticket within 10 minutes, the system should automatically send the AI reply so the customer gets an instant answer.
- **FR-5 (Could — Lead Override Dashboard)**: Support Leads get a simple analytics widget showing how often AI tags are overridden by agents, with ability to export data as CSV, etc.

## 6. Non-Functional Requirements

- **Performance**: Triage and draft generation must feel real-time and fast so agents never wait when opening a freshly arrived ticket.
- **Scalability**: Must scale seamlessly across all mid-market and enterprise workspaces during business-hour peaks.
- **Data Privacy**: Customer ticket content sent to the third-party LLM API must use zero-data-retention / no-training agreements.

## 7. Dependencies & Open Questions

### Dependencies
- **Search Platform Team**: Vector index of Help Center articles (currently refreshed nightly via batch job).
- **External LLM Provider**: OpenAI or Anthropic commercial API (final vendor TBD).

### Open Questions
1. Should clicking "Regenerate draft" count toward a workspace's monthly AI usage allowance, or is pricing flat per seat? *(Owner: TBD · Deadline: TBD)*
2. If an agent does not have permission to view the `Billing` queue, can their AI draft still cite past resolved `Billing` tickets from the same workspace?
