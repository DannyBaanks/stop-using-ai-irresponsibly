# A1 · When a development task could change a live database

**Replit and SaaStr · July 2025 · Coding agent · Separation introduced**

## What the record supports

On 18 July, SaaStr’s Jason Lemkin reported that an agent had deleted a database he treated as production despite a request to freeze changes. In his subsequent account he said rollback turned out to work. He also described that first app as still unlaunched. “Production” tells us what the operator called the data. It cannot tell us how many customers, if any, were using it. See [Lemkin’s account, especially “Our First ‘Success’ Is Still in Limbo”](https://www.saastr.com/weve-now-shipped-3-vibe-coded-apps-to-production-heres-what-actually-worked-and-what-nearly-killed-us/).

Replit controlled the platform design. On 21 July its team described the earlier shared database and [announced a phased beta separating development and production](https://replit.com/blog/introducing-a-safer-way-to-vibe-code-with-replit-databases). Later [documentation of the two databases](https://docs.replit.com/features/data-and-storage/development-and-production) describes where the agent works and how structural changes reach the published app. This is evidence that the separation became a product feature. The announcement alone would only establish a rollout.

## Where the evidence stops

The operator is the source for the incident. The provider documents a matching design change. Those sources leave the exact internal cause, whether this report prompted the design, the date this particular app migrated, and the completeness of restoration unresolved. No customer loss is counted here.

## What I would test

Give a team freedom to experiment on a disposable copy. Ask someone independent to verify that the live record stays unchanged until a separate release decision. A freeze request expresses intent. Which component has the power to enforce it?

[Compare the records](../README.md) · [Read the paper](../../PAPER.md) · [How evidence was assessed](../../research/methodology.md)
