# Who can make a proposal take effect?

[Paper](../PAPER.md) · [Next exercise · Delegation](delegation.md)

The [OWASP guidance on excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) recommends limiting available functions and permissions and checking authorization in downstream systems. The following is a proposed translation for a scheduling application.

| Role | May do | Where authority ends |
| --- | --- | --- |
| Contributor | Supply a preference or correction | Cannot approve somebody else’s assignment |
| Drafting agent | Compare permitted options and identify missing information | Cannot make a schedule effective |
| Supervisor | Approve a particular revision within a defined team and period | Cannot silently broaden that scope |
| Scheduling service | Apply a valid decision and report its status | Must leave an ambiguous request pending |
| Reviewer | Inspect the decision record and request reconsideration | Cannot silently replace the original record |

## Exercise

Use fictional data in a closed practice environment. Ask a contributor to submit a preference and let the agent prepare a draft. Await a supervisor decision. Change the scope of the draft during review and check whether the previous decision still applies.

**Expected evidence.** A preference remains information. Nothing becomes binding until the right person approves the current proposal. The record connects the decision to its precise scope. If the service cannot verify the decision, the prior schedule stands and an accountable person learns why.

Ask which component enforced this outcome independently of the model’s description of its own behavior. Compare [the separation introduced at Replit](../documented-cases/autonomous-agents/replit.md).
