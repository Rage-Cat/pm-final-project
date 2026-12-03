# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on driver interviews (UXR-02, UXR-12: drivers fall back on WhatsApp, texts and paper manifests) and bug reports (BUG-2044: route reassignments take 8–15 minutes to reach drivers), I believe that closing the gap between a route change and the driver knowing about it, for frontline drivers like Diego, will result in drivers working from the current route instead of a stale one, as measured by a 90% reduction in median time from reassignment to driver acknowledgement (from 8–15 minutes to under 1 minute). I will protect the alert dismissal rate (kept at or below 20%) and make a go/no-go decision after the 4-week pilot with 3 accounts.

_Bet type: optimizing the existing (fixing a known friction), so the signals to watch are retention-style: do drivers keep using the app instead of falling back on WhatsApp?_

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Median time from reassignment to driver acknowledgement | Success metric, input (leading) | Under 1 minute (baseline 8–15 minutes) | It measures the exact gap B6 closes: how long a driver follows a stale route. The team can move it directly. |
| Share of route changes acknowledged within 2 minutes | Input (leading) | 80% or more | It shows early in the pilot whether drivers see and act on alerts, before the median settles. |
| Share of route changes still handled by WhatsApp, calls or texts to dispatch | Output (lagging) | Falling through the pilot (target to set from a pilot baseline) | It checks that the faster acknowledgement actually replaces the workaround, not just a faster click. |
| Alert dismissal rate (alerts dismissed or ignored without acknowledgement) | Guardrail | 20% or lower | Faster alerts must not become noise that drivers learn to ignore. It's a line not to cross, not a target to chase. |

**Assumptions and open items:**
- The under-1-minute, 80% and 20% targets are proposed, not taken from the data. The only measured baseline is the 8–15 minute lag (BUG-2044).
- Acknowledgement measures an action, not that the driver followed the new route. The WhatsApp/call row is there to cover that gap. The pilot will need to track it (e.g. dispatcher tally).
- The pilot needs a log that records when dispatch sends a change and when the driver acknowledges it. Dispatcher-side "acknowledged" status is a Could in the PRD, so the metric is measured from the log.
- Segments to check in the pilot: by account, by change type (added, moved, removed) and by device or signal quality, so a good average doesn't hide a failing segment.
- The Module 3 lab also asks you to reconcile the three data snapshots (funnel, cohort heatmap, segmentation) with this hypothesis. This draft doesn't use them yet.
