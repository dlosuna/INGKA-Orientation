# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** **The Dispatcher (Coordinator)** at a regional delivery fleet. They assign routes and run the fleet's day from RouteLogic, and their goal is to see what's really happening on the road and react without chasing drivers.
- **Primary success metric (M3), your leading indicator:** **Compliance completion rate:** the share of coordinators who complete compliance checks in RouteLogic each day, **48% → ≥65%** by the end of the 4-week pilot. Diagnostic: compliance logging time, 14.6 → ≤5 min. North star: full workflow completion, 18% → ≥36%.
- **Moment of misery (M2), the specific friction blocking the goal:** After assigning routes, the coordinator faces a slow workflow: compliance takes **14.6 min vs a 3-min benchmark**, handoff 11.3 vs 4.5, and the daily report 9.7 vs 3. So **69% abandon RouteLogic** and run the day on WhatsApp (*"We keep a WhatsApp group as the real system"*). The board then falls behind: *"I can't trust the board."*
- **Guardrail metric (M3), what must not drop or break:** Manager CSAT on **Reporting (stay ≥4.3, today 4.5)** and **Compliance (stay ≥3.8, today 3.9)**. Simplifying the frontline must not erode the enterprise depth or compliance quality the economic buyer pays for.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** **B1 One-Click Compliance Checklist** is the only feature that directly moves the primary metric (compliance completion, 48% → ≥65%). It removes the biggest gap (14.6 vs 3 min) at the exact step where coordinators drop off, and it's scoped to one existing screen, so it's a clear quick win. **B5 Step Progress Indicator** is low effort, UI only. It targets the M3 funnel drop-off by showing coordinators what's left after route assignment, nudging them to continue into compliance rather than leaving for WhatsApp. **B3 Shift Handoff Wizard** is the next drop-off point (only 31% complete the handoff) and saves ~6.8 min/day. It moves the north star (full workflow completion) and gives the WhatsApp handoffs an in-app home. *Deliberately not on my list:* B7 Contextual AI ETA (11% adoption, doesn't touch the metric) and B8 Fleet Analytics Manager View (a Sales request for managers, who are already satisfied with Reporting at CSAT 4.5).

## AI scoring · Effort vs Value

*Value: 5 = directly moves compliance completion; 4 = moves full workflow completion (north star). Effort for the pilot team (2 engineers, 1 designer, 1 CS lead): 1 = days … 5 = more than the 8-week window (4-week pilot + 4-week GA). Quadrants: Value ≥4 and Effort ≤3 = Quick Win; Value ≥4 and Effort ≥4 = Major Project; Value ≤3 and Effort ≤3 = Fill-In; Value ≤3 and Effort ≥4 = Time Sinker.*

| # | Feature | Value | Effort | Quadrant | Rationale |
|---|---|:-:|:-:|---|---|
| B1 | One-Click Compliance Checklist | 5 | 3 | Quick Win | The only feature that directly attacks the 14.6 vs 3-min compliance step where coordinators leave for WhatsApp, so it moves compliance completion on its own. |
| B3 | Shift Handoff Wizard | 4 | 3 | Quick Win | Targets the next drop-off (only 31% complete the handoff) and saves ~6.8 min/day, but it comes after compliance, so it can't be a 5. |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | Compliance and handoff in 2 taps, but a new mobile surface would use up the whole pilot team; B1 and B3 deliver most of the gain on existing screens. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | Last workflow step, not the primary metric, and AI-generated reports risk the Reporting guardrail (4.5). |
| B5 | Step Progress Indicator | 3 | 1 | Fill-In | Cheap and helps coordinators continue, but it shows the 14.6-min pain without removing it. |
| B6 | Driver Alert Notifications | 3 | 3 | Fill-In | Backed by M2 (8–15 min reassignment delay), but it serves board trust and drivers, not compliance completion. |
| B9 | Compliance Audit Trail Export | 2 | 2 | Fill-In | Doesn't move the metric, but it protects the Compliance guardrail (3.9) by proving a simpler checklist is still audit-ready. |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | The problem is the workflow, not skill; experienced coordinators abandon too. |
| B7 | Contextual AI ETA Display | 1 | 3 | Fill-In (cut) | Only 11% adoption; it doesn't touch the persona's friction and adds the legacy noise we're removing. |
| B8 | Fleet Analytics Manager View | 1 | 4 | Time Sinker | A Sales request for managers, who already rate Reporting 4.5: wrong persona, wrong metric, big build. |

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** **B5 Step Progress Indicator: Value 3 → 4, Fill-In → Quick Win.** The AI judged that a progress indicator only shows the pain rather than removing it. But the M3 funnel shows the steepest drop exactly at the hand-off from route assignment (71%) to compliance (48%). Making the remaining steps visible at Effort 1 is the cheapest lever on that transition, and it amplifies B1. I kept all the other AI scores.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. It correctly scored **B8 Fleet Analytics Manager View (Sales)** at Value 1: managers already rate Reporting 4.5, and no M2 interview asked for it. It also scored **B7 Contextual AI ETA** at Value 1 despite it being a headline investment (11% adoption). The risk I watched for was B2 Smart Daily Report Auto-Fill, an "AI" feature that sounds strategic; the AI held it at Value 3 because it doesn't move the primary metric.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, **B5**. Its origin is the M3 funnel, which shows a 23-point drop between route assignment and compliance, yet the AI scored it as a Fill-In. I raised it to a Quick Win (see the override above).

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** **Now (4-week pilot):** **B1 One-Click Compliance Checklist** (moves the primary metric directly) and **B5 Step Progress Indicator** (Effort 1, pulls coordinators from route assignment into compliance). This fits the pilot team of 2 engineers for 4 weeks. **Next (GA, weeks 5–8):** **B3 Shift Handoff Wizard** once the pilot validates the pattern, plus **B6 Driver Alerts** and **B9 Compliance Audit Trail Export** if managers need proof that compliance quality holds.
- **What I cut, and the “no” I’m protecting the scope from:** **Cut:** B7 Contextual AI ETA (11% adoption), B8 Fleet Analytics Manager View and B10 In-App Coordinator Training. **Later:** B4 Mobile-First Dashboard (a Major Project, to revisit once GA validates the workflow) and B2 Daily Report Auto-Fill (descope to template pre-fill first). **The "no" I'm protecting:** saying no to Sales on the manager dashboard (B8). Managers are already satisfied with Reporting (4.5); our coordinators are the ones abandoning the workflow (69%) and driving the NPS collapse.
- **Prototype/roadmap screenshot link (paste into your deliverables):** _(not filled in)_
