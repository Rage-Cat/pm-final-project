# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Water Tracker Practice

- **Write one feature from the map that, if an engineer asked “why is this a priority for our 12-week roadmap?”, you honestly could not give a strategic answer for.:** glass/bottle amounts
- **Write one feature that looks “correct” for the app but has zero strategic weight, you have no idea if it helps the company make money or whether a single user actually asked for it.:** smart bottle sync
- **Compare V3 to your Step 1 baseline. What changed, and is the output objectively better, did the AI get smarter, or did your added PM knowledge (JTBD, effort/impact, retention) force it to be useful?:** Honestly I think that for the most part, adding more description is better but some points are also just exactly the same as V1 but with more words... which isn't always a good thing. A balance is important.
- **Key takeaway: how does this prove the PM’s role is to think while the AI’s role is to execute?:** Critical thinking around a topic is still important, AI is a support to handle massive amounts of data but we still need to ask the right questions.

----------

# RouteLogic "Velocity"

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** The Shift Scheduling Module for drivers. Only 15% of drivers use it and their CSAT for scheduling is 1.9, and nothing in the research ties it to the frontline's core actions or to the churn risk.
- **Feature that looks "correct" but has zero strategic weight:** AI Predictive ETAs. It is a headline feature that looks right for a modern fleet suite, but only 11% of drivers use it, its CSAT is 2.1, and no user research asked for it. Drivers rank core-action speed above new features (UXR-12). This is why B7 (Contextual AI ETA Display) sits in NEXT, not NOW. It only becomes worth building after B6 fixes the reassignment lag, because an ETA is only as good as the data behind it.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** Honestly I think that for the most part, adding more description is better, but some points are also just exactly the same as V1 but with more words, which isn't always a good thing. A balance is important.

_The first two answers use the Module 3 feature-adoption and CSAT snapshots plus UXR-12. They are my reading of that data, not a finding from the Module 1 exercise._

# Strategic Map: RouteLogic "Velocity"

*Built from the problem hook inputs plus the research and bug data (UXR = interview notes, BUG = bug reports). Items marked (inferred) go beyond the data.*

## 1. Strategic Crisis: The 12-Month "Do Nothing" Scenario
RouteLogic's market position erodes from the frontline up.

- **Frontline abandonment:** Drivers already bypass the app (texting dispatchers, paper manifests, screenshots) because core actions are slow and buried. UXR-12: five of seven drivers keep a paper manifest, and all seven rank core-action speed above new features.
- **Findability, not capability:** The product likely does what users need, but they can't find it (UXR-04: frontline staff use ~5% of features and can't find that 5%). Each release adds buttons and removes none (UXR-11, BUG-2079).
- **Enterprise churn:** A leaner competitor is already being evaluated (UXR-04), and renewal is at risk (UXR-10).
- **Reputation decay:** Admin strength, the reason customers bought, stops protecting the account once daily drivers disengage (UXR-10).
- **Trajectory (inferred):** Without action, a few lost enterprise accounts become a "complex and slow" market reputation that the competitor exploits.

## 2. Moment of Misery: What Users Do Outside the Product
Workarounds are individual and tailored to each user's workload. The evidenced ones:

- **Drivers:** text dispatch to mark stops delivered (UXR-01); screenshot routes each morning (UXR-06); carry paper manifests (UXR-12); retake proof photos repeatedly (UXR-07).
- **Dispatchers:** run a WhatsApp group as the "real system" (UXR-02); distrust the dashboard board (UXR-09).
- **Ops and managers:** evaluate competitors (UXR-04).
- **Drivers on optimizer routes:** override routing daily (UXR-05).

Common thread: every workaround replaces a core action (complete, route, confirm, communicate) that the app makes too slow or too unreliable.

## 3. Problem Hook
**We are losing existing users to external tools due to the high complexity and slowness of our tool for frontline users. Ultimately we risk losing users to competitors' tools.**

## 4. Value Proposition: Velocity
**New value:** Frontline users complete core actions (Start Route, Mark Delivered) fast and with confidence, without hunting through menus. Admin power stays intact, but frontline use no longer pays for it in complexity.

**Why now:**
- Renewal risk is live, not hypothetical (UXR-10).
- A credible simpler alternative is under active evaluation (UXR-04).
- Workarounds become habits over time, and habits are harder to reverse (inferred).
- Frontline voice is unanimous: speed over new features (UXR-12).

## Gaps to Note
- The hook and value proposition focus on complexity and slowness. The data also shows reliability and sync problems (crashes, offline failure, 8–15 min reassignment lag) that drive the same workarounds. If Velocity is scoped to UX only, those stability issues remain exposed to the competitor narrative, so this should be a deliberate scope decision.
- The data shows one account evaluating a competitor, not a competitor "attacking our reputation". The hook is worded as a risk for that reason.
- This map was built before the Module 3 data. That data now adds some figures (4 of 5 accounts cite complexity as a churn reason; coordinator NPS +18 to -12; 31 min a day lost to workarounds), but there is still no ARR-at-risk figure.

## Reflections

- **V3 vs the Step 1 baseline:** Honestly I think that for the most part, adding more description is better, but some points are also just exactly the same as V1 but with more words, which isn't always a good thing. A balance is important.
- **Key takeaway, the PM thinks while the AI executes:** Critical thinking around a topic is still important. AI is a support to handle massive amounts of data, but we still need to ask the right questions.

**Visual version:** [strategic-map.html](strategic-map.html) | live: https://rage-cat.github.io/pm-final-project/01-product-thinking/strategic-map.html
