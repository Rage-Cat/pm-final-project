# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** B6 Driver Alert Notifications. When dispatch changes a driver's route (add, move or remove a stop), Diego gets an alert within seconds, sees exactly what changed, and confirms with one tap.
- **My finalized Must-Haves (after overriding the AI):**
  1. Push alert on route reassignment, within seconds (the 8-15 min gap, BUG-2044).
  2. Alert shows what changed (stop, order), so Diego can act without opening menus.
  3. One-tap acknowledge, with the new route visible.
- **What I demoted from Must → Should/Won't, and why:**
  - Dispatcher sees "acknowledged" status: Should → Could, because it needs dashboard work (BUG-2072) that doesn't fit the 4-week pilot.
  - Sound/vibration settings: Could → Won't, because it's V2 polish that doesn't affect the core pain.
  - Should: compliance flag alerts. Won't (now): quiet hours, two-way chat, ETA alerts (B7), notification centre.
- **One thing my PRD makes explicit that a vague brief would have missed:** What exactly the alert must show (which stop, and whether it was added, moved or removed). A vague brief would only say "your route changed".
- **Where the prototype revealed a gap in my PRD logic (what I updated):** My PRD covered the alert and the one-tap acknowledge, but not what happens when the driver doesn't acknowledge. In the prototype an unacknowledged alert just sat there as a banner and a count, which is exactly the stale-route problem B6 is meant to fix. I updated the PRD with a rule for unacknowledged alerts: the alert stays visible with the count until acknowledged, it is never silently dismissed, and after a set time (to be tuned in the pilot) it escalates so dispatch knows the driver may still be on the old route (a simple notice or log entry, not the full dispatcher "acknowledged" view, which stays a Could). This also supports the guardrail (alert dismissal rate). The prototype also showed that a few small frontend details were needed for a smooth experience: removed stops stay visible at the bottom, greyed out, instead of vanishing; added, moved and removed stops keep a persistent marker after acknowledgement; stop numbers and ETAs update when the route changes; and a legend explains the icons.
- **My shareable prototype URL:** https://rage-cat.github.io/pm-final-project/04-roadmap/driver-alerts-prototype.html

> Demo extras beyond the PRD's scope, added only to make the prototype feel real: swipe-right to mark delivered, ETAs, the street map, and the info/legend panel.
> Success metric: time from reassignment to acknowledgement (baseline 8–15 min). Guardrail: alert dismissal rate.
