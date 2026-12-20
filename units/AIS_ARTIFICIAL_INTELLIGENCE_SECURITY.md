---
title: Artificial Intelligence Security Unit Functional Profile
document_id: ORG-UNIT-AIS
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Artificial Intelligence Security Unit (`AIS`) — Proposed

## 1. Purpose and Mandate

The Artificial Intelligence Security Unit (`AIS`) is a **proposed** emerging capability. It would provide specialized technical AI security for `[ORGANIZATION]`.

`[ROLE-CAIO]` retains a wider AI leadership remit that extends beyond this technical unit. `AIS`, if established, would supply technical AI security depth and coordinate with `[ROLE-CAIO]`, `[ROLE-CISO]`, and the existing ISO units.

This profile does not assert that `AIS` is currently formalized. Formalization is the generic structural option `OPT-FORMALIZE` in [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md).

## 2. Core Functions and Deliverables

Proposed `AIS` functions:

- AI architecture security
- AI security assessments
- AI threat management
- AI data protection, in coordination with `DPU` and `PCU`
- AI discovery and monitoring, in coordination with `SOU`
- AI platform security, in coordination with `SAE`
- AI control validation
- AI lifecycle security
- Agent safeguards, including identity, permissions, and human oversight
- Defensive AI security research

Deliverables would include AI architecture reviews, assessment records, threat notes, control-validation results, agent-safeguard requirements, and defensive-research findings suitable for office-side handling.

## 3. Inputs and Outputs

| Direction | Item | Typical counterpart |
| --- | --- | --- |
| Input | Enterprise AI direction and governance priorities | `[ROLE-CAIO]`, `[ROLE-CISO]` |
| Input | Proposed AI capabilities and assistants | Project sponsors, `SAE`, `PCU` |
| Input | Data-use and privacy constraints | `DPU`, `PCU` |
| Input | Monitoring, vulnerability, and architecture context | `SOU`, `VMU`, `SAE` |
| Output | AI security assessments and architecture conditions | Adoption gate, `SAE`, project sponsors |
| Output | Agent safeguard requirements | `SAE`, `SOU`, `[ROLE-CUSTODIAN]` |
| Output | AI threat and monitoring recommendations | `SOU`, `VMU` |
| Output | AI data-protection conditions | `DPU`, `PCU` |

## 4. Cross-Unit Handoffs

- `AIS` and `SAE` share technical feasibility for AI capabilities; `SAE` remains the enterprise architecture authority unless office-side leadership records a different split.
- `AIS` and `SOU` coordinate AI discovery, monitoring, and AI-assisted investigation safeguards.
- `AIS` and `VMU` coordinate AI infrastructure vulnerability review and AI-assisted advisory triage.
- `AIS` and `DPU` coordinate AI data protection and agent access to protected data.
- `AIS` and `PCU` coordinate privacy, contract, and fiscal implications of AI capabilities.
- `AIS` and `RnC` coordinate assessment evidence for AI systems.
- `AIS` and `TRU` coordinate recoverability and approved-list implications of AI platforms.
- `[ROLE-CAIO]` remains the wider AI leadership authority; `AIS` does not absorb that enterprise remit.

Authoritative workflow narratives: [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 5. Candidate Measure Categories

These categories are candidates only. `ORG` does not publish values. They apply if `AIS` is established or if equivalent work is tracked elsewhere.

- AI security assessments requested and completed
- AI architecture reviews completed
- Agent-safeguard reviews covering identity, permissions, and human oversight
- AI control validations completed
- AI discovery and monitoring coverage
- AI infrastructure findings coordinated with `VMU`
- Defensive research items opened and transitioned to operational units

`[LOCAL_CONTEXT: current values, targets, and reporting period for AIS or equivalent AI security measures]`

## 6. Office-Side Local Context Slots

- `[LOCAL_CONTEXT: whether AIS is informal, proposed, piloted, or formally established]`
- `[LOCAL_CONTEXT: AIS or equivalent AI security headcount, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: AIS supervisor and practitioner assignments]`
- `[LOCAL_CONTEXT: relationship of AIS work to ROLE-CAIO leadership]`
- `[LOCAL_CONTEXT: in-scope AI systems, agents, and platforms]`
- `[LOCAL_CONTEXT: active AIS initiatives, tools, and recent wins]`

## 7. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md`](SAE_SECURITY_ARCHITECTURE_ENGINEERING.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
