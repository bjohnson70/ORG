# ORG

`ORG` is a public strategic framework for framing Information Security Office (ISO) planning and showing how functional units coordinate to protect `[ORGANIZATION]`.

The repository models the ISO by functionality, purpose, and cross-unit coordination. It is written so an AI assistant in an approved work environment (for example, work Copilot) can read this public structure and combine it with sensitive, organization-specific information that stays strictly office-side.

## Purpose

`ORG` exists to:

- Describe how an ISO is organized by function rather than by local titles, headcounts, or product names.
- Show how Administrative Security, Technical Security, executive leadership, and a proposed Artificial Intelligence Security capability operate as one protective system.
- Give unit leads, executives, and work-AI assistants a shared map of mandates, handoffs, and coordination workflows.
- Keep every sensitive operational fact outside this public repository.

## Public Framework vs. Office-Side Local Context

This repository is the **public framework**. It contains generic unit mandates, role tokens, coordination workflows, candidate measure categories, and clearly labeled `[LOCAL_CONTEXT: ...]` slots.

Office-side material is **Local Context**. It stays in approved internal systems and is never committed here. Local Context includes real headcounts, vacancies, recruitment status, named people, organization-specific tools, metrics, incidents, contracts, audit findings, and any other operational detail that would identify or expose `[ORGANIZATION]`.

Pair the two sources only inside an approved work AI environment:

1. Load this public `ORG` structure as the functional model.
2. Load office-side Local Context that was prepared with [`templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md`](templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md).
3. Ask the assistant to merge the two, using public unit IDs and role tokens as the join keys.
4. Keep generated briefings, staffing ledgers, and operational metrics in the approved office-side environment.

A filled Local Context file, a staffing ledger, or any other sensitive operational record must never be committed to `ORG`.

The governance rules for this boundary, including a pre-commit sanitization checklist, live in [`governance/COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md).

## What This Repository Is Not

`ORG` is a public functional model. It does not publish:

- Real organization, agency, partner, facility, or regional names
- Personal names or named incumbents
- Civil-service classifications, budget codes, or policy-control identifiers
- Real headcounts, vacancies, recruitment statuses, transfers, or application volumes
- Named internal vendor or product stacks
- Incident details, audit findings, or other protected operational records

Where those facts are needed for planning, the documents provide `[LOCAL_CONTEXT: ...]` slots for office-side completion.

## Functional Model at a Glance

| Layer | Components |
| --- | --- |
| Executive Leadership | `[ROLE-CIO]`, `[ROLE-CISO]`, `[ROLE-CAIO]`; optional `[ROLE-PILLAR-LEAD]` management layer |
| Administrative Security Pillar | `TRU`, `RnC`, `PCU`, `DPU` |
| Technical Security Pillar | `SAE`, `SOU`, `VMU` |
| Proposed Emerging Capability | `AIS` (Artificial Intelligence Security) |

The authoritative model, including the coordination diagram and generic structural options, is [`architecture/FUNCTIONAL_ORG_MODEL.md`](architecture/FUNCTIONAL_ORG_MODEL.md). End-to-end workflows are in [`coordination/CROSS_UNIT_WORKFLOWS.md`](coordination/CROSS_UNIT_WORKFLOWS.md).

## Quick Navigation

| Area | Path | What you will find |
| --- | --- | --- |
| Repository entry | [`README.md`](README.md) | Purpose, public vs. office-side boundary, and navigation |
| Controlled-document inventory | [`DOCUMENT_CATALOG.md`](DOCUMENT_CATALOG.md) | Every controlled document with ID, path, purpose, and status |
| Governance | [`governance/COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md) | `ORG` adoption rules, anonymity boundary, and sanitization checklist |
| Architecture | [`architecture/FUNCTIONAL_ORG_MODEL.md`](architecture/FUNCTIONAL_ORG_MODEL.md) | Two-pillar model, executive roles, proposed `AIS`, and structural options |
| Technical Recovery | [`units/TRU_TECHNICAL_RECOVERY.md`](units/TRU_TECHNICAL_RECOVERY.md) | Recoverability, ISSPs, classifications, and the procurement gate |
| Risk and Compliance | [`units/RNC_RISK_AND_COMPLIANCE.md`](units/RNC_RISK_AND_COMPLIANCE.md) | Audits, partner compliance, risk registers, and CAP verification |
| Privacy Coordination | [`units/PCU_PRIVACY_COORDINATION.md`](units/PCU_PRIVACY_COORDINATION.md) | PITAs, breach oversight, policy, contracts, and security budgeting |
| Data Protection | [`units/DPU_DATA_PROTECTION.md`](units/DPU_DATA_PROTECTION.md) | DUA review, SRAT, PITA handoff, and DAAF authorization |
| Security Architecture and Engineering | [`units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md`](units/SAE_SECURITY_ARCHITECTURE_ENGINEERING.md) | Architecture, feasibility, identity, and export controls |
| Security Operations | [`units/SOU_SECURITY_OPERATIONS.md`](units/SOU_SECURITY_OPERATIONS.md) | Monitoring, detection, hunting, investigation, and containment |
| Vulnerability Management | [`units/VMU_VULNERABILITY_MANAGEMENT.md`](units/VMU_VULNERABILITY_MANAGEMENT.md) | Advisory lifecycle, applicability, and remediation evidence |
| Artificial Intelligence Security (Proposed) | [`units/AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md`](units/AIS_ARTIFICIAL_INTELLIGENCE_SECURITY.md) | Proposed AI security mandate and lifecycle controls |
| Cross-unit workflows | [`coordination/CROSS_UNIT_WORKFLOWS.md`](coordination/CROSS_UNIT_WORKFLOWS.md) | Six end-to-end protective workflows |
| Executive deep dive | [`presentations/EXECUTIVE_DEEP_DIVE_GUIDE.md`](presentations/EXECUTIVE_DEEP_DIVE_GUIDE.md) | Guide and work-AI prompt for an executive security briefing |
| Office-side template | [`templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md`](templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md) | Blank Local Context template; filled copies stay office-side |
| License | [`LICENSE`](LICENSE) | Apache License 2.0 |

## Role Tokens

Public documents use generic functional role tokens:

- `[ROLE-CISO]` — Chief Information Security Officer
- `[ROLE-CIO]` — Chief Information Officer, representing IT business leadership for DAAF approval
- `[ROLE-CAIO]` — Chief AI Officer; wider leadership remit extends beyond the technical AI unit
- `[ROLE-PILLAR-LEAD]` — optional pillar-level manager
- `[ROLE-UNIT-SUPERVISOR]` — unit supervisor
- `[ROLE-SPECIALIST]` — specialist practitioner
- `[ROLE-ANALYST]` — analyst practitioner
- `[ROLE-CUSTODIAN]` — system custodian who implements controls or remediation

Named incumbents, classifications, and staffing assignments belong only in office-side Local Context.

## Relationship to COG

`ORG` adopts applicable Common Operations Guide (COG) practices by reference, including repository organization, naming, documentation identity, and public/private Local Context boundaries. Project-specific ISO functional content remains in this repository. Shared COG standards remain authoritative in [COG](https://github.com/bjohnson70/COG).

## How to Use This Framework

1. Read this README and [`governance/COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md).
2. Review [`architecture/FUNCTIONAL_ORG_MODEL.md`](architecture/FUNCTIONAL_ORG_MODEL.md) for the pillar and unit map.
3. Open the relevant unit profiles under [`units/`](units/).
4. Follow [`coordination/CROSS_UNIT_WORKFLOWS.md`](coordination/CROSS_UNIT_WORKFLOWS.md) to see how units operate as one system.
5. For an executive briefing, use [`presentations/EXECUTIVE_DEEP_DIVE_GUIDE.md`](presentations/EXECUTIVE_DEEP_DIVE_GUIDE.md) with office-side Local Context in an approved work AI environment.

## Contributing

Any change to `ORG` must preserve the public vs. office-side boundary. Run the sanitization checklist in [`governance/COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md) before commit. Update [`DOCUMENT_CATALOG.md`](DOCUMENT_CATALOG.md) when a controlled document is added, moved, superseded, or retired.

## License

This repository is licensed under the Apache License 2.0. See [`LICENSE`](LICENSE).
