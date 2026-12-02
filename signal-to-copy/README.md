# Signal to approved copy

**A Claim Gate workflow for signal-driven B2B content.**

Signals set the topic. Only confirmed knowledge-base entries support facts. Claim Gate decides what may be said, and four human decision points decide what is used.

This variant places [Claim Gate](../README.md) inside a longer workflow. An external signal, such as industry news, can prompt timely content, but it never becomes product evidence. Every sentence in the final copy still traces back to an approved claim and a confirmed knowledge-base entry.

Test case: B2B insurance software (fictional).

## How it works

![Signal to approved copy workflow](signal-to-copy-flowchart.png)

*13 stages in six blocks, with three validation gates (1, 5 and 12) and four human decision points (6, 9, 11 and 13).*

| Block | Stages | Who decides |
|---|---|---|
| **Signal and relevance** | 1 Signal intake *(gate)* · 2 Relevance matching | System |
| **Evidence and claims** | 3 Evidence governance · 4 Claim generation | System |
| **Claim check** | 5 Claim Gate *(gate)* · 6 Claim approval | **Claim verifier** |
| **Angle** | 7 Prioritisation · 8 Narrative and angle · 9 Narrative approval | **Campaign owner** |
| **Copy** | 10 Copy generation · 11 Version selection | **Content specialist** |
| **Final control** | 12 Final Audit *(gate)* · 13 Final human control | **Campaign owner, brand check** |

Loops back:
- If a claim is **BLOCKED**, only a narrower claim version can go back to *Evidence and claims*.
- If a version is **reworked**, it goes back to the angle or the claim path.
- If the **Final Audit fails**, the work returns to the stage responsible.

## Six rules

1. **Context, not evidence.** An external signal sets context and order, never product evidence.
2. **Confirmed KB only.** Claims are generated only from confirmed knowledge-base entries.
3. **BLOCKED stops the claim.** Only a narrower claim version can re-enter.
4. **Failed audit.** It returns to the responsible stage.
5. **Change after approval.** It needs a new version and renewed affected approvals.
6. **Publishing.** It happens only after all four human decisions, and it stays outside this workflow.

## How it differs from Claim Gate

| | Claim Gate | Signal to approved copy |
|---|---|---|
| **What starts the work** | A campaign brief | An external signal, matched for relevance |
| **Where facts come from** | Evidence supplied with the brief | Confirmed knowledge-base entries only |
| **Output** | A finished visual artefact | Draft copy variants with a trace table |
| **Human decision points** | Five | Four |
| **Last check** | Final control | Final Audit, then final human control |
| **Test case** | Medical diagnostics (fictional) | B2B insurance software (fictional) |

The Claim Gate verdicts and rules apply unchanged at stage 5.

## Worked example

All names, brands, products and data below are fictional.

| Element | Content |
|---|---|
| **External signal SIG-01** | A fictional insurer, Aldermoor Insurance, goes live on a cloud core platform as part of its core modernisation. Press release, 211 days old at the time of the check. Context only: no relationship with the vendor is implied. Freshness window: not defined in the brief, status open. |
| **Internal evidence** | EV-OL-01 and 02 (claim K1): OfficeLane is modular, the insurer selects elements, and it is a front-office solution that integrates with the core and does not replace it. EV-OL-03 (claim K2 v3): service-oriented architecture; integration depends on the insurer and starts with a detailed analysis. |
| **Match** | Contextual relevance only (insurance IT modernisation). No confirmed functional dependency. OfficeLane is not an alternative to the platform in the signal. |
| **Gate status** | K1: ALLOWED WITH QUALIFICATION. K2 v3: ALLOWED. Framing passes the framing test. All results are conditional. |
| **Still missing** | KB owner and review date, product owner confirmation, claim approval, narrative approval, version selection, Final Audit, final human control. |
| **Not used** | Customer case-study material (no reference permission on record), customer results, and any link between modernisation and risk reduction (no evidence). |

**Framing test:** headline questions and framing assert nothing and presuppose nothing.

### Draft variants

Both variants are drafts and are not approved for publication. They use only claims K1 and K2 v3, and no customer or partner names.

**Variant A: choose by need (modularity)**

> Modernising your insurance IT? Consider the role of your front office.
>
> OfficeLane is modular, and you can select the elements that fit your needs. It is a front-office solution that you can integrate with your core system, and it does not replace the core.
>
> Each project starts with a detailed integration analysis.

*Trace:* modular and selection from EV-OL-01. Front office and core from EV-OL-01 and 02. Analysis from EV-OL-03. The headline is framing (SIG-01, framing test).

**Variant B: start with integration (planning)**

> Planning a front-office project? Start with your integration requirements.
>
> Which systems would your front office need to work with?
>
> Integration depends on each insurer, and every project starts with a detailed analysis. OfficeLane has a service-oriented architecture.

*Trace:* dependence on the insurer, analysis and architecture from EV-OL-03. The headline and the question are framing (framing test).

## Pre-publication checklist

- **Sources:** each evidence entry has a named KB owner and a review date, and the source still says what the entry says on the publication date.
- **Signal:** it comes from its originator's own channel, and its age is within the brief's freshness window.
- **Claims:** every sentence maps to an approved claim version and a KB entry in the trace table. No new facts, outcomes, comparisons or guarantees.
- **Limits:** qualifications stay in the text (here: front office only, does not replace the core, integration analysed per project).
- **Framing:** headline questions assert and presuppose nothing.
- **References:** no customer, partner or platform names and no quotes, unless written permission and KB support are on record.
- **Language:** copy rules come from the campaign brief.
- **Brand:** the campaign owner has done the brand check, and any visual adds no meaning beyond the approved claims.
- **Approvals:** every human decision is recorded with decider, date and version. An edit after a decision means a new version and a repeat of the affected approvals.

## Status and limits

A workflow concept with a worked example (October 2026), built on Claim Gate. It is not a production integration.

- The worked example uses stand-in evidence. No approval by any real organisation is simulated.
- Enforcement relies on the model following instructions, so it can fail. That is why the human decision points are part of the design.
- Collecting and using external signals must comply with the sources' terms of service and with data-protection law (for example GDPR). This needs legal review before any implementation. Nothing here is a legal assessment.

The prompts are not published.

## License

Copyright (c) 2026 Małgorzata Dukiet. **All rights reserved.** See [LICENSE](../LICENSE). Published for viewing only.
