# Readiness and risk assessment

[Back to the case study](../README.md)

> Fictional case study. Kestrelmoor Pharmaceuticals and all company figures, including the survey results below, are made up.

## Readiness: ADKAR pulse survey

A pre-launch survey (fictional, 312 responses from 545 people invited, a 57% response rate) asked two questions per ADKAR element on a 1 to 5 scale. Following Prosci's guidance, the plan focuses on the earliest element that scores below 3 for each group (its barrier point), because later elements can't take hold until earlier ones do.

| Group | n | Awareness | Desire | Knowledge | Ability | Reinforcement | Barrier point |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sales reps | 236 | 3.8 | 2.6 | 2.1 | 1.9 | 2.0 | Desire |
| District managers | 31 | 3.4 | 2.4 | 2.0 | 2.2 | 1.8 | Desire |
| MSLs | 30 | 3.5 | 3.1 | 2.0 | 2.1 | 2.3 | Knowledge |
| MLR reviewers | 9 | 2.7 | 2.5 | 1.9 | 2.0 | 2.0 | Awareness |
| Pharmacovigilance | 6 | 2.5 | 3.0 | 2.2 | 2.0 | 2.4 | Awareness |

Low Ability scores are expected before training. They become the focus once Desire and Knowledge are addressed.

**What the open comments said (top themes, reps)**

1. "Will my manager read my dictations?" (mentioned by 41% of reps who commented)
2. "Last time we got a new tool it slowed us down." (27%)
3. "What happens if the AI gets a drug fact wrong in front of a doctor?" (19%)

## Organizational readiness

| Area | Rating | Finding | Action |
| --- | --- | --- | --- |
| Sponsorship | Strong | Both sponsors committed in writing | Give them a specific calendar of asks |
| Data quality | Weak | 14% of account records have outdated specialty or address data | Clean-up sprint in Phase 0 before briefings go live |
| Approved content | Weak | Content library is built for whole emails, not reusable modules | MLR builds about 180 modules in Phase 0 |
| AI governance | Partial | An AI policy exists, but no review board or model change process | Stand up an AI review board using the NIST AI RMF functions |
| Change capacity | Partial | Field had a CRM upgrade 10 months ago | Avoid launching waves during national sales meetings or quarter-end |
| Support model | Partial | Help desk is not trained on AI questions | Champions as tier 0; CRM team as tier 1; vendor as tier 2 |

## AI governance (NIST AI RMF)

| Function | What Kestrelmoor does |
| --- | --- |
| Govern | AI review board (compliance, legal, medical, commercial, IT, privacy) approves each use case and any model or prompt change |
| Map | Each copilot feature has a written intended use, users, data sources and known limits |
| Measure | Monthly accuracy sample of briefings and summaries; monthly compliance audit of saved notes; flag override rates |
| Manage | Kill switch per feature; incident process; issues fixed and re-tested before re-enabling |

## Risk register

Likelihood and impact are rated Low, Medium or High; Severe is used for impact where a regulatory or patient-safety failure is possible.

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- | --- |
| R1 | A possible adverse event in a note is missed or not forwarded in the required window | Medium | Severe | Real-time screen blocks saving until the rep reports it; monthly audit of 200 notes by pharmacovigilance; scenario in certification | Head of Pharmacovigilance |
| R2 | A drafted email contains an off-label or unbalanced claim | Medium | Severe | Drafts assemble only MLR-approved modules with safety language attached; reps can't free-write claims into drafts | Head of MLR Review |
| R3 | Patient details (names, dates of birth, conditions tied to a person) end up in saved notes | Medium | High | Screen flags personal and health details; privacy review of flagged notes; training scenario | Privacy officer |
| R4 | Reps see the copilot as surveillance and avoid it | High | High | Publish tracking policy before pilot; managers see counts, not content; sponsor states it on video | Chief Commercial Officer |
| R5 | District managers keep using call volume to judge reps | High | High | New scorecard approved before wave 1; manager training first | VP, Sales Operations |
| R6 | Briefings show wrong or outdated data | Medium | High | Phase 0 data clean-up; sources and date on every briefing; one-click "report an error" | VP, Sales Operations |
| R7 | MSL summaries misstate a study result | Medium | High | Summaries cite and link sources; MSLs certify on checking; monthly medical accuracy sample | Chief Medical Officer |
| R8 | Commercial and medical data mix, breaking the firewall | Low | Severe | Separate configurations and data access; compliance tests before each wave | Chief Compliance Officer |
| R9 | MLR becomes a bottleneck building modules | High | Medium | Start module build in week 1; contract reviewers for 8 weeks; prioritize the 40 most-used messages | Head of MLR Review |
| R10 | Pharmacovigilance intake is overwhelmed by new flags | Medium | Medium | Forecast from pilot data; temporary staff during waves; triage rules | Head of Pharmacovigilance |
| R11 | Vendor changes the underlying model without notice | Medium | Medium | Contract requires notice; AI review board re-tests before enabling changes | VP, Sales Operations |
| R12 | Change fatigue after last year's CRM upgrade | Medium | Medium | Small pilot; visible quick wins; no launches during quarter-end or national meetings | Change lead |

## Regulatory context

- **Promotion:** At a RAPS conference in March 2026, a former FDA Office of Prescription Drug Promotion official said there is no FDA guidance on using AI in drug promotion, and that the FDA's January 2025 AI guidance covers drug development, not advertising. Kestrelmoor therefore treats AI-drafted material exactly like any other promotional material.
- **Unapproved uses:** FDA's final guidance of January 2025 on sharing scientific information on unapproved uses with health care providers sets the rules for that kind of communication. In this plan, questions about unapproved uses are routed to medical affairs, and the commercial copilot never drafts that content.
- **Privacy:** Drug makers are usually not HIPAA covered entities, but providers can mention patient details in conversation. Company policy and state privacy laws still apply, so the copilot flags those details before a note is saved.
