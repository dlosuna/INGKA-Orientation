# Strategic Map: RouteLogic Foundations

> Built from [`../01-product-thinking/problem-hook.md`](../01-product-thinking/problem-hook.md) and the evidence in [`ai-synthesis.md`](./ai-synthesis.md).
> Purpose: show where RouteLogic should play, how it wins in the field, and what it deliberately won't do.

## 1. Strategy on a page

```mermaid
flowchart LR
    A["Crisis<br/>Fleets run ops on WhatsApp;<br/>routing-first rivals circle renewals"] --> B["Moment of misery<br/>Dispatcher-driver loop is slow,<br/>stale and unreliable"]
    B --> C["Problem hook<br/>If the board can't be trusted,<br/>nothing we sell on top of it can"]
    C --> D["Where to play<br/>The live daily loop between<br/>dispatcher and driver"]
    D --> E["How to win<br/>Real-time · Reliable · One-tap<br/>+ enterprise depth on top"]
    E --> F["Outcome<br/>WhatsApp stops being<br/>the real system; renewals hold"]
```

## 2. Strategic context

| | |
|---|---|
| **Initiative** | RouteLogic Foundations |
| **Business risk (12 months)** | RouteLogic loses the job site first and then the account. The reporting and compliance layer becomes a dashboard of stale data, and routing-first competitors win at renewal. |
| **Core insight** | Our enterprise depth only has value if the field data underneath it is live and trusted. Right now it isn't. |
| **Strategic question** | How do we become the system fleets actually run their day on, without giving up the enterprise depth our largest customers pay for? |

## 3. Who we serve

| Persona | Job to be done | Today's workaround | What winning looks like |
|---|---|---|---|
| **Dispatcher** | Know where every driver and stop is, and react to changes in real time | WhatsApp messages and calls to drivers, because the board lags 20–60 min | Trusts the board enough to stop checking WhatsApp |
| **Driver** | Get through the route fast, with no doubt about what's next or whether a delivery was recorded | Sends photos to the group chat; works around blank offline routes and three-tap status updates | Uses RouteLogic because it's the fastest path, not because it's mandated |
| **Enterprise buyer / ops leader** *(economic buyer)* | Reliable reporting, compliance and ROI they can defend | Distrusts the board and is evaluating leaner competitors | Renews because the reports reflect what happened on the road |

## 4. Evidence base

| Signal | Source | What it tells us |
|---|---|---|
| *"We keep a WhatsApp group as the real system."* | Customer red flag #1 | RouteLogic is the backup, not the system of record |
| *"We're evaluating a leaner competitor that just does routing well."* | Customer red flag #2 | Churn risk is real and comes from a routing-first rival |
| *"I can't trust the board."* | Customer red flag #3 | Trust in the core screen is broken |
| Route reassignments take 8–15 min and send no push alert | Product health synthesis (Critical) | Drivers act on outdated routes |
| Board status lags 20–60 min | Product health synthesis | Root cause of the lost trust in the board |
| App crashes on routes with more than ~40 stops (Android 12/13); routes go blank offline | Product health synthesis (Critical/High) | The app fails exactly where field work happens |
| Proof-of-delivery uploads can fail silently | Product health synthesis (High) | Drivers re-send proof via WhatsApp |
| Marking a stop delivered takes 3 taps across 3 screens; core actions are buried | Product health synthesis (High/Medium) | Using RouteLogic is slower than the workaround |
| Drivers regularly override suggested routes | Product health synthesis (Medium) | Routing quality, which competitors win on, is weak |

## 5. Where to play / where not to play

| ✅ Where we play (next 12 weeks) | ❌ Where we don't play (yet) |
|---|---|
| The **live dispatcher–driver loop**: route changes, stop status and proof of delivery | New enterprise reports, dashboards or compliance modules |
| **Field reliability**: offline routes, large routes, confirmed uploads | Expanding into new segments or geographies |
| **Speed of core driver actions**: start route, mark delivered, report a failed stop | Building a chat feature to compete with WhatsApp |
| **Routing credibility**: local overrides, road closures, access notes | Rebuilding the optimization engine from scratch |

## 6. How we win: strategic pillars

| Pillar | Promise | Pain it removes | Evidence it targets |
|---|---|---|---|
| **1. Real-time loop** | Route changes reach the driver within seconds, with a push alert. The board reflects the road. | Drivers on outdated routes; dispatchers flying blind | 8–15 min reassignment delay; 20–60 min status lag; "I can't trust the board" |
| **2. Field-grade reliability** | Works offline and on long routes, and every upload is confirmed as received | Blank routes, crashes, silent upload failures | Crash on routes with 40+ stops; no offline cache; silent POD failures |
| **3. One-tap core actions** | High-frequency tasks take one tap from the home screen | RouteLogic being slower than WhatsApp | 3 taps across 3 screens; buried actions; onboarding can't be reopened |
| **4. Routing that respects local knowledge** | Drivers can save local overrides and access notes that improve future routes | Regular overrides; the competitor's routing appeal | Missed closures, docks and one-way streets; red flag #2 |
| **5. Enterprise depth on live data** *(moat)* | Existing reporting and compliance, now powered by real-time, trusted data | Reports nobody trusts | "I can't trust the board"; renewal risk |

> **Why this wins:** routing-first competitors can match pillars 1–4. They can't easily match pillar 5. If we fix the daily loop, our enterprise depth turns from a weakness ("we pay for it but run on WhatsApp") into the reason to stay.

## 7. Competitive positioning

| Dimension | Leaner routing-first competitor | RouteLogic today | RouteLogic after Foundations |
|---|---|---|---|
| Daily driver experience | Simple, fast | Complex, slow, buried actions | Simple, fast |
| Real-time sync | *Assumed* strong | 8–60 min lag | Near real-time |
| Routing quality | Their core strength | Frequently overridden | Credible, learns from local knowledge |
| Offline / field reliability | *Unknown* | Weak | Field-grade |
| Enterprise reporting & compliance | Thin | Deep, but built on stale data | Deep and trusted |

*Competitor cells marked as assumed or unknown need validation in [`competitive-and-journey.md`](./competitive-and-journey.md).*

## 8. Success measures (proposed)

| Type | Metric | Why |
|---|---|---|
| **North star** | Share of stops where status and proof are captured in RouteLogic in real time, rather than in WhatsApp | Directly measures whether RouteLogic is "the real system" |
| Leading | Reassignment-to-driver latency; board status lag | Pillar 1 |
| Leading | Crash-free sessions on routes with 40+ stops; POD upload success rate | Pillar 2 |
| Leading | Time and taps to mark a stop delivered | Pillar 3 |
| Leading | Route override rate | Pillar 4 |
| Lagging | Renewal rate and seat retention in at-risk accounts | Business risk |
| **Guardrail** | Enterprise reporting and compliance usage, and satisfaction | Protect the depth customers pay for |

*Baselines and targets get set in Module 3 ([`../03-analytics/hypothesis-and-metrics.md`](../03-analytics/hypothesis-and-metrics.md)).*

## 9. Riskiest assumptions to validate

| # | Assumption | Why it's risky | How to test |
|---|---|---|---|
| 1 | Fixing sync and reliability is enough to pull teams off WhatsApp | WhatsApp may persist for social or habit reasons, not just because of failures | Pilot with 1–2 fleets; track the share of stop updates in-app vs WhatsApp |
| 2 | Lack of trust in the board is the main driver of churn risk | The competitor may win on price or routing alone | Interviews with at-risk accounts; review why deals were won or lost |
| 3 | The three red flags represent the customer base, not a few loud accounts | The evidence comes from a small sample | Survey dispatchers across accounts; check for the same signals in usage data |
| 4 | Simplifying driver flows won't hurt the enterprise features buyers value | Removing or hiding features could upset admins | Guardrail metric; review with the customer advisory board |

## 10. Open questions

- How many accounts and seats come up for renewal in the next 12 months, and which are evaluating competitors?
- Which competitor is it, and what exactly does "does routing well" mean to the customer?
- What share of operational communication happens in WhatsApp today, and can we measure it?
