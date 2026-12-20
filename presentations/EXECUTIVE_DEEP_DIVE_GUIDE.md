---
title: Executive Deep Dive Guide
document_id: ORG-PRES-001
version: 1.0
status: Draft
owner: "[ROLE-CISO]"
last_updated: 2026-12-20
---

# Executive Deep Dive Guide

## 1. Purpose

This guide helps `[ROLE-CISO]`, unit leads, and an approved work AI assistant (for example, work Copilot) produce a holistic Executive / Director Security Deep Dive. The briefing should show how all ISO units coordinate to protect `[ORGANIZATION]` end to end.

The public `ORG` model supplies functions, handoffs, and workflow structure. Office-side Local Context supplies real staffing, metrics, initiatives, tools, and wins. The merge happens only in an approved work AI environment.

## 2. Intended Audience and Outcome

**Audience:** Executive or director leadership responsible for `[ORGANIZATION]` security outcomes.

**Outcome:** A briefing that explains:

- How the ISO is organized by function
- How the six cross-unit workflows protect the enterprise
- Where office-side evidence shows strength, gap, or decision need
- Which structural options remain open, without publishing staffing ledgers in `ORG`

The briefing is a point-in-time report. It must distinguish facts, assessments, recommendations, and pending decisions. It must not present a recommendation as an approved decision.

## 3. Required Sources

Load both sources. Do not invent missing office-side values.

| Source | Location | Use |
| --- | --- | --- |
| Public functional model | [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md) | Pillars, roles, units, diagram, structural options |
| Unit profiles | [`units/`](../units/) | Mandates, handoffs, candidate measures |
| Cross-unit workflows | [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md) | End-to-end protective system |
| Governance boundary | [`governance/COG_ADOPTION_PROFILE.md`](../governance/COG_ADOPTION_PROFILE.md) | What must stay office-side |
| Office-side Local Context | Completed copy of [`templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md`](../templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md) | Headcounts, metrics, initiatives, tools, wins |

If Local Context is missing, produce a framework-only briefing and mark every operational value as unavailable. Do not fabricate numbers.

## 4. Briefing Structure

Use this order unless the executive asks for a different cut:

1. **Protective mission.** One paragraph on how the ISO protects `[ORGANIZATION]` as one system.
2. **Functional map.** Executive leadership, Administrative Security Pillar, Technical Security Pillar, and proposed `AIS`.
3. **How units coordinate.** Walk Workflows 1 through 6, emphasizing handoffs rather than isolated unit activity.
4. **Office-side operating picture.** Insert authorized Local Context: staffing posture, active initiatives, candidate measures with real values, tools by capability, and recent wins.
5. **Risks, gaps, and decisions.** Separate observed gaps from recommended actions and from decisions already made.
6. **Structural options.** Present `OPT-FORMALIZE`, `OPT-PILLAR-LEAD`, `OPT-REALIGN-TECH`, and `OPT-KEEP-CURRENT` as options. Record the selected option only from office-side decision evidence.
7. **Ask of leadership.** List decisions, resources, or unblockers needed, with owner role tokens.

## 5. Presentation Rules

- Use role tokens and unit IDs. Insert personal names only if the office-side briefing audience is authorized to see them, and never write those names back to `ORG`.
- Keep vendor references generic in any artifact that might leave the office-side environment.
- Distinguish zero, no data, unavailable, stale, and unresolved values.
- Identify the reporting period and the generation time of the briefing.
- Disclose missing Local Context as a limitation.
- Keep the generated deep dive office-side if it contains Local Context.

## 6. Ready-to-Use Work-AI Prompt Template

Copy the prompt below into an approved work AI environment. Attach or paste this `ORG` repository content and the completed office-side Local Context. Replace bracketed fields before sending.

```text
You are preparing an Executive / Director Security Deep Dive for [ORGANIZATION].

Use two sources only:
1. The public ORG functional framework, including:
   - architecture/FUNCTIONAL_ORG_MODEL.md
   - units/*.md
   - coordination/CROSS_UNIT_WORKFLOWS.md
   - presentations/EXECUTIVE_DEEP_DIVE_GUIDE.md
   - governance/COG_ADOPTION_PROFILE.md
2. The office-side Local Context provided in this session.

Goal:
Show how the Information Security Office protects [ORGANIZATION] end to end as one coordinated system. Do not present units as isolated silos.

Rules:
- Join public structure to Local Context by unit ID (TRU, RnC, PCU, DPU, SAE, SOU, VMU, AIS) and role token.
- Do not invent headcounts, metrics, vacancies, incidents, tool names, or decisions.
- If a Local Context value is missing, mark it unavailable.
- Distinguish facts, assessments, recommendations, and decisions already made.
- Treat AIS as proposed unless Local Context shows a different office-side status.
- Keep system-custodian implementation distinct from RnC CAP verification and from VMU closure verification.
- Use generic capability names in any summary that could be copied outside this office-side session.
- Do not write Local Context back into the public ORG repository.

Produce the briefing in this order:
1. Protective mission
2. Functional map: [ROLE-CISO], [ROLE-CAIO], optional [ROLE-PILLAR-LEAD], Administrative Security Pillar, Technical Security Pillar, proposed AIS
3. Coordination story using the six workflows:
   - Data and Privacy Review Gate
   - Application Recoverability and Risk Assurance
   - Audit and Corrective Action Verification
   - Detection, Containment, and Incident/Breach Escalation
   - Vulnerability Lifecycle and Architecture Hardening
   - New Security / AI Capability Adoption Gate
4. Office-side operating picture from Local Context: staffing posture, initiatives, measures, tools by capability, wins
5. Risks, gaps, and decisions needed
6. Structural options and any office-side decision evidence
7. Leadership asks, each with an owner role token

Audience: [executive or director audience]
Reporting period: [period]
Briefing date: [date]
Classification of this output: office-side
```

## 7. Quality Check Before Delivery

- [ ] The briefing explains coordination, not only unit inventories.
- [ ] Every operational number traces to Local Context or is marked unavailable.
- [ ] Recommendations are not labeled as decisions.
- [ ] `AIS` status matches office-side evidence or remains proposed.
- [ ] CAP and vulnerability verification remain distinct from custodian implementation.
- [ ] No Local Context was committed to `ORG`.

## 8. Related Documents

- [`architecture/FUNCTIONAL_ORG_MODEL.md`](../architecture/FUNCTIONAL_ORG_MODEL.md)
- [`coordination/CROSS_UNIT_WORKFLOWS.md`](../coordination/CROSS_UNIT_WORKFLOWS.md)
- [`templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md`](../templates/OFFICE_SIDE_LOCAL_CONTEXT_TEMPLATE.md)
- [`governance/COG_ADOPTION_PROFILE.md`](../governance/COG_ADOPTION_PROFILE.md)
