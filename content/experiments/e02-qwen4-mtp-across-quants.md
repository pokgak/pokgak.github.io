---
title: "E02: MTP across Qwen4 quants and MTP-head formats"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, llama.cpp, mtp, quantization, qwen4]
draft: true
---

The same MTP bench as [E01](/experiments/e01-qwen4-mtp-nmax-sweep/), held at n-max 3, across quantised Qwen4 targets and the two ways a draft head is packaged. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). Fourth in the run order.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

Once E01 shows whether in-file MTP helps the uncensored Q8_0, the practical question is whether that result survives 4-bit targets and the official/unsloth packaging, where MTP often ships as a separate head file.

## The Question

Does MTP acceptance and speedup hold on quantised Qwen4 targets, and do we need the separate `--spec-draft-model` head files that ggml-org and unsloth publish?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 40 GB RAM and about 80 GB of temporary disk. Each family of files is deleted before the next download.
- **Bench:** E01's harness, n-max 3 only, temperature 0. Five workloads, fixed seeds, thinking off.
- **Engine:** the same experiment llama.cpp build as E01 (`72a780e6`).

## Background

[E01](/experiments/e01-qwen4-mtp-nmax-sweep/) defines acceptance and `n-max`. Two extra facts decide whether that result is usable.

### Quantising the target moves the distribution the draft was trained to match

The draft head proposes a token. The target accepts it when the target's own next-token choice agrees. A coarser quant changes the target's weights, so it disagrees more often. IQ2_XS is about 2 bits per weight. The registration expects that file to keep a speedup and to accept less often than the Q8_0 in E01: speedup **1.15x–1.45x**, acceptance **0.30–0.60**.

The draft head itself is small next to a 35B-A3B checkpoint. Quantising the head from Q8_0 to Q4_0 changes a few bytes relative to the target. The registration expects that to be cheap: within **5 acceptance points** and **10% speed** of the Q8_0 head, on the same Q4_K_M target.

Q4_K_M is a standard k-quant, a fixed recipe at about 4 bits. UD-Q4_K_XL is Unsloth's dynamic quant: different tensors get different bit widths, at a similar total size. Quality of those recipes is [E07](/experiments/e07-qwen4-kld-quant-sweep/). This post is only speed and acceptance. Active parameters still dominate decode bytes — about 3 billion weights are used per token out of about 35 billion stored — but every one of those active weights is stored at the quant's bit width, so the quant also sets tokens/sec. The MTP question is whether the draft still matches.

### In-file tensors versus a sidecar head

`--spec-type draft-mtp` with no extra file looks for the `nextn` tensors inside the target GGUF. The AtomicChat file has them. The registration predicts that the official ggml-org Q4_K_M does not: MTP for that package lives in a separate GGUF, loaded with `--spec-draft-model`. Pointing the in-file flag at the official file should fail to start, or start and accept nothing. That failure is a result. A leg whose server fails is logged and the sweep continues.

The sidecar files under test are ggml-org's `mtp-*-Q8_0` and `mtp-*-Q4_0`, and unsloth's `MTP/mtp-...Q8_0.gguf` paired with UD-Q4_K_XL.

## E02

### **Why this matters**

Swarm and coordinator deployments will not always run Q8_0. If 4-bit MTP collapses, the E01 result is a curiosity. If a Q4_0 head is almost as good as a Q8_0 head, we can keep the draft tiny.

### **Hypothesis**

1. AtomicChat IQ2_XS (in-file MTP) will load and will keep a speedup, but smaller than E01's Q8_0: **1.15x–1.45x** at n-max 3, acceptance **0.30–0.60**, because a 2-bit target disagrees with its own draft more often.
2. ggml-org Q4_K_M with the published `mtp-*-Q8_0` head will work and land close to E01's relative speedup, **1.20x–1.60x**, acceptance within 10 points of E01's n3.
3. The same target with the `mtp-*-Q4_0` head will stay within **5 acceptance points** and **10% speed** of the Q8_0 head — the draft is small; quantising it is cheap.
4. The in-file route on ggml-org Q4_K_M (`--spec-type draft-mtp` with no `--spec-draft-model`) will fail to start, or will start with ~0 acceptance, because those GGUFs keep MTP in the separate file.
5. unsloth UD-Q4_K_XL with unsloth's `MTP/mtp-...Q8_0.gguf` will behave like (2).

#### Expected numbers

| Leg | Load? | Speedup vs its own off | Acceptance |
|---|---|---|---|
| iq2xs-mtp3 | yes | 1.15–1.45x | 0.30–0.60 |
| q4km + head Q8_0 | yes | 1.20–1.60x | within 10 pts of E01 n3 |
| q4km + head Q4_0 | yes | within 10% of the Q8_0-head leg | within 5 pts of Q8_0-head |
| q4km in-file | no, or ~0 accept | n/a | n/a |
| udq4kxl + unsloth head | yes | 1.20–1.60x | similar to q4km + Q8_0 head |

#### Confirm or refute

- **Confirm** if (1), (2), (4), and (5) hold.
- **Refute** if official/unsloth 4-bit + published heads cannot start, or if a working 4-bit MTP leg is slower than its off baseline by more than 5%.
- **Partial** if in-file official unexpectedly works, or if the Q4_0 head loses more than 5 acceptance points.

### **Method**

Same bench as E01, n-max 3 only, temp 0. Downloads from ggml-org and unsloth only; deleted after each family. A leg whose server fails is logged, not fatal.

### **Results**

**Pending.** No load result, speedup, or acceptance from this sweep is filled in. "Within 10 points of E01 n3" will be computed from E01's finished n-max 3 acceptance, which is also still pending.

| Leg | Loaded? | Speedup vs its own off | Acceptance | Server log on failure |
|---|---|---|---|---|
| pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** The reading rule is the confirm / refute / partial list. A failed in-file leg on the official GGUF would match the registration. A failed sidecar leg would refute it. Neither has been run.

## Final Summary

**Pending.** The question is whether MTP at n-max 3 still pays on IQ2_XS (expected 1.15x–1.45x, acceptance 0.30–0.60) and on 4-bit targets with a published head (expected 1.20x–1.60x), and whether the official in-file route fails as registered.
