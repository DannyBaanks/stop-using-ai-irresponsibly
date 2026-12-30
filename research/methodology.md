# How this review was conducted

[Paper](../PAPER.md) · [Evidence register](../documented-cases/README.md) · [Correction procedure](../CONTRIBUTING.md)

## Scope and search

This is a purposive comparative review of public documents, cut off on 28 December 2026. It is an independent working paper. It has not undergone external peer review. No incident was reproduced. No private logs, interviews or individual records were obtained by this project.

The starting question was whether a documented correction restores what a person downstream relied upon. We sought variation in how a system can influence a decision. Three records concern agents that acted through tools or delegated work. The other fields supply comparisons where a person, organization or statistical process made the consequential decision. Their mechanisms differ.

We searched the public web for first-party incident accounts, product changes, court documents, regulators’ reports, official statistics and original research. Searches used primarily English terms, with both English and Italian material for Italy. We followed names, dates and records into the organizations’ own publications. Example search combinations for repeating the review follow.

| Question | Search terms and archives | Records |
| --- | --- | --- |
| Did a change reach a live service or a reviewer? | Replit database separation, SaaStr rollback, Railway recovery, OpenAI monitoring alerts and subagent | A1–A3 |
| Did an input or review rule change? | EPIC HireVue visual analysis, Detroit 307.5 Williams settlement, NYDFS Apple Card review | E1, J1, F1 |
| Did the next organization act on a correction? | Ofqual grading gaps 2020, UCAS revised choices August September | D1 |
| Who could challenge a decision? | Garante ChatGPT non-users April 2023 | P1 |
| What was actually measured? | FDA CARA recall Z-0826-2022, PubMed MASAI interval cancer | H1, H2 |

These are retrieval aids. Search rankings change. The register fixes the selected documents and locators for a reader who wants to challenge the coding. No exhaustive search log or population denominator exists.

## Inclusion and exclusions

A response record requires a traceable institutional or participant account, a specific decision or exposure, an identifiable affected or potentially affected party, and a documented action already taken. We admit product changes, adoption of rules, regulatory actions and operational recovery. A proposal alone does not qualify. A technical patch, a policy change and a closed recall have distinct meanings. Each card names what was actually completed.

The comparison trial H2 was selected separately because it follows a predefined outcome under two workflows. It is excluded from counts about remediation. We retained F1 because the regulator’s findings challenged the motivating allegation. Complaint, response and confirmation of harm can vary independently.

For example, the [EEOC’s iTutorGroup complaint announcement](https://www.eeoc.gov/newsroom/eeoc-sues-itutorgroup-age-discrimination) and [settlement announcement](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit) establish allegations and an agreed remedy. We did not count them as verification of a corrected screening process in operation. The latter notice says US hiring had ceased. That exclusion says nothing about whether obligations were later fulfilled.

We exclude anonymous anecdotes, planned-only fixes and descriptions that would require disclosing a sensitive procedure to substantiate our account. We omit operational details from the summaries. The underlying records were written for different audiences and may contain technical material.

## A self-reported record outside the count

[S1](../documented-cases/autonomous-agents/my-monorepo.md) was added on 29 December 2026, after the review closed. It describes an incident in which I was the operator, the person affected and the main witness. Its sources are my own public reports, read again that day. I chose it because it happened to me, so it did not go through the search described above, and a self-assigned code for its outcome would test nothing.

It therefore changes no count, table or conclusion in the paper. The nine response records, the three agent records and the comparison trial remain as they were. S1 is here because a project that asks others to disclose their failures should disclose its author’s. Unlike the other records, S1 also uses private material: transcripts and settings on my computer, which Claude read on 29 December. The record says which statements depend on them. Nobody independent has reviewed them.

## A record tied to my own tool

[P2](../documented-cases/privacy/umber-finch.md) was added on 30 December 2026, after the review closed. I chose it because I had just published a tool about it, so it did not go through the search described above. It changes no count, table or conclusion in the paper.

Its sources are the provider’s public statement, read that day, and our own analysis of 15 official Linux packages. The analysis publishes hashes, methods and results. It leaves out the provider’s code. Claude did that analysis, and its maker is the provider under review. Nobody independent has reviewed it.

## Extraction and decision rule

1. Record the system, dates, roles and precise action. Link every factual passage to a primary record or clearly identify its secondary source. A vendor can attest to a deployment. A complainant can describe an experience. Neither alone measures prevalence.
2. Identify the first point at which somebody else could rely on the output. Mark a possible dependency as a hypothesis unless evidence confirms use. Do not substitute an affected service for a count of harmed people.
3. Record exactly what changed, by whom, at what scope. Separate a fix for future work from repair of the earlier outcome.
4. Name a downstream outcome and look for follow-up for the affected person or a defined group after the change. Use **partial** for reported later outcomes that combine proxies, cover only part of the group or cannot establish the original preference. Use **direct** for a measured outcome matching that group and question. Use **unknown** when the selected evidence ends earlier. The trial is outside this coding.
5. Record a plausible competing explanation or a limit on attribution. Keep the proposed safeguard separate. Revise a row when new primary material warrants it and retain the revision in Git.

The outcome questions were selected during review. They were not preregistered. A single AI-assisted editorial pass produced the coding. There was no independent second coder, agreement estimate or author contact. Source text was checked against the summaries. Case records link to the relevant publication, sometimes to an abstract or an evolving product page. We do not redistribute source documents.

## How sensitive is the comparison?

Under the downstream rule, D1 provides partial follow-up. Under a question about the immediate object, A2 also has an affirmative answer because the provider reports data recovery. F1 reports a program for declined applicants, a different group from existing customers contesting their limits. Counting those program outcomes as resolution of the complaints would change the answer by changing the population.

The evidence is selective. Providers choose what they disclose, legal documents describe negotiated obligations, and publication favors visible failures. Limited follow-up may reflect privacy, the purpose of a source or this search. No rate of failure, probability of harm, ranking of providers or causal effect of a safeguard can be estimated from this collection. Interpret the randomized trial only within its own design.
