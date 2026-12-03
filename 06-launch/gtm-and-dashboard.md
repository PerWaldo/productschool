# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6 · Lab 6 GTM launch plan.** RouteLogic Velocity (B2B path). Structure follows the PulseAI sample GTM plan.
>
> | Scenario | Goal | Tier | Status |
> |---|---|---|---|
> | Reviewable Compliance Checklist for existing Velocity accounts | **Engagement / adoption** | **M · targeted** | Draft. **Conditional on a SHIP decision** from the [Lab 5 experiment](../05-experimentation/experimentation-plan.md) |
>
> Targets below are proposals to confirm after the experiment. Names in `[brackets]` are placeholders for the accountable person.

## Go-to-market summary

This is a **targeted (M) launch** of the Reviewable Compliance Checklist to coordinators at existing RouteLogic Velocity accounts. Operations leads opt their accounts in.

- **Goal:** adoption. Make the checklist the default way eligible compliance checks are logged, and keep the experiment's time saving at scale without weakening record accuracy.
- **Channels:** in-product guidance where coordinators already work (owned); an admin announcement and enable toggle for operations leads (owned); and a customer-success-led pilot champion story (earned).
- **Paid media:** none. The audience is already inside the product.
- **Rollout:** a feature flag, account by account. Every wave depends on the audited-error guardrail holding.

## Success dashboard

| KPI | Baseline | Target (proposed) | Measurement window |
|---|---|---|---|
| **Adoption:** % of eligible compliance checks completed with the checklist at enabled accounts | 0% (new feature) | ≥ 60% | Day 30 after each account is enabled |
| **Account activation:** % of invited accounts whose operations lead enables it | 0% | ≥ 50% of invited accounts | 60 days after launch |
| **Efficiency held:** average eligible compliance-workflow time at enabled accounts | 14.6 min reported; re-measured in the experiment | A reduction no smaller than the experiment's lower confidence bound and ≥ 30% (MDE) | Rolling 4 weeks, reviewed at days 30, 60 and 90 |
| **Guardrail:** audited compliance error rate (pilot − pre-launch) | Set by the experiment's control arm | ≤ +2 pp (non-inferiority margin) | Monthly audit sample |
| **Guardrail:** Core Dispatch CSAT, coordinators | 4.1 / 5 | ≥ 4.1 | Quarterly survey |
| **Outcome:** Compliance CSAT, coordinators | 2.2 / 5 | ≥ 3.0 | 90 days |

## 1 · Feature & goal

**Feature:** Reviewable Compliance Checklist (M4 PRD). It gives coordinators editable prefilled context, an explicit *verified / issue found / unable to verify* decision on every item, a mandatory note for exceptions, and a summary that flags follow-ups. Nothing is pre-approved.

**What the M5 experiment told us:** _to be filled at the read date._ This plan assumes **SHIP**: at least a 30% time reduction versus control at p < 0.05, with the audited-error guardrail inside +2 pp. If the result is **Iterate**, the plan shrinks to a tier S beta extension. If it is **Kill** or **Investigate**, there is no launch.

**Primary GTM goal: engagement / adoption.** This is an existing-product enhancement, so awareness is the wrong goal: coordinators already open the compliance flow daily (77% of daily active coordinators use compliance features). Conversion is also wrong, because there is no new SKU or price. The value only appears if coordinators actually use the checklist for real checks. Success is therefore a change in behaviour, not reach.

## 2 · Target audience

| | Segment | Why them |
|---|---|---|
| **Primary** | Coordinators/dispatchers at existing Velocity accounts who log compliance checks daily | They do the work. The reported 14.6-min average and 2.2/5 Compliance CSAT are theirs. |
| **Secondary** | Operations leads/fleet managers (account admins) and the customer's compliance owner | They decide whether the account enables the feature, and they must trust that prefilled data never becomes silent approval. |
| **Internal** | Customer Success Managers (CSMs), Support, and Account Executives handling renewals | Complexity was a churn reason in 4 of 5 churned accounts (small sample). They need a credible and accurate story. |

**Not in scope:** drivers. The driver proof-of-delivery work is a separate hypothesis. Also out of scope: prospects and new markets.

## 3 · Launch tier: **M (targeted)**

- **Reach:** large within the installed base (most daily coordinators), but limited to one workflow and one role.
- **Revenue impact:** indirect. It supports renewal and retention by reducing coordinator burden. There is no new revenue line, and any churn effect is still unproven.
- **What silence would risk:**
  - Operations leads never enable it.
  - Coordinators don't find it or don't trust prefilled data.
  - Without guidance, customers may misread it as automatic compliance approval, which is a reputational and regulatory risk.
- **Launch or release?** A **launch**, but a targeted one. It changes how a compliance process is recorded, so admins need to opt in and CS needs enablement. It is not L/XL: there is no new market, no pricing change and no external campaign.

## 4 · Channels

| # | Type | Channel | Why it reaches this audience |
|---|---|---|---|
| 1 | **OWNED** | **In-product:** entry point on the existing compliance screen, a three-step first-use walkthrough, and "What's new" in the Velocity app | Coordinators are already in the compliance flow every day. Guidance appears at the moment of the job. |
| 2 | **OWNED** | **Admin announcement:** email and release notes to operations leads, plus an in-admin enable toggle with a short audit explainer | Operations leads gate adoption. They read release notes and admin settings, not coordinator screens. |
| 3 | **EARNED** | **Pilot champion story via CSMs:** an operations lead from a pilot account shares results in a customer webinar or advisory board. It becomes a case study **only after** audited results are approved. | Peer evidence from a similar fleet is more credible to compliance-minded buyers than vendor claims. |

**Paid: deliberately none.** Paid social or ads would reach people outside the installed base and spend money on an awareness goal we don't have.

## 5 · Enablement & assets

| Asset | For | Purpose |
|---|---|---|
| **Enablement brief and FAQ** | CS, Support, Sales | What it does and doesn't do. Prefill is *context, not verification*. Every item needs an explicit decision. "Unable to verify" means follow-up, not a pass. Where prefilled data comes from, and how to disable the feature. |
| **Two-minute demo video** (built on the [clickable prototype](../04-roadmap/compliance-checklist-prototype.html)) | Coordinators, operations leads | Shows the review, the exception note and the follow-up summary. |
| **One-pager for operations leads** | Operations leads, compliance owners | Experiment results with confidence intervals, how audits were run, the guardrail, and how to enable or roll back. |
| **In-app walkthrough copy and tooltips** | Coordinators | First-use guidance. Wording reviewed with compliance so it never implies certification. |
| **Help-center article and support macros** | Support | Handle "Why can't I submit?", "Prefill is wrong" and "What does unable to verify do?" |
| **Renewal talk track** | Account Executives, CSMs | Position it as reduced coordinator burden, with **no compliance-guarantee claims**. |

## 6 · Ownership & budget

| Role | Named owner | Responsibilities |
|---|---|---|
| Product Manager | `[PM name]` | Go/no-go from the experiment, rollout waves, dashboard, post-launch decision |
| Product Marketing | `[PMM name]` | Messaging, release notes, admin email, one-pager, compliance review of copy |
| Design | `[Designer name]` | In-app walkthrough, entry point, demo-video storyboard |
| Engineering | `[Eng lead name]` | Feature flag, per-account enable toggle, instrumentation, prefilled-data reliability, rollback |
| Customer Success | `[CS lead name]` | Pilot champion, onboarding calls for wave accounts, webinar |
| Support | `[Support lead name]` | Help article, macros, ticket tagging for checklist issues |
| Compliance/Audit | `[Compliance reviewer name]` | Monthly audit sample, guardrail sign-off before each wave |

**Budget and resource gaps.** There is no paid media spend. Amounts are to be confirmed; the extra costs to flag before the plan is locked are:

- **Audit hours.** Independent review of about 1,500 records per arm in the experiment, then monthly samples. This is the largest cost and capacity risk.
- **Demo-video production.** Internal or freelance.
- **CSM time** for onboarding calls in each wave.
- **In-app guidance tooling,** if no tool is already licensed.

**Assets we can't build yet:** a customer case study, which needs approved audited results and customer consent; and claims about specific regulations, which need legal and compliance review.

## 7 · Timeline

| Phase | When | Activities |
|---|---|---|
| Readiness | Week −2 to 0 (after the Lab 5 read date) | Ship decision recorded. Enablement brief, FAQ and macros drafted. Walkthrough copy reviewed by compliance. Dashboard live. |
| **Phase 1: beta** | Weeks 1–2 | Control-arm coordinators at the pilot accounts are switched on. Wave 1 adds 3–5 opt-in accounts chosen by CSMs. Internal CS and Support training. Guardrail review before week 3. |
| **Phase 2: launch moment** | Week 3 | Opt-in becomes available to all accounts. Admin email, release notes, "What's new", in-app walkthrough. CSM outreach to priority renewal accounts. |
| **Phase 3: post-launch** | Weeks 4–12 | Weekly adoption and activation review. Monthly audit sample. Champion webinar around week 6. Reviews at days 30, 60 and 90. Case study only after audit approval. Post-launch decision at day 90. |

## 8 · Success metrics, bad signals and diagnosis

| Metric | Bad signal | Likely diagnosis | Action |
|---|---|---|---|
| Account activation | Accounts invited, but few operations leads enable it | Trust gap: the compliance owner fears silent approval, or the message is wrong for admins | Lead with the audit method and guardrail data; CSM calls with the compliance owner |
| Adoption (% of checks) | High activation, low share of checks done with the checklist | Coordinators don't find it, or prefilled data is wrong so it isn't faster | Check entry-point analytics and the rate of prefill edits; fix data-source quality |
| Efficiency held | High adoption, but average time doesn't fall | Coordinators re-edit most prefilled fields, or delays sit outside the flow | Measure the edit rate per field; check pilot timing boundaries |
| Audited error rate | Time drops sharply while errors rise toward +2 pp | **Rubber-stamping:** prefilled context accepted without real review | Pause rollout waves; strengthen review prompts; involve compliance (critical) |
| "Unable to verify" rate | Rising, with follow-ups left open | Prefilled data source is unreliable, or the follow-up workflow is missing | Prioritize data-source fixes and a follow-up queue |
| Core Dispatch CSAT | Drops below 4.1 | Change fatigue or spill-over to core dispatch | Investigate before the next wave |

**Most likely post-launch decision: double down or iterate.**

- **Double down** (expand to configurable checklists and drafts from the PRD Should/Could list) if all of these hold at day 90:
  - adoption ≥ 60%;
  - the time saving is held;
  - the error-rate guardrail holds.
- **Iterate** on prefill data sources and the follow-up workflow if adoption is high but the time saving shrinks, or "unable to verify" grows.
- **Pivot or deprioritize** if any of these happen:
  - operations leads won't enable it despite the evidence;
  - the audited error rate breaches the margin.

> **Why this plan is launch-ready**
>
> - **Gated on evidence.** It launches only on a pre-committed SHIP decision, and every rollout wave is gated by an independent audit.
> - **Goal matches the feature.** Adoption fits an enhancement for existing users, and the metrics measure behaviour, not reach.
> - **Channels meet the audience where it already is:** coordinators in the product, operations leads in admin and email, peers through CS.
> - **Every activity has a named owner.** The real cost (audit capacity) is flagged, and no budget is invented.
> - **Accuracy over hype.** Messaging never claims automatic compliance, and a rubber-stamping signal triggers a pause.
