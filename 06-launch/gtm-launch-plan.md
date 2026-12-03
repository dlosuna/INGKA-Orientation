# RouteLogic One-Click Compliance Checklist, Launch Plan

**Scenario:** existing B2B product, new workflow feature (B1) · **Goal:** Engagement · **Tier:** M · **Status:** Ready for pilot; GA depends on the week-4 go/no-go · **Feeds:** final-presentation deck

> Built from [`../01-product-thinking/problem-hook.md`](../01-product-thinking/problem-hook.md), [`../02-discovery/competitive-and-journey.md`](../02-discovery/competitive-and-journey.md), [`../03-analytics/hypothesis-and-metrics.md`](../03-analytics/hypothesis-and-metrics.md), [`../04-roadmap/roadmap-prd-prototype.md`](../04-roadmap/roadmap-prd-prototype.md) and [`../04-roadmap/prd-and-prototype.md`](../04-roadmap/prd-and-prototype.md). Template answers: [`gtm-and-dashboard.md`](./gtm-and-dashboard.md).

---

## 1 · Feature & goal

| | |
|---|---|
| **Feature** | **B1 · One-Click Compliance Checklist:** daily compliance becomes a single-screen, pre-filled confirmation that opens right after route assignment. Coordinators review only what changed and confirm the rest in one click. |
| **Goal** | **Engagement.** Coordinators already know and pay for RouteLogic: 94% open the fleet view every day. They don't need awareness. They need a reason to **stay in RouteLogic after route assignment instead of moving the day to WhatsApp**. Today 69% abandon at that point, compliance takes 14.6 min vs a 3-min benchmark, and complexity is the churn reason in 4 of 5 churning accounts. The feature only pays off if it changes daily behaviour before renewals. |

## 2 · Target audience

**Primary**
**Coordinators (The Dispatcher) at existing RouteLogic accounts where the feature is switched on**, who log compliance today (77% of coordinator daily active users). They are rolled out in this order: (1) accounts citing complexity or evaluating a leaner competitor, (2) accounts renewing within 12 months, (3) all other accounts. They live in RouteLogic and WhatsApp, not in marketing channels: they respond to guidance inside the tool at the moment of work, and to their own operations lead.

**Secondary**
**Fleet managers at the same accounts** (the economic buyers). They rate Reporting 4.5 and Compliance 3.9 and need proof that the faster flow is **still audit-ready** and that their coordinators are back in the system. This is the audience that decides renewals.

## 3 · Launch tier

> **Tier: M (targeted).** The audience is our existing coordinator base, one persona at one step of the workflow, with no new segment, market or pricing. Revenue impact is indirect but material: the feature protects at-risk renewals where complexity is the stated churn reason. A multi-channel L campaign would spend effort reaching people who already log in every day. A silent S release would risk the WhatsApp habit staying in place (completion stuck at 48%), and managers never hearing that the complexity problem was fixed. A targeted, in-product and CS-led launch is the honest size.

## 4 · Channels

- `OWNED` **In-app prompt, walkthrough and lifecycle email.** A "Next: Daily compliance (≈3 min)" prompt on the route assignment success screen, a one-time walkthrough on first use, and a coordinator email on GA day with a nudge on day 7 to anyone who hasn't adopted. It reaches coordinators at the exact moment of misery, where 69% leave today, at zero cost and fully measurable.
- `OWNED` **CS-led check-ins with at-risk accounts.** The CS lead runs 20-minute sessions with the coordinator lead and fleet manager at every at-risk or renewing account, using the pilot results one-pager. It reaches the economic buyer before renewal and handles the "is it still audit-ready?" objection in person.
- `EARNED` **Pilot account references and peer advocacy.** We turn the 3 pilot accounts into named references: a quote and before/after numbers in the one-pager, plus a reference call on request. Operations leads trust other fleets more than vendors, and "15 minutes to 3" is a story coordinators tell each other.

*No paid channel: the audience is logged-in users we already reach for free, and paid media would only reach strangers.*

## 5 · Enablement & assets

- In-app prompt copy and a 3-step walkthrough for the one-click flow.
- Coordinator email (GA day and day-7 nudge) and a manager email ("Same audit-ready record, completed faster").
- Pilot results one-pager: before/after compliance completion and time, one customer quote, and the guardrail results.
- 60-second demo video: a screen recording of the real flow, from route assignment to "Compliance complete".
- CS talk track and FAQ: "Is compliance still audit-ready?", "What about expired documents?", "When is PDF export coming?" (the answer: in the next release, not this one).
- Support knowledge-base article: missing pre-fill data, items blocked by expired documents, and the legacy flow when the feature flag is off.
- Sales/AM renewal slide: going from complexity to simplicity, with pilot data.
- Release notes and a "What's new" entry.
- Launch dashboard: compliance completion, weekly adoption, logging time, edit rate and the guardrails.

## 6 · Ownership & budget

| Owner | Owns |
|---|---|
| **PM (Diego)** | Launch plan, week-4 go/no-go call, messaging (copy for emails, release notes and in-app), dashboard definition, post-launch decision. Messaging approved by **end of week 4**. |
| **Design ([name])** | In-app prompt and walkthrough, demo video, one-pager layout. Assets ready by **end of week 4**. |
| **Engineering: tech lead ([name])** | Feature-flag rollout by account, instrumentation, launch dashboard live **before the first pilot account is switched on (end of week 1)**. |
| **Engineering ([name])** | Rollout fixes, legacy-flow fallback, monitoring on GA day. |
| **CS lead ([name])** | Pilot check-ins, collecting quotes and references, talk track and FAQ, at-risk account sessions from week 5. |
| **Support ([name, to be confirmed by week 3])** | Publishing and owning the knowledge-base article; briefed on the pre-fill and blocking logic before GA. **The launch is blocked until this person is named.** |
| **Account managers** | Use the renewal slide in renewal conversations at at-risk accounts. Briefed only; no extra work. |

**Budget:** **none required.** All channels are owned or earned, with no paid media, agency or production spend.
**Gaps to close before launch:**
- **No product marketing person:** the PM writes and owns all messaging.
- **No video production:** the demo is a screen recording.
- **No analytics tooling:** the dashboard costs engineering time from GA hardening.
- **Support isn't in the core team:** see the owner row above.

**Not promised in this launch:** PDF audit export (B9) or a mobile experience (B4). Messaging and the FAQ must say "next", not "now".

## 7 · Timeline

- **Week 1:** Flag on for the 3 pilot accounts, with 3 matched control accounts tracked on the current flow ([M5 experiment](../05-experimentation/experimentation-plan.md)); launch dashboard live; CS kick-off with each pilot account.
- **Weeks 2–3:** Weekly pilot check-ins; track completion, time, edit rate and guardrails; collect quotes. Support owner named by the end of week 3.
- **Week 4:** Pilot readout and **go/no-go**. Messaging, video, one-pager, FAQ and KB article finalised.
- **Week 5 (launch moment):** GA via the flag for at-risk and renewing accounts; in-app prompt and walkthrough on; coordinator and manager emails sent; release notes published; CS sessions start.
- **Week 6:** Rollout to all remaining accounts; day-7 email nudge to coordinators who haven't adopted.
- **Weeks 7–9:** Weekly dashboard review; early-warning triggers monitored (see section 8); references from the pilot accounts used in renewals.
- **Week 10:** 30-day post-GA review and decision to double down, iterate, pivot or deprioritise (next candidates: B3 Shift Handoff Wizard, B9 Audit Trail Export).

## 8 · Success metrics

- **Compliance completion rate:** the share of coordinators who complete daily compliance in RouteLogic. **48% → ≥65% (7-day rolling average) by 4 weeks after GA.** This measures whether the engagement goal is changing daily behaviour. It is the primary metric.
- **Weekly adoption:** the share of coordinators at accounts where the feature is on who complete at least one one-click checklist a week. **≥70% within 4 weeks of GA.** This measures whether the channels are reaching and converting coordinators.
- **Compliance logging time:** **14.6 → ≤5 min** (benchmark 3.0). This measures whether the product removes the friction it promises.
- **Guardrail:** managers' satisfaction with **Compliance stays ≥3.8** and with **Reporting ≥4.3**, with no drop in the completeness of compliance records.

**Bad signals to watch for:**
- **Weekly adoption ≥50% but completion still < 55% two weeks after GA:** coordinators open it but don't finish, so the entry point or pre-fill is failing, not the messaging. Run a CS diagnostic with 3 accounts within 5 working days.
- **Edit rate > 30% of pre-filled fields:** coordinators don't trust the pre-fill, so "one click" is an illusion. Fix the data sources before expanding the rollout.
- **Managers' Compliance satisfaction < 3.8 at any point:** speed is costing compliance quality. Pause the rollout to new accounts and review compliance records with CS and Legal.

> **Why this plan is launch-ready:** the goal (engagement) follows from an existing audience whose problem is behaviour, not awareness. The tier is sized honestly for an existing base and the renewal stakes. Every channel reaches coordinators and managers where they already are, inside RouteLogic and in their CS relationship. Every activity has an owner and a deadline, budget is explicitly zero, and the gaps are surfaced. The metrics measure the engagement goal directly, and each bad signal has a threshold and an action the PM can take within a week.
