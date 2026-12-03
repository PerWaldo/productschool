# PRD & Prototype Sprint

> **Module 4 · Lab 2 — working draft.** Built from the proposed B1 Now feature in the [Lab 1 roadmap](roadmap-prd-prototype.md). This is a prototype for discussion, not a production compliance tool.

## MoSCoW scope

**Core outcome:** Help a coordinator review and record a sample compliance check with less repetitive entry, without presenting unverified information as verified.

| Priority | Scope | Reason |
|---|---|---|
| Must | Open a sample check with clearly labeled, editable prefilled context. | Makes the proposed time-saving mechanism visible while allowing correction. |
| Must | Explicitly review each sample check as verified, issue found, or unable to verify; no check is pre-approved. | Protects against silent approval and captures uncertainty. |
| Must | Require a note when an issue is found or an item cannot be verified; block incomplete submissions with an explanation. | Makes exceptions visible rather than hiding them. |
| Must | Show an accurate review summary, including exceptions, and make its simulation-only status unmistakable. | Lets the coordinator inspect the outcome without implying an actual compliance decision or persisted record. |
| Should | Save a draft and resume later; capture provenance and a durable audit trail in a real system. | Important for production, but this standalone prototype has no persistence or verified integration. Assess these as potential production release blockers. |
| Could | Configurable checklists and bulk processing. | Potential improvements after the workflow and obligations are understood. |
| Won't now | Real integrations, automatic compliance approval, AI-generated regulatory advice, export, user accounts or production storage. | Avoids pretending unverified rules or data sources are real. |

These are AI-assisted scope suggestions, not user-approved overrides. **Accuracy, required evidence and auditability are not optional for a real deployment**, even where implementation is outside this prototype.

## Simplified PRD

- **Title:** Reviewable Compliance Checklist
- **Author:** Product owner / training participant
- **Status:** Draft
- **Target:** Clickable functional prototype

### 1. The big picture

**Vision:** Help coordinators complete required checks more efficiently while keeping their decisions explicit and reviewable.

**Press release:** RouteLogic is exploring a simpler way for coordinators to review compliance checks. Instead of repeatedly entering familiar context, a proposed checklist would present information for the coordinator to inspect and correct.

Each check would still require an explicit decision. Exceptions would remain visible, and the product would not claim that a record is compliant merely because a form was submitted. The required checks and data sources are still to be validated.

**Success metrics:** Primary: a proposed 50% reduction in average eligible compliance-workflow time versus a comparable control over a four-week pilot. Guardrail: no increase in independently audited compliance error rate. The exercise reports a 14.6-minute coordinator average, but its population and measurement boundaries require verification; 7.3 minutes is only the implied target if the comparable control is 14.6 minutes. Define eligible checks, incomplete workflows, audit criteria, sample size and uncertainty before a pilot. See [measurement details](../03-analytics/hypothesis-and-metrics.md).

### 2. The details

**User stories and acceptance criteria**

1. As a coordinator, I want to open a check with editable context so that I can review it without re-entering every detail. **Acceptance:** The entry screen opens a checklist showing illustrative sample context; blank context cannot be submitted.
2. As a coordinator, I want to record my review of each item so that nothing is assumed verified. **Acceptance:** No item starts selected; every item requires an explicit selection. An issue or inability to verify requires a note.
3. As a coordinator, I want a clear summary of the decisions I recorded so that I can see what needs attention. **Acceptance:** The confirmation lists the chosen results and any note; unresolved items are flagged for follow-up, and the screen states that nothing has been saved or certified.

**Screens to build**

1. **Entry:** Prototype warning, sample route, date, driver and vehicle context, and a button to start review.
2. **Checklist:** Editable sample context, three illustrative check items, explicit decisions, exception note, validation messages and review action.
3. **Confirmation:** Sample context, each recorded decision, any note, a follow-up status if needed and a way to start again.

**Functional requirements**

1. Use locally embedded example data only; clearly label all fields and check items illustrative and not verified regulatory requirements.
2. Allow the coordinator to edit all prefilled context and require nonblank values before recording.
3. Require a deliberate selection of verified, issue found, or unable to verify for each check; never preselect a result.
4. Require a nonblank note if any item has an issue or cannot be verified.
5. On invalid input, show specific errors and retain the entered data for correction.
6. On valid input, show a summary matching the entered values and each decision; flag exceptions for follow-up, not as approved.
7. Label the summary a local simulation with no saved record or actual compliance determination. Allow a fresh start that clears previous responses.

**Smart behaviors**

| Situation | Outcome |
|---|---|
| User opens the sample check | Show editable sample context; no checks are selected. |
| Required context or a check decision is missing | Stay on the checklist and explain what is missing. |
| Any check has an issue or cannot be verified | Require a note; show a follow-up warning in the summary. |
| Every item is verified | Show the recorded selections, not a claim of regulatory compliance. |
| User starts over | Clear their choices and restore the sample context. |

**Technical constraints:** Single self-contained HTML file using browser memory and standard JavaScript, with no external API, login, library, backend or persistent storage. This deviates from the lab's suggested React `useState` constraint because the repository already uses standalone HTML prototypes; browser memory supplies equivalent temporary demo state. Do not enter real customer or compliance information.

**Design reference:** The light workspace, purple accents and green primary action take broad inspiration from a [public image of a real company called RouteLogic](https://www.routelogic.nl/front_assets/img/hero/screen-1600.jpg). Its [support guide](https://www.routelogic.nl/en/support) describes routes, assignments and vehicles. No connection to this training scenario or a product named Velocity has been verified. The example date, context and checklist are not verified real-product data or requirements.

**Mobile layout:** The interactive flow sits inside a scrollable phone frame; explanatory text sits outside it. A sticky purple app header shows the RouteLogic Velocity name with illustrative settings and profile icons. Context fields and actions stack, with larger touch targets and text inputs. The same review and exception rules apply on every screen size.

### 3. The logistics

**Out of scope:** Production integrations, actual compliance checks or approvals, persistent records, exports, authentication, offline synchronization, live analytics and regulatory advice.

**Edge cases and safety:** Blank context, missing decisions, and an empty exception note block the simulated submission. An issue or unknown status remains visible and requires follow-up. Prefilled example fields are not evidence of verification. No text is sent to a server, and refreshing the page loses the session.

**Decision log**

1. Explicit review beats automatic approval; the name “One-Click” is an idea, not permission to skip mandatory review.
2. Use illustrative local data rather than invent real rules or connect to live records. Before production, determine which data sources, evidence, permissions and durable audit controls are actually required.

**Light evaluation — proposed, not measured**

1. In a moderated prototype test, target all sample submissions with an issue or unknown result to display follow-up rather than an approval. Test both outcomes and incomplete forms.
2. Compare average completion time against a comparable control using the pre-agreed timing boundaries; the 50% improvement is the proposed pilot target, not a prototype result.
3. For a real pilot, target no increase in independently audited compliance error rate versus control. Set audit definitions, sample and a feasible uncertainty-based decision rule first; a small prototype test cannot prove this guardrail.

## Lab reflection and deliverables

- **Explicit rather than vague:** Prefilled data is context, not verification; every review decision and exception must be visible.
- **Prototype logic to discuss:** The checklist must handle “unable to verify” separately from “issue found.” Both need follow-up rather than an automatic pass. No user test has yet validated this choice.
- **Prototype:** [Open locally](compliance-checklist-prototype.html) or view the [screenshot](compliance-checklist-screenshot.png); [GitHub Pages link](https://perwaldo.github.io/productschool/04-roadmap/compliance-checklist-prototype.html) becomes available after publication.
- **Next:** Review with a coordinator, compliance and engineering; replace sample items only after confirming the real workflow, required evidence, source reliability and production controls.
