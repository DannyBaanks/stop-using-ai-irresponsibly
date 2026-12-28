# What must survive a handoff?

[Paper](../PAPER.md) · [Next exercise · Recovery](reversibility.md)

A scheduling assistant asks one helper to compare coverage and another to estimate cost. Both need the time slots. Neither needs the private reason behind an unavailable evening.

## Give every helper a bounded assignment

| Question | Example decision |
| --- | --- |
| What outcome is requested? | Return coverage gaps for the draft week. |
| What information is necessary? | Team availability by slot, without personal explanations. |
| Which actions are permitted? | Calculate and return an assessment. Further delegation needs a separate decision. |
| When does the assignment end? | When the draft changes, the request expires or the owner stops it. |
| Who verifies completion? | A named reviewer checks coverage and confirms outstanding work has stopped. |

[Anthropic’s engineering account of multi-agent research](https://www.anthropic.com/research/multi-agent-research-system) discusses defining task boundaries. [A3](../documented-cases/autonomous-agents/oversight.md) illustrates why the people responsible for oversight also need to verify their own role survives delegation.

## Exercise

On paper, withdraw the draft after one helper finishes and the other is still working. Ask which results are still valid, who can stop the unfinished task, and what a late result can change. Check whether someone outside the team receives the expected status update.

**Evidence to look for.** Every assignment has a recorded owner and end condition. Late work remains associated with the withdrawn draft. The supervisor can account for all outstanding work and the independent reviewer can confirm receipt. Treat a missing acknowledgement as unresolved.

A stop request can prevent future actions. It cannot by itself repair work that already took effect. Continue with [recovery](reversibility.md).
