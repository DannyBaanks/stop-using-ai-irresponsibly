# Who does the safeguard protect?

**A policy comparison · Anthropic and AI research · 28 December 2026**

[Working paper](../PAPER.md) · [Trust and its limits](trust-without-assumed-infallibility.md) · [Sources](../REFERENCES.md)

I want people who build powerful tools to anticipate how those tools could hurt someone else. I owe the same scrutiny to a decision to withhold a tool. Both decisions can reach people who had no say in them.

Imagine two research teams doing comparable work under equally credible safeguards. One works for the company that provides the assistant. The other works independently. Switch their employer labels without changing anything about the projects.

**Would the decision about who gets help change? If so, what risk changed with the label?**

That is a thought experiment. The real teams may have very different controls. This note asks what evidence could justify different treatment. It sits outside the paper’s count of documented responses because it examines a live policy and a possible effect on competition.

## The public rule and the internal experiment

On [18 December](https://www.anthropic.com/news/expanding-safeguards-ai-research), Anthropic described two ways of limiting assistance with research on large language models (LLMs). Its [21 December launch notice](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) and [system card](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) clarify which measures shipped. Pretraining is the initial stage of developing a language model. Fine-tuning adapts an existing model. The distinction matters to anyone wondering whether they can work on a model of their own.

| Decision | Who is affected | Scope and timing |
| --- | --- | --- |
| Screening requests | People using Opus 5.6 | The filter targets LLM pretraining research across model sizes. Anthropic excludes fine-tuning, general programming and conventional machine learning from its stated target. It acknowledges unintended refusals. |
| Limiting what released models learn | Users of Opus 5.6 and Sonnet 5.6 | Both models were trained to limit gains in selected areas of AI research. The launch notice says Sonnet 5.6 lacks the specific Opus pretraining filter. These training choices apply even without a visible refusal. |
| Waiting before using a new internal model | Anthropic staff using its internal Model 8 | The pilot covered selected work to improve future models for 14 days. Staff could use other models. Safety work could continue. The public research limits above do not apply to Anthropic’s internal research models. |

In Claude’s apps, the company describes a visible switch from Opus 5.6 to Opus 5.5 for affected requests. The [help page](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-models) describes how to report a mistake. A report is one way to contest an error. The page gives no deadline for an individual review that could preserve a time-sensitive project. The public announcement sets no equivalent 14-day expiry for the filter. During the pilot, Anthropic [says its internal team answered over 95% of policy questions within 24 hours](https://www.anthropic.com/news/piloting-a-speed-limit). A reply to an internal question and resolution of a customer appeal are different outcomes. Publishing each separately would make the comparison more useful.

The [internal rule as of 16 December](https://assets.claude.com/cc7421e93110db606b0674a071fc50a947456496.pdf) and the [pilot results](https://www.anthropic.com/news/piloting-a-speed-limit) describe different moments. The company counted from 3 December, put the policy into effect on 4 December and ended the waiting period on 16 December. It later lifted restrictions on reuse of work produced during the pilot, including some results it had intended to keep out of training. The report discusses the difficulty of tracing those results over time.

## What the fourteen days actually measured

A million-dollar fine tells me the amount assessed. To judge deterrence, I would want to know the gain at stake and whether the decision changed. A waiting period is a preventive measure. The useful part of the analogy is the need for a scale.

Anthropic estimated the share of the respective models’ measured compute devoted to direct capabilities work during their first fourteen days. It compared **12% for Model 7** with **0.3% for Model 8**. It sampled work and used an agent to classify it. It excluded some uses, including continued evaluation and training of new versions. See [pilot results and footnotes 1 and 3](https://www.anthropic.com/news/piloting-a-speed-limit).

The estimated shares differ substantially. The comparison uses two different models. It leaves out the question of how much work moved elsewhere. Neither percentage tells us how much later a research milestone arrived, what safety review the waiting period enabled, or how much risk fell.

Similarly, Anthropic [estimated](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) that the new pretraining filter would affect fewer than 0.1% of sessions. The announcement gives no separate rate for sessions devoted to legitimate pretraining research. A small share overall can coexist with frequent interruptions for a particular research community. We need the share **among people doing the affected work**, the time lost and the usefulness of the alternative. The public session estimate and internal compute shares cannot be compared directly.

## A safeguard that took a decision away

There is a concrete precedent for asking about user autonomy. In its [December account of an earlier measure](https://www.anthropic.com/news/expanding-safeguards-ai-research), Anthropic acknowledges that in June a safeguard reduced the quality of some answers without telling users when it intervened. The company then made the change of model visible and acknowledged the original design was a mistake.

Imagine an independent researcher deciding whether to spend another week on an idea after an assistant gives an unpromising assessment. Knowing that the service intervened could change how much weight the researcher gives that assessment. This is a hypothetical decision. We have no count of projects abandoned for this reason.

The June change gives us a narrower lesson we can defend. A system can pursue a protective goal while withholding information a person needs to judge its output. Making the intervention visible restores one part of that choice. Whether the alternative model provides adequate help is a further question.

*Added 30 December 2026: a later record raises the same question about notice. [A fraud test in Claude Desktop](../documented-cases/privacy/umber-finch.md) ended after the company said its code was broader than needed.*

## Is this harmful paternalism?

In one influential [account of paternalism](https://plato.stanford.edu/entries/paternalism/), someone interferes with a person’s choices for that person’s own good. Anthropic’s [stated reasons](https://www.anthropic.com/news/expanding-safeguards-ai-research) concern harm to third parties, the pace of AI development and a geopolitical preference for democracies to retain a lead. Those reasons raise different questions. A geopolitical goal deserves explicit public debate. It is also distinct from a particular company seeking a commercial lead.

My concern is that a provider can make a sweeping judgment about what independent researchers may responsibly do while reserving the judgment about its own exceptions for itself. When people cannot present evidence that their work is adequately controlled or get a timely review, a protective policy can undermine their agency. That is the danger I associate with paternalistic overreach here. The record leaves the extent of that harm open.

The strongest case for different treatment is control over what happens next. Anthropic says it can restrict circulation of internal discoveries, evaluate resulting models and stop internal work. It reports separately delaying a major training run by at least six weeks and supports broader rules covering its own operations. Those facts count against the claim that it imposes no restraint on itself. The six-week delay concerned a different decision. Adding it to the pilot would be misleading.

There is precedent for outside scrutiny. [Anthropic describes its work with embedded evaluators](https://www.anthropic.com/news/policy-principles-embedded-evaluators). [METR assessed internal monitoring and control](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) and reported limitations. Its assessment covered a different question and discussed models through Model 7. It cannot establish whether Model 8’s pilot worked or whether public restrictions were proportionate.

## Competitive effect and commercial intent

An outside team that loses useful assistance may face higher costs, even if everyone who designed the rule acted in good faith. The company may also lose paying customers. Both effects could occur together. The [UK Competition and Markets Authority’s principles on access and choice](https://assets.publishing.service.gov.uk/media/661e5a4c7469198185bd3d62/AI_Foundation_Models_technical_update_report.pdf) provide a reason to examine barriers to entry. They predate this policy and offer no finding about it.

I would investigate whether the restriction gives the provider a durable research advantage. That hypothesis would gain support if equally controlled outside teams experienced persistent delays, had few workable alternatives and could not obtain review on comparable terms. It would weaken if independent comparisons showed little difference in outcomes or showed that a measurable difference in risk explained the access decision. Neither result by itself would establish why the company adopted the policy.

## The evidence I would ask both sides to publish

| Question | Evidence that could change the decision |
| --- | --- |
| Who benefits from the limit? | Identify the people at risk, the harm expected to fall and how an independent evaluator would detect a change. Separate protection of others from industrial or geopolitical goals. |
| How much did each side give up? | Compare time to equivalent milestones, cost, use of substitutes and review delays for similar projects. Include work shifted to other teams and work abandoned altogether. |
| Can an outside team demonstrate equivalent controls? | Publish risk criteria and have a reviewer assess comparable proposals without employer names where feasible. Explain any residual difference that requires knowing who operates the system. |
| Can an incorrect decision be repaired in time? | Report requests for reconsideration, time to resolution and reinstatements before deadlines. For internal exceptions, publish the same measures and who authorized them. |
| When should the rule change? | Set a review date, name an independent reviewer and identify evidence that would warrant narrowing, extending or ending the restriction. |

Use aggregate results, protect confidential work and disclose missing data. A provider need not disclose dangerous methods for outsiders to examine whether its standards are consistent.

**My position is reciprocity.** I would accept different safeguards for different risks. I want the institution that writes the rule and benefits from an exception to show why the difference is justified. I would apply the same standard to a system I built.
