---
title: Technical Recovery Unit Functional Profile
document_id: ORG-UNIT-TRU
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Technical Recovery Unit (`TRU`)

## 1. Purpose and Mandate

The Technical Recovery Unit (`TRU`) maintains enterprise application recoverability for `[ORGANIZATION]`. It stewards Information System Security Plans (ISSPs), application classifications, and recovery instructions so critical systems can be restored in a controlled, evidenced way.

`TRU` also maintains approved software and hardware lists that act as an IT procurement gate, and it conducts joint ISSP assessments with the Risk and Compliance Unit (`RnC`).

## 2. Core Functions and Deliverables

- Steward ISSPs for in-scope applications and keep recovery content current.
- Classify applications according to the office-side classification scheme.
- Maintain recovery instructions and supporting recoverability evidence.
- Plan and facilitate tabletop exercises that test recovery assumptions.
- Maintain approved software and hardware lists used as an IT procurement gate.
- Conduct joint ISSP application assessments with `RnC`.
- Advise project teams when a proposed acquisition or system change affects recoverability, classification, or approved-list status.

Deliverables include ISSP packages, classification records, recovery instructions, tabletop after-action notes, approved-list updates, and joint assessment records.

## 3. Inputs and Outputs

| Direction | Item | Typical counterpart |
| --- | --- | --- |
| Input | Application inventory, architecture notes, and recovery dependencies | `[ROLE-CUSTODIAN]`, `SAE` |
| Input | Risk findings and assessment requests | `RnC` |
| Input | New capability or acquisition proposals | `SAE`, `PCU`, project sponsors |
| Input | Privacy or data-authorization constraints that affect recovery design | `PCU`, `DPU` |
| Output | ISSP, classification, and recovery instruction packages | `[ROLE-CUSTODIAN]`, `RnC`, executive leadership |
| Output | Approved-list decisions used as a procurement gate | Procurement partners, `SAE`, project sponsors |
| Output | Tabletop results and recoverability gaps | `RnC`, `SOU`, `[ROLE-CISO]` |
| Output | Joint ISSP assessment results | `RnC` |

## 4. Cross-Unit Handoffs

- `TRU` and `RnC` jointly assess ISSP applications. `TRU` stewards recoverability content; `RnC` places residual risk on the application risk register and tracks follow-up.
- `TRU` supplies approved-list, ISSP, and recovery readiness input to the new security or AI capability adoption gate with `SAE`, `PCU`, `RnC`, and `SOU`.
- `TRU` coordinates with `SAE` when recovery architecture, integration, or platform constraints affect restorability.
- `TRU` coordinates with `SOU` when exercises or incidents reveal detection, containment, or restoration gaps.
- `TRU` receives data-handling constraints from `DPU` and `PCU` when recovery copies, backups, or alternate processing involve protected data.

Authoritative workflow narratives: [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 5. Candidate Measure Categories

These categories are candidates only. `ORG` does not publish values.

- ISSP coverage and currency
- Application classification completeness
- Recovery-instruction completeness and test evidence
- Tabletop exercise completion and identified gaps
- Approved-list request volume, cycle time, and exception rate
- Joint ISSP assessment completion with `RnC`
- Recoverability gaps aged by severity or mission impact

`[LOCAL_CONTEXT: current values, targets, and reporting period for TRU measures]`

## 6. Office-Side Local Context Slots

- `[LOCAL_CONTEXT: TRU headcount, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: TRU supervisor and practitioner assignments]`
- `[LOCAL_CONTEXT: in-scope application inventory and classification counts]`
- `[LOCAL_CONTEXT: ISSP status ledger]`
- `[LOCAL_CONTEXT: approved software and hardware lists]`
- `[LOCAL_CONTEXT: tabletop calendar, results, and open recovery gaps]`
- `[LOCAL_CONTEXT: active TRU initiatives, tools, and recent wins]`

## 7. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/RNC_RISK_AND_COMPLIANCE.md`](RNC_RISK_AND_COMPLIANCE.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
