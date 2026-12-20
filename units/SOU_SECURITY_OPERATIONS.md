---
title: Security Operations Unit Functional Profile
document_id: ORG-UNIT-SOU
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Security Operations Unit (`SOU`)

## 1. Purpose and Mandate

The Security Operations Unit (`SOU`) provides continuous security monitoring, detection, threat hunting, investigation, and containment for `[ORGANIZATION]`. Coverage includes SIEM and digital evidence, IAM monitoring, and cloud security telemetry.

`SOU` also evaluates AI-assisted investigation workflows, measuring analyst validation, investigation time, accuracy, and capacity. Evaluation results stay office-side.

## 2. Core Functions and Deliverables

- Monitor SIEM, IAM, and cloud security telemetry for suspicious activity.
- Detect, triage, hunt, investigate, and contain security events.
- Preserve and use digital evidence needed for investigation and later verification.
- Escalate potential privacy breaches to `PCU`.
- Exchange detection and remediation evidence with `VMU`.
- Coordinate architecture and IAM issues with `SAE`.
- Evaluate AI-assisted investigation workflows for analyst validation, investigation time, accuracy, and capacity.
- Support operational-readiness review for new security or AI capabilities.

Deliverables include detection and investigation records, containment actions, escalation notices to `PCU`, evidence packages for `VMU` or `RnC`, and AI-assisted workflow evaluation notes.

## 3. Inputs and Outputs

| Direction | Item | Typical counterpart |
| --- | --- | --- |
| Input | Telemetry from SIEM, IAM monitoring, and cloud security telemetry | `[ROLE-CUSTODIAN]`, `SAE` |
| Input | Vulnerability and exposure context | `VMU` |
| Input | Architecture or identity changes | `SAE` |
| Input | AI investigation-assistant proposals | `SAE`, proposed `AIS` |
| Output | Investigation and containment records | `[ROLE-CISO]`, `[ROLE-CUSTODIAN]` |
| Output | Potential privacy-breach escalations | `PCU` |
| Output | Detection evidence related to vulnerabilities | `VMU` |
| Output | Operational-readiness findings | Adoption gate, `SAE` |
| Output | AI-assisted investigation evaluation results | `[ROLE-CISO]`, `SAE`, proposed `AIS` |

## 4. Cross-Unit Handoffs

- `SOU` detects and contains; `PCU` handles potential privacy-breach reporting and partner-notification oversight.
- `SOU` and `VMU` exchange remediation and detection evidence so exposure and observed activity stay aligned.
- `SOU` and `SAE` coordinate architecture and IAM so monitoring and conditional access remain effective.
- `SOU` supplies operational-readiness input to the new security or AI capability adoption gate.
- `SOU` coordinates with `TRU` when incidents or exercises reveal recovery gaps.
- `SOU` coordinates with `RnC` when investigations produce audit or CAP evidence needs.
- `SOU` coordinates with proposed `AIS` on AI-system monitoring and AI-assisted investigation safeguards.

Authoritative workflow narratives: [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md).

## 5. Candidate Measure Categories

These categories are candidates only. `ORG` does not publish values.

- Alert volume, triage volume, and aging
- Detection-to-investigation and investigation-to-containment cycle time
- Hunt campaigns completed
- Escalations to `PCU` for potential privacy breach
- Evidence exchanges with `VMU`
- IAM or cloud-telemetry coverage gaps
- AI-assisted investigation: analyst validation rate, investigation time, accuracy, and capacity
- Operational-readiness reviews completed for new capabilities

`[LOCAL_CONTEXT: current values, targets, and reporting period for SOU measures]`

## 6. Office-Side Local Context Slots

- `[LOCAL_CONTEXT: SOU headcount, vacancies, and recruitment status]`
- `[LOCAL_CONTEXT: SOU supervisor and practitioner assignments]`
- `[LOCAL_CONTEXT: monitoring coverage across SIEM, IAM, and cloud telemetry]`
- `[LOCAL_CONTEXT: active investigations and containment status]`
- `[LOCAL_CONTEXT: AI-assisted investigation evaluation results]`
- `[LOCAL_CONTEXT: active SOU initiatives, tools, and recent wins]`

## 7. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`units/VMU_VULNERABILITY_MANAGEMENT.md`](VMU_VULNERABILITY_MANAGEMENT.md)
- [`units/PCU_PRIVACY_COORDINATION.md`](PCU_PRIVACY_COORDINATION.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
