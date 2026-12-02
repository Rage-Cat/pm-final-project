# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** B6 Driver Alert Notifications. When dispatch changes a driver's route (add, move or remove a stop), Diego gets an alert within seconds, sees exactly what changed, and confirms with one tap.
- **My finalized Must-Haves (after overriding the AI):**
  1. Push alert reaches the driver within seconds of dispatch reassigning, adding, moving or removing a stop.
  2. The alert states what changed, per stop (added, moved from/to, removed).
  3. One-tap "Got it" acknowledgement that updates the driver's route.
  4. Unacknowledged-alert count stays visible until the driver acknowledges.
  5. Time from reassignment to acknowledgement is logged (primary metric).
- **What I demoted from Must → Should/Won't, and why:** Sound/vibration settings, quiet hours, driver-to-dispatcher chat, ETA-change alerts and a notification centre were demoted to Should/Won't. They don't help close the 8–15 minute gap in how long reassignments take to reach a driver (BUG-2044), and they would delay the pilot.
- **One thing my PRD makes explicit that a vague brief would have missed:** What happens to stops the driver has already delivered, and to the numbering and ETAs when stops are added, moved or removed. A vague brief would only say "notify the driver".
- **Where the prototype revealed a gap in my PRD logic (what I updated):** _(to fill in: e.g. removed stops needed to stay visible, greyed out, rather than disappear; added/moved/removed also needed persistent markers, not just the one-time alert.)_
- **My shareable prototype URL:** _(to fill in once published; the file is `driver-alerts-prototype.html` in this folder)_

> Demo extras beyond the PRD's scope, added only to make the prototype feel real: swipe-right to mark delivered, ETAs, the street map, and the info/legend panel.
> Success metric: time from reassignment to acknowledgement (baseline 8–15 min). Guardrail: alert dismissal rate.
