---
title: Risk and Compliance Unit Functional Profile
document_id: ORG-UNIT-RNC
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Risk and Compliance Unit (`RnC`)

## 1. Purpose and Mandate

The Risk and Compliance Unit (`RnC`) is the ISO lead contact for IT audits and assessments. It provides compliance oversight of distributed or affiliated partner entities, maintains application risk registers, and monitors Corrective Action Plans (CAPs).

`RnC` verifies CAP evidence. System custodians implement corrective actions. Those duties stay distinct: custodian implementation is not `RnC` verification, and `RnC` verification is not a substitute for custodian implementation.

`RnC` also conducts joint ISSP application assessments with the Technical Recovery Unit (`TRU`).

## 2. Core Functions and Deliverables

- Serve as lead contact for IT audits, assessments, and evidence requests.
- Oversee compliance expectations for distributed or affiliated partner entities.
- Conduct joint ISSP application assessments with `TRU`.
- Maintain application risk registers and residual-risk records.
- Monitor CAPs, collect evidence, and verify whether corrective actions are complete.
- Distinguish custodian implementation status from `RnC` verification status in every CAP record.
- Advise other ISO units when a finding, exception, or partner-compliance issue affects a gate or workflow.

Deliverables include audit coordination packages, partner-compliance oversight records, joint ISSP assessment results, risk-register updates, and CAP verification records.

## 3. Inputs and Outputs

| Direction | Item | Typical counterpart |
| --- | --- | --- |
| Input | Audit or assessment notices and evidence requests | External or internal assessors, `[ROLE-CISO]` |
| Input | ISSP packages and recoverability evidence | `TRU` |
| Input | CAP implementation evidence | `[ROLE-CUSTODIAN]` |
| Input | Privacy, data-authorization, or architecture constraints | `PCU`, `DPU`, `SAE` |
| Output | Coordinated audit responses and evidence packages | Assessors, `[ROLE-CISO]` |
| Output | Application risk-register entries and residual-risk statements | `TRU`, executive leadership |
| Output | CAP verification results, including accepted, rejected, or incomplete evidence | `[ROLE-CUSTODIAN]`, `[ROLE-CISO]` |
| Output | Partner-entity compliance observations | Partner oversight channels, `PCU` |

## 4. Cross-Unit Handoffs

- `RnC` and `TRU` jointly assess ISSP applications and keep recoverability findings aligned with the application risk register.
- `RnC` coordinates audits and verifies CAP evidence from `[ROLE-CUSTODIAN]`. Custodians implement; `RnC` verifies.
- `RnC` supplies compliance input to the new security or AI capability adoption gate.
- `RnC` coordinates with `PCU` when audit or partner findings have privacy, contract, or breach implications.
- `RnC` coordinates with `VMU` and `SOU` when findings depend on vulnerability disposition or detection evidence.
- `RnC` coordinates with proposed `AIS` when assessments include AI systems or AI-enabled controls.

Authoritative workflow narratives: [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 5. Candidate Measure Categories

These categories are candidates only. `ORG` does not publish values.

- Audit and assessment requests received, in progress, and closed
- Evidence-request cycle time
- Joint ISSP assessments completed with `TRU`
- Application risk-register coverage and aging of open risks
- CAP items by implementation status vs. verification status
- CAP evidence rejection or return rate
- Partner-entity compliance reviews completed and overdue

`[LOCAL_CONTEXT: current values, targets, and reporting period for RnC measures]`

## 6. Office-Side Local Context Slots

- `[LOCAL_CONTEXT: RnC headcount, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: RnC supervisor and practitioner assignments]`
- `[LOCAL_CONTEXT: active audits, assessments, and evidence calendars]`
- `[LOCAL_CONTEXT: application risk register extracts]`
- `[LOCAL_CONTEXT: CAP ledger distinguishing custodian implementation from RnC verification]`
- `[LOCAL_CONTEXT: partner-entity compliance inventory]`
- `[LOCAL_CONTEXT: active RnC initiatives, tools, and recent wins]`

## 7. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/TRU_TECHNICAL_RECOVERY.md`](TRU_TECHNICAL_RECOVERY.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
