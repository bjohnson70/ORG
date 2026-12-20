---
title: Office-Side Local Context Template
document_id: ORG-TMPL-001
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Office-Side Local Context Template

## Handling Notice

This blank template may be published in `ORG` so unit leads and `[ROLE-CISO]` can copy it.

**A completed copy of this template is office-side Local Context. Never commit a filled copy to `ORG`.** Do not paste filled values into issues, pull requests, or public chat.

Use the completed copy only in an approved work AI environment, paired with the public `ORG` framework.

## How to Use

1. Copy this file to an approved office-side location.
2. Replace every `[LOCAL_CONTEXT: ...]` slot with authorized office-side facts, or mark the slot unavailable.
3. Keep unit IDs and role tokens unchanged so work AI can join Local Context to `ORG`.
4. Load the public `ORG` documents and this completed file into the approved work AI session.
5. Store the completed file and any generated briefing in the office-side environment.

## Session Metadata

- Organization label for this office-side session: `[LOCAL_CONTEXT: organization display name for internal use only]`
- Reporting period: `[LOCAL_CONTEXT: reporting period]`
- Prepared by role: `[LOCAL_CONTEXT: ROLE-CISO or ROLE-UNIT-SUPERVISOR]`
- Preparation date: `[LOCAL_CONTEXT: date]`
- Work AI environment: `[LOCAL_CONTEXT: approved assistant name]`

## Executive Leadership

- `[ROLE-CISO]` incumbent or acting assignment: `[LOCAL_CONTEXT: assignment]`
- `[ROLE-CIO]` incumbent or acting assignment: `[LOCAL_CONTEXT: assignment]`
- `[ROLE-CAIO]` incumbent or acting assignment: `[LOCAL_CONTEXT: assignment]`
- `[ROLE-CAIO]` wider remit notes: `[LOCAL_CONTEXT: AI leadership scope beyond the technical AI unit]`
- Pillar-level management layer in force: `[LOCAL_CONTEXT: yes/no and ROLE-PILLAR-LEAD assignments]`
- Selected structural option: `[LOCAL_CONTEXT: OPT-FORMALIZE / OPT-PILLAR-LEAD / OPT-REALIGN-TECH / OPT-KEEP-CURRENT / other office-side decision]`

## Enterprise Snapshot

- Mission priorities for this period: `[LOCAL_CONTEXT: priorities]`
- Material risks or constraints: `[LOCAL_CONTEXT: risks]`
- Decisions needed from executive leadership: `[LOCAL_CONTEXT: decisions]`

## Unit Context

Repeat the block below for `TRU`, `RnC`, `PCU`, `DPU`, `SAE`, `SOU`, `VMU`, and proposed `AIS`.

### Unit: `[UNIT-ID]`

- Formal, informal, proposed, or equivalent status: `[LOCAL_CONTEXT: status]`
- `[ROLE-UNIT-SUPERVISOR]` assignment: `[LOCAL_CONTEXT: assignment]`
- Headcount: `[LOCAL_CONTEXT: headcount]`
- Vacancies: `[LOCAL_CONTEXT: vacancies]`
- Recruitment status: `[LOCAL_CONTEXT: recruitment status]`
- Practitioner mix by role token: `[LOCAL_CONTEXT: ROLE-SPECIALIST / ROLE-ANALYST counts]`
- Active initiatives: `[LOCAL_CONTEXT: initiatives]`
- Tools by capability: `[LOCAL_CONTEXT: SIEM, IAM/Data Security platform, Cloud Security Telemetry, DLP/Governance Export Controls, AI Security Assistant, Identity/Conditional Access, or other capabilities]`
- Candidate measures with current values: `[LOCAL_CONTEXT: measure name, value, period, and source]`
- Open gaps: `[LOCAL_CONTEXT: gaps]`
- Recent wins: `[LOCAL_CONTEXT: wins]`
- Cross-unit blockers: `[LOCAL_CONTEXT: blockers]`

## Workflow Context

### Workflow 1 — Data and Privacy Review Gate

- Active DUA / SRAT / PITA / DAAF cases: `[LOCAL_CONTEXT: cases]`
- DAAF approval status by case, including CIO signature, CISO signature, and project hold status: `[LOCAL_CONTEXT: DAAF approvals]`
- Items awaiting executive sign-off: `[LOCAL_CONTEXT: pending authorizations]`

### Workflow 2 — Application Recoverability and Risk Assurance

- ISSP and classification posture: `[LOCAL_CONTEXT: posture]`
- Approved-list exceptions: `[LOCAL_CONTEXT: exceptions]`
- Application risk-register highlights: `[LOCAL_CONTEXT: risks]`

### Workflow 3 — Audit and Corrective Action Verification

- Active audits or assessments: `[LOCAL_CONTEXT: audits]`
- CAP items with implementation status separate from `RnC` verification status: `[LOCAL_CONTEXT: CAP ledger]`

### Workflow 4 — Detection, Containment, and Incident or Breach Escalation

- Monitoring coverage notes: `[LOCAL_CONTEXT: SIEM, IAM, cloud telemetry coverage]`
- Active investigations or containments: `[LOCAL_CONTEXT: cases]`
- Potential privacy-breach escalations: `[LOCAL_CONTEXT: escalations]`
- AI-assisted investigation evaluation: `[LOCAL_CONTEXT: analyst validation, time, accuracy, capacity]`

### Workflow 5 — Vulnerability Lifecycle and Architecture Hardening

- Open applicable advisories: `[LOCAL_CONTEXT: advisories]`
- Evidence awaiting custodian submission or `VMU` verification: `[LOCAL_CONTEXT: queue]`
- AI infrastructure vulnerability reviews: `[LOCAL_CONTEXT: reviews]`

### Workflow 6 — New Security or AI Capability Adoption Gate

- Capabilities in gate review: `[LOCAL_CONTEXT: proposals]`
- Gate conditions outstanding by unit: `[LOCAL_CONTEXT: conditions]`

## Briefing Notes

- Facts leadership already knows: `[LOCAL_CONTEXT: known facts]`
- Assessments for this briefing: `[LOCAL_CONTEXT: assessments]`
- Recommendations, clearly marked as recommendations: `[LOCAL_CONTEXT: recommendations]`
- Decisions already made: `[LOCAL_CONTEXT: decisions]`
- Limitations and missing data: `[LOCAL_CONTEXT: limitations]`

## Completion Check

- [ ] Every filled value is authorized for the intended office-side audience.
- [ ] No completed copy of this file will be committed to `ORG`.
- [ ] Unit IDs and role tokens were preserved for join with the public framework.
- [ ] Missing values are marked unavailable rather than estimated.
