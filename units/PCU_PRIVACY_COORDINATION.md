---
title: Privacy Coordination Unit Functional Profile
document_id: ORG-UNIT-PCU
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Privacy Coordination Unit (`PCU`)

## 1. Purpose and Mandate

The Privacy Coordination Unit (`PCU`) leads privacy threat and impact assessment for `[ORGANIZATION]`. It performs Privacy Threat Assessments and Privacy Impact Assessments (PITAs), serves as the primary organization breach-reporting function, and oversees partner or business-associate breach notifications.

`PCU` also owns security and privacy policy coordination, contract review for security and privacy terms, security-office budgeting, and the fiscal or contract lead role for new security capabilities.

## 2. Core Functions and Deliverables

- Conduct Privacy Threat Assessments and PITAs.
- Receive data-protection handoffs from `DPU` and complete the privacy assessment path.
- Serve as the primary organization breach-reporting function.
- Oversee partner or business-associate breach notifications.
- Coordinate security and privacy policy.
- Review contracts for security and privacy terms.
- Manage security-office budgeting.
- Act as fiscal and contract lead for new security capabilities.
- Escalate potential privacy incidents received from `SOU` or other units.

Deliverables include PITA packages, breach-reporting records, partner-notification oversight records, policy updates, contract-review notes, budget artifacts, and fiscal or contract packages for new capabilities.

## 3. Inputs and Outputs

| Direction | Item | Typical counterpart |
| --- | --- | --- |
| Input | DUA, SRAT, and DAAF packages requiring privacy assessment | `DPU` |
| Input | Potential privacy-breach indicators | `SOU`, `[ROLE-CUSTODIAN]` |
| Input | Partner or business-associate breach notices | Partner entities, contract managers |
| Input | New capability proposals needing privacy, contract, or fiscal review | `SAE`, proposed `AIS`, project sponsors |
| Output | PITA results and privacy conditions | `DPU`, executive sign-off path, project sponsors |
| Output | Organization breach reports and notification decisions | Executive leadership, required reporting channels |
| Output | Partner-notification oversight findings | Partner entities, `RnC` |
| Output | Policy, contract, budget, and fiscal-lead packages | `[ROLE-CISO]`, procurement and contract partners |

## 4. Cross-Unit Handoffs

- `DPU` completes DUA review, initial SRAT, and DAAF preparation, then hands privacy assessment to `PCU`. `PCU` completes the PITA path before the CIO and CISO sign the DAAF. Both signatures are required before project work proceeds.
- `SOU` escalates potential privacy breaches to `PCU`. `PCU` owns breach reporting and partner-notification oversight.
- `PCU` supplies privacy, contract, and fiscal input to the new security or AI capability adoption gate.
- `PCU` coordinates with `RnC` when privacy findings intersect audits, CAPs, or partner compliance.
- `PCU` coordinates with `TRU` when recovery design or approved-list decisions affect protected data.
- `PCU` coordinates with proposed `AIS` when AI capabilities process personal or otherwise protected information.

Authoritative workflow narratives: [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 5. Candidate Measure Categories

These categories are candidates only. `ORG` does not publish values.

- PITA requests received, in progress, and completed
- PITA cycle time
- Breach reports opened, assessed, and closed
- Partner or business-associate notifications received and overseen
- Contract reviews completed and returned for revision
- Policy reviews completed
- New-capability fiscal or contract packages completed
- Security-office budget actions completed against the office-side calendar

`[LOCAL_CONTEXT: current values, targets, and reporting period for PCU measures]`

## 6. Office-Side Local Context Slots

- `[LOCAL_CONTEXT: PCU headcount, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: PCU supervisor and practitioner assignments]`
- `[LOCAL_CONTEXT: active PITA inventory]`
- `[LOCAL_CONTEXT: breach and partner-notification ledger]`
- `[LOCAL_CONTEXT: policy and contract review queue]`
- `[LOCAL_CONTEXT: security-office budget status]`
- `[LOCAL_CONTEXT: active PCU initiatives, tools, and recent wins]`

## 7. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/DPU_DATA_PROTECTION.md`](DPU_DATA_PROTECTION.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
