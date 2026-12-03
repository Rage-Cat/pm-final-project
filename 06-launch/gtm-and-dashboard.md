# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Feature:** B6 Driver Alert Notifications (RouteLogic Velocity): a push alert when dispatch changes a driver's route, showing what changed, with one-tap acknowledge.
**Persona:** Diego, the frontline driver, who works around the app with WhatsApp, texts and paper manifests.
**Launch size:** **M (targeted).** It touches one role (drivers) inside existing accounts, so it needs a staged rollout and enablement, not a market-wide campaign. Silence would risk drivers ignoring the alerts and dispatchers still using WhatsApp.
**Launch or release?** A launch, because it only works if dispatchers also change their habit.

**Goal: engagement.** The feature lives inside the existing product, so the aim is for drivers to act on alerts, not to create awareness.
**Audience:** drivers and dispatchers on the 3 pilot enterprise accounts, then the rest of the enterprise base.

| Channel | Type | Why it reaches the audience |
|---|---|---|
| In-app first-run message and alert onboarding | Owned | Drivers are in the app daily. |
| Customer Success account briefings and dispatcher huddles | Owned | Dispatchers decide whether WhatsApp stays the "real system". |
| Release notes and a short demo video (the prototype) | Owned | Gives account managers something to show enterprise buyers. |

**Enablement and assets:** a one-page "what changes for dispatchers" brief for CS and Support, a 60-second demo using the live prototype, and an FAQ (what an alert looks like, what to do if you miss one, how to turn WhatsApp reporting off).

**Ownership** (named individuals still to confirm with the team):

| Activity | Owner |
|---|---|
| Plan, metrics and go/no-go decision | Product manager (me) |
| Alert build, delivery log | Engineering lead (name to confirm) |
| Dispatcher briefings and pilot accounts | Customer Success manager (name to confirm) |
| Support FAQ | Support lead (name to confirm) |

**Budget and gaps:** no paid spend. Extra cost: engineering time for the delivery log and the dispatcher dashboard "acknowledged" status (BUG-2072, currently a Could). No dedicated video or design resource, so the demo reuses the prototype.

**Timeline**
1. **Phase 1, beta (weeks 1-4):** 3 pilot accounts, drivers only. Measure the baseline lag first. This is the pilot in `03-analytics/hypothesis-and-metrics.md`.
2. **Phase 2, launch (week 5-6):** go/no-go. If it passes, release to all enterprise accounts with CS briefings, release notes and the demo.
3. **Phase 3, post-launch (weeks 7-12):** weekly metric review, dispatcher feedback, then decide on compliance-flag alerts (Should) and the dispatcher "acknowledged" view (Could).

**Most likely post-launch decision:** iterate. Double down if the median time to acknowledge is under 2 minutes and use of WhatsApp/calls falls; pivot if acknowledgement is fast but the workarounds stay; stop if the dismissal rate passes 35%.

**Bad signals:** high acknowledgement but unchanged WhatsApp use (drivers tap, but dispatch still messages); high dismissal (alert noise); low adoption on one account (dispatcher didn't change habit).

**Evidence status:** the M5 experiment plan is not yet written, so there are no experiment results. The targets below are proposals, and the only measured baseline is the 8-15 minute lag (BUG-2044).

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Median time from reassignment to driver acknowledgement | 8-15 min (BUG-2044) | Under 1 min | 4-week pilot, then weekly |
| Share of route changes acknowledged within 2 min | Not measured yet (pilot baseline) | 80% or more | 4-week pilot |
| Share of route changes still handled by WhatsApp, calls or texts | Not measured yet (pilot baseline) | Falling through the pilot | Weeks 1-12 |
| Alert dismissal rate (guardrail) | n/a | 20% or lower | Weeks 1-12 |
