# Strategic Map: RouteLogic Foundations

> Built from [`problem-hook.md`](./problem-hook.md), the evidence in [`ai-synthesis.md`](../02-discovery/ai-synthesis.md), and the Module 3 data snapshots in [`hypothesis-and-metrics.md`](../03-analytics/hypothesis-and-metrics.md).
> Purpose: show where RouteLogic should play, how it wins in the field, and what it deliberately won't do.

## 1. Strategy on a page

```mermaid
flowchart LR
    A["Crisis<br/>Complexity drives 4 of 5 churns;<br/>NPS +18 → -12"] --> B["Moment of misery<br/>69% of coordinators abandon<br/>after route assignment"]
    B --> C["Problem hook<br/>When the work leaves RouteLogic,<br/>the board and reports go with it"]
    C --> D["Where to play<br/>The coordinator's daily workflow:<br/>assign · comply · hand off · report"]
    D --> E["How to win<br/>Fastest tool for everyday work<br/>+ enterprise depth on top"]
    E --> F["Outcome<br/>WhatsApp stops being<br/>the real system; renewals hold"]
```

## 2. Strategic context

| | |
|---|---|
| **Initiative** | RouteLogic Foundations |
| **Business risk (12 months)** | Complexity costs us the accounts that matter. It is now the churn reason in 4 of 5 churning accounts (was 1 of 8), and leaner competitors win at renewal by being simpler for daily work. |
| **Core insight** | Coordinators like the board (CSAT 4.1) but abandon the workflow after route assignment (69%). The real day then happens in WhatsApp, so the board and reports, our enterprise depth, are built on an incomplete picture. |
| **Strategic question** | How do we become the system fleets actually run their day on, without giving up the enterprise depth our largest customers pay for? |

## 3. Who we serve

| Persona | Job to be done | Today's workaround | What winning looks like |
|---|---|---|---|
| **Dispatcher / Coordinator** *(primary)* | Run the whole dispatch day (assign, comply, hand off, report) and know what is really happening on the road | Leaves RouteLogic after route assignment; handoffs, status and changes run through WhatsApp and calls | Completes the full workflow in RouteLogic, because it's faster than the workaround |
| **Driver** | Get through the route fast, with no doubt about what's next or whether a delivery was recorded | Sends photos to the group chat; works around blank offline routes and three-tap status updates | Uses RouteLogic because it's the fastest path, not because it's mandated |
| **Enterprise buyer / ops leader** *(economic buyer)* | Reliable reporting, compliance and ROI they can defend | Distrusts the board and is evaluating leaner competitors | Renews because the reports reflect what happened on the road |

## 4. Evidence base

| Signal | Source | What it tells us |
|---|---|---|
| *"We keep a WhatsApp group as the real system."* | Customer red flag #1 | RouteLogic is the backup, not the system of record |
| *"We're evaluating a leaner competitor that just does routing well."* | Customer red flag #2 | Churn risk is real and comes from a routing-first rival |
| *"I can't trust the board."* | Customer red flag #3 | The board's picture of the day is incomplete because the work happens elsewhere |
| 69% of coordinators abandon the workflow after route assignment; only 18% file the daily report | Snapshot 2: workflow completion | Coordinators leave RouteLogic right after the first task of the day |
| Compliance logging takes 14.6 min vs a 3-min benchmark; handoff takes +6.8 min and the daily report +6.7 min | Snapshot 2: workflow timing | The biggest bottleneck is compliance, then handoff and reporting |
| Coordinators: Board adoption 91% and Core Dispatch CSAT 4.1; Compliance CSAT 2.2, Scheduling 2.6, Reporting 1.3 | Snapshots 1 and 3 | The board isn't the problem; the surrounding workflow is |
| Coordinator NPS fell from +18 to -12; daily time lost rose from 9 to 31 min; complexity is cited by 4 of 5 churning accounts | Snapshot 3: account health | The pain is rising and is now driving churn |
| Velocity pilot: +34% route-assign speed | Snapshot 3 | Simplification moves the metric |
| Route reassignments take 8–15 min and send no push alert | Product health synthesis (Critical) | Drivers act on outdated routes |
| Board status lags 20–60 min | Product health synthesis | Root cause of the lost trust in the board |
| App crashes on routes with more than ~40 stops (Android 12/13); routes go blank offline | Product health synthesis (Critical/High) | The app fails exactly where field work happens |
| Proof-of-delivery uploads can fail silently | Product health synthesis (High) | Drivers re-send proof via WhatsApp |
| Marking a stop delivered takes 3 taps across 3 screens; core actions are buried | Product health synthesis (High/Medium) | Using RouteLogic is slower than the workaround |
| Drivers regularly override suggested routes | Product health synthesis (Medium) | Routing quality, which competitors win on, is weak |

## 5. Where to play / where not to play

| ✅ Where we play (next 12 weeks) | ❌ Where we don't play (yet) |
|---|---|
| The **coordinator's workflow after route assignment**: compliance checks, shift handoff, daily report | New enterprise reports, dashboards or compliance modules |
| **Route assignment speed**: build on the Velocity pilot | Investing further in low-adoption features (AI Predictive ETAs at 23%, Financial Reporting at 8% for coordinators) |
| The **live dispatcher–driver loop**: route changes, stop status and proof of delivery | Expanding into new segments or geographies |
| **Field reliability**: offline routes, large routes, confirmed uploads | Building a chat feature to compete with WhatsApp |
| **Speed of core driver actions**: start route, mark delivered, report a failed stop | Rebuilding the optimization engine from scratch |

## 6. How we win: strategic pillars

| Pillar | Promise | Pain it removes | Evidence it targets |
|---|---|---|---|
| **1. Simple coordinator workflow** *(primary)* | Pre-filled compliance checks in about 3 min, one-tap shift handoff, and a daily report that builds itself; low-use features moved out of the way | 69% drop-off after route assignment; 31 min lost per day | Compliance 14.6 vs 3 min; handoff +6.8 min; report +6.7 min; Compliance CSAT 2.2 |
| **2. Real-time loop** | Route changes reach the driver within seconds, with a push alert. The board reflects the road. | Drivers on outdated routes; dispatchers flying blind | 8–15 min reassignment delay; 20–60 min status lag; "I can't trust the board" |
| **3. Field-grade reliability** | Works offline and on long routes, and every upload is confirmed as received | Blank routes, crashes, silent upload failures | Crash on routes with 40+ stops; no offline cache; silent POD failures |
| **4. One-tap core actions** | High-frequency tasks take one tap from the home screen | RouteLogic being slower than WhatsApp | 3 taps across 3 screens; buried actions; onboarding can't be reopened |
| **5. Routing that respects local knowledge** | Faster assignment, plus local overrides and access notes that improve future routes | Slow assignment (8.2 vs 4 min); regular overrides; the competitor's routing appeal | Velocity pilot +34%; red flag #2 |
| **6. Enterprise depth on live data** *(moat)* | Existing reporting and compliance, now powered by complete, trusted data | Reports nobody trusts | "I can't trust the board"; renewal risk; Manager Reporting CSAT 4.5 to protect |

> **Why this wins:** leaner competitors can match pillars 1–5. They can't easily match pillar 6. If the daily work stays in RouteLogic, our enterprise depth turns from a weakness ("we pay for it but run on WhatsApp") into the reason to stay.

## 7. Competitive positioning

| Dimension | Leaner routing-first competitor | RouteLogic today | RouteLogic after Foundations |
|---|---|---|---|
| Daily driver experience | Simple, fast | Complex, slow, buried actions | Simple, fast |
| Coordinator workflow after route assignment | *Unknown* | ~36 min vs a 10.5-min benchmark; 69% abandon | Near benchmark |
| Real-time sync | *Assumed* strong | 8–60 min lag | Near real-time |
| Routing quality | Their core strength | Frequently overridden | Credible, learns from local knowledge |
| Offline / field reliability | *Unknown* | Weak | Field-grade |
| Enterprise reporting & compliance | Thin | Deep, but built on stale data | Deep and trusted |

*Competitor cells marked as assumed or unknown need validation in [`competitive-and-journey.md`](../02-discovery/competitive-and-journey.md).*

## 8. Success measures (proposed)

| Type | Metric | Why |
|---|---|---|
| **North star** | Full workflow completion rate (coordinators who reach "File Daily Report"): 18% → ≥36% | Directly measures whether RouteLogic is "the real system" for the whole day |
| Leading | Compliance logging time: 14.6 → ≤5 min | Pillar 1 |
| Leading | Daily time lost to manual workarounds: 31 → ≤15 min | Pillar 1; tied to NPS and churn |
| Leading | Reassignment-to-driver latency; board status lag | Pillar 2 |
| Leading | Crash-free sessions on routes with 40+ stops; POD upload success rate | Pillar 3 |
| Leading | Time and taps to mark a stop delivered | Pillar 4 |
| Leading | Route assignment time (8.2 → ~4 min); route override rate | Pillar 5 |
| Lagging | Coordinator NPS; renewal rate and seat retention in at-risk accounts | Business risk |
| **Guardrail** | Manager CSAT on Reporting (≥4.3) and Compliance (≥3.8) | Protect the depth customers pay for |

*Hypothesis, targets and decision window: [`../03-analytics/hypothesis-and-metrics.md`](../03-analytics/hypothesis-and-metrics.md).*

## 9. Riskiest assumptions to validate

| # | Assumption | Why it's risky | How to test |
|---|---|---|---|
| 1 | Making the workflow after route assignment faster is enough to pull coordinators off WhatsApp | WhatsApp may persist for social or habit reasons, not just because of slowness | 4-week controlled pilot (3 vs 3 accounts); track compliance completion against control and the share of handoffs done in-app |
| 2 | Complexity, not price or routing alone, is the main driver of churn | The competitor may win on price or routing quality | Interviews with at-risk accounts; review why deals were won or lost (complexity is cited by 4 of 5 churning accounts) |
| 3 | Simplifying compliance logging keeps it complete and audit-ready | Pre-filling or cutting steps could reduce compliance quality | Guardrail on Manager Compliance CSAT; audit sample during the pilot |
| 4 | Simplifying driver flows won't hurt the enterprise features buyers value | Removing or hiding features could upset admins | Guardrail metric; review with the customer advisory board |

## 10. Open questions

- How many accounts and seats come up for renewal in the next 12 months, and which are evaluating competitors?
- Which competitor is it, and what exactly does "does routing well" mean to the customer?
- What share of operational communication happens in WhatsApp today, and can we measure it?
