# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on driver interviews (UXR-02, UXR-12: drivers fall back on WhatsApp, texts and paper manifests) and bug reports (BUG-2044: route reassignments take 8–15 minutes to reach drivers), I believe that sending drivers an instant alert that shows exactly what changed, with one-tap acknowledgement (B6 Driver Alert Notifications), for frontline drivers like Diego will result in drivers working from the current route and less reliance on WhatsApp and phone calls, as measured by a 90% reduction in median time from reassignment to driver acknowledgement (from 8–15 minutes to under 1 minute). I will protect the alert dismissal rate (kept at or below 20%) and make a go/no-go decision after the 4-week pilot with 3 accounts.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Median time from reassignment to driver acknowledgement | North-star | Under 1 minute (baseline 8–15 minutes) | It measures the exact gap B6 is meant to close: how long a driver follows a stale route. |
| Share of route changes acknowledged within 2 minutes | Leading indicator | 80% or more | It shows early in the pilot whether drivers see and act on alerts, before the median settles. |
| Alert dismissal rate (alerts dismissed or ignored without acknowledgement) | Guardrail | 20% or lower | Faster alerts must not become noise that drivers learn to ignore. |

**Assumptions to confirm:**
- The under-1-minute, 80% and 20% targets are proposed, not taken from the data. The only measured baseline is the 8–15 minute lag (BUG-2044).
- The pilot needs a log that records when dispatch sends a change and when the driver acknowledges it.
- Dispatcher-side "acknowledged" status is a Could in the PRD, so the metric is measured from the log, not from a dispatcher screen.
