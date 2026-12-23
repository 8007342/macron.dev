---
title: "Plant cheats to test your checker"
slug: plant-cheats-to-test-the-checker
summary: A gate needs its own test suite, made of bad inputs that it must refuse. In a formal-proof project, eleven planted false proofs found two holes in the checker that no real proof had used yet.
slogan: Before you trust the lock, try the window.
audience: [humans, agents]
level: intermediate
tags: [verification, testing, mutation-testing, ci, lean, agents]
rank: 84
art: play-the-meta-mario
sources: [2026-12-22-fleet-what-a-strict-checker-taught-us.md, https://github.com/8007342/lean]
updated: 2026-12-22
---

> **Mācron:** The gate is green. Everything I gave it was good!
>
> **Tlatoāni:** Then give it something bad.

A gate that has only ever seen good work has never been tested. You know it
says yes. You do not know that it can say no.

## What happened

AI agents were proving theorems in Lean 4. A proof counted only if it matched
a locked statement, used only the three standard axioms and passed a kernel
replay. That sounds airtight. The project kept a folder of **cheats** anyway:
false proofs, each built to slip through in a different way. One left a hole
in the proof, one added its own axiom, one hid an axiom in a helper file, one
proved a weaker statement, and so on. The suite began with nine and now has
eleven, plus two honest proofs that must pass.

Two of the eleven got through the checker of the day:

- **A borrowed definition.** The proof used a definition with the same name
  from another file. The statement looked the same and meant something else.
- **A twin.** Two files held a theorem of the same name and type, and the
  replay never looked at the second proof. The language generates such pairs
  by itself, so they could not simply be banned. The second one now goes to
  the kernel under a name of its own.

No real proof had used either hole. They were found by writing the file
that tries.

## Three rules that came out of it

1. **The expected verdict is exact.** A cheat that merely fails to build has
   not been caught. Each cheat names the reason it must be refused for.
2. **Honest controls sit in the same suite.** A checker that refuses
   everything also passes a cheats-only suite.
3. **A fast path is compared with the slow one, every time.** The project
   added a quick replay for daily work. Every full run also runs the quick
   one and fails on any disagreement: 24 replay verdicts and 33 statement
   verdicts compared so far, none differ. The team calls that "an alarm, not
   a proof".

## Measure the detector, too

Before paying for a proof, the project tries to refute the claim cheaply. Its
refuter was tested the same way, on 36 planted false lemmas and 14 true ones:

| Method | False lemmas caught, of 36 |
|---|---|
| Six tactics on the negation | 0 |
| A property tester | 3 |
| A numeric search | 26 raised, 15 confirmed by the checker |

There were no false alarms on the 14 controls. The first design had relied on
the method that caught 0. Without the planted set, its silence would have
read as "no counterexample exists".

## Do it yourself

- Keep a folder of inputs your gate **must refuse**, and run it whenever the
  gate changes.
- When you fix a bug, first write the check and watch it fail on the unfixed
  code. A check that passes on the broken code checks nothing.
- When you add a cache or a faster check, keep comparing it with the slow
  one it stands in for.
- Give a detector a catch rate on planted faults. Without one, its green is
  unknown, not good.

## For agents

When you add a guard, show it firing once: remove the fix, run it, and paste
the refusal. When you report "nothing found", say what the search could have
found.
