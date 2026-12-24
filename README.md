# Rolling out an AI copilot to a pharma field team: a change management case study

A change plan for bringing a generative AI assistant to 380 sales reps and 64 medical science liaisons at a mid-size pharmaceutical company, built with ADKAR, Kotter's 8 steps and Prosci's research on what makes change stick.

**Author:** Michael Blackwell · **Type:** consulting-style case study · **Reading time:** about 10 minutes

> **This is a fictional case study.** Kestrelmoor Pharmaceuticals, its people, its tool and every company-specific number (headcount, baseline survey results, targets) are made up for this exercise. It does not describe any real company's program. Industry figures are real and cited in [docs/sources.md](docs/sources.md).

## At a glance

- **The change:** Kestrelmoor is putting "Field Copilot," a generative AI assistant inside its CRM, in front of 444 field employees. It writes pre-call briefings, turns dictated notes into call reports, drafts follow-up emails from approved content and summarizes literature for medical teams.
- **Why it's hard:** The technology is the easy part. The industry has bought AI faster than people use it. In Deloitte's 2026 State of AI survey of 378 life sciences and health care leaders, only 24% of workers with AI access use it more than 60% of the time in their daily workflow, and 89% of life sciences and health care companies have not redesigned jobs around AI. In Deloitte's 2026 life sciences outlook, only 22% of executives said they have scaled AI successfully.
- **The biggest risks are compliance risks:** a missed adverse event, an off-label claim in a drafted email, or patient details saved in a call note. Each one has a guardrail and an owner in this plan.
- **The plan:** 12 months in four phases, with a 90-day pilot in 4 districts and a go/no-go gate before every wave.
- **The goal by month 12:** 60% of users relying on the copilot for most of their calls, 2.5 hours a week of admin given back to each rep, and zero compliance flags reaching a saved record.

## Contents

| Section | Detail file |
| --- | --- |
| 1. Situation and goals | below |
| 2. Approach | below |
| 3. Stakeholder map and analysis | [docs/stakeholder-analysis.md](docs/stakeholder-analysis.md) |
| 4. Change impact assessment by role | [docs/change-impact-assessment.md](docs/change-impact-assessment.md) |
| 5. Readiness and risk assessment | [docs/readiness-and-risk.md](docs/readiness-and-risk.md) |
| 6. Communications plan | [docs/communications-plan.md](docs/communications-plan.md) |
| 7. Training plan | [docs/training-plan.md](docs/training-plan.md) |
| 8. Resistance management | [docs/resistance-management.md](docs/resistance-management.md) |
| 9. Adoption KPIs and measurement plan | [docs/adoption-kpis.md](docs/adoption-kpis.md) |
| 10. Phased roadmap | [docs/roadmap.md](docs/roadmap.md) |
| 11. Recommendations | below |
| Sources | [docs/sources.md](docs/sources.md) |

## 1. Situation and goals

**The company (fictional).** Kestrelmoor Pharmaceuticals is a US-only drug company with about 3,600 employees and two marketed brands, one in cardiometabolic disease and one in immunology. Its field force has 380 sales reps in 38 districts, led by 38 district managers and 6 regional directors. Medical affairs has 64 medical science liaisons (MSLs) and 8 MSL managers.

**The problem.** Reps spend too little of their week with doctors. Deloitte reports that biopharma reps spend less than one-third of their workday with customers, and nearly 70% of reps it surveyed said admin work like post-meeting reports adds little or no value. Kestrelmoor's own (fictional) time study matches that: reps spend 32% of their time with health care providers and 6.5 hours a week on call notes and follow-up.

The barrier is people more than software. In a 2025 Salesforce survey of 400 life sciences leaders, organizational change management ranked second among barriers to adopting AI, behind only security, privacy and compliance concerns. Medical affairs is heading the same way: in ZS's 2025 medical affairs survey, nearly 90% of respondents planned to invest in generative AI for data analysis and insights, and ZS calls upskilling MSLs in digital skills critical.

**The tool.** Field Copilot runs inside the CRM and does four things:

1. **Pre-call briefing:** a one-page summary of the account from approved CRM and sales data.
2. **Dictated call reports:** the rep talks, the copilot fills in the report, and a screen checks the text for possible adverse events, off-label mentions and patient details before it can be saved.
3. **Follow-up drafts:** emails built only from content that medical, legal and regulatory (MLR) review has already approved.
4. **Medical summaries (MSLs only):** literature summaries and insight capture from approved scientific sources, set up separately from the commercial version.

A person reviews everything before it is saved or sent. This mirrors how vendors are building these tools today: Veeva's 2026 guide to its agentic call report says "Nothing enters the system of record without a human review."

**Goals for the program (month 12)**

| Goal | Baseline (fictional) | Target |
| --- | --- | --- |
| Users who rely on the copilot for most of their calls | 0% | 60% |
| Rep admin time per week | 6.5 hours | 4.0 hours |
| Share of rep time with health care providers | 32% | 40% |
| Call reports finished within 24 hours | 68% | 90% |
| Compliance flags (adverse event, off-label, patient details) that reach a saved record | not measured | 0 in monthly audit |
| Users certified before they get access | not applicable | 100% |

At 2.5 hours saved a week, 380 reps and 46 working weeks, the field gets back about 43,700 hours a year, roughly 24 full-time equivalents of selling time. That figure is an estimate built on the fictional baseline.

## 2. Approach

Three frameworks, each doing a different job:

- **Prosci ADKAR (Awareness, Desire, Knowledge, Ability, Reinforcement)** for the individual. Prosci says "organizational change happens one person at a time," so the readiness survey scores each role on all five elements and the plan targets the earliest weak element (the "barrier point") for each group.
- **Kotter's 8 steps** for the organization's sequence: urgency, a guiding coalition, a vision, a volunteer army (the champion network), removing barriers, short-term wins (the pilot), sustained acceleration (the waves) and instituting the change (new job expectations and metrics).
- **Prosci's Best Practices research** for where to spend effort. Its 12th edition found that projects with extremely effective sponsors met objectives 79% of the time, compared with 27% for extremely ineffective sponsors, and that 43% of participants named mid-level managers as the most resistant group. Both findings shape this plan.

AI governance follows the four functions of the NIST AI Risk Management Framework (Govern, Map, Measure, Manage).

## 3. Stakeholder map

Eleven groups, mapped by how much the change affects them and how much influence they have over its success. Full analysis, including what each group needs and who owns the relationship, is in [docs/stakeholder-analysis.md](docs/stakeholder-analysis.md).

```mermaid
quadrantChart
    title Stakeholders by impact and influence
    x-axis Low impact --> High impact
    y-axis Low influence --> High influence
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed and involved
    Chief Commercial Officer: [0.35, 0.95]
    Chief Medical Officer: [0.4, 0.9]
    Compliance: [0.55, 0.85]
    MLR reviewers: [0.7, 0.75]
    District managers: [0.8, 0.8]
    Regional directors: [0.5, 0.7]
    Drug safety: [0.65, 0.6]
    Sales reps: [0.95, 0.45]
    MSLs: [0.85, 0.4]
    CRM and IT team: [0.6, 0.55]
    HR and L&D: [0.3, 0.35]
```

The groups that decide whether this works are in the top right. District managers sit there because reps take their cue from them, and Prosci's research says this layer is the most likely to resist.

## 4. Change impact by role

The change is not the same size for everyone. Full assessment: [docs/change-impact-assessment.md](docs/change-impact-assessment.md).

| Role | People | What changes most | Impact |
| --- | --- | --- | --- |
| Sales reps | 380 | Dictate and review call notes instead of typing them; use briefings before calls | High |
| District managers | 38 | Coach from copilot briefings; stop judging reps by call volume | High |
| MSLs | 64 | Use summaries and insight capture; check every summary against the source | High |
| MLR reviewers | 14 | Approve reusable content modules up front instead of one email at a time | High |
| Drug safety intake | 9 | More possible adverse events flagged, earlier | Medium |
| Compliance | 7 | Monitor copilot flags and audit samples monthly | Medium |
| CRM and IT team | 19 | Run, tune and support the tool | Medium |
| Regional directors | 6 | Sponsor in their region; review adoption data | Low |

## 5. Readiness and risk

A (fictional) pre-launch pulse survey of 312 people scored each group on ADKAR from 1 to 5. A score below 3 is a gap.

| Group | Awareness | Desire | Knowledge | Ability | Reinforcement | Barrier point |
| --- | --- | --- | --- | --- | --- | --- |
| Sales reps | 3.8 | 2.6 | 2.1 | 1.9 | 2.0 | Desire |
| District managers | 3.4 | 2.4 | 2.0 | 2.2 | 1.8 | Desire |
| MSLs | 3.5 | 3.1 | 2.0 | 2.1 | 2.3 | Knowledge |
| MLR reviewers | 2.7 | 2.5 | 1.9 | 2.0 | 2.0 | Awareness |
| Drug safety | 2.5 | 3.0 | 2.2 | 2.0 | 2.4 | Awareness |

Reps know the tool is coming but don't yet want it; their top worry in open comments was that managers would use the copilot to watch them. MLR and the drug safety team barely know it affects them. Those two findings drive the first eight weeks of the plan.

**Top five risks** (full register of 12 risks: [docs/readiness-and-risk.md](docs/readiness-and-risk.md))

| Risk | Likelihood | Impact | Main mitigation |
| --- | --- | --- | --- |
| A possible adverse event in a dictated note is missed or not forwarded | Medium | Severe | Screen blocks saving until the rep reports it; monthly audit sample by the drug safety team |
| A drafted email makes an off-label or unbalanced claim | Medium | Severe | Drafts only assemble MLR-approved modules; no free-written claims |
| Reps see the copilot as surveillance and avoid it | High | High | Publish a "what we track and what we don't" policy before launch |
| District managers keep judging reps by call volume | High | High | Change manager scorecards before wave 1 |
| Briefings contain wrong or outdated data, and trust drops | Medium | High | Data quality fixes in Phase 0; every briefing shows its sources and date |

There is no FDA guidance on using AI in drug promotion yet (a former OPDP official said so at a RAPS conference in March 2026), so Kestrelmoor treats every AI-drafted communication as fully subject to its existing promotional review rules.

## 6. Communications

Messages come from the people each audience listens to: the sponsors for the "why," district managers for "what it means for you," and champions for "how." Medical and commercial messages stay separate, because MSLs do non-promotional work and need to hear that their version is built differently. Full plan with 16 planned messages: [docs/communications-plan.md](docs/communications-plan.md).

## 7. Training

No one gets access until they pass a role-based certification. Reps and MSLs take about 5 hours of training each, and district managers about 6.5 because they also learn to coach with the tool. Every course includes compliance scenarios (an adverse event mentioned mid-call, a doctor asking about an unapproved use) practiced in a sandbox with made-up data. A champion in every sales district and MSL team (46 in all) runs huddles and office hours after go-live. Full plan: [docs/training-plan.md](docs/training-plan.md).

## 8. Resistance management

The plan expects resistance and plans for it by source: fear of surveillance, fear of replacement, distrust of AI accuracy, "another tool," and managers losing a familiar metric. Each has a diagnosis by ADKAR element, a response and an owner, plus an escalation path for people still stuck after 60 days. Full plan: [docs/resistance-management.md](docs/resistance-management.md).

## 9. Adoption KPIs

Logins don't prove adoption. The plan measures in three layers and watches compliance throughout. Full definitions, data sources and owners: [docs/adoption-kpis.md](docs/adoption-kpis.md).

| Layer | Example KPI | Month 12 target |
| --- | --- | --- |
| Adoption (leading) | Weekly active users | 80% by month 9 |
| Proficiency | Share of calls with a copilot-drafted report the user kept with light edits | 70% |
| Outcomes (lagging) | Rep time with providers | 40%, up from 32% |
| Guardrails | Adverse event flags forwarded to the drug safety team on time | 100% |

Pilot districts are compared with similar districts that haven't started yet, so the outcome numbers show what the copilot changed rather than what the year changed.

## 10. Roadmap

Four phases over 12 months, with a go/no-go gate before each wave. Dates are illustrative. Full roadmap with gate criteria: [docs/roadmap.md](docs/roadmap.md).

```mermaid
gantt
    title Field Copilot rollout (illustrative dates)
    dateFormat YYYY-MM-DD
    axisFormat %b
    section Phase 0 Prepare
    Governance, sponsors, impact assessment :p0a, 2027-01-04, 8w
    MLR content modules, data fixes :p0b, 2027-01-18, 8w
    section Phase 1 Pilot
    Pilot in 4 districts and 10 MSLs :p1, 2027-03-01, 13w
    Gate 1 go or no-go :milestone, g1, 2027-05-31, 0d
    section Phase 2 Waves
    Wave 1 Northeast and Mid-Atlantic :w1, 2027-06-07, 6w
    Wave 2 Southeast and Central :w2, 2027-07-19, 6w
    Wave 3 West and all MSLs :w3, 2027-08-30, 6w
    section Phase 3 Sustain
    Reinforce and hand over to business owners :p3, 2027-10-11, 12w
```

## 11. Recommendations

Each recommendation comes from a finding above and the number behind it.

1. **Name two sponsors, the Chief Commercial Officer and the Chief Medical Officer, and give them a calendar.** Sponsorship is the top factor in Prosci's research: 79% of projects with extremely effective sponsors met objectives, compared with 27% with extremely ineffective ones. Each sponsor attends the pilot readout and one district meeting per wave.
2. **Train district managers first and change their scorecards before wave 1.** Prosci found 43% of change practitioners name mid-level managers as the most resistant group, and Kestrelmoor's managers scored lowest on Reinforcement (1.8). If managers are still judged on call volume, reps will be too.
3. **Publish a "what we track and what we don't" policy before launch.** Desire is the reps' barrier point (2.6), and surveillance was their top worry. Managers see usage counts, never the text of notes or dictations. Only 29% of life sciences and health care companies measure worker trust at all, according to Deloitte, so Kestrelmoor will measure it every 30 days.
4. **Gate access on certification with compliance scenarios.** Deloitte found only 15% of life sciences and health care organizations rate their talent as highly prepared for AI. A missed adverse event is the worst outcome in the risk register, so no one uses the tool before practicing that scenario.
5. **Let the copilot assemble approved content, never write claims.** There is no FDA guidance on AI in promotion yet. Approving reusable content modules up front also turns MLR from a bottleneck into a partner, which matters because MLR reviewers (2.7) and the drug safety team (2.5) had the lowest Awareness of any group.
6. **Measure daily use and interaction quality, not logins or call volume.** Only 24% of workers with AI access use it more than 60% of the time in their daily workflow (Deloitte). The program reports "share of calls using the copilot" and time with providers, and drops call volume as a success measure, as Deloitte's work on biopharma reps also recommends.
7. **Fund reinforcement through month 12 and redesign the rep job.** In Prosci's research, 63% of projects that set aside resources for reinforcement met objectives, compared with 41% that didn't. Deloitte found 89% of life sciences and health care companies have not redesigned jobs around AI. Kestrelmoor will rewrite the rep job description and call-reporting rules, so the old manual process is retired rather than left alongside the new one.

## What this case study shows

- Building a change strategy from a stakeholder analysis, impact assessment and readiness data
- Turning ADKAR scores into specific interventions by role
- Planning around regulated-industry risks: promotional review, adverse event reporting and patient privacy
- Writing communications and training plans with owners, channels and timing
- Defining adoption KPIs that separate use from results

## Repository contents

```
README.md                          The case study (start here)
docs/stakeholder-analysis.md       Stakeholder map, needs and engagement owners
docs/change-impact-assessment.md   What changes for each role, and how much
docs/readiness-and-risk.md         ADKAR readiness scores and the full risk register
docs/communications-plan.md        Who hears what, from whom, when
docs/training-plan.md              Role-based curriculum, certification, champions
docs/resistance-management.md      Expected resistance, diagnosis and responses
docs/adoption-kpis.md              KPI definitions, targets and measurement plan
docs/roadmap.md                    Phases, waves and go/no-go gate criteria
docs/sources.md                    Every outside source used, with links
```
