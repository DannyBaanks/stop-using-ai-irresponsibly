# What worries me about AI

[Home](README.md) · [Working paper](PAPER.md) · [Case register](documented-cases/README.md) · [Corrections](CONTRIBUTING.md)

I spend my days working with AI agents. I like having collaborators who can take an idea in several directions while I’m still figuring out the question. Sometimes one of those directions makes me change my mind. I want to keep that freedom, including the freedom to say I was wrong.

This is where I collect the questions that follow me back to work. Some come from personal experience. Others come from reading what happened to someone else. Each entry links to the argument or evidence behind it and names something that could change my view.

I want to keep the moment an answer stops working. Each objection below tests an answer and opens another question. You can [challenge the argument too](CONTRIBUTING.md#to-challenge-an-answer).

## What could my agent delete without asking me?

**A question for me.** In December, agents I was running deleted my own repository twice. Claude wrote the commands. I chose the settings that let them run. Which of those choices would I defend if the work had been yours?

**Objection.** An approval for every command would wear me out, and I’d start approving without reading. Which few actions deserve a refusal that neither the agent nor I can skip in a hurry?

[I gave them permission](research/i-gave-them-permission.md) · [What the reports support](documented-cases/autonomous-agents/my-monorepo.md)

## What does the software on my computer know about me?

**A question about both sides.** A company put a fraud check in an app I use, and I couldn’t read what it did. I published a tool to tell people whether it had run. My tool overstated what one file meant. Who checks the person who does the checking?

**Objection.** A detailed notice can help the people committing fraud. How much can a company explain before the protection stops working, and who gets to decide that it’s enough?

[A fraud check that people couldn’t read](documented-cases/privacy/umber-finch.md) · [Who does the safeguard protect?](research/who-does-the-safeguard-protect.md)

## Who owns reality when a warning goes unseen?

**A question about evidence.** My log records a change of color. A colleague says she couldn’t tell that pressing the button would send a draft to the whole team. Which of us gets to decide whether I warned her?

**Objection.** My colleague can be mistaken about what the software did. I can be mistaken about what my log proves. I’d ask her what she expected and check the actual delivery separately. If our accounts are compatible, why did my review process treat one as evidence against the other?

[El uróboros expansivo](research/el-uroboros-expansivo.md) · [The expanding ouroboros](research/the-expanding-ouroboros.md) · [Try the button exercise](resources/for-developers.md#what-does-the-button-mean)

## Who gets to break the circle?

**A question about feedback.** I want a consequence to find its way back to someone who can change the decision. But I can close every complaint by confirming that my software works as designed. Where can someone challenge the design itself?

**Objection.** The person affected may want to leave. If my only way to improve requires them to stay, I’ve given them another job. What would I have to learn to do without them?

[Where the metaphor runs out](research/the-expanding-ouroboros.md#an-objection-to-my-own-snake) · [Who can change the rule?](research/who-authorizes-the-auditor.md)

## What would count as a successful explanation?

**A use of AI I want.** I’d like an agent to explain a service agreement in words I understand. If I understand it and decide against signing up, would the people who built the agent count that as a success?

**Objection.** A clear explanation can still leave me unable to use the service as promised. Who in the company would try the whole sequence, from the question I asked to the files I expected to get back?

[Compare two explanations of the same fictional clause](research/who-checks-the-explanation.md) · [Responsibility across teams](research/accountability.md)

## What did you agree to when you chose my software?

**A question for me.** “Nobody has to use it” is an easy thing to say when I’m the one who built it. If you asked my agent to edit a document, what did you have every reason to expect it would leave alone?

**Objection.** I can’t anticipate every use or promise a perfect release. But I can tell you what I tested, make it possible to limit the change and help put things right when I get it wrong. What would you need from me if the software did exactly what I designed it to do and the design was the problem?

[What I owe my users](research/what-i-owe-my-users.md) · [Question a design decision](CONTRIBUTING.md#to-challenge-an-answer)

## Does a greater duty to protect give me more authority?

**A question about the job.** I expect a butcher to handle food with care. That duty comes with the work. If a system I build becomes part of somebody else’s daily routine, what precautions should become part of mine?

**Objection.** Preventing some harms may require me to intervene quickly. How could I make that intervention narrow, temporary and open to challenge, especially if I benefit from keeping it in place?

[The limits of the butcher analogy](research/what-i-owe-my-users.md#where-the-analogy-stops) · [Who can question the rule?](research/who-authorizes-the-auditor.md)

## Can I finish my thought?

**A design concern.** I want an agent to start sketching while I talk. I worry about the moment a half-finished sentence changes someone else’s plans. In a demonstration, I’d like to see the speaker stop halfway, correct a word and walk away. What reached the person on the other end?

[Speech, timing and permission](research/when-the-microphone-becomes-an-execution-channel.md) · [What the study measured](research/time-to-correct.md) · [An exercise anyone can try on paper](safeguards/human-authorization.md#the-unfinished-sentence)

**Objection.** I could have agreed in advance to let the agent handle routine changes. Making me repeat that decision every time could make the tool harder to use. Which change would take us beyond what I agreed to?

## What are we teaching people to copy?

**A responsibility I share.** When I show someone how fast I can work with an agent, I choose what they get to see. I worry that I can teach them to repeat a shortcut without showing them the limits that made it reasonable in my workspace. I’d like a first-time user to be able to reproduce the safeguards from the same demonstration, including what happens when a decision is still open.

[Responsibility for a public demonstration](research/when-the-microphone-becomes-an-execution-channel.md#the-responsibility-of-the-people-who-promote-the-workflow) · [Questions for developers](resources/for-developers.md)

**Objection.** A five-minute demonstration can’t teach every setting. Which protections would someone following along get by default, and which missing one would make my example unsafe to copy?

**A way to find out.** Give someone the short version of the demonstration and an ordinary installation. [What reaches them first, the shortcut or the safeguard?](research/when-hype-outruns-reasoning.md)

## Who can step in if the person I trust can’t?

**A personal principle.** Someone I trust can mean every word of a promise and still be unable to keep it. I can be just as mistaken about what I’ll be able to do tomorrow. Before I promise that someone will review an agent’s work, I want to see how the person waiting for help gets an answer when the usual reviewer is away.

[Trust without assumed infallibility](research/trust-without-assumed-infallibility.md) · [Who can step in](research/accountability.md)

**Objection.** The substitute might be available immediately and still lack the power to change anything. What can they do for the person waiting before the deadline passes?

## How far does my permission travel?

**A question about delegation.** I want agents to divide difficult work among themselves. I also want the person responsible for oversight to know when a task changes hands. A useful demonstration would follow one instruction through the whole team and show who still has the power to question the result.

[A documented change to oversight](documented-cases/autonomous-agents/oversight.md) · [A delegation exercise](safeguards/delegation.md)

**Objection.** Every handoff could honor my instructions exactly, even if I had no business making the decision in the first place. [Who gave me that authority?](research/who-authorizes-the-auditor.md)

## What did the undo button leave behind?

**A question about evidence.** A corrected grade and a place at the university a student chose are different outcomes. I want to follow the correction until we know which choices the student actually regained. I’d revise my account if a follow-up tracked the original applicants to those outcomes.

[England’s grading reversal](documented-cases/education/england.md) · [How consequences travel](research/consequence-propagation.md)

**Objection.** Someone might now prefer the alternative they found. If I automatically restore the original arrangement, whose choice have I restored?

## Who decides what counts as protection?

**An open policy question.** I welcome safeguards that protect people from risks they never agreed to take. I worry when the same institution sets the limits for others and grants exceptions to itself. Independent evidence comparing similar work under similar conditions could justify different rules or make a case for changing them.

[A comparison of public restrictions and an internal pilot](research/who-does-the-safeguard-protect.md) · [The ethical position behind the question](research/individual-existential-right.md)

**Objection.** One team may have safeguards another team lacks. If both teams could demonstrate the same protections, would the restriction still follow the name on the door?

## What would we lose by saying no?

**A question I owe the reader.** People can lose something valuable when a useful system is withheld. A Swedish screening trial gives me a reason to take that possibility seriously. I want to know which people benefited, under what conditions, and whether the benefit survives a change in setting.

[What the trial measured](documented-cases/healthcare/masai.md) · [What the comparisons can support](research/methodology.md)

**Objection.** A benefit averaged across a group can leave some people worse off. Whose experience would lead me to narrow a recommendation that helped others?

## Who gave authority its authority?

**An open philosophical question.** I keep returning to a problem that resembles Russell's paradox in its structure, though it is not the same formal contradiction. An authority sets the rules for who may exercise authority. But what legitimizes that authority? If a higher authority validates it, what legitimizes the higher one? If two authorities validate each other, what validates the arrangement they form?

The question becomes practical when applied to AI systems. A system can follow every rule, pass every audit and enforce every permission exactly as designed while the original rules remain unjustified. Technical verification can establish whether a rule was followed; it cannot, by itself, establish whether the rule deserved to govern.

Delegation adds another layer: if I do not have legitimate authority to decide something on another person's behalf, what gives me the authority to delegate that decision to an AI system?

I do not have a complete answer. I want to keep the question open rather than disguise a provisional position as a finished proposal.

[The authority recursion and its limits](research/authority-and-legitimacy.md) · [Individual existential rights](research/individual-existential-right.md) · [Delegation](safeguards/delegation.md)

### Would a veto for everyone solve it?

**Objection.** Two people need the same evening off. Each can veto a schedule that puts them on duty. While everyone waits, both may lose the chance to make plans.

**Where that leaves me.** I can accept a decision deadline and still question the rule that settled the dispute. Who could change that rule if it also protects the person who wrote it?

[Follow the objections through a fictional shift dispute](research/who-authorizes-the-auditor.md) · [Add a counterexample](CONTRIBUTING.md#to-challenge-an-answer)

---

When I add a concern here, I’ll say what I value, who might bear the cost and what evidence would make me reconsider. A question can belong here while the evidence is still incomplete. The [case register](documented-cases/README.md) has its own [requirements](research/methodology.md).
