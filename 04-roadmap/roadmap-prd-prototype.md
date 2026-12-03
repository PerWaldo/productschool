# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

**Lab 1 working draft — open for discussion.** [Open the interactive roadmap](roadmap.html) or view the [roadmap screenshot](roadmap-screenshot.png). It is also published on [GitHub Pages](https://perwaldo.github.io/productschool/04-roadmap/roadmap.html).

### Strategic anchors

- **Persona:** Fleet dispatcher/coordinator responsible for compliance checks.
- **Moment of misery:** The reported average time to log compliance checks is 14.6 minutes; we do not yet know which specific steps cause the delay. The existing dispatcher interview describes synchronization, not compliance.
- **Primary metric:** Reduce average time per eligible compliance workflow by 50% versus a comparable control in a proposed four-week pilot.
- **Primary guardrail:** No increase in audited compliance errors versus control. Also monitor record completeness, workflow completion and Core Dispatch satisfaction.
- **Scenario constraints:** Two engineers, one designer and one customer-success lead; a four-week pilot across three accounts in the Lab 1 guide. The earlier two-account proposal is not an agreed sample size. Neither account count establishes sufficient evidence.

The 14.6-minute figure is an **average**, and its population and measurement boundaries need confirmation. If the control average were 14.6 minutes, a 50% reduction would imply 7.3 minutes; this is a target, not a result. See the [hypothesis and measurement questions](../03-analytics/hypothesis-and-metrics.md).

### Initial AI-assisted instincts, before detailed scoring

1. **B1 One-Click Compliance Checklist:** directly targets the selected workflow; the viability of safe prefill is unknown.
2. **B3 Shift Handoff Wizard:** handoff has a reported time gap, but its connection to compliance time needs checking.
3. **B5 Step Progress Indicator:** might be a small change, though it may not remove the slowest steps.

### Reviewed backlog

Scores are provisional estimates, not engineering sizing or evidence of achieved impact. Value 1–5 estimates impact on the chosen compliance-time metric; effort 1–5 estimates total implementation complexity. For the exercise, **high value = 4–5** and **low effort = 1–2**. The resulting quadrants inform the lanes, not a commitment to ship. "Cut" means out of this pilot roadmap, not a decision to abandon the need permanently.

| ID | Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---:|---:|---|---|---|
| B1 | One-Click Compliance Checklist | 5 | 2 | Quick win | **Now** | A narrowly scoped, reviewable prefilled checklist targets the primary workflow. Low effort assumes existing reliable data and rules; validate with engineering and compliance. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major project | **Next** | Could save time if the report includes the measured compliance work; the overlap and AI accuracy are unverified, and integration and review may be costly. |
| B3 | Shift Handoff Wizard | 2 | 2 | Fill-in | **Later** | The reported 6.8-minute handoff gap suggests a separate opportunity, but not a proven reduction in compliance-check time. |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time sink | **Cut** | A broad dashboard rebuild may improve navigation but has an uncertain direct impact on compliance time. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-in | **Later** | Orientation might help users, but a progress indicator alone may not shorten the measured check. |
| B6 | Driver Alert Notifications | 2 | 3 | Time sink | **Cut** | Route-change alerts address a documented driver-dispatch handoff; their effect on coordinator compliance time is unproven. |
| B7 | Contextual AI ETA Display | 1 | 4 | Time sink | **Cut** | Predictive ETA is not directly tied to the selected compliance-time outcome; model and integration effort are uncertain. |
| B8 | Fleet Analytics Manager View | 1 | 4 | Time sink | **Cut** | An executive dashboard serves a different persona and is unlikely to reduce the coordinator's check time directly. |
| B9 | Compliance Audit Trail Export | 2 | 3 | Time sink | **Cut** | An export may help regulatory audits, but is not itself the audited accuracy guardrail or a demonstrated time saver for logging checks. Confirm legal obligations before deferring. |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-in | **Later** | Onboarding could help users, but the cause of the compliance delay and its effect on established users are unknown. |

### Audit and tradeoffs

- **AI scoring draft to challenge:** B6 is **2 / 3** because the evidence supports route-change alerts, not a compliance-time improvement, and reliable notifications require technical assessment. B9 is **2 / 3** because exporting records differs from making checks faster or ensuring their accuracy. An independent initial score table and user overrides have not yet been recorded; do not treat these as completed human overrides.
- **Human judgment needed:** Confirm or change the scores with the user, engineering, design and compliance. B2's high value depends on an unverified overlap with compliance checks; move or rescore it if that assumption fails.
- **Now has one candidate, not an invented 2–3:** B1 is the only provisional quick win that directly targets the primary metric. B3 and B5 were initial instincts but do not yet have evidence of enough compliance impact. B1 is a candidate for Lab 2, subject to your review.
- **Strategic tension:** Faster checks versus accurate, complete and auditable records. Prefill must be reviewable and must not silently certify missing or unverified information. Auditability remains required even if the separate export feature is deferred.
- **Another tension:** The original research highlights delayed dispatch updates and driver handoffs; this roadmap deliberately optimizes the later compliance hypothesis. Deferring those needs does not make them unimportant.
- **Before committing to the pilot:** Observe real compliance checks; confirm the timing unit, reliable data sources, mandatory fields and engineering scope; define independent audit, completion and completeness measures, and a feasible comparison/sample design. If these assumptions fail, re-score B1 rather than force it into Now.

The interactive roadmap is a shareable Lab 1 artifact, not proof that any feature is built or validated.

## PRD snippets

**Proposed B1:** A reviewable checklist with editable prefilled context and explicit decisions for every check. The prototype blocks incomplete entries and highlights issues or unknowns instead of silently approving them. See the [full MoSCoW scope and simplified PRD](prd-and-prototype.md).

- **Must:** editable, clearly labelled prefilled context; an explicit *verified / issue found / unable to verify* decision for every item, with nothing preselected; a mandatory note for exceptions; a summary that flags follow-ups and is clearly marked as a simulation.
- **Should / Could:** save a draft and resume; provenance and a durable audit trail; configurable checklists and bulk processing.
- **Won't now:** real integrations, automatic compliance approval, AI-generated regulatory advice, export or production storage.
- **Key decision:** explicit review beats automatic approval. Prefilled data is context, not verification.

## Wireframes / prototype

[Interactive checklist prototype](compliance-checklist-prototype.html) · [Screenshot](compliance-checklist-screenshot.png) · [GitHub Pages version](https://perwaldo.github.io/productschool/04-roadmap/compliance-checklist-prototype.html). This uses illustrative data and does not save records or determine compliance.
