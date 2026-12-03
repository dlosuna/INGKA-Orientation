# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

A 4-week controlled pilot that proves **B1 · One-Click Compliance Checklist** changes coordinator behaviour before we fund GA and the next workflow steps (B3, B9). The sample is small, so the decision rests on pre-committed thresholds against a control group, not on statistical significance.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | If coordinators get a pre-filled, one-click compliance checklist right after route assignment, they will complete compliance in RouteLogic instead of leaving for WhatsApp, raising compliance completion from 48% to ≥65%. |
| Experiment design (A/B, etc.) | A feature-flagged A/B test at account level. **Treatment:** 3 at-risk accounts with B1 and B5. **Control:** 3 matched accounts (similar fleet size, region and baseline completion) on the current flow. 1-week baseline, then 4 weeks live. Team: 2 engineers, 1 designer, 1 CS lead. |
| Primary metric | Compliance completion rate (7-day rolling average), treatment vs control. Diagnostics: compliance logging time (14.6 → ≤5 min) and edit rate on pre-filled fields. |
| Guardrail metric | Manager CSAT on Compliance ≥3.8 and Reporting ≥4.3, and 100% of submissions with all mandatory fields. The pilot pauses automatically if Compliance CSAT drops below 3.8. |
| Decision rule (ship / kill / pivot) | Pre-committed for week 4. **Ship to GA** if treatment completion is ≥65% and ≥10 points above control, logging time is ≤5 min, and the guardrails hold. **Iterate** (2 more weeks) if completion is 55–64% or the edit rate is above 30%. **Pivot** if logging time drops but completion doesn't move against control. **Kill** if completion is below 55% at week 4 or a guardrail is breached. |

## Findings & decision _(after running it)_

_Pending: the pilot runs in weeks 1–4, with the go/no-go decision at the end of week 4._
