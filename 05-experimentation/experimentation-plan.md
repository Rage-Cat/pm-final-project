# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

B6 Driver Alert Notifications is tested in a 4-week pilot before any full rollout. The test asks one question: when dispatch changes a route, do drivers acknowledge it within minutes instead of after 8-15 minutes, and does that replace WhatsApp and calls? The decision rules are fixed below before any data comes in.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | We believe push alerts on route changes (with what changed and one-tap acknowledge) for frontline drivers like Diego will result in drivers working from the current route in the app, measured by 80% or more of route changes acknowledged within 2 minutes (baseline: unknown, expected to be low given the 8-15 min lag, BUG-2044) within 4 weeks. We will protect the alert dismissal rate (20% or lower) throughout. |
| Experiment design (A/B, etc.) | Controlled pilot, A/B split by depot (not by driver). Control (A): today's experience, where dispatch tells the driver by WhatsApp, call or text and the app updates late. Variant (B): the same app plus B6, a push alert on reassignment showing what changed, with one-tap acknowledge. If the 3 pilot accounts have too few depots to split, fall back to a pilot against a comparison group (matched accounts or depots without B6, same weeks). |
| Primary metric | Share of route changes acknowledged within 2 minutes. The median time from reassignment to acknowledgement (target under 1 minute) is read alongside it. |
| Guardrail metric | Alert dismissal rate at or below 20%. Cross it and we investigate before deciding. |
| Decision rule (ship / kill / pivot) | See Shipping criteria. Fixed before launch. |

## Parameters

| Parameter | Value |
|---|---|
| Feature | B6 Driver Alert Notifications (Must scope: push alert, what changed, one-tap acknowledge) |
| Persona | Diego, the frontline driver (plus the dispatchers who message him) |
| Expected outcome | Drivers act on route changes in the app, not via WhatsApp, calls or paper |
| Primary metric | Share of route changes acknowledged within 2 minutes |
| Baseline | Not measured yet. The first 1-2 weeks of delivery-log data set it. Assumed about 10% for planning (an assumption, not data) |
| MDE (smallest lift worth shipping) | +25 percentage points (to about 35%). The ship target is much higher (80%), so MDE is a floor, not the goal |
| Guardrail and boundary | Dismissal rate 20% or lower. Investigate above 20%, kill above 35% |
| Secondary (read, not decided on) | Median time to acknowledge; share of changes still handled by WhatsApp, calls or texts (dispatcher tally) |
| Sample size | About 40 route changes per arm (80% power, 5% significance, 10% baseline, +25 pt MDE; hand calculation, re-run in the Experiment Brief Builder). Route changes cluster by depot, so plan for far more than 40 in practice |
| Split | 50/50 by depot |
| Duration | 4 weeks, so two full weekly cycles are covered after any novelty effect. Read the results on the last day of week 4 |
| Significance | p below 0.05 |

## Control and variant

- **Control (A):** the current app. A dispatcher changes a route, the app updates after a lag (8-15 min, BUG-2044), and dispatch messages the driver on WhatsApp or by phone.
- **Variant (B):** the same app plus one change: an instant push alert on reassignment that shows what changed (stops added, moved or removed) with a one-tap Acknowledge. Screens as in the PRD and prototype (`04-roadmap/`). Nothing else changes: no compliance flag alerts, no dispatcher "acknowledged" view, no settings.

## Why split by depot, not by driver

Dispatch is shared. If half of one dispatcher's drivers have alerts and half don't, the dispatcher keeps messaging everyone on WhatsApp, and the two groups contaminate each other. Splitting by depot keeps one dispatcher's habits inside one arm.

## Shipping criteria (set before launch)

| Outcome | What we see | What we do |
|---|---|---|
| **Ship** | Share acknowledged within 2 min is 70% or more and clears the MDE with p below 0.05; the confidence interval stays above the MDE; median under 2 min; dismissal 20% or lower; WhatsApp and call share falling in the variant | Roll out to all enterprise accounts (GTM Phase 2). Record the learning |
| **Iterate** | Positive but the interval crosses the MDE, or acknowledgement is under 70% | Extend the pilot, or sharpen the alert (wording, timing). Do not ship on a feeling |
| **Investigate** | Acknowledgement is fast but WhatsApp and call share does not fall; or dismissal is above 20%; or one account or segment lags | Find the cause (dispatcher habit, alert noise, signal quality) before deciding. Fast acknowledgement without behaviour change means pivot the focus to dispatcher habits |
| **Kill** | No difference to control, or dismissal above 35% | Stop B6, record the learning, move to the next bet (for example Compliance, drivers' reddest CSAT cell at 2.8) |

**Read date:** last day of week 4. No early decisions (no peeking).

## Segments to check

By account, depot, change type (added, moved, removed stop), device and signal quality, and new versus experienced drivers. A good overall result can hide a lagging account.

## Risks and assumptions

- The baseline is unmeasured. The first weeks of delivery-log data replace the assumed 10%, and the sample size is re-run.
- With 3 pilot accounts there may be few depots. This is the main weakness of the design, which is why the comparison-group fallback exists.
- Acknowledgement measures a tap, not that the driver followed the new route. The WhatsApp and call tally covers that gap.
- The 70%, 80%, 20%, 35% and MDE thresholds are my proposals, not data.
- Dispatchers need to send changes in-app for the variant to be a fair test (see the pilot opt-in in `06-launch/gtm-and-dashboard.md`).
- The delivery log (engineering) must record when dispatch sends a change and when the driver acknowledges it.

## Findings & decision _(after running it)_

_Not run yet. To be filled in at the read date._
