---
title: ORG COG Adoption Profile
document_id: ORG-GOV-001
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# ORG COG Adoption Profile

## 1. Purpose

This document is the project governance profile for `ORG`. It records how `ORG` adopts applicable Common Operations Guide (COG) practices and establishes the strict public vs. office-side Local Context boundary that keeps organization-identifying and sensitive operational data out of this public repository.

## 2. Scope

This profile applies to every file committed to `ORG`, every pull request, and every work-AI use of this repository. It governs:

- What may appear in the public framework
- What must remain office-side
- How contributors sanitize content before commit
- How `ORG` references COG without copying shared standards into this repository

## 3. COG Adoption

`ORG` adopts applicable COG guidance by reference from [COG](https://github.com/bjohnson70/COG), including:

- [COG-STD-001 Repository Standard](https://github.com/bjohnson70/COG/blob/main/standards/REPOSITORY_STANDARD.md)
- [COG-STD-002 Naming Standard](https://github.com/bjohnson70/COG/blob/main/standards/NAMING_STANDARD.md)
- [COG-STD-004 Documentation Standard](https://github.com/bjohnson70/COG/blob/main/standards/DOCUMENTATION_STANDARD.md)
- [COG-STD-005 Information Presentation Standard](https://github.com/bjohnson70/COG/blob/main/standards/INFORMATION_PRESENTATION_STANDARD.md)
- [COG-STD-006 Core Portability Standard](https://github.com/bjohnson70/COG/blob/main/standards/CORE_PORTABILITY_STANDARD.md)
- [COG-GOV-001 Shared vs. Project-Specific Governance](https://github.com/bjohnson70/COG/blob/main/governance/SHARED_VS_PROJECT_SPECIFIC.md)

COG remains authoritative for those shared practices. `ORG` remains authoritative for the ISO functional model, unit profiles, coordination workflows, and the anonymity rules in this profile.

A COG reference does not authorize disclosure of office-side Local Context.

## 4. Public Framework vs. Office-Side Local Context

`ORG` is a **public framework**. It may describe functions, mandates, generic workflows, role tokens, candidate measure categories, and empty `[LOCAL_CONTEXT: ...]` slots.

**Office-side Local Context** is any organization-specific, personally identifying, or operationally sensitive information. It stays in approved internal systems and approved work AI environments. It is never committed to `ORG`.

| Belongs in public `ORG` | Belongs only in office-side Local Context |
| --- | --- |
| Functional unit mandates and handoffs | Real organization, agency, partner, facility, or regional names |
| Generic role tokens such as `[ROLE-CISO]` | Personal names and named incumbents |
| Candidate measure categories | Real headcounts, vacancies, recruitment status, transfers, application volumes |
| Capability names such as SIEM or IAM | Named internal vendor or product stacks |
| Generic structural options | Actual staffing ledgers and selected org-chart decisions |
| Empty `[LOCAL_CONTEXT: ...]` slots | Filled metrics, incidents, findings, contracts, and tool inventories |
| Blank Local Context template | Completed Local Context files |

Work AI assistants may combine the public framework with office-side Local Context only inside an approved work environment. Outputs that contain Local Context remain office-side.

## 5. Anonymity and Sanitization Rules

Contributors must apply these rules with zero exceptions:

1. Do not name any real organization, agency, department, partner entity, facility, or region.
2. Do not include personal names.
3. Do not include civil-service classifications, budget codes, or policy-control identifiers.
4. Do not include real headcounts, vacancies, recruitment statuses, transfers, or application counts.
5. Describe tools by capability, such as SIEM, IAM/Data Security platform, Cloud Security Telemetry, DLP/Governance Export Controls, AI Security Assistant, or Identity/Conditional Access.
6. Use `[ORGANIZATION]` for the protected enterprise and `[LOCAL_CONTEXT: ...]` wherever office-side facts would otherwise appear.
7. Keep filled templates, staffing ledgers, and operational extracts out of git history, issues, pull-request text, and committed files.

Public documents may use generic functional labels such as distributed or affiliated partner entities, system custodians, and executive leadership.

## 6. Pre-Commit Sanitization Checklist

Complete this checklist before every commit and before opening or updating a pull request:

- [ ] No real organization, agency, department, partner, facility, or regional names are present.
- [ ] No personal names are present.
- [ ] No civil-service classifications, budget codes, or policy-control identifiers are present.
- [ ] No real headcounts, vacancies, recruitment statuses, transfers, or application counts are present.
- [ ] Vendor and product references use generic capability names.
- [ ] Every place that needs operational facts uses a labeled `[LOCAL_CONTEXT: ...]` slot.
- [ ] No filled Local Context file, staffing ledger, incident record, audit finding, or contract extract is staged.
- [ ] Role references use the approved tokens: `[ROLE-CISO]`, `[ROLE-CAIO]`, `[ROLE-PILLAR-LEAD]`, `[ROLE-UNIT-SUPERVISOR]`, `[ROLE-SPECIALIST]`, `[ROLE-ANALYST]`, `[ROLE-CUSTODIAN]`.
- [ ] Controlled documents have YAML front matter with `title`, `document_id`, `version`, `status`, `owner`, and `last_updated`.
- [ ] [`DOCUMENT_CATALOG.md`](../DOCUMENT_CATALOG.md) lists every controlled document with ID, path, purpose, and status.
- [ ] Relative markdown links resolve to existing files.
- [ ] The change still describes function, purpose, and coordination rather than local implementation detail.

If any checklist item fails, remove or generalize the content before commit. When unsure whether a fact is identifying or sensitive, keep it office-side.

## 7. Controlled Documents and Catalog

Controlled documents in `ORG` use concise YAML front matter and `SCREAMING_SNAKE_CASE.md` filenames. [`DOCUMENT_CATALOG.md`](../DOCUMENT_CATALOG.md) is the authoritative inventory.

`README.md` remains the human entry point and is not a controlled document. [`LICENSE`](../LICENSE) remains the Apache-2.0 license file.

## 8. Naming and Organization

- Functional folders use lowercase names: `governance/`, `architecture/`, `units/`, `coordination/`, `presentations/`, `templates/`.
- Controlled documents use `SCREAMING_SNAKE_CASE.md`.
- Conventional repository files keep their conventional names, including `README.md` and `LICENSE`.

## 9. Work-AI Use

An approved work AI assistant may:

- Read the public `ORG` framework
- Read office-side Local Context that the user is authorized to provide
- Produce office-side briefings that merge both sources

The assistant must not be asked to write Local Context back into `ORG`. Generated artifacts that contain staffing, metrics, incidents, or named systems stay in the approved office-side environment.

## 10. Exceptions

Any exception to this profile must be documented in `ORG` without including the sensitive fact that prompted the exception. Exceptions cannot authorize committing Local Context to this public repository.

## 11. Related Documents

- [`README.md`](../README.md)
- [`DOCUMENT_CATALOG.md`](../DOCUMENT_CATALOG.md)
- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md`](../templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md)
