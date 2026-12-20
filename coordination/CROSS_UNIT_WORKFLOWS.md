---
title: ORG Cross-Unit Workflows
document_id: ORG-COORD-001
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# ORG Cross-Unit Workflows

## 1. Purpose

This document is the authoritative description of the end-to-end workflows that show how the Information Security Office (ISO) operates as one cohesive protective system for `[ORGANIZATION]`.

Unit profiles remain authoritative for each unit's mandate. This document is authoritative for the handoff sequence across units.

## 2. Shared Rules

- Join work by unit ID (`TRU`, `RnC`, `PCU`, `DPU`, `SAE`, `SOU`, `VMU`, proposed `AIS`) and role token.
- `[ROLE-CUSTODIAN]` implements controls, recovery actions, and remediation.
- ISO units assess, advise, monitor, gate, or verify. Verification is not implementation.
- Office-side case records, evidence, and metrics stay in Local Context.
- Proposed `AIS` participates where AI security is in scope, even if the capability is not yet formalized.

## 3. Workflow 1 — Data and Privacy Review Gate

**Path:** `DPU` DUA / SRAT / DAAF → `PCU` PITA → CIO and CISO signatures

**Purpose:** Prevent a project or data use from proceeding until data-use, risk, privacy, and executive authorization conditions are satisfied.

| Step | Owner | Action | Output |
| --- | --- | --- | --- |
| 1 | Project sponsor / `[ROLE-CUSTODIAN]` | Submit proposed data use, sharing request, or project intake | Intake package |
| 2 | `DPU` | Review the DUA | DUA conditions or return |
| 3 | `DPU` | Perform the initial SRAT | Initial risk and threat analysis |
| 4 | `DPU` | Prepare the DAAF and hand privacy assessment to `PCU` | DAAF draft and PITA handoff |
| 5 | `PCU` | Complete the PITA and record privacy conditions | PITA result |
| 6 | `DPU` / `PCU` | Assemble the authorization package | Complete DAAF package |
| 7 | `[ROLE-CIO]` and `[ROLE-CISO]` | Each reviews and signs the DAAF. Hold project work if either signature is missing. | Both signatures recorded or project on hold |
| 8 | `DPU` | Notify the project that work may proceed or must wait | Start authorization or hold notice |

Project work may proceed through this gate only after both signatures are recorded. The CIO represents IT business leadership and the CISO represents information security. `RnC` may later use residual risk from this gate on an application or project risk record.

`[LOCAL_CONTEXT: active DUA, SRAT, PITA, and DAAF cases]`

## 4. Workflow 2 — Application Recoverability and Risk Assurance

**Path:** `TRU` ISSP stewardship and procurement gate ↔ `RnC` risk assessment and risk register

**Purpose:** Keep application recoverability, classification, procurement eligibility, and residual risk aligned.

| Step | Owner | Action | Output |
| --- | --- | --- | --- |
| 1 | `[ROLE-CUSTODIAN]` / project sponsor | Provide application, architecture, and recovery information | Application package |
| 2 | `TRU` | Steward the ISSP, classification, and recovery instructions | ISSP and recoverability record |
| 3 | `TRU` | Apply the approved software/hardware list as an IT procurement gate when acquisition is in scope | Approved-list decision or exception path |
| 4 | `TRU` and `RnC` | Conduct the joint ISSP application assessment | Joint assessment record |
| 5 | `RnC` | Record residual risk on the application risk register | Risk-register entry |
| 6 | `TRU` / `RnC` | Track recoverability gaps and risk follow-up | Open-gap and risk follow-up list |
| 7 | `TRU` | Use tabletop exercises to test recovery assumptions | Exercise results and gaps |

`TRU` owns recoverability stewardship. `RnC` owns risk assessment and risk-register placement. Neither unit silently absorbs the other's duty.

`[LOCAL_CONTEXT: ISSP status, approved-list decisions, and application risk-register extracts]`

## 5. Workflow 3 — Audit and Corrective Action Verification

**Path:** `RnC` audit coordination and evidence verification ↔ system custodians

**Purpose:** Coordinate IT audits and verify CAP evidence while keeping custodian implementation distinct from `RnC` verification.

| Step | Owner | Action | Output |
| --- | --- | --- | --- |
| 1 | Assessor | Issue audit or assessment notice | Audit request |
| 2 | `RnC` | Act as lead contact and coordinate evidence collection | Coordination plan |
| 3 | `[ROLE-CUSTODIAN]` and affected ISO units | Provide requested evidence | Evidence package |
| 4 | `RnC` | Submit coordinated response | Audit response |
| 5 | Assessor | Issue findings | Finding record |
| 6 | `[ROLE-CUSTODIAN]` | Implement corrective actions | Implementation evidence |
| 7 | `RnC` | Verify CAP evidence; accept, reject, or return incomplete evidence | Verification result |
| 8 | `RnC` | Report CAP status with implementation and verification shown separately | CAP status for `[ROLE-CISO]` |

Custodian implementation status and `RnC` verification status are recorded as separate facts. A custodian statement that work is done is not verification.

`[LOCAL_CONTEXT: active audits, findings, and CAP ledger]`

## 6. Workflow 4 — Detection, Containment, and Incident or Breach Escalation

**Path:** `SOU` detection/containment → `PCU` potential privacy breach handling; `SOU` ↔ `VMU` remediation/detection evidence; `SOU` ↔ `SAE` architecture and IAM

**Purpose:** Detect and contain harmful activity, escalate privacy implications, and keep operations aligned with vulnerability and architecture work.

| Step | Owner | Action | Output |
| --- | --- | --- | --- |
| 1 | `SOU` | Monitor SIEM/digital evidence, IAM, and cloud security telemetry | Detection or hunt lead |
| 2 | `SOU` | Investigate and contain | Investigation and containment record |
| 3 | `SOU` | Escalate potential privacy breach indicators to `PCU` | Privacy escalation |
| 4 | `PCU` | Handle organization breach reporting and partner-notification oversight | Breach-handling record |
| 5 | `SOU` and `VMU` | Exchange detection and remediation evidence | Shared exposure and activity picture |
| 6 | `SOU` and `SAE` | Coordinate architecture and IAM issues revealed by operations | Architecture or identity follow-up |
| 7 | `[ROLE-CUSTODIAN]` | Implement containment support, recovery, or remediation actions | Implementation evidence |
| 8 | `SOU` | Evaluate AI-assisted investigation workflows when used | Analyst validation, time, accuracy, and capacity notes |

`SOU` owns detection and containment. `PCU` owns privacy-breach handling. `VMU` and `SAE` remain responsible for their vulnerability and architecture duties.

`[LOCAL_CONTEXT: active investigations, privacy escalations, and containment status]`

## 7. Workflow 5 — Vulnerability Lifecycle and Architecture Hardening

**Path:** `VMU` advisory / applicability / verification ↔ system custodians, `SOU`, and `SAE`

**Purpose:** Move advisories from intake to verified disposition without transferring custodian remediation duties to the ISO.

| Step | Owner | Action | Output |
| --- | --- | --- | --- |
| 1 | `VMU` | Track the advisory | Advisory record |
| 2 | `VMU` | Determine applicability using asset and architecture context | Applicability determination |
| 3 | `VMU` | Request asset-level remediation evidence from `[ROLE-CUSTODIAN]` when applicable | Evidence request |
| 4 | `[ROLE-CUSTODIAN]` | Perform remediation or document non-applicability evidence | Implementation or non-applicability package |
| 5 | `VMU` | Verify closure or documented non-applicability | Verification result |
| 6 | `VMU` | Preserve the historical disposition unless contradictory evidence warrants reopening | Disposition history |
| 7 | `VMU` and `SOU` | Exchange detection evidence that may confirm exposure or exploitation | Detection-informed disposition |
| 8 | `VMU` and `SAE` | Coordinate hardening when architecture change is required | Hardening recommendation |
| 9 | `VMU` | Include AI infrastructure vulnerability review and AI-assisted advisory triage when in scope | AI-related review record |

`[LOCAL_CONTEXT: open advisories, applicability decisions, and verification queue]`

## 8. Workflow 6 — New Security or AI Capability Adoption Gate

**Path:** `SAE` / `AIS` technical feasibility + `PCU` fiscal/contract/privacy + `TRU` approved-list/ISSP/recovery + `RnC` compliance + `SOU` operational readiness

**Purpose:** Adopt a new security or AI capability only after technical, privacy, fiscal, recoverability, compliance, and operational-readiness conditions are addressed.

| Step | Owner | Action | Output |
| --- | --- | --- | --- |
| 1 | Project sponsor | Propose the capability, including any AI security assistant | Proposal |
| 2 | `SAE` | Perform technical feasibility, architecture, identity, and export-control review | Technical feasibility result |
| 3 | Proposed `AIS` | Provide AI security assessment when the capability is AI-related | AI security conditions |
| 4 | `PCU` | Review privacy, contract, and fiscal or budget implications | Privacy, contract, and fiscal result |
| 5 | `TRU` | Review approved-list, ISSP, and recovery implications | Recoverability and procurement-gate result |
| 6 | `RnC` | Review compliance and residual-risk implications | Compliance result |
| 7 | `SOU` | Review operational readiness, monitoring, and investigation support | Operational-readiness result |
| 8 | `DPU` | Complete data-use authorization when protected data is in scope | DAAF path as required |
| 9 | `[ROLE-CISO]` and, for AI leadership matters, `[ROLE-CAIO]` | Record the adoption decision | Adopt, adopt with conditions, or hold |

`[ROLE-CAIO]` wider leadership remit remains in force for AI direction. Technical AI security input comes from `SAE` and proposed `AIS`.

`[LOCAL_CONTEXT: active capability proposals and gate decisions]`

## 9. How the Workflows Fit Together

The six workflows form one protective system:

- Workflow 1 authorizes data use before projects proceed.
- Workflow 2 keeps applications recoverable and risk-visible.
- Workflow 3 turns audit findings into verified corrective action.
- Workflow 4 detects, contains, and escalates incidents and potential breaches.
- Workflow 5 reduces exposure through verified vulnerability disposition and hardening.
- Workflow 6 admits new capabilities only through a multi-unit gate.

Executive deep-dive briefings should present these workflows as a single coordination story. See [`presentations/EXECUTIVE_DEEP_DIVE_GUIDE.md`](../presentations/EXECUTIVE_DEEP_DIVE_GUIDE.md).

## 10. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/TRU_TECHNICAL_RECOVERY.md`](../units/TRU_TECHNICAL_RECOVERY.md)
- [`units/RNC_RISK_AND_COMPLIANCE.md`](../units/RNC_RISK_AND_COMPLIANCE.md)
- [`units/PCU_PRIVACY_COORDINATION.md`](../units/PCU_PRIVACY_COORDINATION.md)
- [`units/DPU_DATA_PROTECTION.md`](../units/DPU_DATA_PROTECTION.md)
- [`units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md`](../units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md)
- [`units/SOU_SECURITY_OPERATIONS.md`](../units/SOU_SECURITY_OPERATIONS.md)
- [`units/VMU_VULNERABILITY_MANAGEMENT.md`](../units/VMU_VULNERABILITY_MANAGEMENT.md)
- [`units/AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md`](../units/AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md)
