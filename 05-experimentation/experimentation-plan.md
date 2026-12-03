# Experimentation Plan

> **Module 5 · ★ Deliverable 5 · Lab 5 experiment brief.** RouteLogic Velocity (B2B path). It builds on the [Module 3 hypothesis and metrics](../03-analytics/hypothesis-and-metrics.md) and the [Module 4 PRD and prototype](../04-roadmap/prd-and-prototype.md).
>
> **Status: designed, not run.** Every number below is either a reported exercise figure or a planning assumption, and each one is labelled. No experiment result exists yet.

## Overview

We will test whether the **Reviewable Compliance Checklist** shortens the time coordinators spend logging compliance checks without making the records less accurate. The test is a coordinator-level A/B test: half the coordinators keep today's flow and half get the checklist, for four weeks.

A two-week instrumented baseline comes first. It establishes the real baseline and variance, because the exercise reports only an average (14.6 minutes) and no spread. The decision rule is committed before any data arrives.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | The Reviewable Compliance Checklist reduces eligible compliance-workflow time for coordinators by 50% versus control, without increasing the audited error rate. |
| Experiment design (A/B, etc.) | Two-arm A/B test, randomized by **coordinator** (50/50, stratified by account and pre-period time), 4 weeks after a 2-week baseline. Delivered behind a feature flag. |
| Primary metric | Average time to complete an eligible compliance-workflow check, analysed on log time and summarised as the % change versus control. |
| Guardrail metric | Independently audited compliance error rate (blind to arm), plus incomplete or abandoned checks. |
| Decision rule (ship / kill / pivot) | **Ship** if time falls ≥ 30% versus control (p < 0.05) and the guardrail passes. **Iterate** if the direction is positive but below 30%. **Kill** if there is no improvement or the metric gets worse. **Investigate** at once if the guardrail is breached. See the full criteria below. |

## Pre-work: prior inputs

| Input | From | Content |
|---|---|---|
| Hypothesis sentence | M3 | Simplifying the compliance-check workflow for fleet dispatchers will reduce completion time by 50% versus a comparable control, without increasing the audited compliance error rate, assessed after a four-week pilot. |
| Primary metric & guardrail | M3 | Primary: average eligible compliance-workflow time (reported 14.6 min; benchmark 3.0 min). Guardrail: audited compliance error rate, with no increase allowed. |
| Feature under test | M4 PRD | Reviewable Compliance Checklist: editable prefilled context; an explicit verified, issue found or unable to verify decision on each item; a mandatory note for exceptions; and a summary that flags follow-ups. |

## Step 1 · Experiment parameters

| Parameter | Value | Source / note |
|---|---|---|
| Feature under test | Reviewable Compliance Checklist | M4 PRD, Must scope only. Should/Could items (drafts, bulk, configurable lists) are excluded so the test changes one thing. |
| Persona | Fleet dispatcher/coordinator who completes required compliance checks while keeping operations moving | M2/M3 persona. 77% of daily active coordinators use compliance features (exercise data). |
| Expected outcome | Coordinators spend less time re-entering familiar context and complete each check with explicit decisions | M3 hypothesis |
| Primary success metric | Average time per eligible compliance check, from opening the check to recording it, including waiting inside the flow. Incomplete attempts are recorded separately. | M3 metric; unit fixed here as **one eligible check** |
| Baseline | **14.6 min** average (reported, exercise data). Re-measure in a 2-week pre-period with the same instrumentation in both arms. | The population, timing boundaries and spread are unknown; the 3.0-min benchmark is context, not a baseline. |
| Guardrail & boundary | **Audited compliance error rate** (a stratified random sample of eligible records in both arms, reviewed by an auditor blind to arm). **Investigate** after any critical error caused by accepting unedited prefilled data. **Pause** if the observed pilot rate exceeds control by ≥ 2 percentage points (pp) at a weekly safety review. **Ship only if** the upper bound of a one-sided 95% confidence interval for (pilot − control) is ≤ +2 pp. | The non-inferiority margin of 2 pp is a proposal that the compliance lead must agree. The M3 wording, "no increase", cannot be demonstrated statistically. A secondary guardrail is that the incomplete/abandoned-check rate does not rise. |
| Minimum detectable effect (MDE) | **30% relative reduction** (14.6 → about 10.2 min if control stays at 14.6) | The smallest gain worth the rollout and change-management cost. 50% remains the **target** in the hypothesis; 30% is the **floor** for shipping. |
| Sample size per arm | **Primary:** about 79 independent checks per arm, or about **390 checks (about 10 coordinators) per arm** after clustering. **Guardrail:** about **1,470 audited records per arm** before clustering. The guardrail sets the size of the test. | Illustrative; see the assumptions below. The course calculator is built for conversion rates, so a means method on log time is used here. |
| Traffic split & duration | 50/50 by coordinator, stratified by account and pre-period average time. **4 weeks** (covers 4 weekly cycles and one month-end) after a 2-week baseline. Aim for ≥ 20 coordinators per arm. | Coordinator-level randomization stops one person from using both flows. Report week 1 separately to expose novelty or learning effects. |
| Significance threshold | Two-sided **α = 0.05**, 80% power, primary analysis only. The guardrail uses a one-sided 95% non-inferiority bound. | A p-value is the probability of seeing a difference at least this large *if the feature had no effect*. It is not the probability that the hypothesis is true. |

### Sample-size assumptions (illustrative)

- **Primary (time):** check times are right-skewed, so they are analysed on a log scale. Assumed log-scale standard deviation: 0.8. A 30% reduction equals ln(0.7) ≈ −0.36. With a two-sided α of 0.05 and 80% power, that requires about **79 checks per arm** if every check were independent.
- **Clustering:** checks by the same coordinator are correlated. Assumptions: about 40 eligible checks per coordinator in 4 weeks, and an intra-cluster correlation of 0.1. The design effect is then 1 + 39 × 0.1 = 4.9, giving about **390 checks, or about 10 coordinators, per arm**. Analysis uses coordinator-clustered standard errors, or compares coordinator-level means, and adjusts for each coordinator's pre-period time (CUPED) to reduce variance.
- **Guardrail (error rate):** assumed baseline error rate of 5% and a 2 pp non-inferiority margin, with a one-sided 95% bound and 80% power. That requires about **1,470 audited records per arm** before clustering. This is more than four weeks of checks from 20 coordinators per arm, so the plan is to audit **all** eligible records, or to recruit more coordinators. If the target is still not reached, the guardrail result is *inconclusive*, and the decision cannot be **Ship**.
- **Replace these assumptions** with real figures from the two-week baseline before the test starts. If the real numbers differ, recalculate and record the change before any data is read.

## Step 2 · Isolation: control and variant

**Control (A): today's experience.** The coordinator opens the existing compliance-logging flow and re-enters route, date, driver and vehicle context by hand for each check. This is the workflow reported at **14.6 min on average** against a 3.0-min benchmark, with **Compliance CSAT of 2.2/5** (exercise data). No coordinator interview about compliance has yet been collected, so the control's exact steps must be documented during the baseline period.

**Variant (B): one change, the Reviewable Compliance Checklist (M4 PRD).**

1. **Entry:** sample route, date, driver and vehicle context, and a "Start review" action.
2. **Checklist:** editable prefilled context (blank values cannot be submitted). Each check item needs an explicit decision of *verified*, *issue found* or *unable to verify*. **Nothing is preselected.** An issue or an unverifiable item requires a note. Invalid input shows specific errors and keeps the entered data.
3. **Confirmation:** a summary of each recorded decision and note. Exceptions are flagged for follow-up, never shown as approved.

In the real test, the prefilled context comes from existing route and vehicle records. Their reliability must be confirmed with engineering first. The prototype uses illustrative local data only.

**Isolation check: identical in both arms**

- App version and release train. Only the feature flag differs.
- The compliance check items, the rules and what counts as an eligible check.
- The audit process, auditors, sampling and error definitions. Auditors are blind to arm.
- Route assignment, the live dispatch board, scheduling, notifications and driver app behaviour.
- Pilot communications. Both arms get the same "we are measuring compliance time" briefing. The variant gets only an in-product first-use hint, no extra training.
- Timing instrumentation: the same start/stop events and the same handling of interruptions and abandoned checks.
- **Contamination risks to monitor:** coordinators at the same account sharing a screen or a check, and account-wide process changes during the test. Stratify by account and log any such events.

## Step 3 · Hypothesis and shipping criteria

**Hypothesis (filled in)**

> I believe that the **Reviewable Compliance Checklist** for **fleet dispatchers/coordinators** will result in **less time spent re-entering context while every check still receives an explicit decision**, as measured by a **50% reduction** in **average eligible compliance-workflow time per check** within **4 weeks**. We will protect the **audited compliance error rate** throughout the test.

**Shipping criteria (filled in)**

> We will **SHIP** if **average eligible compliance-workflow time** improves by **≥ 30%** versus control at **p < 0.05**, and the **audited compliance error rate** does not exceed **control + 2 pp** (upper one-sided 95% bound) after **4 weeks**.
>
> We will **ITERATE** if the direction is positive but the reduction is below 30%, or if the guardrail is inconclusive because the audit sample is too small.
>
> We will **KILL** if the primary metric shows no improvement or moves negatively.
>
> We will **INVESTIGATE (pause)** if the guardrail boundary is breached or a critical error is linked to accepting unedited prefilled data, whatever the primary result.
>
> The read date is fixed at the end of week 4. No results are reviewed before then, except a weekly guardrail-only safety check by someone outside the decision.

**Hardest parameter to define, and did it change the hypothesis?**

The MDE and the guardrail boundary were the hardest, and both changed the M3 hypothesis.

- **MDE:** M3 used 50% as both the ambition and the go/no-go threshold. As a shipping floor, that would reject a 35% time saving that is still worth having. So the target stays at 50%, and the floor to ship is now 30%.
- **Guardrail:** "no increase in errors" sounds safe but cannot be proven with any sample. Turning it into a 2 pp non-inferiority margin showed that **the guardrail, not the primary metric, sets the sample size**: about 1,470 audited records per arm versus about 390 checks for time. In practice, the audit capacity agreed with compliance decides whether four weeks is enough.

## Findings & decision _(after running it)_

_Not run yet; there are no results._ At the week-4 read date, record:

- control and variant average times;
- the % reduction with its 95% confidence interval;
- the audited error rate in each arm, with the non-inferiority bound;
- incomplete-check rates and sample sizes;
- the Ship, Iterate, Kill or Investigate decision, applied mechanically from the criteria above.

The [GTM plan](../06-launch/gtm-and-dashboard.md) launches only if the decision is **Ship**.
