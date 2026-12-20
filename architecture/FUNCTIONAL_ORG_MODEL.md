---
title: ORG Functional Organization Model
document_id: ORG-ARCH-001
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# ORG Functional Organization Model

## 1. Purpose

This document is the authoritative functional model of the Information Security Office (ISO) for `[ORGANIZATION]`. It describes how executive leadership, two operating pillars, and a proposed emerging capability coordinate to protect the enterprise.

The model is organized by function, purpose, and cross-unit coordination. Actual staffing ledgers, incumbents, vacancies, and selected structural decisions stay office-side.

## 2. Design Principles

- Organize by protective function rather than by local titles or product names.
- Keep executive accountability visible for security and for the wider AI leadership remit.
- Separate administrative assurance work from technical architecture, operations, and vulnerability work, while requiring explicit handoffs.
- Treat system custodians as implementers. ISO units assess, advise, monitor, verify, or gate; they do not silently absorb custodian duties.
- Model current and proposed structures as generic architectural options until office-side leadership records a decision.

## 3. Role Tokens

| Token | Functional meaning |
| --- | --- |
| `[ROLE-CISO]` | Accountable executive for the ISO and enterprise information security |
| `[ROLE-CIO]` | Chief Information Officer and IT business approver for the DAAF |
| `[ROLE-CAIO]` | Chief AI Officer; wider leadership remit extends beyond the technical AI unit |
| `[ROLE-PILLAR-LEAD]` | Optional pillar-level manager between executive leadership and unit supervisors |
| `[ROLE-UNIT-SUPERVISOR]` | Supervisor of a functional unit |
| `[ROLE-SPECIALIST]` | Specialist practitioner within a unit |
| `[ROLE-ANALYST]` | Analyst practitioner within a unit |
| `[ROLE-CUSTODIAN]` | System custodian who implements controls, recovery actions, or remediation |

Named people, classifications, and reporting assignments belong only in office-side Local Context.

## 4. Executive Leadership

`[ROLE-CISO]` leads the ISO, sets protective priorities, and is the executive owner of this public framework.

`[ROLE-CAIO]` holds a wider AI leadership remit that extends beyond any single technical AI unit. That remit includes enterprise AI direction, governance alignment, and coordination with security. Technical AI security work, when established, is modeled under the proposed `AIS` capability and still coordinates with `[ROLE-CAIO]`.

An optional pillar-level management layer may place a `[ROLE-PILLAR-LEAD]` over the Administrative Security Pillar, the Technical Security Pillar, or both. That layer is a structural option, not a required current-state fact.

`[LOCAL_CONTEXT: executive incumbents, acting assignments, and current reporting lines]`

## 5. Administrative Security Pillar

The Administrative Security Pillar covers recoverability, risk and compliance, privacy, and data-protection authorization.

| Unit ID | Unit | Primary mandate |
| --- | --- | --- |
| `TRU` | Technical Recovery Unit | Enterprise application recoverability, ISSP stewardship, classifications, recovery instructions, tabletop exercises, and the approved software/hardware procurement gate |
| `RnC` | Risk and Compliance Unit | IT audit and assessment lead contact, partner-entity compliance oversight, application risk registers, and CAP evidence verification |
| `PCU` | Privacy Coordination Unit | PITAs, breach reporting and partner-notification oversight, security and privacy policy, contract review, and security-office budgeting |
| `DPU` | Data Protection Unit | DUA review, initial SRAT, PITA handoff to `PCU`, and DAAF management requiring both `[ROLE-CIO]` and `[ROLE-CISO]` signatures |

Unit profiles:

- [`units/TRU_TECHNICAL_RECOVERY.md`](../units/TRU_TECHNICAL_RECOVERY.md)
- [`units/RNC_RISK_AND_COMPLIANCE.md`](../units/RNC_RISK_AND_COMPLIANCE.md)
- [`units/PCU_PRIVACY_COORDINATION.md`](../units/PCU_PRIVACY_COORDINATION.md)
- [`units/DPU_DATA_PROTECTION.md`](../units/DPU_DATA_PROTECTION.md)

## 6. Technical Security Pillar

The Technical Security Pillar covers architecture and engineering, security operations, and vulnerability management.

| Unit ID | Unit | Primary mandate |
| --- | --- | --- |
| `SAE` | Security Architecture and Engineering Unit | Enterprise security architecture, integration and capacity requirements, technical alternatives, feasibility reviews, export controls, reporting infrastructure, and identity/conditional access reviews |
| `SOU` | Security Operations Unit | Continuous monitoring, detection, threat hunting, investigation, and containment across SIEM/digital evidence, IAM monitoring, and cloud security telemetry |
| `VMU` | Vulnerability Management Unit | Advisory tracking, applicability determination, custodian remediation-evidence collection, closure or non-applicability verification, and AI-related vulnerability review |

Unit profiles:

- [`units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md`](../units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md)
- [`units/SOU_SECURITY_OPERATIONS.md`](../units/SOU_SECURITY_OPERATIONS.md)
- [`units/VMU_VULNERABILITY_MANAGEMENT.md`](../units/VMU_VULNERABILITY_MANAGEMENT.md)

## 7. Proposed Emerging Capability: AIS

`AIS` (Artificial Intelligence Security) is a proposed emerging capability. It would provide specialized technical AI security covering architecture, assessments, threat management, data protection, discovery and monitoring, platform security, control validation, lifecycle security, agent safeguards, and defensive research.

`AIS` is modeled as proposed. It is not asserted as a currently formalized unit. Coordination with `[ROLE-CAIO]`, `SAE`, `SOU`, `VMU`, `DPU`, `PCU`, and `RnC` is part of the proposed design.

Profile: [`units/AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md`](../units/AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md)

`[LOCAL_CONTEXT: whether AIS is informal, proposed, piloted, or formally established]`

## 8. Functional Coordination Diagram

```mermaid
flowchart TB
  subgraph EXEC["Executive Leadership"]
    CIO["[ROLE-CIO]"]
    CISO["[ROLE-CISO]"]
    CAIO["[ROLE-CAIO]"]
    PLEAD["Optional [ROLE-PILLAR-LEAD]"]
  end

  subgraph ADMIN["Administrative Security Pillar"]
    TRU["TRU Technical Recovery"]
    RNC["RnC Risk and Compliance"]
    PCU["PCU Privacy Coordination"]
    DPU["DPU Data Protection"]
  end

  subgraph TECH["Technical Security Pillar"]
    SAE["SAE Security Architecture and Engineering"]
    SOU["SOU Security Operations"]
    VMU["VMU Vulnerability Management"]
  end

  AIS["AIS Artificial Intelligence Security - Proposed"]
  CUST["[ROLE-CUSTODIAN] System Custodians"]

  CISO --> PLEAD
  CAIO -.-> AIS
  PLEAD --> ADMIN
  PLEAD --> TECH

  DPU -->|"DUA / SRAT / DAAF"| PCU
  PCU -->|"DAAF approval package"| CIO
  PCU -->|"DAAF approval package"| CISO
  TRU <-->|"ISSP stewardship and joint assessment"| RNC
  RNC <-->|"audit coordination and CAP verification"| CUST
  SOU -->|"potential privacy breach"| PCU
  SOU <-->|"detection and remediation evidence"| VMU
  SOU <-->|"architecture and IAM"| SAE
  VMU <-->|"applicability and remediation evidence"| CUST
  VMU <-->|"hardening and architecture"| SAE
  SAE <-->|"feasibility and operational readiness"| SOU
  SAE <-->|"AI technical security"| AIS
  TRU -->|"approved list / ISSP / recovery"| SAE
  PCU -->|"privacy, contract, fiscal gate"| SAE
  RNC -->|"compliance gate"| SAE
```

Primary coordination links:

1. `DPU` to `PCU` for data-use, initial risk, and privacy assessment handoff, then both CIO and CISO signatures before project work proceeds.
2. `TRU` with `RnC` for ISSP stewardship, joint application assessment, and risk-register alignment.
3. `RnC` with `[ROLE-CUSTODIAN]` for audit coordination and CAP evidence verification.
4. `SOU` to `PCU` for potential privacy-breach handling; `SOU` with `VMU` and `SAE` for detection, remediation, architecture, and IAM.
5. `VMU` with `[ROLE-CUSTODIAN]`, `SOU`, and `SAE` for advisory applicability, remediation evidence, and hardening.
6. `SAE` and proposed `AIS` with `PCU`, `TRU`, `RnC`, and `SOU` for new security or AI capability adoption.

The authoritative workflow narratives are in [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 9. Generic Structural Options

Current vs. proposed structure is modeled as a set of generic architectural options. This public document does not record which option is in force.

| Option ID | Option | What it changes | What stays office-side |
| --- | --- | --- | --- |
| OPT-FORMALIZE | Formalize an informal unit | Converts an informal or proposed capability, such as `AIS`, into a named functional unit with a published mandate | Whether the unit currently exists, who leads it, and staffing |
| OPT-PILLAR-LEAD | Add a pillar-level management layer | Inserts `[ROLE-PILLAR-LEAD]` between executive leadership and unit supervisors | Whether the layer exists, span of control, and incumbents |
| OPT-REALIGN-TECH | Realign technical roles from `DPU` to `SAE` | Moves technical architecture or SIEM engineering alignment from `DPU` toward `SAE` | Which duties currently sit in `DPU`, which people would move, and timing |
| OPT-KEEP-CURRENT | Retain the current functional grouping | Leaves unit boundaries as currently practiced | The current grouping itself, if it would identify local structure beyond this generic model |

Office-side leadership records the selected option, decision date, and staffing effects in Local Context. This model remains the public map of functions and handoffs.

`[LOCAL_CONTEXT: selected structural option, decision status, and staffing ledger]`

## 10. System Custodians

`[ROLE-CUSTODIAN]` represents the system owners and operators who implement recovery actions, privacy or security controls, and vulnerability remediation. ISO units coordinate with custodians. They do not replace custodian implementation duties.

`RnC` verifies CAP evidence. `VMU` verifies closure or documented non-applicability. Custodians perform the underlying implementation or remediation.

## 11. Office-Side Slots

- `[LOCAL_CONTEXT: current pillar and unit roster]`
- `[LOCAL_CONTEXT: headcounts, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: informal vs. formal status of each unit]`
- `[LOCAL_CONTEXT: selected structural options and decision records]`
- `[LOCAL_CONTEXT: named tools mapped to generic capability categories]`

## 12. Related Documents

- [`README.md`](../README.md)
- [`governance/COG_ADOPTION_PROFILE.md`](../governance/COG_ADOPTION_PROFILE.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
- [`DOCUMENT_CATALOG.md`](../DOCUMENT_CATALOG.md)
