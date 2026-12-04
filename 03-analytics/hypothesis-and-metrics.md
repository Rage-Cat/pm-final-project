# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

Based on a fleet dispatcher interview (UXR-02: drivers don't see a reassigned route for ten to fifteen minutes, so dispatch keeps a WhatsApp group as the real system), the bug evidence (BUG-2044: reassignments take 8-15 minutes to reach drivers) and the data (drivers' CSAT is 4.3 for Core Dispatch but 2.8 for Compliance; 31 min a day is lost to manual workarounds, up from about 9; coordinator NPS fell from +18 to -12), plus driver behaviour that shows the same distrust of the app (UXR-01, UXR-12: texting dispatch, paper manifests), I believe that closing the gap between a route change and the driver knowing about it, for frontline drivers like Diego, will result in drivers working from the current route in the app instead of switching to WhatsApp and calls, as measured by a 90% reduction in median time from reassignment to driver acknowledgement (from 8-15 minutes to under 1 minute). I will protect the alert dismissal rate (kept at or below 20%) and will make a go/no-go decision after a 4-week pilot with 3 accounts.

**Key learning (Module 1 hook to now):** my hook was "the tool is too complex and slow for frontline users". The data narrowed it: drivers already like the core dispatch board (88% use it, CSAT 4.3), so the leak is at its edges, where the board doesn't tell them the route changed.

## Step 3 table

| Field | Answer |
|---|---|
| Qualitative evidence | fleet dispatcher: "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02); supporting context, driver behaviour (UXR-01, next bet B+1): "To mark a stop delivered I tap through three screens... I've started just texting my dispatcher instead." (UXR-01) |
| Quantitative evidence | Drivers: Live Dispatch Board 88% adoption, CSAT 4.3; Compliance CSAT 2.8; 31 min/day lost to workarounds (was ~9); coordinator NPS -12 (was +18); reassignment lag 8-15 min (BUG-2044) |
| Persona | Diego, frontline driver: wants to confirm each delivery and move on without fighting the app; friction is that the app lags behind reality, so he learns about route changes minutes late and falls back on dispatch's WhatsApp, calls and paper |
| Problem | Drivers learn about route changes minutes late, and from dispatch's WhatsApp/calls, not the app |
| Strategic outcome | Drivers trust the app as the source of truth, which cuts manual workarounds and targets a driver pain linked to churn in enterprise accounts (not yet proven to move churn) |
| Primary success metric | Median time from reassignment to acknowledgement: under 1 min |
| Guardrail | Alert dismissal rate at or below 20% |
| Decision window | 4 weeks, 3 accounts. Scale if the median is under 2 min and 70%+ of changes are acknowledged within 2 min; pivot if acknowledgement is fast but WhatsApp/call use doesn't fall; kill if dismissal exceeds 35% |

## Reconciling the three snapshots

1. **Feature adoption by role: confirms and adds nuance.** Drivers cluster on Live Dispatch (88%), Route Optimizer (72%) and Compliance (64%); everything else is under 25%. The snapshot shows usage, not time spent, so it can't prove "feature noise". The dispatch board is the screen drivers already live in, which is where an alert belongs.
2. **Coordinator workflow: partly doesn't apply.** It measures coordinators, not drivers. It does back the general point that the tool is slow (compliance 14.6 min vs 3 min benchmark), which explains why an external tool feels faster. No driver-level timing exists yet.
3. **Account health and CSAT: confirms urgency, points at a different cell.** Drivers' lowest cells are Compliance 2.8, Scheduling 1.9, Reporting 1.1 and AI 2.1. Core Dispatch (4.3) is their best. So B6 does not fix the reddest cells. The NPS drop (+18 to -12) and 31 min/day lost justify the urgency, and the Problem Hook holds.

**Pivot check:** the data does not contradict B6, but it does not prove it either. The 8-15 min lag and the workarounds are qualitative and bug evidence, and no snapshot measures stale-route time. The biggest quantified driver pain is Compliance, which is only a Should in B6 (compliance flag alerts). The first pilot step is to measure the baseline.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Median time from reassignment to driver acknowledgement | Success metric, input (leading) | Under 1 minute (baseline 8-15 minutes) | The exact gap B6 closes. The team can move it directly. |
| Share of route changes acknowledged within 2 minutes | Input (leading) | 80% or more | Shows early whether drivers see and act on alerts. |
| Share of route changes still handled by WhatsApp, calls or texts to dispatch | Output (lagging) | Falling through the pilot (target set from the pilot baseline) | Checks that fast acknowledgement replaces the workaround, not just a faster click. |
| Alert dismissal rate | Guardrail | 20% or lower | Faster alerts must not become noise. A line not to cross, not a target. |

**Assumptions and open items:**
- The under-1-minute, 80%, 20% and decision thresholds are my proposals, not from the data. The only measured baseline is the 8-15 minute lag.
- Acknowledgement measures an action, not that the driver followed the new route. The WhatsApp/call row covers that gap (dispatcher tally in the pilot).
- The pilot needs a log of when dispatch sends a change and when the driver acknowledges it.
- Segments to check: by account, change type (added, moved, removed) and device or signal quality.
