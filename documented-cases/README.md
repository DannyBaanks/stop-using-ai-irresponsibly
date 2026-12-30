# Evidence register

[Paper](../PAPER.md) · [Methods and inclusion rules](../research/methodology.md) · [Questions for a public review](../resources/for-users.md)

Each row is a decision in a particular setting. The links lead to chronologies, source limitations and the question I would ask before relying on the system again. The register includes corrective action, preventive design and a trial. Inclusion carries no judgment of wrongdoing.

## What changed, and what could a person rely on?

| Record | What the sources document | Reasonable reliance to examine | Who could intervene if that failed? |
| --- | --- | --- | --- |
| [A1 · Replit and SaaStr](autonomous-agents/replit.md) | A change to live data reported by the operator. Separate databases introduced. | A development task stays in its assigned environment. | Platform team and release owner |
| [A2 · PocketOS and Railway](autonomous-agents/pocketos.md) | Operational disruption, restoration and an extended recovery window. | The rental desk can work from current reservations. | Service operator and infrastructure provider |
| [A3 · Delegated oversight](autonomous-agents/oversight.md) | A task changed human notification. A reviewer was updated. | Oversight survives a handoff. | Oversight owner outside the task |
| [E1 · HireVue](employment/hirevue.md) | A disputed input was removed from new assessments. | Job-relevant evidence determines an interview score. | Employer and assessment designer |
| [H1 · CARA](healthcare/cara.md) | A version-specific notice and a terminated recall. | A clinical service knows which version informed a decision. | Vendor and clinical service owner |
| [J1 · Detroit](justice/detroit.md) | An arrest, a revised evidence rule and a settlement. | Corroboration has a source independent of the initial lead. | Investigator and reviewing authority |
| [D1 · A levels](education/england.md) | Revised results followed by admissions reporting. | A corrected grade reaches a decision-maker in time. | Exam board and admissions office |
| [F1 · Apple Card](finance/apple-card.md) | An allegation the regulator did not substantiate. Review policy changed. | A customer can obtain a timely reconsideration. | Issuing bank |
| [P1 · Italy](privacy/italy.md) | Information and objection channels extended to non-users. | A person outside the product can raise a concern. | Provider and data protection authority |
| [H2 · MASAI](healthcare/masai.md) | A randomized comparison measured interval cancers. | Screening performance holds under the specified human and AI workflow. | Clinical team and trial oversight |

The last two columns are our interpretation of the appropriate dependency and fallback. They make no claim that a particular intervention occurred.

## A record of my own, outside the count

| Record | What the sources document | Reasonable reliance to examine | Who could intervene if that failed? |
| --- | --- | --- | --- |
| [S1 · My monorepo and Claude Code](autonomous-agents/my-monorepo.md) | My own reports of two deletions, a guard that failed and a partial recovery. | Cleaning up one project leaves the others alone. | Me, and the provider of the tool |

I’m the operator, the witness and the author, so this record stays out of the paper’s nine responses and the follow-up table below. [Why it’s separate](../research/methodology.md#a-self-reported-record-outside-the-count).

## A record tied to my own tool, outside the count

| Record | What the sources document | Reasonable reliance to examine | Who could intervene if that failed? |
| --- | --- | --- | --- |
| [P2 · Umber Finch](privacy/umber-finch.md) | A fraud test ended and its code removed. The provider says the code was broader than needed. | A person can find out what an app may check on their computer. | Provider |

I publish a tool about this case, and the tool got something wrong. [Why it’s separate](../research/methodology.md#a-record-tied-to-my-own-tool). Whether the collected data was deleted is unknown from these sources.

## How far can we follow the correction?

The unit here is **one response record**. We ask whether the cited material reports a later outcome for an identifiable affected group beyond the immediate correction. See the [coding rule](../research/methodology.md). “Unknown” describes this review’s evidence, never a finding of failure.

| ID | Last directly documented point relevant to the question | Outcome sought after that point | Follow-up in these sources |
| --- | --- | --- | --- |
| [A1](autonomous-agents/replit.md) | Operator reports rollback worked | Affected users’ work reconciled | Unknown |
| [A2](autonomous-agents/pocketos.md) | Provider reports restoration | Rental commitments reconciled | Unknown |
| [A3](autonomous-agents/oversight.md) | Review rule updated | Reviewers receive needed notices on comparable later tasks | Unknown |
| [E1](employment/hirevue.md) | Visual analysis dropped from new assessments | Earlier candidates reconsidered | Unknown |
| [H1](healthcare/cara.md) | Recall terminated | Patient-level reassessment where warranted | Unknown |
| [J1](justice/detroit.md) | Policy approved and agreement entered | Outcomes of prior cases after review | Unknown |
| [D1](education/england.md) | Grades reissued | Placement after revision | Partial, aggregate follow-up |
| [F1](finance/apple-card.md) | Terms review made faster | Dispositions of the original complainants’ appeals | Unknown |
| [P1](privacy/italy.md) | Objection process available | Outcomes of requests by previously affected non-users | Unknown |
| [H2](healthcare/masai.md) | Trial outcome measured | No preceding corrective episode | Outside this comparison |

A narrower question can have a stronger answer. For example, A2 provides affirmative evidence of restored data. It cannot settle what happened to individual rental commitments. The outcomes sought here are research questions. Their presence in the table does not imply that those harms occurred.
