# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** Diego, the frontline driver.
- **Goal, what is this user ultimately trying to achieve?:** Drive the right route, the first time, and move on to the next stop without fighting the app.
- **Friction, the main barrier (moment of misery) stopping them:** Route changes take 8-15 minutes to reach Diego (BUG-2044), so he keeps driving a stale route while dispatch chases him on WhatsApp. On top of that, core actions are buried under accumulated features (BUG-2055, BUG-2079): "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (next bet, B+1)
- **External tools the user is forced to use:**
  - **Evidenced:** SMS/text messages to his dispatcher in place of marking stops delivered in the app (UXR-01).
  - **Adjacent behaviors from the same driver population:** paper manifests carried "just in case" (UXR-12), morning route screenshots (UXR-06), and a WhatsApp group as the "real system" on the dispatch side (UXR-02).
  - **The dispatcher side of the same problem (UXR-02, fleet dispatcher, mid-size 3PL):** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." This matches BUG-2044 (Critical): route changes take 8-15 minutes to reach drivers with no push alert, so drivers act on stale routes.
- **The process, the 3–5 manual steps they take:**
  1. Dispatch changes the route (adds, moves or removes a stop), but the driver's app does not update for 8-15 minutes and there is no push alert (BUG-2044).
  2. Dispatch tells the driver on the WhatsApp group or by phone call instead (UXR-02).
  3. Diego, mid-route, reads the message or takes the call and works out which stop changed (unverified; the data doesn't say how).
  4. He checks the new order against the app, his paper manifest or a morning route screenshot (UXR-12, UXR-06).
  5. If the message is late or missed, he keeps driving the stale route until someone catches it ("by then they've driven the wrong way", UXR-02).
- **Core frustration, where the process feels most "broken":** The app lags behind reality: route changes reach Diego minutes late, so he trusts dispatch's WhatsApp more than the app (B6). The user also has to dig into menus to find what he needs to do, so he uses an external system which isn't necessarily faster but feels more familiar (B+1).
- **The evidence, a quote or behavior from the research:**
  - Fleet dispatcher, on route changes (UXR-02, BUG-2044, B6): "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."
  - Driver, on delivery confirmation (UXR-01, BUG-2055, next bet B+1): "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."
- **Journey map, a shareable link or the map file you committed:** [journey map](https://rage-cat.github.io/pm-final-project/02-discovery/journey-map.html)

## Future-state journey (Strategy: strip and accelerate)

Each bullet is Action → Benefit.

1. **Start of shift:** Open the app → today's route is on the first screen, so no screenshots or paper needed.
2. **On the road:** Dispatch changes the route → the driver gets an alert within seconds instead of 8-15 minutes, so no stale route (B6, BUG-2044).
3. **On the road:** See what changed and tap once to confirm → dispatch sees it was received, so no WhatsApp or calls and no driving the wrong way (B6, UXR-02).
4. **Next stop:** The app follows the new route automatically → no paper or screenshots to re-check, and dispatch sees progress live. At the doorstep, one swipe to deliver comes next (B+1).

## Three competitive advantages over the manual workaround

1. **Faster than WhatsApp.** The app tells Diego about a route change within seconds, so he no longer waits 8-15 minutes or relies on a message from dispatch (B6).
2. **One source of truth.** Dispatch sees that the driver received the change in the system, so nobody chases drivers on WhatsApp or calls (B6).
3. **Works with hands full.** One tap to see what changed, and later one swipe to deliver, work at a doorstep in the rain where menus and typing don't (B6, then B+1).

**Biggest opportunity gap:** the app lags behind reality. Route changes take 8-15 minutes to reach drivers (BUG-2044), so dispatch runs the real system on WhatsApp and drivers drive the wrong way (B6). Drivers also abandon the app at delivery confirmation, the most frequent action of the day, because the workaround feels more familiar than the three screens in the way. That is the next bet after B6 (B+1 One Swipe to Deliver).

**Evidence status:** the future-state steps are design proposals based on UXR-01, UXR-02, UXR-06, UXR-12, BUG-2044, BUG-2055 and BUG-2079. They have not been tested with drivers. Stage 2 is B6 (see `04-roadmap/prd-and-prototype.md`).
