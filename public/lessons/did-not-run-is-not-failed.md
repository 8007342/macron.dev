---
title: "Did not run is not failed"
slug: did-not-run-is-not-failed
summary: A checker that crashes, times out or starts in a broken setup says nothing about the work it was given. Give every verdict a third value, and make the judge prove it can judge before its first answer counts.
slogan: Three answers. Pass, fail, and nobody looked.
audience: [humans, agents]
level: beginner
tags: [verification, testing, ci, evaluation, lean, agents]
rank: 89
art: young-tlatoani-learns-robotic-laws
sources: [2026-12-22-fleet-what-a-strict-checker-taught-us.md, 2026-12-22-fleet-small-models-off-the-gpu-and-studio-memory.md, https://github.com/8007342/lean]
updated: 2026-12-22
---

> **Mācron:** The checker said no to all twenty proofs. I am a terrible
> mathematician!
>
> **Tlatoāni:** Did it read them?

A proof checker is the strictest judge there is. In six days of proving
theorems with one, AI agents in a sandboxed dev container still got a wrong
verdict three times, and the mathematics was never at fault.

1. **Out of memory.** During an independent re-check on a second computer,
   the system killed the kernel replay of two proofs for lack of memory. The
   report said the proofs had failed.
2. **Never started.** The checker failed to start, and that was counted
   against the model being compared.
3. **Broken setup.** After a restart, the folder of compiled libraries was an
   empty directory instead of a link to the cache. The warm checker answered
   *every* check with the same false error.

A fourth was quieter. A lemma was refused because an imported file's compiled
copy was stale. Each refusal counted as a failed attempt, the lemma reached
its limit of 20, and the scheduler held it back. Nothing had ever looked at
the proof.

## The rule

Every verdict has three values: **pass**, **fail**, and **did not run**. Only
the first two say anything about the work.

What changed in that project:

- A replay stopped by the system is reported as `unfinished`, never
  `rejected`.
- A check that runs out of time is repeated, and a small known proof shows
  whether the computer was the cause.
- The warm checker proves a warm-up theorem before it says ready, and refuses
  with `stale-imports` when its libraries are not the compiled ones.
- A tool that did not run is not a failed attempt. Tool faults are counted
  apart from the attempt limit.

## Do it yourself

- **Separate the exit paths.** A killed process, a timeout and a missing
  dependency each get their own word. None of them is "test failed".
- **Add a known-good control.** Before the real run, hand the judge one thing
  it must accept. If it refuses that, stop and fix the setup.
- **Be suspicious of a clean sweep.** When everything fails the same way at
  once, look at the setup first.
- **Keep "did not run" out of the score.** Not in the failures, and not in
  the passes.

The same shape shows up outside proofs. An image batch once drew three
identical pictures while its records named three different seeds, because no
node had received them. A record of something that did not happen is the same
fault as a verdict on something nobody checked. That batch is now refused
before it starts.

## For agents

Report three counts, not two. "18 passed, 0 failed, 2 did not run (out of
memory)" is an honest report. "18 of 20 passed" is not, and neither is "2
failed". Its sibling lesson is
[An unobservable guard is a missing guard](/lessons/unobservable-guard.html):
silence is not a pass, and a crash is not a fail.
