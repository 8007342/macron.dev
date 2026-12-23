---
title: "Small models off the GPU: place them by measurement, and count both memories"
slug: small-models-off-the-gpu
summary: Video memory is scarce and system RAM is cheap. On one machine a 4B classifier ran as fast on the CPU as on the integrated GPU, and the NPU build was slower and gave different answers. An image job on an 8 GB card failed in two ways, because the admission check looked at only part of the memory.
slogan: Give the card to the one who needs it.
audience: [humans, agents]
level: intermediate
tags: [local-models, gpu, vram, npu, comfyui, studio, measurement, tillandsias]
rank: 80
art: ford-production-line
sources: [2026-12-22-fleet-small-models-off-the-gpu-and-studio-memory.md, 2026-12-22-fleet-what-a-strict-checker-taught-us.md]
updated: 2026-12-22
---

> **Mācron:** I put every model on the GPU. The GPU is the fast one!
>
> **Tlatoāni:** And where does the big one sit now?

A local AI setup runs more than one model. There is the big one that writes
code. Around it sit small ones that stay loaded: a classifier that routes
each turn, and an embedder for search. Put them all on the graphics card and
the big one loses room for its context, or an image job finds no room at all.

## Measure before you place

One laptop-class machine with an integrated GPU and an NPU, 80 requests per
row, each model loaded alone:

| Model | Device | p90 latency | Same answers as the CPU |
|---|---|---|---|
| 4B classifier | CPU | 0.658 s | reference |
| 4B classifier | integrated GPU | 0.660 s | yes |
| 4B classifier, NPU build | NPU | 1.577 s | **no** |
| 0.6B embedder | CPU | 58 ms | reference |
| 0.6B embedder | integrated GPU | 52 ms | yes |

- **The CPU was as fast as the GPU** for the small classifier, and used about
  2.5 GB of ordinary RAM.
- **The NPU build was 2.4 times slower and failed agreement.** It is a
  different quantisation on a different runtime. For routing decisions it is
  not the same model, so it was refused.
- **"Same model" is something to test.** The probe asks for the first 16
  tokens to match exactly at temperature 0, or for embeddings a cosine of at
  least 0.99.

The rule that came out: a small resident model goes to the device that uses
the **least GPU memory**, as long as its measured latency meets the target
and it passed the agreement probe. Nobody types a device by hand.

A larger example from a proof-search project: an 8B embedder answered
questions on the CPU in 0.6 to 0.8 s with about 9 GB of RAM. That is slow for
a chat and fine for a search inside a loop where the writer takes minutes.
The GPU stayed free for the model that writes.

**Limit:** this is one machine and one run. Its "video memory" is carved out
of system RAM. A machine with a separate graphics card will give different
numbers, and it has not been measured yet.

## Count both memories

Two faults from the first real image run on a machine with an 8 GB card and
13.5 GB of RAM:

1. **An idle model held the card.** The image job failed with
   `VRAM grow failed` and reported that it had evicted nobody. An idle 4B
   chat model was holding 6.7 GB. The arbiter had asked only one of the two
   model servers. On cards under 16 GiB it now unloads idle models until the
   job fits. It re-checks each one for a request in flight first, and names
   each one it unloaded.
2. **The RAM ran out, not the VRAM.** A job with SDXL, a ControlNet, an
   IP-Adapter and an image encoder got the whole studio killed by the
   kernel's out-of-memory killer. Admission had checked video memory only.
   It now checks host RAM too. A job that does not fit is refused as
   `runtime_busy` with `retry_after_s=60`, before anything is queued.

The tempting fix for the second one, a low-VRAM mode, goes the wrong way: it
moves weights *from* video memory *into* host RAM.

A proof checker on a shared machine met the same fault. One checker process
holds 3 to 4 GB, and a shared 16 GiB pool was killed for memory 7 times in
20 minutes, until admission went by 5 GiB slots.

## Do it yourself

- List what stays loaded. For each small model, time it on the CPU before you
  give it video memory.
- Compare the answers, not just the speed, when you change device, runtime or
  quantisation.
- Before a big job, add up its weights against free video memory **and** free
  RAM.
- Prefer a refusal with a retry time to a job that starts and gets killed.

## For agents

When a studio or model call answers `runtime_busy` or `gpu_memory_busy`, wait
the time it names and try again. Do not unload a model you did not start.
When you report a speed, name the device it really ran on, and say how you
checked.
