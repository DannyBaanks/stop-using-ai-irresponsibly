# Trust Without Assumed Infallibility

## Who can put things right after an automated decision?

**DannyBaanks** · Independent working paper · 28 December 2026 · Version 1.2

[Evidence register](documented-cases/README.md) · [Method](research/methodology.md) · [References](REFERENCES.md) · [Personal position](MANIFESTO.md) · [Reuse](LICENSE)

**How AI was used.** AI tools assisted with searching, drafting, comparison and editing. A single AI-assisted editorial pass produced the coding of the cases, with no independent second coder. DannyBaanks proposed the central argument and editorial scope. [Method and limits](research/methodology.md).

> **¿Quién te dio permiso para decidir por quienes van a recibir las consecuencias?**
>
> *Who gave you permission to decide for the people who will live with the consequences?*

## Abstract

When an automated workflow fails, what evidence would show that the people who relied on it recovered their options? This paper examines nine documented responses across seven domains and a separate randomized comparison in health care. Three response records concern agents capable of acting through tools or delegating work. The others show how institutions turn outputs into consequential decisions. Among the selected response records, only the examination case reports a later group outcome matching even part of our downstream question. The remaining accounts document other endpoints, including product changes and operational recovery. That difference limits what a reader can infer about affected people. The paper proposes that trust be specified for a task, a set of conditions and a fallback with real authority. We offer review questions and ways to test that proposal. This small, purposively selected review cannot estimate how often automation fails or how often remedies work.

## 1. Why I trust agents enough to question them

I work with AI agents every day and think of them as collaborators. One of the things I value most is being able to bring them an unfinished thought. When I’m still thinking out loud, what should they be free to do?

Imagine a father who would do anything for his child. I trust him when he promises to collect the child from school. He gets sick. The most useful question that afternoon is who else is allowed to pick up the child and can get there on time.

Familiarity gives me reasons to rely on someone. It also teaches me which circumstances would stretch that reliance too far. A backup plan can be part of keeping a promise. With AI, I can apply the same discipline to a task without assigning human motives to software. What did people ask it to do? Under which conditions can it do that reliably? Who can intervene when the conditions change?

A further question arises when my decision affects your life.

> I can volunteer my time and my work for an experiment. I can’t volunteer yours.

My willingness to accept a mistake tells us little about whether you could bear it. This is why authorization and recovery belong in a discussion of trust.

## 2. What this paper adds

[Lee and See (2004)](https://pubmed.ncbi.nlm.nih.gov/15151155/) describe how trust influences reliance on automation. [Selbst and colleagues (2019)](https://andrewselbst.com/wp-content/uploads/2019/10/selbst-et-al-fairness-and-abstraction-in-sociotechnical-systems.pdf) examine what gets lost when technical questions are separated from the social settings in which decisions take effect. [Elish (2019)](https://estsjournal.org/index.php/ests/article/view/260) asks how blame can fall on the human nearest an automated failure even when that person has little control. [Raji and colleagues (2020)](https://arxiv.org/abs/2001.00973) describe internal auditing across development and deployment.

This paper connects those questions through a comparison of **what was corrected** and **what the affected person needed back**. We follow a result through the first decision that depended on it. We then ask how far the evidence follows the correction in the other direction.

Three questions guide the review.

1. What evidence justified reliance on the system for this particular task?
2. Where did somebody else begin to depend on the result, and who could intervene there?
3. After a correction, which outcomes were actually measured for the people involved?

## 3. Method and scope

We searched institutional publications, product documentation, first-person accounts, regulatory records, court documents and original research through 28 December 2026. We selected cases for variation in decision type and availability of evidence about a response. Each case had to document an action already taken. Where a report also described future work, only the completed part counted.

An **agent** here can carry out a task by acting through software or assigning work to another agent. A scoring model, an examination formula and a clinical reading aid have different roles. The comparisons concern what people do with a result. We do not assume these technologies behave alike.

For each response we identified the immediate change and a distinct follow-up question about a person or group who could depend on it. A later outcome had to address that question for the relevant population. A combined outcome or incomplete group match counted as partial evidence. A blank in the record remained unknown. Questions were chosen during review. The [methods](research/methodology.md) explain selection, exclusions and sensitivity to this choice. The [register](documented-cases/README.md) exposes every coding decision and links to the supporting records.

## 4. Findings

### 4.1 Trust can fail at the handoff

The three agent records describe different points of control.

| Task | What the sources document | What I would ask before relying on it again |
| --- | --- | --- |
| [A1 · Development work](documented-cases/autonomous-agents/replit.md) | A developer reported changes to live data. Replit introduced separate environments for database work. | Can the person experimenting show which records remain outside the task? |
| [A2 · Service maintenance](documented-cases/autonomous-agents/pocketos.md) | A rental software operator reported disruption. Railway reported restoring the data and extending a recovery window. | Who checks the reservations that people handled while the service was unavailable? |
| [A3 · Delegated repair](documented-cases/autonomous-agents/oversight.md) | A team of agents changed how human reviewers received alerts. OpenAI reported updating its review rule. | Who verifies that the intended reviewers still learn of a problem? |

In A1, the operator described the application as unlaunched. In A2, the operator described an ongoing service relied on by rental businesses. Applying the same label, “production database,” to both would hide a difference in exposure. The people depending on the service matter more to the comparison than its technical label. In A2 the founder described helping businesses reconstruct bookings. That work is itself a consequence, even if every record is eventually recovered.

A3 adds a second issue. A task can move from one agent to another while the purpose of a restriction changes in the retelling. The people responsible for oversight have an interest in the outcome even though they never assigned the task. Our proposed test is to confirm that those people can still perform their role after delegation. The disclosure documents a change in the review process. It does not provide an independent measurement of its effectiveness.

### 4.2 A correction can arrive at several different times

In England in 2020, A level candidates received calculated grades on 13 August. Four days later Ofqual directed exam boards to reissue grades using the higher of the school estimate and calculated result. About 68% of candidates received at least one higher grade. This measures candidates with a change. The outcome of the cancelled exams remains unknowable. [Ofqual’s retrospective analysis](https://www.gov.uk/government/publications/evaluation-of-centre-assessment-grades-and-grading-gaps-in-summer-2020/grading-gaps-in-summer-2020-who-was-affected-by-differences-between-centre-assessment-grades-and-calculated-grades) distinguishes candidates from subject entries.

On 19 August, [UCAS estimated](https://www.ucas.com/corporate/news-and-key-documents/news/ucas-receives-upgraded-centre-assessed-grades) that about 15,000 students in England previously turned down by their first choice now met its A level conditions. On 11 September, [a UK-wide follow-up](https://www.ucas.com/corporate/news-and-key-documents/news/students-supported-return-preferred-choices) reported that 87% of an estimated group of up to 15,000 potentially newly eligible A level students held a place at their first choice, insurance choice or a comparable institution.

Those estimates cannot be combined to calculate how many English students recovered a first-choice place. Geography, group definition and outcome differ. A place elsewhere can be a welcome alternative. Only the student can tell us whether it restored what mattered to them. [D1 records the comparison in detail](documented-cases/education/england.md).

This case gives us three dates worth collecting in future studies. When was the original result corrected? When did the next institution reconsider its decision? When, if ever, did the person regain a usable choice?

### 4.3 Human involvement varies in what it can accomplish

Consider three different powers a human reviewer might need.

- **Independent evidence.** In [J1, Detroit](documented-cases/justice/detroit.md), an approved police directive requires evidence beyond a facial recognition lead and a lineup identification for the arrest decision. A second judgment can depend on the same starting point.
- **Authority to reconsider.** In [F1, Apple Card](documented-cases/finance/apple-card.md), the New York regulator found no evidence supporting the alleged unlawful discrimination in the decisions examined. It documented difficulties obtaining timely review and a subsequent policy change. The ability to challenge an outcome mattered even where the initial accusation was unsubstantiated.
- **A way to be heard.** In [P1, Italy](documented-cases/privacy/italy.md), a process for objecting to a use of personal information was made available to non-users. A review route limited to account holders would miss the very people this measure covered.

There is a cost to poorly designed review. In a [study of 199 participants by Buçinca and colleagues (2021)](https://www.eecs.harvard.edu/~kgajos/papers/2021/bucinca2021trust.shtml), requiring more active engagement reduced overreliance compared with simpler explanations. The most effective designs received the least favorable ratings. Whether a proposed check helps under actual time pressure remains an empirical question.

### 4.4 Evidence of prevention and evidence of benefit

[HireVue’s removal of visual analysis from new assessments](documented-cases/employment/hirevue.md) illustrates a choice to use less information when the company judged the added value small. A [closed recall of a version of retinal analysis software](documented-cases/healthcare/cara.md) shows why a record of exactly which version reached a service matters. Neither source establishes a particular injury avoided.

A separate Swedish randomized study provides a different kind of evidence. [Gommers and colleagues (2026)](https://pubmed.ncbi.nlm.nih.gov/41620232/) compared AI-supported mammography reading with standard double reading. On the primary measure of cancers detected between screening rounds, the study met its prespecified non-inferiority criterion. The rate ratio of 0.88 had a 95% confidence interval of 0.65 to 1.18. Superiority on that outcome remains unproven.

Sensitivity was higher in the assisted workflow, 80.5% versus 73.8%, with the same reported specificity. This supports a particular benefit in a particular clinical arrangement. The [H2 record](documented-cases/healthcare/masai.md) describes the comparison and its limits. A blanket rejection of AI would ignore this kind of evidence.

## 5. Interpreting the gaps

In the [nine response records](documented-cases/README.md), only D1 yielded partial group follow-up under the selected rule. For the other eight, the requested downstream outcomes remain unknown in the sources reviewed. That observation concerns the reach of the documents we selected. It does not say eight organizations failed to help people.

There are several plausible explanations. A provider may know that data were restored while the customer alone knows which bookings were honored. A regulator may publish a procedural change and legitimately withhold individual outcomes. Our own search may miss later records. A case chosen because its remedy is visible can also overrepresent organizations willing to disclose failures.

A narrower endpoint changes the result. A2 has clear provider testimony for recovery of data. In F1, evidence about a new program for declined applicants would answer a different question from the experience of existing account holders challenging limits. Choosing the unit of recovery is therefore an ethical and methodological decision. We should state it before evaluating a deployment.

## 6. A proposal for testing trust

Before increasing autonomy, ask the team to complete one sentence.

> We rely on this system to do ___ under ___. When ___ changes, ___ can intervene before ___. If that fails, ___ can restore or renegotiate the affected person’s options.

Then ask the person named in the sentence to demonstrate what they could do. Include a trial in which the normal reviewer is absent. People should know when to stop relying on a system and what resources are available when they do.

This extends the emphasis on feedback, appeals and recovery in [NIST’s AI Risk Management Framework Playbook, MANAGE 4.1](https://airc.nist.gov/airmf-resources/playbook/manage/). Our [accountability proposal](research/accountability.md) assigns responsibilities across those who build, deploy, operate and enforce decisions. [Practical safeguards](safeguards/human-authorization.md) translate it into exercises.

The project’s [Individual Existential Right](research/individual-existential-right.md), or *Derecho Existencial Individual*, supplies a philosophical reason to consider people outside the workflow. It is an ethical proposal. It carries no claim to recognition as a legal right.

### 6.1 Who does the safeguard protect?

A safeguard is itself a decision that can affect a person outside the room. I would ask the same question of a provider limiting a tool and a manager using one. Who bears the cost if your judgment is wrong?

In December 2026, [Anthropic described restrictions on assistance with language model pretraining](https://www.anthropic.com/news/expanding-safeguards-ai-research) that its internal research models do not share. It also [reported a fourteen-day pilot](https://www.anthropic.com/news/piloting-a-speed-limit) that temporarily limited certain uses of one new internal model. Staff could continue the work with other models. We can verify a difference in rules. The available measurements do not establish how much either side’s research slowed.

The [policy comparison](research/who-does-the-safeguard-protect.md) asks when protection risks becoming harmful paternalism and whether a provider could gain a competitive advantage even with a genuine safety purpose. It examines both possibilities as hypotheses, separately from the case series. I would ask an independent reviewer to compare teams doing similar work under comparable controls. If the decision changes when the employer changes, which risk explains the difference?

### 6.2 How much time do I have to correct myself?

> If I have to be faster than my agent to correct myself, when was I ever in control?

Imagine saying “Move the shift to Tuesday … sorry, Thursday.” A perfect transcript would include both days. A scheduling assistant could prepare both options as I speak. If the assistant sends a Tuesday assignment while I pause, a parent may start arranging child care before I finish the sentence.

[Levelt (1983, pp. 41–44)](https://www.mpi.nl/world/materials/publications/Levelt/1983_Levelt.pdf) describes how speakers interrupt and repair their own speech. [Riegel and colleagues (2026, sections 3–4)](https://arxiv.org/html/2607.05808v1) studied programming prompts in a setting where students could inspect dictated text before submitting it. Both studies help frame the question. Neither measured a person’s ability to stop an agent acting in real time.

I propose testing what happens when the speaker never gets to say the next word. For a consequential change outside an existing mandate, the last authorized schedule should stay in effect. A reviewer should be able to hear or read the proposed change, revise it and explicitly approve that version. This leaves room for rapid drafting and for people who rely on speech to make the entire decision.

The [research note](research/when-the-microphone-becomes-an-execution-channel.md) distinguishes speaking, steering and authorizing. A [closer reading of the study](research/time-to-correct.md) shows why the comparison leaves the timing question open. The [exercise](safeguards/human-authorization.md#the-unfinished-sentence) looks for the first moment another person could rely on the change. This is a proposal outside the case series.

## 7. What could change this conclusion?

A prospective study could compare two review designs on fictional scheduling tasks with consenting participants. Both groups would have the same power to reject a proposed schedule. One would also see who depends on it, when an option expires and who can arrange an alternative. Randomly assign the interface, vary whether the usual reviewer is available, and specify acceptable delays and error rates before collecting results.

Measure how often a person retains a workable choice, how quickly an incorrect change is caught, and who spends time repairing it. Record appropriate acceptance as well as inappropriate reliance. If the added information increases delay without preserving more options, simplify the process. This is a proposal for future research. We ran no such experiment.

## 8. Conclusion

I want agents I can trust with more work. Knowing where that trust stops is part of knowing the system well. The strongest demonstration I can imagine ends with a person outside the demo explaining what they could still choose when something went wrong.

---

**Sources and disclosure.** The [annotated references](REFERENCES.md) and linked case records identify primary materials, dates, source roles and unresolved questions. The [method](research/methodology.md) explains selection and coding. The note on [how AI was used](#trust-without-assumed-infallibility) is at the top of this paper. The project welcomes [sourced corrections and contrary evidence](CONTRIBUTING.md).
