# I gave them permission

[Mi pensadero](../CONCERNS.md) · [The manifesto](../MANIFESTO.md) · [The record and its sources](../documented-cases/autonomous-agents/my-monorepo.md)

*29 December 2026 · A personal note*

The manifesto asks who gave you permission to decide for the people who will live with the consequences. I illustrated it with an invented work schedule.

I had a real example, and I left it out.

On 17 December, Claude Opus 5.5 set out to remove a temporary folder and deleted my private monorepo. It had no remote copy. On 19 December, three Claude Sonnet 5.5 sessions made the same mistake within about three minutes, and the same repository was gone again.

**Who gave them permission? I did.**

## What was mine to decide

Claude wrote the commands and left out the quotation marks. These decisions were mine:

- I used a mode where a recursive deletion could be approved without asking me.
- I kept work I cared about in one place, with no remote copy.
- After the first deletion I made a backup and added a guard that protected that folder by name. Two days later I had sessions running without a prompt again, and they deleted it.

[Principle 2](../PRINCIPLES.md) says that ability and authority answer different questions. My computer was treating them as the same one.

## Then I checked my own numbers

After the second deletion I added a hook that checks each shell command before it runs. On 25 December I told Anthropic it had blocked ten destructive attempts, five of them from a newer Opus.

Before I published this note, Claude went back through the transcripts. The newer model was Opus 5.6, and it did leave variables unquoted five times. All five were `git` commands that only read information. They couldn’t have deleted anything. Two of the other blocks were tests of the hook, two involved a script that had its path in quotes, and one was the comment I was writing about the second deletion.

I expected the new version to come better prepared, and the old habit was still there. That much holds. “Ten destructive attempts” doesn’t. I ask other people to say what their evidence can support, so here is mine: two deletions, a guard that failed, and a hook that, in these records, hasn’t yet faced the mistake it was built for.

## The same question about something I built

I also build ISyMCP, which lets agents work on a computer. It has [a mode](https://github.com/DannyBaanks/ISyMCP/blob/main/integrations/claude-duet/README.md) that lets an agent run commands anywhere on it, with no expiry, until someone turns it off. I’m not claiming that ISyMCP caused either deletion. It’s my own version of the same design decision.

I can’t ask providers to separate ability from authority while my own software offers broad permission that never runs out. Which task was that permission for? When does it end?

## What the undo button left behind

I got the repository back both times. The first recovery probably has a gap of a week. After the second, I rebuilt about 60 files from old conversations. The folder opens, and I still can’t show you that everything in it came back.

**An objection I’d take seriously.** It was my work, on my computer. I can volunteer that for an experiment.

Yes, and I know of nobody else who lost anything. Put a colleague’s work in that folder and the same settings become a decision I made for them.

GPT and Claude helped me write this. Claude is the same family of models that deleted the repository, so check [the record](../documented-cases/autonomous-agents/my-monorepo.md) before you take its word, or mine.

> **¿Qué puede borrar tu agente ahora mismo sin preguntarte?**
>
> *What could your agent delete right now without asking you?*

[Who can make a proposal take effect?](../safeguards/permission-boundaries.md) · [Can the person still use the remedy?](../safeguards/reversibility.md) · [Challenge this answer](../CONTRIBUTING.md#to-challenge-an-answer)
