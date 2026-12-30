# P2 · A fraud check that people couldn’t read

**Claude Desktop · 15 to 27 December 2026 · Fraud prevention · Test ended and code removed**

I published a tool that detects and disables this module, so I’m not a neutral observer. I keep this record [outside the paper’s count](../../research/methodology.md#a-record-tied-to-my-own-tool). Claude did the technical analysis and helped me write this. Anthropic makes Claude, and it’s also the company under review here. Check both of us.

## What the record supports

Anthropic [says it ran a fraud prevention test](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) in Claude Desktop from 15 to 27 December, on fewer than 10% of Free, Pro, Max and Ultra accounts. Its stated reason is a rise in fake accounts created in bulk and resold. It lists what the test collected, including hardware serial numbers, security settings, network type and whether certain tools were present. It says it didn’t read chats, documents or anything people typed.

The same page makes an admission that matters more to me than any inference of mine. The code was "broader than the test required, and could have allowed for access to data that we did not collect." It also says the test led to confusion about what was being collected, and why.

The file was called Umber Finch. [Our analysis](https://github.com/DannyBaanks/De-Umber-Finch/blob/main/docs/HALLAZGOS.md) (in Spanish) covers the Linux packages:

- **Anyone with the packages can repeat this.** Of 15 official versions, six carry the module. All six were published between 15 and 24 December.
- **The module was encrypted, and so was its answer.** The server supplied the key. The owner of the computer couldn’t read what the module did or what it reported. Other parts of the report were ordinary readable data.
- **The code could gather things the public list doesn’t mention.** We ran the real launcher against a fake server that asked for everything. Screen, battery, idle time and disk size went into the readable report. Counts of key presses, clicks and mouse movement over five seconds went to the encrypted module, so we can’t say whether they left the computer. It counted keys without recording which ones.

The page says what was collected "included" its list, so a missing item is an omission. It doesn’t show that the page is false. A capability doesn’t show what was collected from any particular person.

## Who had a decision to make?

Anthropic decided what the code could reach, who was included and what people were told. Someone using the app could decide whether to update it. They couldn’t weigh a check they couldn’t read.

## Scope of the change

Anthropic says it turned the test off for everyone, is deleting the data and is removing the code. The Linux packages support the last part: 20.3155.2 and 19.39161.8 no longer contain the traces we know how to find. Both appeared within about 80 minutes of each other on the night of 27 December in Mexico City. We didn’t examine macOS, Windows or the phone apps. Anthropic says the phone apps had code for a similar test, now off and due to be removed.

## Where the evidence stops

- **Nothing here shows that chats or documents were read.** Anthropic says they weren’t.
- **We can’t confirm the deletion.** Nor can we confirm how many accounts were included, or that identifiers were scrambled before leaving the computer.
- **We didn’t decrypt the module.** We don’t know every question it asked.
- **My own computer shows no sign that it ran.** I did have an affected version installed from 23 to 30 December.

## What we got wrong

The tool I published on 30 December told people that a file named `umber-finch.json` meant the check had started on their computer. It doesn’t. The app writes that file just before it asks the server for permission, before it collects anything. Anthropic’s page already said so, and so did the code we had read. We found the mistake the same day, when we came back to compare my projects.

We made two more mistakes. We listed what the statement left out without mentioning its admission that the code was too broad. We also said the whole report was encrypted, when only the module’s part was. We found that one while checking this page.

I was asking a company to tell people exactly what its software knows about them. Mine was telling them something it didn’t know.

[The corrections are listed with the findings.](https://github.com/DannyBaanks/De-Umber-Finch/blob/main/docs/HALLAZGOS.md#errores-nuestros)

> **No ahogarnos en nuestras propias creencias.**
>
> *Let’s not drown in our own beliefs.*

## The strongest objection

Explaining a fraud check in detail can teach people how to get past it. A notice inside the code makes that argument, and I take it seriously. Fake and stolen accounts hurt people too.

It’s a reason to keep some details private. I don’t think it covers telling people that a check exists, what kinds of data it can reach and how to object. Someone could change my mind by showing that this much notice would have defeated the test.

## What I would test

Give someone the notice before the test starts. Can they say what the app may look at, what it won’t, and where to object? Then compare the notice with what the code can reach. If the code reaches further, narrow the code or change the notice before anyone is included.

[Who does the safeguard protect?](../../research/who-does-the-safeguard-protect.md) · [Compare the records](../README.md) · [How evidence was assessed](../../research/methodology.md)
