# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Visual version:** https://rage-cat.github.io/pm-final-project/06-launch/gtm-dashboard.html

**Feature:** B6 Driver Alert Notifications (RouteLogic Velocity): a push alert when dispatch changes a driver's route, showing what changed, with one-tap acknowledge.

**Goal: engagement.** The problem is behaviour, not awareness: drivers already have the app but use WhatsApp, calls and paper instead. The aim is for drivers to act on alerts.

**Audience**
- **Primary:** drivers like Diego who receive route reassignments, on the 3 pilot enterprise accounts.
- **Secondary:** those accounts' dispatchers, who decide whether changes go out in-app or on WhatsApp.
- After go/no-go: all enterprise accounts.

**Launch tier: M (targeted).** Reach is drivers and dispatchers on enterprise accounts. Revenue impact is retention, not new sales: 4 of 5 churned accounts cited complexity, and coordinator NPS fell from +18 to -12. That alerts alone move churn is not proven. Silence would risk drivers ignoring alerts and dispatchers staying on WhatsApp. No press or events. It is a launch, not a release, because it only works if dispatch changes its habit.

**Channels (all owned, no paid spend)**
1. **Dispatcher huddles and Customer Success account briefings** (owned): dispatchers decide whether WhatsApp stays the real system.
2. **Shift-start driver huddle, led by the dispatcher, plus a self-explanatory first alert** (owned): reaches drivers where they are. A first-run message only reaches them once they open the app.
3. **Release notes and a 60-second demo video from the prototype** (owned): a sales-support asset for account managers and buyers, not an adoption channel.

**Enablement and assets**
- CS/Support: a one-page "what changes for dispatchers" brief, and an FAQ (what an alert looks like, what to do if you miss one, how to stop WhatsApp reporting).
- Support: an escalation path for late or missing alerts.
- Drivers: a short in-app tip and a "what if I miss an alert" answer.
- Demo video and release notes.

**Ownership** (role-based; each has a date)

| Activity | Owner | Due |
|---|---|---|
| Plan, metrics, go/no-go decision | PM (me) | Go/no-go at week 5 |
| Alert build and delivery log (launch gate) | Engineering lead | Before week 1 |
| Pilot account opt-in and briefings | CS manager | Week 1 |
| Weekly metric review | PM (me) | Every Monday |
| Support FAQ and escalation path | Support lead | Before week 1 |

**Budget and gaps**
- No paid spend.
- Engineering time for the delivery log, which is a **launch gate**: without it the headline metric can't be measured.
- Dispatcher "acknowledged" view (BUG-2072, currently a Could).
- No spare design resource for the video (the team's designer is on the build), so the demo reuses the prototype.
- To confirm before launch: pilot accounts have agreed to take part and send route changes in-app, and phone notification permissions and battery settings don't block pushes.

**Timeline**
1. **Phase 1, beta (weeks 1-4):** 3 pilot accounts, drivers only. Baselines are logged in week 0, before alerts go on (alerts off). Funding gate: weeks 1-4 go ahead only if the week 0 baseline shows a median lag of 5 minutes or more (a proposal); otherwise the effort moves to B+1 One Swipe to Deliver (delivery confirmation). The alert is built behind a switch during week 0, so a failed gate wastes little.
2. **Phase 2, launch (weeks 5-6):** go/no-go, then roll out to all enterprise accounts with briefings, release notes and demo.
3. **Phase 3, post-launch (weeks 7-12):** weekly review, then decide on compliance-flag alerts and the dispatcher acknowledged view.

**Go/no-go criteria:** scale if the median is under 2 minutes, 70% or more of changes are acknowledged within 2 minutes, and dismissal is 20% or lower (between 20% and 35% means investigate first). Pivot if acknowledgement is fast but WhatsApp use doesn't fall. Stop if dismissal exceeds 35%. Rollback: switch the alert off per account and go back to the current process.

**Most likely post-launch decision:** iterate.

**Evidence status:** the pilot is designed in `05-experimentation/experimentation-plan.md` but hasn't run, so there are no results yet. The KPI targets below are what we aim for; the go/no-go thresholds are the minimum for rollout. Targets and thresholds are proposals; the only measured baseline is the 8-15 minute lag (BUG-2044).

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Median time from reassignment to driver acknowledgement | 8-15 min (BUG-2044) | Under 1 min | By week 4, then weekly |
| Share of route changes acknowledged within 2 min | Measure in week 0 | 80% or more | Week 4 |
| Share of route changes still handled by WhatsApp, calls or texts | Measure in week 0 | Down 50% from baseline | Week 8 |
| Alert dismissal rate (guardrail) | n/a | 20% or lower | Weeks 1-12 |

## Bad signals and responses

| Bad signal | Trigger | Action |
|---|---|---|
| Fast acknowledgement, WhatsApp unchanged | WhatsApp share down less than 20% at week 4 | Dispatcher huddle; ask the account to send changes in-app only |
| Alert noise | Dismissal over 20% for 2 weeks | Batch or trim alert types |
| One account lagging | Acknowledgement under half the pilot average at week 3 | CS visit to that account |
