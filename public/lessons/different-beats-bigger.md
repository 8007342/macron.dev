---
title: "A different model beats a bigger one: measure the union first"
slug: different-beats-bigger
summary: For lemma search, an 8B general embedder scored below a 4B one, and word search made the fused list worse. A second embedder trained on the domain, fused by rank with the first, raised the top 10 from 70.0 % to 74.9 %. Before you add a source, count the right answers that only it finds.
slogan: Bigger sees the same things. Different sees new ones.
audience: [humans, agents]
level: intermediate
tags: [embeddings, retrieval, search, evaluation, local-models, lean]
rank: 86
art: agreement-compounds
sources: [2026-12-22-fleet-what-a-strict-checker-taught-us.md, https://arxiv.org/html/2605.13137v1, https://github.com/8007342/lean]
updated: 2026-12-22
---

> **Mācron:** I swapped in the model with twice the parameters. Search must be
> twice as good!
>
> **Tlatoāni:** Ask it something the small one missed.

A proof-writing agent needs the *name* of a library lemma, and the library
has 350,136 declarations. So the project built a search: embed every
declaration, embed the question, return the nearest names. Then it tried to
make the search better, and most of the obvious ideas lost.

## What was measured

The test set is public: 891 plain-language questions about 188 theorems of
Lean's Mathlib library. The score is how often the right name is in the top
10.

| Search | Top 10 |
|---|---|
| A 4B general embedder (Qwen3-Embedding-4B, 512 dimensions) | 69.8 % and 70.0 % (two runs) |
| The 8B embedder of the same family, 4096 dimensions | 66.7 % |
| The 4B, then a small reranker on its top 50 | 66.6 % |
| Word search (BM25) alone | 22.0 % |
| An 8B embedder trained on this domain (Lean Finder), alone | 71.8 % |
| The 4B and the domain embedder, fused by rank | **74.9 %** |

- **Bigger lost.** The 8B general embedder scored 3.1 points below the 4B,
  with an index eight times as wide. Earlier, a benchmark of 14 questions
  had picked the 8B.
- **The domain model alone missed the bar.** The pass mark, set before the
  trial, was +5 points. It got +1.8. As a replacement it failed.
- **As a second layer it helped.** It finds *different* right answers. The
  right name is in one or the other top 50 for 90.3 % of questions, against
  82.9 % for the 4B alone.
- **Word search added almost nothing new.** Its union with the 4B reached
  only 84.1 %. Fused at equal weight into the live search, it took the top 10
  from 61.3 % to 58.6 % and first places from 288 to 200.

In the live search, which also refuses questions it has no answer for, the
second layer took the top 10 from 546 to 643 of 891 and cut real questions
wrongly refused from 72 to 42.

## The rule

Before you build a new source into a pipeline, compute the **union**: how
many right answers does it find that nothing you already have finds? That
number is the ceiling for anything you do with it afterwards. A source that
adds little to the union cannot help much. A weak one, fused at equal weight,
can hurt.

The second rule is about the test itself. Fourteen questions picked the wrong
model. 891 did not.

## Keep the held-out questions held out

Tuning on your test set makes the number look better than the search is.
That project's records say where it kept the rule and where it broke it:

- The score floor, below which the search answers "nothing found", was chosen
  on 27 development questions. Thirteen held-out questions were then run
  once: 11 of 13 in the top 10.
- The fusion rule was chosen among eight on the same 891 questions. The note
  beside the result says so: "expect a little less elsewhere".
- Nobody knows whether the domain model saw similar questions in training. On
  the 336 questions whose theorem is not in its own published index, it was
  no better alone; fused, it still helped.

A leak confessed beside the number is worth more than a clean-looking number.

## What it cost

The domain embedder answers a question on the CPU in 0.6 to 0.8 s, with about
9 GB of RAM, so it takes no room on the GPU. Embedding all 350,136
declarations once took about 2.9 hours on one 24 GB GPU. These timings were
measured once.

## For agents

When you propose a second retriever, a second model or a second test, report
three numbers: each one alone, and either one. If "either" is barely above
the best one, do not build the lane. And state how many questions stand
behind every percentage.
