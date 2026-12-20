---
title: Security Architecture and Engineering Unit Functional Profile
document_id: ORG-UNIT-SAE
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Security Architecture and Engineering Unit (`SAE`)

## 1. Purpose and Mandate

The Security Architecture and Engineering Unit (`SAE`) defines and assesses enterprise security architecture for `[ORGANIZATION]`. It sets integration and capacity requirements, evaluates technical alternatives and configurations, and reviews technical feasibility for new capabilities, including AI security assistants.

`SAE` also covers governance and export controls, securing of reporting infrastructure, and identity/conditional access reviews.

## 2. Core Functions and Deliverables

- Maintain enterprise security architecture patterns and integration requirements.
- Assess capacity and technical alternatives for security capabilities.
- Review configurations against architecture and control expectations.
- Perform technical feasibility reviews for new capabilities, including AI security assistants.
- Define and assess governance and export controls, including DLP/Governance Export Controls.
- Secure reporting infrastructure used for security visibility and decision support.
- Review identity and conditional access designs.
- Advise `SOU`, `VMU`, `TRU`, and proposed `AIS` on architecture constraints and hardening options.
- Accept optional realignment of technical architecture or SIEM engineering work from `DPU` when that structural option is selected office-side.

Deliverables include architecture decisions, feasibility reviews, configuration assessments, identity/conditional access review notes, export-control assessments, and reporting-infrastructure security requirements.

## 3. Inputs and Outputs

| Direction | Item | Typical counterpart |
| --- | --- | --- |
| Input | New capability or AI-assistant proposals | Project sponsors, `PCU`, proposed `AIS` |
| Input | Detection, telemetry, or identity gaps | `SOU` |
| Input | Vulnerability hardening needs | `VMU` |
| Input | Recoverability or approved-list constraints | `TRU` |
| Input | Data-protection architecture questions | `DPU` |
| Output | Feasibility and configuration assessments | Project sponsors, `[ROLE-CISO]`, adoption gate |
| Output | Architecture and integration requirements | `SOU`, `[ROLE-CUSTODIAN]`, proposed `AIS` |
| Output | Identity/conditional access review results | `SOU`, `[ROLE-CUSTODIAN]` |
| Output | Export-control and reporting-infrastructure requirements | `PCU`, `SOU`, `[ROLE-CUSTODIAN]` |

## 4. Cross-Unit Handoffs

- `SAE` leads technical feasibility for the new security or AI capability adoption gate, with `PCU`, `TRU`, `RnC`, `SOU`, and proposed `AIS`.
- `SAE` and `SOU` coordinate architecture, telemetry, and IAM so detections remain operable.
- `SAE` and `VMU` coordinate hardening when vulnerability dispositions require architecture change.
- `SAE` and `TRU` coordinate when architecture or approved-list decisions affect recoverability.
- `SAE` and `DPU` coordinate data-protection architecture and any optional SIEM-engineering realignment.
- `SAE` and proposed `AIS` coordinate AI architecture, platform security, and control validation.

Authoritative workflow narratives: [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 5. Candidate Measure Categories

These categories are candidates only. `ORG` does not publish values.

- Feasibility reviews requested, in progress, and completed
- Configuration assessments completed
- Identity/conditional access reviews completed
- Export-control assessments completed
- Architecture exceptions opened and closed
- New-capability technical gate decisions issued
- Reporting-infrastructure security reviews completed

`[LOCAL_CONTEXT: current values, targets, and reporting period for SAE measures]`

## 6. Office-Side Local Context Slots

- `[LOCAL_CONTEXT: SAE headcount, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: SAE supervisor and practitioner assignments]`
- `[LOCAL_CONTEXT: current architecture standards and exception ledger]`
- `[LOCAL_CONTEXT: identity/conditional access review queue]`
- `[LOCAL_CONTEXT: named platforms mapped to SIEM, IAM, cloud telemetry, export control, and AI assistant capabilities]`
- `[LOCAL_CONTEXT: active SAE initiatives, tools, and recent wins]`

## 7. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/SOU_SECURITY_OPERATIONS.md`](SOU_SECURITY_OPERATIONS.md)
- [`units/AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md`](AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
