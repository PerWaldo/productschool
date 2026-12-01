# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Pre-work: starting point

- **Persona and goal:** Fleet dispatcher coordinating drivers and route changes to keep deliveries on track and know which stops are complete.
- **Friction:** Reassignments can reach drivers 8–15 minutes late; delivery status can lag 20–60 minutes on the dashboard.
- **Workaround:** Research reports texts, WhatsApp and other manual workarounds. The exact dispatcher process and channel for each reassignment still need validation.
- **Problem hook:** RouteLogic must restore trust in frontline delivery workflows before drivers and coordinators' reliance on workarounds further undermines adoption and puts enterprise renewals at risk.
- **Value proposition:** Make route changes, delivery completion and status updates easier to act on and more dependable while preserving enterprise capabilities.

Sources: [problem hook](../01-product-thinking/problem-hook.md), [persona and workaround](../02-discovery/competitive-and-journey.md), and [AI synthesis](../02-discovery/ai-synthesis.md).

## Snapshot 1: feature adoption by role

The exercise reports the percentage of each role's daily active users who used each feature:

| Feature | Drivers | Coordinators | Managers |
|---|---:|---:|---:|
| Live Dispatch Board | 88% | 91% | 34% |
| Route Optimizer | 72% | 85% | 28% |
| Compliance Checklist | 64% | 77% | 18% |
| Financial Reporting Suite | 3% | 8% | 86% |
| Shift Scheduling Module | 15% | 42% | 79% |
| AI Predictive ETAs | 11% | 23% | 9% |

**Initial reflection:** Dispatchers use the dispatch board and route optimizer frequently, consistent with these being important workflows. High use does not mean they work well: the previously reported synchronization delays can still cause friction in heavily used features. The snapshot does not measure synchronization reliability or show whether unused features create interface clutter.

Scheduling is used by 42% of daily active coordinators, but the existing moment of misery concerns route changes and stale status, not scheduling. Daily feature use alone does not establish whether scheduling is underused: we need to know how often coordinators are expected to schedule shifts. The guide's statement that everything outside the three core features is below 25% does not hold for coordinator scheduling at 42%.

**Decision after reflection:** Keep synchronization as the working focus while staying open to a pivot.

## Snapshot 2: coordinator workflow completion

The exercise presents a coordinator workflow funnel and average task times:

| Workflow stage | Reached |
|---|---:|
| Open RouteLogic | 100% |
| Load today's fleet view | 94% |
| Assign routes via optimizer | 71% |
| Log compliance checks | 48% |
| Complete shift handoff | 31% |
| File daily report | 18% |

| Workflow task | Average | Benchmark | Gap |
|---|---:|---:|---:|
| Load fleet view | 1.5 min | 1.0 min | +0.5 min |
| Assign routes | 8.2 min | 4.0 min | +4.2 min |
| Log compliance checks | 14.6 min | 3.0 min | +11.6 min |
| Complete shift handoff | 11.3 min | 4.5 min | +6.8 min |
| File daily report | 9.7 min | 3.0 min | +6.7 min |

**Initial reflection:** Compliance has the largest reported time gap: 14.6 minutes versus a 3-minute benchmark. Assignment, handoff and reporting also exceed their benchmarks. This points to a potentially important coordinator workflow beyond our current synchronization focus, but the snapshot does not tell us that compliance friction causes the messaging workaround or that faster compliance would resolve stale route changes.

**Check the funnel:** The guide says 69% abandon the workflow after route assignment. The table shows 31% reach shift handoff **out of the starting group**. If the stages represent a nested funnel, 40 percentage points of the starting group are lost between assignment (71%) and handoff (31%), equivalent to approximately 56% of those reaching assignment—not 69%. The exact stage definitions, denominator and whether every stage is required should be confirmed.

**Decision after reflection:** Compare synchronization and compliance in Snapshot 3 before deciding.

## Snapshot 3: account health and satisfaction

The exercise reports:

- Coordinator CSAT: **4.1/5 for core dispatch**, **2.2/5 for compliance**, **2.6/5 for scheduling** and **1.3/5 for reporting**.
- Coordinator NPS: **+18 two years ago**, with the guide describing a **30-point decline**. The current score is ambiguously rendered in the PDF; a 30-point decline from +18 would imply −12, which needs confirmation.
- Average daily time lost to manual workarounds: **31 minutes**, compared with approximately **9 minutes** two years ago.
- **4 of 5 accounts** cited complexity as a churn reason, compared with **1 of 8** two years ago. The sample and selection are unclear, so do not generalize without context.
- The Velocity pilot reports **+34% route-assignment speed**; the sample, comparison and definition of speed are not provided.

**Initial reflection:** Compliance combines frequent daily use (77% of daily active coordinators), a large time gap and low CSAT, making it a strong alternative opportunity. Core dispatch has high adoption and a 4.1/5 CSAT, but a cluster-wide average does not rule out serious synchronization problems for particular workflows or users. The separate research reports delays; the snapshots do not establish which opportunity has greater business impact.

The guide describes compliance and scheduling as the lowest-rated frontline clusters, but reporting is lower for both coordinators (1.3) and drivers (1.1). Reporting's low daily use by coordinators (8%) does not by itself establish its importance or expected usage frequency. The NPS trend and small churn sample indicate reasons to investigate, not proof that any one workflow causes churn.

**Decision after reflection:** Focus the exercise hypothesis on coordinator compliance checks. Keep route-change and status synchronization as a separate opportunity, not an assumed cause of compliance friction.

**Implication for discovery:** The existing dispatcher journey describes route reassignment and status, not the compliance workflow. Before treating a specific solution as validated, investigate how coordinators complete compliance checks, where time is spent and which workarounds they use.

## Exercise elements: coordinator compliance

| Element | Working answer | What still needs validation |
|---|---|---|
| Qualitative evidence | A fleet dispatcher reports that delayed route reassignments lead the team to use a WhatsApp group as the "real system" (UXR-02). Another reports not trusting the status board because updates lag (UXR-09). | These original observations concern synchronization, not compliance checks. The supplied research contains no compliance-specific moment of misery; seek additional evidence or interview coordinators. |
| Quantitative evidence | The exercise reports 14.6 minutes on average to log compliance checks versus a 3-minute benchmark; coordinator Compliance CSAT is 2.2/5. | Confirm the population, timing boundaries and benchmark comparability. |
| Persona | A fleet dispatcher/coordinator responsible for completing required compliance checks while keeping operations moving. | Confirm that this role performs the checks in the target accounts and understand their goal and actual workflow. |
| Problem to solve | Coordinators spend substantial time logging required compliance checks, creating a potential administrative burden. | Identify which steps cause the delay and whether work is shifted outside the product. |
| Strategic outcome | Coordinators spend less time completing checks without compromising record quality; reduced administrative burden may support customer confidence and retention. | Establish whether time saved translates into valued outcomes and whether compliance friction influences renewal decisions. |
| Primary success metric | Average completion time for the eligible compliance workflow, targeted at 50% lower in the pilot than in a comparable control. | Confirm the workflow unit, eligibility, timing method, baseline and interpretation of the target. |
| Guardrail | Audited compliance error rate must not increase versus the comparable control; completeness is an additional proposed guardrail. | Define audit criteria, eligible records, completeness threshold and statistical decision rule. |
| Decision window | Proposed four-week pilot, followed by go, pivot or inconclusive decision. | Predefine the minimum sample, precision and comparison design; four weeks alone is not sufficient evidence. |

### Questions for compliance discovery

1. Walk through the last compliance check you completed: what triggered it, and what did you do from start to finish?
2. Which steps involve waiting, repeated entry, finding information or checking another system? How often does each happen?
3. If you cannot complete a check in RouteLogic, what do you do instead, and how is the final record reconciled?
4. What information and approvals are mandatory, and what happens if a record is incomplete or wrong?

Capture observed behavior and exact participant quotes separately from interpretations. Do not treat answers to these questions as established facts until they have been collected. The original research notes and bug reports shared by the user confirm the dispatch and driver evidence, but do not describe the coordinator compliance-check workflow.

## Working product hypothesis

> Based on reports of frontline complexity and manual workarounds, and the exercise data showing coordinator compliance checks take 14.6 minutes on average versus a 3-minute benchmark and score 2.2/5 for satisfaction, I believe that simplifying the compliance-check workflow for fleet dispatchers will reduce the time required to complete it by **50% versus a comparable control**, without increasing the audited compliance error rate. After a **four-week pilot**, I will make a go/no-go decision if the agreed minimum sample and precision requirements are met.

The qualitative synthesis describes overall frontline complexity and workarounds; it does not identify a specific compliance-check workaround. The 50% reduction is a proposed target, not a result. If the control average were 14.6 minutes, a 50% reduction would mean **7.3 minutes** on average. The benchmark is context, not proof this target is achievable.

**Expected strategic outcome:** Less time spent on compliance and less administrative burden for coordinators. Improved adoption, customer confidence and retention are possible downstream outcomes to validate, not established effects.

## Success metrics

| Metric | Type | Baseline / target | Why it matters |
|---|---|---|---|
| Average time to complete the compliance-check workflow | Primary success metric | Reported baseline: 14.6 minutes. Target: 50% lower than a comparable control during the pilot. | Measures whether the workflow becomes faster. |
| Audited compliance error rate | Guardrail | Baseline to establish. Target: no increase versus the comparable control. | Protects compliance quality while reducing time. |
| In-app compliance workflow completion | Supporting metric | Define eligible workflows, baseline and threshold before the pilot. | Detects whether faster times come at the expense of completing required checks. |
| Compliance record completeness | Proposed guardrail | Define required fields, eligible records, audit method and acceptable threshold before the pilot. | Protects required information independently of speed and error rate. |
| Time lost and text workarounds | Supporting metrics | Define collection method, period and baseline before the pilot. | Tests whether work is genuinely reduced rather than moved outside the product. |
| Compliance and Core Dispatch CSAT | Supporting outcome and proposed guardrail, respectively | Establish role-specific baselines and an acceptable Core Dispatch threshold. | Tracks satisfaction with compliance while protecting the existing dispatch experience. |

Calculate the time reduction as `(control average − pilot average) / control average × 100`. The exercise reports 14.6 minutes as an **average**, not a median: confirm its population, time boundaries and comparability before using it as a pilot baseline. Define workflow start and end, eligible coordinators, audit criteria, comparison groups and handling of incomplete checks before measurement. The exercise's 48% funnel figure uses the starting workflow group as its denominator and should not be assumed to be the pilot's compliance completion rate.

**Measurement design to agree before launch:** Identify eligible workflows independently of successful in-app completion; specify whether the timing unit is a daily sequence, an individual check or another unit. Record starts, completed and incomplete attempts, waiting and interruptions consistently across pilot and control; report incomplete attempts separately so they cannot make the average appear faster by disappearing from it. Define a consistent, independently audited sample of eligible records for both groups.

The colleague's proposed **5,000 completed stops** is a sample-planning figure to investigate, not an established number of compliance checks. Determine how stops map to eligible checks and how many dispatchers and accounts they represent; account for repeated observations and any account-level clustering when assessing sample size and uncertainty. Set a minimum sample based on the primary metric and error-rate guardrail before starting.

Track churn as a longer-term business outcome, not a four-week go/no-go metric. Define how to collect Compliance CSAT and Core Dispatch CSAT and assess whether sufficient responses can be obtained within the pilot.

## Proposed decision after four weeks

- **Go:** The minimum sample and precision requirements agreed before launch are met, the pilot reduces average time by at least 50% versus the control, and the audited error rate does not increase.
- **Pivot:** With sufficient evidence, the time target is missed or the audited error rate increases; investigate and revise the workflow.
- **Inconclusive:** Sample size, measurement quality or statistical uncertainty prevents a reliable decision. Continue learning rather than treating missing evidence as success.

Agree the audit method, minimum sample, completeness threshold, acceptable uncertainty and how the guardrail will be assessed **before** the pilot. For the currently proposed zero-increase guardrail, a pre-specified upper confidence bound on the pilot-minus-control error-rate difference at or below zero is one possible stringent decision rule; confirm the confidence level and feasibility in advance. If the bound remains above zero, the guardrail has not passed: distinguish evidence of an increase from an inconclusive result. No sample size or precision threshold is established yet. An observed absence of errors or a non-significant difference alone does not establish that the error rate has not increased.

## Key learning

The original hook centered on unreliable dispatch synchronization. The quantitative snapshots prompted a pivot to compliance checks as a potentially larger, measurable coordinator burden—while the synchronization problem remains a separate opportunity to investigate.

## Driver perspective: independent first draft

This is a separate exploratory hypothesis, not a replacement for the selected dispatcher compliance hypothesis. The initial hypothesis was drafted before seeing the user's proposed outcome; the evidence below incorporates the subsequently shared original research.

### Persona and existing evidence

- **Role and goal:** Delivery driver who needs to complete stops and retain a reliable record while following current route instructions.
- **Moment of misery:** Diego, a delivery driver, says: “To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead.” (UXR-01; see also BUG-2055).
- **Related reliability issue:** Proof-of-delivery photos can fail silently on weak signal (BUG-2061; UXR-07). The original bug report estimates approximately 35% failure under weak-signal conditions; its sample and denominator need confirmation. These observations describe related problems but do not establish that the same driver experiences both at every stop.
- **Current workaround:** The synthesis reports texts, screenshots and paper manifests. Five of seven focus-group participants kept paper manifests as backup (UXR-12); the sample does not establish customer-wide prevalence.

### Reconcile the three snapshots

1. **Feature adoption:** Among daily active drivers, 88% use the Live Dispatch Board, 72% use Route Optimizer and 64% use the Compliance Checklist. These are frequently used features; adoption does not prove delivery completion or proof uploads are reliable. We do not have a stop-completion adoption or upload-failure baseline.
2. **Workflow completion:** The funnel and 14.6-minute compliance average describe **coordinators**, not drivers. They cannot be treated as driver completion rates or driver time savings.
3. **Account health:** Driver CSAT is 4.3/5 for core dispatch, 2.8/5 for compliance, 1.9/5 for scheduling and 1.1/5 for reporting. Reporting is the lowest score, but its 3% daily usage does not establish expected frequency, the importance of the task or the impact of improving it. High core-dispatch satisfaction does not rule out specific failures; the snapshots do not directly measure the delivery-proof workflow.

### Proposed driver hypothesis

> Based on reports that delivery completion is cumbersome and proof-of-delivery photos can fail silently, I believe that making delivery completion and proof capture simpler and more dependable will increase the share of eligible delivery attempts with a complete, server-confirmed record for drivers, without increasing incorrect or incomplete delivery records.

**Candidate primary metric:** Percentage of eligible delivery attempts with the required delivery outcome and proof confirmed by the server within an agreed window. Set the window, baseline and improvement target before testing; do not assume the coordinator's 50% target applies to drivers.

**Candidate guardrail:** Audited incorrect or incomplete delivery records among eligible attempts, including evidence of work completed outside the app. Protect required proof and avoid treating locally queued or pending uploads as server-confirmed.

**Measurement questions:** Define eligible attempts, required proof, retries and duplicate handling. Include offline and manually completed attempts; reconcile against a source independent of successful in-app uploads so failures are not excluded from the denominator. Establish the baseline, target, minimum sample, decision window and acceptable uncertainty before a pilot.

**Trade-off to compare:** A driver compliance hypothesis could align more closely with the dispatcher initiative (64% daily use; compliance CSAT 2.8/5). This draft instead prioritizes completion and proof reliability because the qualitative research describes those failures specifically. The data available does not establish which opportunity has greater impact.

### Comparison with the user's driver hypothesis

The user's proposal focuses on a one-tap stop-completion and compliance-proof flow, more in-app completion instead of texting, a 50% reduction in median compliance-check time, Core Dispatch CSAT of at least 4.0, record completeness, and a four-week pilot with at least two accounts and 5,000 completed stops.

| Topic | Shared ground | Difference or question to resolve |
|---|---|---|
| Driver problem | Both address cumbersome stop completion and manual workarounds. | The independent draft also emphasizes silently failed proof uploads; confirm whether delivery proof and the compliance checks in the exercise are the same workflow. |
| Evidence | The supplied original notes confirm Diego's rainy-doorstep quote, three-screen flow and texting workaround (UXR-01; BUG-2055); driver Compliance CSAT is 2.8/5. | Diego's quote concerns stop completion, not necessarily the compliance checks measured in the exercise. |
| Primary outcome | Both aim for reliable in-app completion. | The user's proposed primary metric is median compliance-check time; the independent draft proposes the share of eligible delivery attempts with a complete, server-confirmed record. Decide which outcome represents the driver problem best. |
| Time target | A 50% reduction is a possible ambition to test. | The guide reports **14.6 minutes as an average for coordinators**, not a driver median. A driver baseline is needed before projecting driver time savings or applying that target. |
| Solution | A simpler completion flow may reduce effort. | One tap is a proposed design, not validated; required proof and compliance steps may make a single tap inappropriate. |
| Guardrails | Both protect record quality and existing product value. | Define record completeness and an audited error-rate guardrail. Driver Core Dispatch CSAT is reported as 4.3/5; the user's proposed 4.0 floor would allow a 0.3-point drop, so confirm that tolerance and response requirements. |
| Pilot | A four-week pilot is a useful proposed starting point. | Two accounts and 5,000 completed stops are candidate minimums, not proof of sufficient sample size. Relate stops to eligible attempts and checks, include out-of-app and incomplete outcomes, and account for clustering by driver and account. |
| Business outcome | Reduced manual effort and retention are worthwhile outcomes. | The 31-minute time-lost figure is not established as a driver baseline; a causal reduction in churn is not demonstrated and is unlikely to be conclusive in four weeks. |

### Combined driver draft to discuss

> Based on reports that drivers need three taps across three screens to mark a stop delivered and may text dispatch instead, as well as reports of silent proof-upload failures, I believe that simplifying delivery completion and making proof status dependable will increase the share of eligible driver delivery attempts completed in-app with a complete, server-confirmed record. I will protect audited record accuracy, completeness and Core Dispatch CSAT, and assess the result after a proposed four-week pilot once minimum sample and precision requirements are agreed.

This is a working synthesis, not a finalized measurable hypothesis: establish a driver baseline and improvement target for the primary metric, define the confirmation window and completeness threshold, and agree the CSAT tolerance. Measure driver completion time and messaging workarounds as supporting outcomes; test whether one-tap completion is appropriate rather than assuming it. Churn remains a longer-term outcome.
