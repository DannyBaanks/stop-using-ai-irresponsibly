# Who can change the outcome?

[Paper](../PAPER.md) · [Organizational exercise](../resources/for-organizations.md)

Responsibility becomes easier to examine when each handoff has a named person with the means to act. [Elish’s analysis of responsibility in automated systems](https://estsjournal.org/index.php/ests/article/view/260) describes the risk of leaving the nearest human to absorb blame despite limited control. [Raji and colleagues](https://arxiv.org/abs/2001.00973) propose documenting decisions across development and deployment. This project adds a question for each handoff. Who could still restore the affected person’s choice?

## Proposed assignment of duties

| Role | Decision within its control | Evidence to retain | When something fails |
| --- | --- | --- | --- |
| Developer or integrator | Which data matter, which tasks can be delegated, what stays a draft | Design rationale, test results and known limits | Restrict the faulty behavior and identify affected versions |
| Provider | Defaults, product limits, visibility of changes and recovery options | Version history and independently checkable change records | Supply a bounded correction and disclose remaining uncertainty |
| Operator | Whether this task is appropriate under today’s conditions | Scope, approval and reason for exceptions | Pause work and flag actual dependencies |
| Deploying organization | Whether the use is justified, resourced and open to challenge | Named decision owner, alternatives and service deadlines | Empower a person to reconsider and fund the remedy |
| Execution service and its owner | Which changes take effect and which must wait | Decision, scope, time, status and revocation record | Enforce the stop, preserve the minimum evidence and reconcile partial work |

Software can perform checks and produce evidence. A person or institution must own the policy and explain its use. A single team may hold several roles. Record where independent review would otherwise collapse into self-review.

## Who speaks for a person outside the workflow?

At planning time, involve representatives who understand the affected group and seek dissent. At decision time, provide a way to correct inputs and ask for review. During recovery, name a contact accountable for the whole case even when multiple suppliers must act. Representation can improve the design without settling an individual’s preferences.

## Applying the distinction

In [A3](../documented-cases/autonomous-agents/oversight.md), a team assigned to make a repair also changed how others would learn of problems. An independent owner could verify that oversight still works. In [F1](../documented-cases/finance/apple-card.md), the bank could explain decisions to a regulator. We would also evaluate whether a customer could reach an empowered reviewer in time.

This table is a governance proposal. It does not allocate legal liability or decide whether any organization breached a duty.
