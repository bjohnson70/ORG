---
title: Data Protection Unit Functional Profile
document_id: ORG-UNIT-DPU
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Data Protection Unit (`DPU`)

## 1. Purpose and Mandate

The Data Protection Unit (`DPU`) governs data-use authorization for `[ORGANIZATION]`. It reviews Data Use Agreements (DUAs), performs the initial Security Risk and Threat Analysis (SRAT), hands privacy assessment work to `PCU`, and manages the Data Assessment and Authorization Form (DAAF).

Both the Chief Information Officer (`[ROLE-CIO]`) and the Chief Information Security Officer (`[ROLE-CISO]`) must sign the DAAF before project work can proceed. The CIO represents IT business leadership and the CISO represents information security.

An optional structural boundary exists: technical architecture or SIEM engineering functions may align with `SAE` rather than remain inside `DPU`. That realignment is a generic architectural option. Current placement stays office-side.

## 2. Core Functions and Deliverables

- Review DUAs for permitted use, sharing conditions, and protection obligations.
- Perform the initial SRAT for proposed data uses or projects.
- Hand PITA work to `PCU` when privacy assessment is required.
- Manage the DAAF package through completeness, conditions, and executive sign-off.
- Prevent project start when required DAAF authorization is absent.
- Coordinate with `SAE` when data-protection architecture or telemetry engineering questions arise.
- Coordinate with proposed `AIS` when a data use involves AI training, inference, or agent access.

Deliverables include DUA review notes, initial SRAT records, PITA handoff packages, and DAAF authorization records.

## 3. Inputs and Outputs

| Direction | Item | Typical counterpart |
| --- | --- | --- |
| Input | Proposed data use, sharing request, or project intake | Project sponsors, `[ROLE-CUSTODIAN]` |
| Input | DUA drafts and partner data-sharing terms | `PCU`, contract partners |
| Input | Architecture or telemetry questions | `SAE`, `SOU` |
| Output | DUA review result and conditions | `PCU`, project sponsors |
| Output | Initial SRAT | `PCU`, `RnC`, project sponsors |
| Output | PITA handoff | `PCU` |
| Output | DAAF package for executive sign-off | `[ROLE-CIO]` and `[ROLE-CISO]` (both required) |
| Output | Authorization or hold decision communicated to the project | Project sponsors, `[ROLE-CUSTODIAN]` |

## 4. Cross-Unit Handoffs

- `DPU` starts the data and privacy review gate: DUA, SRAT, and DAAF preparation, then handoff to `PCU` for PITA, then both CIO and CISO signatures before project work proceeds.
- `DPU` coordinates with `PCU` on privacy conditions, contract terms, and any later breach implications of an authorized data use.
- `DPU` coordinates with `RnC` when residual data-use risk belongs on an application or project risk record.
- `DPU` coordinates with `SAE` on technical architecture, export controls, and any optional realignment of SIEM engineering work.
- `DPU` coordinates with `TRU` when authorized data stores affect recovery copies or classifications.
- `DPU` coordinates with proposed `AIS` on AI data protection and agent access to protected data.

Authoritative workflow narratives: [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 5. Candidate Measure Categories

These categories are candidates only. `ORG` does not publish values.

- DUA reviews received, in progress, and completed
- Initial SRAT completion and cycle time
- PITA handoffs issued to `PCU`
- DAAF packages awaiting executive sign-off
- Projects held for missing DAAF authorization
- DAAF conditions issued and later confirmed
- Data-use requests involving AI systems

`[LOCAL_CONTEXT: current values, targets, and reporting period for DPU measures]`

## 6. Office-Side Local Context Slots

- `[LOCAL_CONTEXT: DPU headcount, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: DPU supervisor and practitioner assignments]`
- `[LOCAL_CONTEXT: active DUA, SRAT, and DAAF inventory]`
- `[LOCAL_CONTEXT: executive sign-off path and pending authorizations]`
- `[LOCAL_CONTEXT: whether technical architecture or SIEM engineering currently sits in DPU or SAE]`
- `[LOCAL_CONTEXT: active DPU initiatives, tools, and recent wins]`

## 7. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/PCU_PRIVACY_COORDINATION.md`](PCU_PRIVACY_COORDINATION.md)
- [`units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md`](SAE_SECURITY_ARCHITECTURE_ENGINEERING.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
