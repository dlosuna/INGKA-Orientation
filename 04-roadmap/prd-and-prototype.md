# B1 · One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** The Dispatcher (Coordinator): runs the fleet's day from RouteLogic and abandons the workflow after route assignment because compliance takes 14.6 min vs a 3-min benchmark.

## 1. The Big Picture
- **Vision:** To eliminate the 15-minute compliance detour that pushes coordinators out of RouteLogic and onto WhatsApp, by turning daily compliance into a pre-filled, one-click confirmation right after route assignment.
- **Press release:** Today, RouteLogic launched the One-Click Compliance Checklist for fleet coordinators. Every morning, coordinators assign routes and then hit a compliance step that takes 14.6 minutes, nearly five times the 3-minute benchmark. It's the point where 69% of them give up on RouteLogic and run the rest of the day on WhatsApp. As customers told us: "We keep a WhatsApp group as the real system" and "I can't trust the board."
- **Success metric:** Compliance completion rate: 48% → ≥65% of coordinators completing compliance in RouteLogic daily (diagnostic: logging time 14.6 → ≤5 min)
- **Guardrail:** Manager CSAT on Compliance ≥3.8 and Reporting ≥4.3 (no drop in compliance record completeness)

## 2. The Details
### User stories
- As a coordinator, I want compliance to open right after I assign routes, so that I don't have to hunt for it or leave RouteLogic.
- As a coordinator, I want the checklist pre-filled with my drivers, vehicles and routes, so that I only review instead of retyping.
- As a coordinator, I want to confirm all unchanged items in one click, so that compliance takes minutes, not a quarter of an hour.
- As a coordinator, I want what changed since yesterday highlighted, so that I focus on the real exceptions.
- As a coordinator, I want a clear confirmation when compliance is saved, so that I trust it's done and move on without WhatsApp.
- As a fleet manager, I want the simplified checklist to save the same compliance record, so that my reports and audits stay complete.
### Screens to build
- 1. Entry point – Route assignment success screen with a "Routes assigned ✓ · Next: Daily compliance (≈3 min)" prompt and a "Start compliance" button.
- 2. Core – Single-screen pre-filled compliance checklist: vehicles/drivers grouped, changed items highlighted, mandatory fields flagged, "Confirm all" button and per-item edit.
- 3. Confirmation – "Compliance complete" summary: items confirmed, exceptions logged, time taken, and "Next: Shift handoff" link.
### Functional requirements
- The system must open the compliance checklist within one click from the route assignment success screen.
- The system must pre-fill at least 80% of checklist fields from existing driver, vehicle, route and previous-day data.
- The system must display the entire checklist on a single screen with no step-to-step navigation.
- The system must let the coordinator confirm all pre-filled items with one action.
- The system must block submission until every mandatory non-pre-fillable field is completed.
- The system must save the result to the existing compliance record format, with no changes to manager reports.
- The system must log compliance_started and compliance_completed events with a timestamp, coordinator ID and account ID.
- The system must show the old compliance flow when the account's feature flag is off.
### Smart behaviors (Situation → Outcome)
- If a driver or vehicle differs from yesterday → highlight the item and exclude it from "Confirm all" until reviewed.
- If a mandatory field is empty → disable "Confirm all" and scroll to the first missing field.
- If the coordinator edits a pre-filled value → mark it as an exception and include it in the confirmation summary.
- If a document (licence, inspection) expires within 7 days → show a warning badge on that item.
- If all items are confirmed → show the confirmation screen with time taken and a "Next: Shift handoff" link.
- If the coordinator leaves the screen before submitting → keep their progress in the session and restore it on return.
### Technical constraints
- No external API calls; use hard-coded mock data for drivers, vehicles, routes and yesterday's answers.
- No database or backend; React useState only, with state lost on refresh.
- No authentication or user management.
- No real feature-flag service; simulate it with a toggle in the UI.
- No AI or generated answers; pre-fill only from the mock data.
- No native mobile build; a responsive web layout only.
- No PDF export, push notifications, handoff or report functionality.
- Single-page app with 3 screens and client-side navigation only.

## 3. The Logistics
### Features out
- No AI-generated compliance answers; no native mobile app or mobile-first redesign (B4); no audit PDF export (B9); no driver-side compliance or push alerts (B6); no changes to regulatory content or new compliance modules; no external integrations for pre-fill (telematics, HR, licence systems); no shift handoff or daily report changes (B3, B2); no login, settings or history.
### Edge cases & safety guard
- No pre-fill data for a vehicle or driver → show empty required fields and exclude them from "Confirm all".
- Driver or vehicle changed since yesterday → highlight it and require an explicit review before confirming.
- Document expired → block confirmation of that item and flag it as an exception.
- Coordinator leaves mid-checklist → keep progress in the session and restore it on return.
- Zero routes assigned → hide the compliance prompt and show "Assign routes first".
- Duplicate submission → show "Already completed today" with the existing record.
- Safety: never auto-confirm an item without the coordinator's action; never invent or guess compliance values; never submit with mandatory fields empty; never overwrite or delete an existing compliance record.
### Decision log
- Removed AI-generated answers and external integrations, to focus on pre-filling only data RouteLogic already holds, keeping compliance accurate and buildable by 2 engineers in 4 weeks.
- Kept the existing compliance record format instead of redesigning the data model, so manager reports and audits keep working unchanged (protecting the Compliance ≥3.8 and Reporting ≥4.3 guardrails).
### Evals
- Pre-fill accuracy ≥ 95% of pre-filled fields match the source data, and ≥ 80% of fields are pre-filled.
- Time-on-task: a coordinator completes the checklist in ≤ 5 min (target 3 min), and in ≤ 3 clicks when nothing changed.
- Safety: 100% of submissions have every mandatory field completed, and 0 items are auto-confirmed without the coordinator's action.

## MoSCoW scope
- **Must:** - Single-screen checklist replacing the multi-step compliance flow; - Entry point right after route assignment; - Pre-fill from existing RouteLogic data (driver, vehicle, route, yesterday's unchanged answers); - "Confirm all" with exception editing; - Mandatory non-pre-fillable fields stay required; - Writes to the existing compliance record and data model; - Instrumentation: compliance start and completion events, time on step per coordinator and account; - Per-account feature flag with fallback to the old flow
- **Should:** - Autosave and resume of a partial checklist; - "What changed since yesterday" highlights; - Confirm across the whole fleet at once; - Compliance completion status visible in the existing manager view; - Clear inline validation and error messages
- **Could:** - Proactive alerts (expiring licences, overdue inspections); - Checklist templates configurable per account or region; - Reminder or nudge if compliance isn't done by a set time; - Keyboard shortcuts and quick actions; - Deeper link with B5 Step Progress Indicator
- **Won't (now):** - AI-generated compliance answers; - Native mobile app or mobile-first redesign (B4); - Audit PDF export (B9); - Driver-side compliance or push alerts (B6); - Changes to regulatory content or new compliance modules; - New external integrations for pre-fill (telematics, HR, licence systems); - Handoff or daily report changes (B3, B2)

