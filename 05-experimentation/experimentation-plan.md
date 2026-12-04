# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

B6 Driver Alert Notifications is validated with a 4-week pilot in 3 enterprise accounts, not an A/B test. Dispatch is shared, so a per-driver split would let dispatchers' WhatsApp habits leak between groups, and there are too few accounts for a statistically sound split. Instead, the pilot measures a before-and-after change against a baseline. The decision rules are fixed before any data comes in.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | We believe push alerts on route changes (with what changed and one-tap acknowledge) for frontline drivers like Diego will result in drivers working from the current route in the app, measured by 80% or more of route changes acknowledged within 2 minutes, and a median time to acknowledge under 1 minute (from 8-15 minutes, BUG-2044), within 4 weeks. We will protect the alert dismissal rate (20% or lower) throughout. |
| Experiment design | Pilot with before-and-after measurement: 3 pilot accounts, 1 week of baseline logging before the pilot (week 0, alerts off), then B6 on for the 4-week pilot (weeks 1-4). Same drivers, same dispatchers, so no split is needed. If other enterprise accounts do not get B6 in the same weeks, track the same metrics there as a comparison. |
| Primary metric | Share of route changes acknowledged within 2 minutes. The median time from reassignment to acknowledgement (target under 1 minute) is read alongside it. |
| Guardrail metric | Alert dismissal rate at or below 20%. |
| Decision rule (ship / kill / pivot) | See Shipping criteria. Fixed before launch. |

## Pilot parameters

| Parameter | Value |
|---|---|
| Feature | B6 Driver Alert Notifications (Must scope: push alert, what changed, one-tap acknowledge) |
| Persona | Diego, the frontline driver (plus the dispatchers who message him) |
| Expected outcome | Drivers act on route changes in the app, not via WhatsApp, calls or paper |
| Baseline | Not measured yet. Measured in week 0, before alerts go on, from the delivery log (change timestamps) and a dispatcher tally of WhatsApp and call handling. Time to acknowledge can't be logged without alerts, so it is estimated from the tally. The only known figure is the 8-15 minute lag (BUG-2044) |
| Guardrail and boundary | Dismissal rate 20% or lower. Investigate above 20%, kill above 35% |
| Secondary (read, not decided on) | Share of changes still handled by WhatsApp, calls or texts (dispatcher tally) |
| Funding gate | Weeks 1-4 are released only if the week 0 baseline confirms the lag is real: a median of 5 minutes or more from change to driver awareness (my proposal, set below the 8-15 minute bug range). If the lag is already shorter, alerts stay off and the effort moves to the next bet, B+1 One Swipe to Deliver (delivery confirmation). Build the alert behind a switch during week 0, so a failed gate wastes little |
| Duration | Week 0 baseline, then 4 weeks with B6 (weeks 1-4). Covers at least two full weekly cycles |
| Read date | Last day of week 4, feeding the go/no-go at week 5 |
| Segments | Account, depot, change type (added, moved, removed stop), device and signal quality |

## Before and after

- **Before (baseline):** the current app. A dispatcher changes a route, the app updates after a lag (8-15 min), and dispatch messages the driver on WhatsApp or by phone.
- **After (B6):** the same app plus one change: an instant push alert on reassignment that shows what changed, with a one-tap Acknowledge. Screens as in the PRD and prototype (`04-roadmap/`). Nothing else changes: no compliance flag alerts, no dispatcher "acknowledged" view, no settings.

## Shipping criteria (set before launch)

| Outcome | What we see | What we do |
|---|---|---|
| **Ship** | Median under 2 min and 70% or more of changes acknowledged within 2 min; dismissal 20% or lower; WhatsApp and call share falling | Roll out to all enterprise accounts (GTM Phase 2). Record the learning |
| **Iterate** | Better than baseline but under 70% acknowledged within 2 min | Extend the pilot or sharpen the alert (wording, timing). Do not ship on a feeling |
| **Investigate** | Acknowledgement is fast but WhatsApp and call share does not fall; or dismissal is above 20%; or one account lags | Find the cause (dispatcher habit, alert noise, signal quality) before deciding. Fast acknowledgement without behaviour change means pivot the focus to dispatcher habits |
| **Kill** | No improvement on the baseline, or dismissal above 35% | Stop B6, record the learning, move to the next bet: B+1 One Swipe to Deliver first (Diego's biggest pain), then Compliance (drivers' reddest CSAT cell at 2.8) |

No early decisions: read the results on the read date, not before.

**Targets versus thresholds:** the KPI targets in the GTM dashboard (under 1 min median, 80% within 2 min) are what we aim for. The ship thresholds above (under 2 min median, 70% within 2 min) are the minimum that justifies a rollout.

## Risks and limits

- Without a control group, other changes in the same weeks (new dispatchers, seasonal volume, other releases) could move the numbers. Keep a log of anything else that changes in the pilot accounts, and use the comparison accounts if available.
- Early enthusiasm can inflate week 1, so judge on weeks 3-4 as well as the average.
- Acknowledgement measures a tap, not that the driver followed the new route. The WhatsApp and call tally covers that gap.
- The thresholds (70%, 80%, 20%, 35%) are my proposals, not data. The baseline replaces the assumptions once measured.
- Dispatchers need to send changes in-app for the pilot to be a fair test (see the pilot opt-in in `06-launch/gtm-and-dashboard.md`).
- The delivery log (engineering) must record when dispatch sends a change and when the driver acknowledges it.

## Findings & decision _(after running it)_

_Not run yet. To be filled in at the read date._

_For illustration only, see the [hypothetical findings appendix](hypothetical-findings-appendix.md). Its numbers are invented, not real data._
