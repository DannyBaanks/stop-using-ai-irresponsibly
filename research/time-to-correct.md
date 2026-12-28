# What did the worker hear?

[Collection](../CONCERNS.md) · [Voice and authorization](when-the-microphone-becomes-an-execution-channel.md) · [Working paper](../PAPER.md) · [Try the exercise](../safeguards/human-authorization.md#the-unfinished-sentence) · [Source notes](../REFERENCES.md)

*A companion to the research note on voice and authorization · 28 December 2026*

> **If I have to be faster than my agent to correct myself, when was I ever in control?**

Sometimes I find out what I think by saying it out loud. That’s one of my favorite reasons to work with an AI agent. I can start a sentence, hear how bad my first idea sounds and change it halfway through. I want the software to leave me room for that second thought.

## The sentence I hadn’t finished

Imagine that I’m preparing the [work schedule from the manifesto](../MANIFESTO.md).

> “Move the shift to Tuesday … sorry, Thursday.”

The microphone works. The transcript is word perfect. The assistant knows who I am. There are still two days in that sentence, and only one belongs in the draft.

Now imagine the assistant sends a notice during the pause. I stop it and correct the schedule. The worker reads the first notice on the bus and calls a relative to arrange child care. I see a successful correction. The worker has two conflicting messages and another call to make.

I could also have said Thursday clearly and seen Tuesday appear in a translated instruction. Reading my own words back to me would miss that error. I want to review what the service is about to change, in language I understand.

## When does a correction arrive in time?

In this example, three people could give honest answers that seem to contradict each other.

| Ask | What they might report | What to check |
| --- | --- | --- |
| The supervisor | “I corrected myself before I finished speaking.” | Did the assistant revise the proposal? |
| The engineer | “We stopped the change before the final schedule was saved.” | Could a notice leave while the schedule was still provisional? |
| The worker | “I was already making arrangements.” | What did the first notice lead them to believe, and when did they see the correction? |

The first point at which someone could reasonably rely on a message may come before the system records a final decision. I would put the approval check before the first message that presents a new assignment as settled. That changes what I would measure in a demonstration.

## What evidence do we have?

### People correct themselves as they speak

[Willem Levelt (1983, pp. 41–44)](https://www.mpi.nl/world/materials/publications/Levelt/1983_Levelt.pdf) analyzed 959 spontaneous repairs by Dutch speakers describing visual patterns. His account separates noticing trouble and breaking off, the interval that can include an expression such as “sorry,” and the repair itself. An interface that commits during that interval can miss the correction even with accurate speech recognition. That last observation is my inference. The study involved no AI agents.

### A draft gives people a choice

In [Riegel and colleagues’ programming study (2026, sections 3–4)](https://arxiv.org/html/2607.05808v1), students chose how to submit their prompts. **The interface displayed every voice transcript in a message box before the student chose to send it.** The researchers compared what students did with that opportunity. They did not test a system that acted as students spoke.

The authors report 919 students, of whom 813 used only text across the activity, including the warm-up. Here are the first-attempt success proportions from their table 1, expressed as percentages. Each cell gives the percentage and the number of attempts in that group.

| Programming problem | Typed | Dictated, sent unchanged | Dictated, edited before sending |
| --- | ---: | ---: | ---: |
| Count negative values | 52% (830) | 35% (51) | 38% (26) |
| Sum even values | 58% (831) | 38% (40) | 50% (30) |
| Find the last zero | 36% (830) | 31% (35) | 26% (35) |

On the first two problems, the authors found lower odds of immediate success for unedited speech compared with typing. For the third, the overall test was inconclusive. The comparisons between edited speech and typing did not establish a statistically significant difference. The small voice groups, self-selection and exploratory tests leave substantial uncertainty. We cannot infer that editing caused better results or that the methods are equivalent. The researchers measured whether generated code solved a task on the first try. They did not measure unintended actions or time to intervene.

### What a product describes

[OpenAI’s introduction to Skydive](https://openai.com/index/meet-skydive/) describes beginning work while a person is speaking. It also describes real-time checks and short review pauses before certain actions. The [product guide](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows) distinguishes stopping a task from pausing by moving the pointer or typing, during which some actions may continue.

Those distinctions matter. Preparing an option early can save time. A check can prevent an error. The documents alone cannot tell us how often a speaker has time to catch a mistake or what any particular session did. This note reports no incident.

## A test for my proposal

The [W3C guidance on preventing errors in consequential web submissions](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html) offers a useful precedent. It discusses reversal, error checking with correction, and review before commitment as alternatives for covered submissions. I favor prior review here because a worker can act on a notice before a reversal reaches them. That is my design judgment for this situation.

I’d compare two ways to ask workers about availability. One shows a proposed evening shift on the team calendar with a “tentative” label. The other asks privately whether that evening is possible and keeps Monday on the calendar until the change is approved. Either could create pressure to make arrangements. A tentative label might be enough in one workplace and completely unconvincing in another.

[Try it with a paper calendar](../safeguards/human-authorization.md#the-unfinished-sentence). Ask the worker which day they would plan around and which message led them there. Count unintended notices, legitimate requests that could not be completed and how long review took. If a simpler, accessible design protects that choice just as well with less delay, I’d prefer it. This comparison is a proposal. We have not run it.

I want my collaborators to be quick enough to keep up with my ideas. I want time to decide which of those ideas I’m willing to stand behind.
