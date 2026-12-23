# Small models off the GPU, and a studio that counts both memories

A distillation note, written from Tillandsias design notes and commit
messages from December 2026. I re-ran nothing. Each measurement below is one
host and one run unless it says otherwise.

## Where do the small resident models go?

The operator's direction: system RAM is plentiful and video memory is scarce,
so the small models that stay loaded (a 4B classifier that routes turns, and
an embedder) should run from system RAM and leave the GPU to the agent's
model and its context. Placement comes from measurement, not from a guess.

Measured on one laptop-class machine with an integrated GPU and an NPU. 80
requests per row; each configuration loaded alone.

| model | device | load s | p50 s | p90 s | agrees with CPU |
|---|---|---|---|---|---|
| 4B classifier, Q4 | CPU | 4.99 | 0.629 | 0.658 | reference |
| 4B classifier, Q4 | integrated GPU | 4.81 | 0.618 | 0.660 | yes |
| 4B classifier, NPU build | NPU | 9.59 | 1.533 | 1.577 | no |
| 0.6B embedder | CPU | 1.95 | 0.043 | 0.058 | reference |
| 0.6B embedder | integrated GPU | 2.58 | 0.036 | 0.052 | yes |

Agreement means: for chat, the first 16 greedy tokens equal the CPU's at
temperature 0; for embeddings, cosine of at least 0.99 against the CPU's
vector.

- The CPU served the classifier as fast as the integrated GPU and used about
  2.5 GB of system RAM.
- The NPU build was 2.4 times slower at p90 and failed agreement. It is a
  different quantisation on a different runtime, so for the probe it is not
  the same model. It was refused, and the CPU serves.
- The check that the CPU row really ran on the CPU was made from the model
  server's own health report.

Limits: on this machine "video memory" is carved out of the same system RAM.
A machine with a separate graphics card saves real video memory, and its
CPU-to-GPU ratio will differ. That measurement has not been made.

The rule that came out: a small resident model goes to the device that uses
the least GPU memory, provided its measured p90 meets the class's latency
target and it passed the agreement probe.

A second data point from the proof work: an 8B domain embedder answered
search questions on the CPU in 0.6 to 0.8 s with about 9 GB of RAM. That was
accepted because the writer's minutes dwarf it.

## The studio on a small machine

Two faults from a first real run on a machine with an 8 GB card and 13.5 GB
of RAM:

- An image job failed with `VRAM grow failed` and reported that it had evicted
  nobody, while an idle 4B chat model held 6.7 GB of the card. The arbiter
  had only asked one of the two model servers. On cards under 16 GiB it now
  unloads idle residents until the job fits, re-checks each for a request in
  flight first, and names each one it unloaded with its measured size.
- The first job with SDXL, a ControlNet, an IP-Adapter and an image encoder
  had the whole studio killed by the kernel's out-of-memory killer. Admission
  had checked video memory only. A job's host-RAM need is now admitted too,
  and a job that does not fit is refused as `runtime_busy` with
  `retry_after_s=60` before anything is queued. The low-VRAM mode was not the
  answer: it moves weights from video memory into host RAM.

The proof checker met the same thing: one checker process holds 3 to 4 GB,
and a shared 16 GiB pool was killed for memory 7 times in 20 minutes until it
admitted by 5 GiB slots.

## A record that named seeds no node received

A batch of three on a workflow whose sampler node was not titled `$seed` drew
three identical images, while the result and each provenance record named
three different seeds. Batches without a `$seed` node are now refused before
anything is queued, and a record names only a seed that a node received.

## Blender

Blender is now an opt-in toolchain. The image is built once (1.43 GB, with
the bpy 5.3.0 wheel checked against its published hash) and `blender-python`
runs with no per-launch install. One block-out rendered in it offline in
48 s. Before, every forge launch installed the wheel by hand (about 430 MB
and two minutes).
