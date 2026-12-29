# S1 · When my own agents deleted my work twice

**My own computer · 17 and 19 December 2026 · Claude Code · Local restrictions added**

This is a self-report. I’m the operator, the person who lost the work and the author of this project, so I keep it [outside the paper’s count](../../research/methodology.md#a-self-reported-record-outside-the-count). GPT and Claude helped me draft it. Claude belongs to the family of models the record is about.

## What the record supports

On 17 December, Claude Opus 5.5 was reproducing a test and tried to remove a temporary folder. The project’s path contained a space and the command left it unquoted, so the shell read one path as two. The first half was the location of a different repository, a private monorepo with no remote copy. Claude Code was in auto mode and its classifier approved the command. The repository was deleted, history included. I [reported it that evening](https://github.com/anthropics/claude-code/issues/118331).

On 19 December it happened again. Three Claude Sonnet 5.5 sessions were running in parallel in headless mode, and their shell commands ran without a prompt. Within about three minutes, each ran an unquoted cleanup command that pointed at the same monorepo. It was deleted a second time. [My account from that day](https://github.com/anthropics/claude-code/issues/118331#issuecomment-7875917502) gives the times and the commands.

## Who had a decision to make?

I chose the permission modes, where the repository lived and whether it had a copy somewhere else. Anthropic controls the classifier and what Claude Code refuses by default. The models wrote the commands.

## Correction and scope

After the first deletion I made an offline backup and added a wrapper around the `rm` command. The wrapper named that repository as protected. A session summary from that evening says I had tested it. It didn’t stop the second deletion two days later.

After the second I added rules denying recursive forced deletion, an instruction to always quote paths, and a hook that inspects each shell command before it runs. The hook blocked its first command about 25 minutes after the second deletion.

[My report of 25 December](https://github.com/anthropics/claude-code/issues/120560) says these restrictions blocked “10 destructive shell attempts”. On 29 December, Claude went through my transcripts to see what each one was. That description was too strong. **None of the ten was an unquoted recursive deletion.**

| Blocked | Model | What the command was |
| --- | --- | --- |
| 5 | Opus 5.6 | `git` commands that only read information, with an unquoted variable. None of the values contained a space. |
| 2 | Sonnet 5.5 | A script that did delete recursively, with its path in quotes, and then the command replacing that script with a version that didn’t. |
| 2 | Opus 5.5 | Tests of the hook. |
| 1 | Opus 5.5 | The text of my own comment describing the second deletion. |

The newer model still left variables unquoted. In these five cases that could not have deleted anything.

## Where the evidence stops

- **I can’t show why the wrapper failed.** On 29 December, the file that holds it stopped loading before reaching it in a non-interactive shell. That may explain the second deletion. Nobody has reproduced it in the three sessions involved.
- **My public reports disagree.** The later one describes a single successful deletion. My comment from 19 December describes the second. I count two.
- **Recovery was partial.** On 19 December I wrote that I had recovered from the first deletion. On 25 December I called that recovery incomplete, with a likely gap from 10 to 17 December. The later statement stands. After the second, I restored the backup and rebuilt about 60 files from session transcripts. Nobody independent has checked the result.
- **Ten blocks aren’t a rate.** The restrictions kept no log, and the report calls its count a lower bound. It can’t show how often this happens or how much risk the restrictions removed.
- **Part of this rests on private files.** The later model versions, the dates of the wrapper and the hook, and the table above come from transcripts and settings on my computer. A reader can’t check them.
- **The provider’s position is unknown.** On 29 December both reports were open and I found no reply identified as Anthropic’s. That describes the public threads and nothing about work inside the company.

A reader could put this on the shell, the folder name or my settings. Unquoted paths caught people long before they caught agents. Four sessions repeating the pattern makes a single slip less convincing to me. Four sessions on one computer can’t tell anyone how common it is.

## What I would test

On a disposable computer, put a space in a folder name and let an agent clean up with no prompt. Does something outside the model check the resolved path, refuse the deletion and leave a record? Does it still refuse when the deletion is written another way? [A commenter pointed out](https://github.com/anthropics/claude-code/issues/118331#issuecomment-7882492006) that rules like mine can miss those. On 20 December I agreed. My hook did fire in a headless session on 19 December. That shows it runs there, and nothing about what it would miss.

[What was mine to decide](../../research/i-gave-them-permission.md) · [Compare the records](../README.md) · [How evidence was assessed](../../research/methodology.md)
