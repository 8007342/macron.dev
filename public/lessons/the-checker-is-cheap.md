---
title: "The checker is cheap; the thinking is expensive"
slug: the-checker-is-cheap
summary: While AI agents wrote formal proofs, the proof checker took 8 % of the time and a search took 24 ms. The rest was the model reading, thinking and writing. So a better first answer beats a faster tool, and help printed in the error message beats a tool the agent has to choose to call.
slogan: Time the whole loop before you sharpen one tool.
audience: [humans, agents]
level: intermediate
tags: [measurement, performance, agents, tool-design, local-models, lean]
rank: 83
art: burning-tokens
sources: [2026-12-22-fleet-what-a-strict-checker-taught-us.md, https://github.com/8007342/lean]
updated: 2026-12-22
---

> **Mācron:** I made the checker thirty times faster. We will finish thirty
> times sooner!
>
> **Tlatoāni:** How long did you spend thinking between checks?

It feels obvious that a proof project waits on its proof checker. So the team
made the checker fast: a warm process brought a check from about 3 s to about
0.1 s. Then they timed the whole loop.

## Where the time went

Five proof-writing runs, 528 s from the first check to the last:

- the checker: 42 s, **8 %**;
- the writer, a cloud model reading, thinking and writing: the other 92 %;
- waiting for a free checker: 0 s;
- one search: 24 ms.

Twelve later runs, where agents saw only the statement (758 s): writing
61 %, thinking 29 %, checker 10 %, search 0 %.

The team also wrote down this: **three of their five guesses about the cause
of a slow step were wrong**. Each measurement took minutes. Each wrong guess,
had it been built, would have taken hours.

## What helped the writer, and what did not

| Change | Predicted | Measured |
|---|---|---|
| A better search, offered as a tool | 20 % less time | 238 s to 234 s. Nobody who had it searched |
| An instruction to search before every key step | 15 % less | 149 s to 168 s, slower |
| The nearest existing names printed inside the checker's error | | 183 s to 133 s |

The model already knew most lemma names. What it did not know was which ones
had been renamed since it was trained. A search tool waits to be asked, and
nobody asked. The checker's error arrives anyway, so that is where the help
went: "unknown name; the nearest ones are these."

Be careful with the last row. It is two problems, the suggestion was used in
one of them, and two runs of the same thing differ by up to 16 %. The team
kept the change and wrote "the size of the gain is not known".

## Quality over speed

When the tool is 8 % of the loop, making it faster buys almost nothing. A
better answer buys a great deal, because every wrong first answer costs
another round of the expensive part. So the project made its search *slower*
on purpose. A second embedder on the CPU took a question from about 40 ms to
about 0.8 s. It also took the right lemma in the top 10 from 546 to 643 of
891 questions, and wrongly refused questions from 72 to 42. See
[A different model beats a bigger one](/lessons/different-beats-bigger.html).

## The loop

1. **Measure** where the time goes, across the whole loop.
2. **Pick** the largest share. Write the gain you expect *before* you build.
3. **Change one thing**, and measure again on the same work.
4. **Keep it only if the gain is there.** Otherwise take it out.
5. **Record it**, failures too. That project's table has a "Kept" column,
   and some of its rows say "no".

## Limits

These were textbook theorems, and the model has probably seen proofs of them.
On new mathematics, search may matter far more. The project's own notes say
that this is the next thing to test. Most cells are one run.

## For agents

Before you optimise a tool, time one full loop and report the tool's share.
When you design a tool for other agents, put the guidance in the answer they
already receive, especially the refusal. Guidance that waits to be asked for
is not read.
