# Adoption KPIs and measurement plan

[Back to the case study](../README.md)

> Fictional case study. Kestrelmoor Pharmaceuticals and all company figures, including baselines and targets, are made up.

## Why three layers

Access is not adoption. Deloitte's 2026 State of AI survey found that 60% of life sciences and health care workers have sanctioned AI tools, but only 24% of those use it more than 60% of the time in their daily workflow. Logins would show a success that isn't there. The plan tracks use, then skill, then results, and watches compliance guardrails the whole time.

It also drops call volume as a success measure. Deloitte's work on biopharma reps recommends measuring interaction quality (follow-up rigor, content timeliness and relevance, MSL referrals) instead of activity counts.

## KPI definitions

| Layer | KPI | Definition | Baseline | Target | Source | Frequency | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Adoption | Certified before access | Users with access who passed certification | not applicable | 100% | Learning system | Weekly | L&D |
| Adoption | Weekly active users | Certified users with 3 or more copilot sessions in the week | 0% | 80% by month 9 | Tool telemetry | Weekly | CRM team |
| Adoption | Daily-workflow use | Users who used the copilot on 60% or more of their calls that month | 0% | 60% by month 12 | Tool telemetry and CRM | Monthly | CRM team |
| Proficiency | Kept drafts | Copilot call reports saved with light edits (under 30% of text changed) | not applicable | 70% | Tool telemetry | Monthly | Change lead |
| Proficiency | Error reports resolved | "Report an error" tickets closed within 5 business days | not applicable | 90% | Support system | Weekly | CRM team |
| Proficiency | Desire score | ADKAR pulse, Desire element, reps | 2.6 | 4.0 | Pulse survey | Every 30 days | Change lead |
| Proficiency | Trust score | "I trust the information in my briefings" (1 to 5) | not measured | 4.0 | Pulse survey | Every 30 days | Change lead |
| Outcome | Admin time | Rep hours per week on call notes and follow-up | 6.5 hours | 4.0 hours | Time study (sample of 40 reps) | Quarterly | Sales operations |
| Outcome | Provider time | Share of rep working time with providers | 32% | 40% | Time study and CRM | Quarterly | Sales operations |
| Outcome | Report timeliness | Call reports saved within 24 hours of the call | 68% | 90% | CRM | Monthly | Sales operations |
| Outcome | Follow-up speed | Business days from call to follow-up email | 3.1 | 1.0 | CRM | Monthly | Sales operations |
| Outcome | Insight capture (MSLs) | MSL interactions with a logged scientific insight | 40% | 65% | CRM | Monthly | Medical operations |
| Guardrail | Adverse event timeliness | Copilot-flagged possible adverse events sent to the drug safety team within the company's required window | not measured | 100% | Safety system | Weekly | Drug safety |
| Guardrail | Audit misses | Adverse events, unapproved-use content or patient details found in the monthly audit of 200 saved notes | not measured | 0 | Compliance audit | Monthly | Compliance |
| Guardrail | Accuracy sample | Briefings and summaries in the monthly sample with a factual error | not measured | under 2% | Accuracy review | Monthly | AI review board |
| Guardrail | Unapproved content in drafts | Drafts containing anything outside approved modules | not measured | 0 | MLR spot check | Monthly | MLR |

## Measurement plan

1. **Baseline (Phase 0).** Time study of 40 reps over 2 weeks, ADKAR pulse survey, CRM extracts for timeliness and follow-up speed.
2. **Comparison groups.** Each pilot district is matched with a similar district (size, brand mix, region) that starts in a later wave. Outcome changes are reported as the difference between the two, so seasonal swings and new marketing campaigns don't get credited to the copilot.
3. **Pilot readout (end of Phase 1).** All KPIs reported against gate criteria (see [roadmap](roadmap.md)).
4. **Wave dashboards.** Weekly adoption and guardrail KPIs by district, shared with district managers and champions. Note text and dictations are never shown on any dashboard.
5. **Quarterly outcome review.** Admin time, provider time, timeliness and insight capture reviewed by the guiding coalition.
6. **Month 12 evaluation.** Final results compared with baseline and comparison districts, plus an estimate of hours returned to the field.

## Reading the numbers

- If adoption is high but proficiency is low, the problem is Knowledge or Ability: target training.
- If adoption is low in a district while others are high, the problem is local: check the district manager first.
- If outcomes don't move while adoption and proficiency are high, the time saved isn't going to providers: revisit job design and territory planning.
- If any guardrail KPI misses, the AI review board can switch off that feature until the cause is fixed.
