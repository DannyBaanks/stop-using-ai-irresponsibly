# What I owe my users

[Mi pensadero](../CONCERNS.md) · [The manifesto](../MANIFESTO.md) · [Challenge this answer](../CONTRIBUTING.md#to-challenge-an-answer)

*28 December 2026 · A personal note*

I wrote “Who gave you permission to decide for the people who will live with the consequences?” Then I looked at the systems I build.

I changed one word.

**Who gave me permission to decide for the people who will live with the consequences?**

I work with agents every day. I appreciate them enough to trust them with work I care about. When somebody chooses to use something I built, I become one of the people whose judgment they’re relying on. “They chose to install it” tells me how the relationship began. It tells me very little about what I owe them now.

## What comes with the job?

I don’t expect my butcher to know how to perform surgery. I do expect him to keep his tools clean. If he cuts meat beautifully and neglects hygiene, that changes my opinion of the quality of his work. Even on a day when nobody gets sick.

What’s the equivalent of a clean knife in my line of work?

The [ACM Code of Ethics, sections 2.5 and 3.7](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf), gives me a starting point. It asks computing professionals to evaluate foreseeable risks and asks leaders to reconsider their responsibilities as people come to depend on a system. The code also recognizes leadership through informal influence. That matters when people learn how to use a tool by watching someone they trust.

A developer who spots a risk may be able to document it and bring it to the team. A release manager may be able to stop the rollout. If I control the budget, I can give someone the time to investigate. I’d ask each of us what we did with the power we actually had.

## Suppose the software worked exactly as I designed it

Imagine you’re using ISyCode. This is a fictional design exercise. I’m using my own project because I want the question pointed at me.

You select one paragraph of a shared guide and ask an agent to make it clearer. The paragraph improves. When you save, a formatter I chose changes the spacing throughout the file. A colleague who was halfway through reviewing the guide now has to sort your change out from mine.

You tell me, “I selected one paragraph for a reason.”

Suppose I can show you a passing test for every step, including the step that reformatted the file. You’ve just given me a reason to question the specification behind those tests.

Before calling the feature finished, I’d want to answer three questions.

| Question | What I would look for in this example |
| --- | --- |
| What did I promise to change? | The preview lets you judge whether the selected paragraph is clearer. |
| What did you reasonably expect me to leave alone? | A comparison shows whether anything outside the selection changed. You can decline wider edits and keep the useful one. |
| What do I owe you if I get it wrong? | A way to recover the intended edit without losing your colleague’s later work, an explanation of what happened and a check for the same problem in the next release. |

**An objection I’d take seriously.** A team might require a consistent format across every file. In that setting I’d want you to see the team rule and its effect before committing the edit. I’d also want to know who can change that rule. A technical explanation alone leaves your original complaint unanswered.

## Where the analogy stops

The butcher’s responsibility for the food he sells gives him a reason to warn me about a problem. Does it give him permission to inspect my refrigerator?

Imagine I propose collecting every document my users edit so I can catch mistakes like the one above. More examples might help me find more failures. That benefit still leaves me responsible for explaining why I need the contents of someone else’s work. I’d start with a local comparison and an invented example someone can share voluntarily.

A duty to prevent harm can require action. **What justifies the extra authority I’m asking for, and who can take it back?** That question applies to my safeguards too.

## What I hope you’ll tell me

You can disagree with my design without first proving you’re a better engineer. I can question somebody else’s choices without claiming to know how much they care. What I’d find hardest, and most useful, is hearing that a choice I’m especially proud of caused somebody else a problem I never thought to look for.

> Mi capacidad de reconocer una consecuencia que alguien más pudo haber pasado por alto no me hace superior a esa persona. Me recuerda que necesito que otros hagan lo mismo por mí.
>
> *Seeing a consequence someone else may have missed doesn’t make me better than them. It reminds me that I need others to do the same for me.*

[What happens when I teach people to copy my work?](when-hype-outruns-reasoning.md) · [Who can put things right?](accountability.md)
