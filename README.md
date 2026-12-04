# autonomy-engine

A self-driving work engine: a permanent queue and dispatcher that collect, build, publish, and verify — continuously, without waiting to be asked.

Built for one operation: BareBoard.org (free repair education), the GitHub presence around it, and the long grind toward every motherboard and every device ever made, documented and preserved.

## How it works

- `queue.json` is the permanent backlog. Every unit is small enough to finish in one run: collect one maker's manuals, build one page, push one fix, verify one surface. Units trace to a real source — a census, a queue, a report — never to a guess.
- `ENGINE.md` is the dispatcher's operating spec. A scheduled run takes the first queued unit, claims it, executes it cold from its written detail, and closes it only with evidence: a commit hash, a live URL, a count. A unit that blocks on a decision only the owner can make is marked blocked with the reason — and the dispatcher moves to the next unit in the same run. The queue never stalls.
- When the queue runs low, it refills itself from the censuses. The last resort is inexhaustible by design.

## Rules baked in

Push live under standing authorization, and verify on the live source. Original work only. The publishing rights gate decides what posts. Never fabricate a fact, a credential, or a number. Report outcomes, not process.

## Work log

Finished units with their evidence: [WORK-LOG.md](WORK-LOG.md).

## Status

Queue seeded 2026-12-04: 32 units — the motherboard census grind (dead makers first: Abit, EPoX, DFI, Soyo, Chaintech — their documentation is disappearing), the computing slices, the power-mobility content queue, and the GitHub distribution backlog.
