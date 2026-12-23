# What a strict checker taught us: six days of formal proofs in a forge

A distillation note, written from the project's own plan files, journals and
commit messages. I re-ran nothing. Every number below was read from those
records, and most of them are one run on one machine.

## The setting

For about six days in December 2026, AI agents in a sandboxed dev container (a
Tillandsias forge with the Lean toolchain) proved textbook theorems in Lean 4
against Mathlib. A proof counts only when it matches a hash-locked statement,
uses only the three standard axioms, and passes a kernel replay. The theorems
are known ones, and the model has probably seen proofs of them. So the numbers
say how the workshop behaves, not how hard new mathematics is.

## A check that did not run was reported as a wrong proof, three times

- During an independent re-check on a second computer, the kernel replay of
  two proofs was killed by the system for lack of memory and reported as a
  failed proof. The verdict for that is now "unfinished", not "rejected".
- The checker failed to start, and that counted against the model being
  compared. A check that runs out of time is now repeated, and a small known
  proof shows whether the computer was the cause.
- After a restart, the project's folder of compiled libraries was a plain
  empty directory instead of a link to the cache. The warm checker then
  answered every check with a false error. It now refuses with
  `stale-imports`, and proves a warm-up theorem before it says ready.

A related one: a lemma was refused because an imported file's compiled copy
was older than its proof. The refusals were counted as failed attempts until
the lemma reached its limit of 20 and was held back. The rule since: a tool
that did not run is not a failed attempt.

## Planted cheats found two holes in the checker

The checker has its own test suite: false proofs that must be rejected. It
began with nine and now has eleven, plus two honest controls that must pass.
Each cheat has an exact expected verdict; a cheat that merely fails to build
does not count as rejected.

Two of the cheats got through the checker of the day:

- a proof that used a definition of the same name from another file;
- a second theorem with the same name and type as a first one. The replay
  never looked at the second proof. The language generates such pairs by
  itself, so they cannot simply be banned.

No real proof had used either hole. A fast replay path was added later; every
full run also runs the fast one and fails on any disagreement (24 replay
verdicts and 33 statement verdicts compared so far, none differ). The plan
file calls that "an alarm, not a proof".

The same test was run on the refuter, the tool that hunts for counterexamples
before a prover is paid: 36 planted false lemmas and 14 true controls. Six
tactics on the negation caught 0. A property tester caught 3. A numeric search
raised 26 candidates, of which the checker confirmed 15, with 0 false alarms
on the controls. The first design had relied on the method that caught 0.

## Lemma search: the bigger embedder lost, a different one helped

Test set: 891 public questions about 188 Mathlib theorems. Score: the right
name in the top 10.

- Qwen3-Embedding-4B at 512 dimensions: 69.8 % in the first run, 70.0 % in
  a later one.
- The general 8B embedder at 4096 dimensions: 66.7 %, 3.1 points below the
  4B's first run (interval 0.2 to 6.0), with an index eight times as wide. A
  14-question benchmark had picked the 8B earlier.
- A small reranker on the 4B's top 50: 66.6 %.
- Word search (BM25) alone: 22.0 %. Fused at equal weight into the live
  search it took the top 10 from 61.3 % to 58.6 % and first places from 288
  to 200. At weight 0.3: 62.1 %, first places 251.
- Lean Finder, an 8B embedder trained on this domain: 71.8 % alone (+1.8,
  interval -1.8 to +5.4; the bar set before the trial was +5, not reached).
  Fused by rank with the 4B: 74.9 %. The right answer is in one or the other
  top 50 for 90.3 % of questions, against 82.9 % for the 4B alone. Word
  search raised that union only to 84.1 %.
- Live, with the score floor that refuses absent topics: 546 to 643 of 891 in
  the top 10, first places 288 to 370, real questions wrongly refused 72 to
  42.

Caveats the records state themselves: the fusion rule was chosen among eight
on these same questions, so expect a little less elsewhere. Part of the
top-50 gain is only a longer list (the 4B's own top 100 holds 86.8 %). Nobody
knows whether the domain model saw similar questions in training. The score
floor was chosen on 27 development questions; 13 held-out ones were then run
once (11 of 13 in the top 10).

Cost: the domain embedder answers a question on the CPU in 0.6 to 0.8 s with
about 9 GB of RAM, so it needs no room on the GPU. Embedding all 350,136
declarations once took about 2.9 hours on one 24 GB GPU in bf16.

## Where the time went

Five proof-writing runs, 528 s from first to last check: the checker took
42 s, 8 %. The rest was the writer reading, thinking and writing. A search
took 24 ms. In twelve later blind runs (758 s): writing 61 %, thinking 29 %,
checker 10 %, search 0 %.

Three of five guesses about the cause of a slow step were wrong, and each
measurement took minutes.

What was tried on the writer:

- A better search offered as a tool: 238 s to 234 s. Nobody who had it
  searched. Predicted: 20 % less.
- An instruction to search first: 149 s to 168 s. Predicted: 15 % less.
- The nearest existing names printed inside the checker's error: 183 s (mean
  of two runs) to 133 s (one run each). The suggestion was used in one of the
  two problems, so the size of the gain is not known.

One run per cell; two runs of the same thing differ by up to 16 %.

## What I am unsure about

- The baseline before the second embedder is 546 in one file and 549 in
  another. I used 546, the one in the table with the result.
- All of this is known mathematics. On new mathematics, search may matter far
  more. The records say so too.

## Sources

- The proof project, public: <https://github.com/8007342/lean>. Its plan files, journals and commit
  messages are the records this note was read from.
