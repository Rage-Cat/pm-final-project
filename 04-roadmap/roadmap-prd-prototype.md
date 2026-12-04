# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._

**RouteLogic Velocity** · Team: 2 engineers + 1 designer + 1 CS lead · Persona: Diego, the frontline driver

![RouteLogic Velocity roadmap](https://rage-cat.github.io/pm-final-project/04-roadmap/routelogic-velocity-roadmap.png)

Interactive version: [open the roadmap](https://rage-cat.github.io/pm-final-project/04-roadmap/routelogic-velocity-roadmap.html) (opens in a browser).

### NOW: Pilot (4 weeks, 3 accounts)
- **B6 Driver Alert Notifications** (Quick Win): solves problems from both personas. It is the only item in the pilot.

**Why B6 first:** it targets the 8-15 minute reassignment lag (BUG-2044), the one driver pain with a measurable baseline and a clear owner. The three-screen delivery confirmation is Diego's biggest pain, but there is no baseline for it yet, so it is the next bet once B6 has been read out: **B+1 One Swipe to Deliver** (BUG-2055, High; driver quote UXR-01: "I've started just texting my dispatcher instead"). B1 is not part of this pilot.

### NEXT: GA Release (weeks 5-8)
- **B+1 One Swipe to Deliver** (Quick Win): targets Diego's biggest pain, the three-screen delivery confirmation (BUG-2055, High). One swipe on the stop card replaces 3 taps on 3 screens, and the swipe is already shown in the prototype. First item in NEXT, built after the week 5 go/no-go.
- **B1 One-Click Compliance Checklist** (Major Project): delivers the most for the frontline driver persona and is worth the higher effort. Scoped after the week 5 go/no-go, not built during the pilot.
- **B5 Step Progress Indicator** (Quick Win): value for the frontline driver at a small amount of effort.
- **B7 Contextual AI ETA Display** (Fill-In): low effort but still useful, and builds on something we already spent time and money on.

### LATER: Backlog
- **B9 Compliance Audit Trail Export** (Fill-In): low effort but still useful.

### Cut List
- **B2 Smart Daily Report Auto-Fill:** too much effort for little value.
- **B3 Shift Handoff Wizard:** too much effort for little value.
- **B4 Mobile-First Coordinator Dashboard:** too much effort for little value.
- **B8 Fleet Analytics Manager View:** our focus is on the frontline driver, and this does not help him at all.
- **B10 In-App Coordinator Training:** for coordinators, and the persona is a driver.

## PRD snippets

_The key elements of your simplified PRD._

**B6 Driver Alert Notifications** (details in the [PRD sprint](https://github.com/Rage-Cat/pm-final-project/blob/main/04-roadmap/prd-and-prototype.md))
- **Problem:** reassignments take 8–15 minutes to reach drivers (BUG-2044), so drivers follow stale routes.
- **Persona:** Diego, frontline driver.
- **Must:** push alert within seconds of a reassignment; alert shows what changed (stop, order); one-tap acknowledge with the new route visible.
- **Should:** compliance flag alerts. **Could:** dispatcher sees "acknowledged" status.
- **Won't (now):** sound/vibration settings, quiet hours, two-way chat, ETA alerts (B7), notification centre.
- **Metric:** time from reassignment to acknowledgement. **Guardrail:** alert dismissal rate.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Interactive prototype of B6 (retro Miami theme): [open it live](https://rage-cat.github.io/pm-final-project/04-roadmap/driver-alerts-prototype.html). Use the dispatcher panel to add, move or remove a stop, then act as Diego: tap the banner, press "Got it", swipe a stop right to deliver, and tap **i** for the legend.
