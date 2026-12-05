---
title: "E03: MLX 8-bit vs llama.cpp Q8_0, Qwen4-35B-A3B"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, mlx, llama.cpp, qwen4, apple-silicon]
draft: true
---

Plain decode, no MTP: MLX 8-bit against llama.cpp Q8_0 on Qwen4-35B-A3B, from a 512-token prompt out to 32k. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). MTP on MLX is [E14](/experiments/e14-mlx-native-mtp-warren-fork/), on a different quant and a patched mlx-lm. The 4-bit companion is [E04](/experiments/e04-mlx-4bit-vs-llamacpp-q4/).

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

Aiman approved a speed/memory comparison of Unsloth/MLX Qwen4 quants against our llama.cpp Q8_0. Unsloth ships no MLX 8-bit, so the 8-bit MLX leg is `mlx-community/Qwen4-35B-A3B-8bit`.

## The Question

On this M3 Ultra, does MLX 8-bit prefill and decode faster, and with less memory, than llama.cpp Q8_0 at 512–32k context?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. The coordinator and the production servers share the GPU. The claim is the ratio.
- **MLX:** a virtualenv with PyPI mlx-lm. Checkpoint `mlx-community/Qwen4-35B-A3B-8bit`. The download is deleted afterwards. The official 8-bit file is ~60 GB on disk. Planned budget about 80 GB RAM and about 60 GB of temporary disk.
- **llama.cpp:** `llama-bench -fa 1 -ngl 99` on ggml-org Q8_0 and on the AtomicChat Q8_0. Prompt lengths 512, 2k, 8k, and 32k, plus 128 generated tokens, 2 reps.
- **Same prompts** on the MLX side, through `mlx_lm.stream_generate`.
- **Memory:** `/usr/bin/time -l` (maximum resident set) and MLX `peak_memory`.

## Background

### Two runtimes, one chip

llama.cpp runs a GGUF with ggml's Metal backend. It is what the servers already speak: slots, speculative decoding, KV-cache types, GGUF quants. MLX is Apple's array framework. `mlx-lm` builds the model as a lazy graph and fuses work inside an evaluation boundary. The [throughput-gap experiments](/experiments/mlx-inference-throughput-gap/) on this machine found that fusion is the difference between a kernel launch per operation and a decode step that hides a lot of compute behind the weight load. Those experiments were Mistral and Qwen at 4-bit, not this Qwen4 checkpoint. They explain why two engines with the same weights can still differ, and why a microbenchmark that evaluates every op is the wrong comparison. This post compares the engines the way each one is actually driven: `llama-bench` and `stream_generate`.

### Prefill and decode are different workloads

Prefill reads the whole prompt in a batch. The weights move once and apply to many tokens, so the step is much more compute-heavy than decode. Decode emits one token and pays the weight read again. A runtime can be faster at one and merely close at the other.

The registration expects the MLX advantage, if it exists, to show up in prefill, and to be widest at 32k, where the batched prompt is longest. Decode is expected closer to llama.cpp: **0.9x–1.3x**. An earlier Inkling comparison, cited in the registration as about 1.6x versus inkling-rs on both prefill and decode, is the prior. It is not a Qwen4 measurement.

Context lengths in the bench are 512, 2048, 8192, and 32768. Flash attention is on (`-fa 1`). All layers on the GPU (`-ngl 99`).

### What "8-bit" does and does not mean

Both sides are about 8 bits per weight, which is why decode can plausibly be close: similar bytes moved per token. They are not the same file. MLX 8-bit and GGUF Q8_0 use different layouts, and the AtomicChat file is an uncensored edit of the weights. The registration expects the two llama.cpp Q8_0 files, AtomicChat and ggml-org, to land within 5% of each other on speed, because the architecture and the size match. How far the uncensored edit moves the token distribution is [E07](/experiments/e07-qwen4-kld-quant-sweep/), not this post.

Qwen4-35B-A3B still only activates about 3 billion parameters per token. Peak memory has to hold the stored experts anyway, plus the runtime's cache. The registration expects MLX's peak to be **10–25% lower** than llama.cpp's, and llama.cpp's peak in the **~60–80 GB** band.

MoE routing does not change the split between prefill and decode. It changes how many bytes a decode step reads. Both engines pay that cost. The experiment is which engine pays less overhead around it.

## E03

### **Why this matters**

Earlier Inkling work found MLX about 1.6x faster than inkling-rs on both prefill and decode. If the same gap appears for Qwen4, MLX is the better engine for long-context jobs even before MTP.

### **Hypothesis**

MLX 8-bit will prefill **1.4x–2.0x** faster than llama.cpp Q8_0 at 2k–32k, and the gap will be largest at 32k. Decode will be closer: **0.9x–1.3x**. Peak memory for MLX 8-bit will be **10–25% lower** than llama.cpp Q8_0 (the official 8-bit is ~60 GB on disk). AtomicChat uncensored Q8_0 and ggml-org Q8_0 will be within 5% of each other on llama.cpp speed (same architecture, similar size). Absolute tok/s will be lower than a quiet machine because the coordinator and production servers share the GPU; the claim is the ratio.

#### Expected numbers

| Test | llama.cpp Q8_0 | MLX 8-bit | Ratio |
|---|---|---|---|
| Prefill 512 | baseline | 1.3–1.8x | |
| Prefill 2048 / 8192 | baseline | 1.4–2.0x | |
| Prefill 32768 | baseline | 1.5–2.2x, widest gap | |
| Decode 128 after short prompt | baseline | 0.9–1.3x | |
| Peak memory | ~60–80 GB | 10–25% lower | |

#### Confirm or refute

- **Confirm** if prefill ratio ≥ 1.4x at 8k or 32k and decode is at least 0.9x, with MLX peak memory no higher than llama.cpp.
- **Refute** if MLX prefill is slower than llama.cpp at every length, or decode is < 0.75x.
- **Partial** if prefill wins but decode loses by 10–25%, or memory goes the other way.

### **Method**

venv with PyPI mlx-lm. llama-bench `-fa 1 -ngl 99` (pp 512/2k/8k/32k + tg128, 2 reps) on ggml-org Q8_0 and AtomicChat Q8_0 vs `mlx_lm.stream_generate` on the same synthetic prompts. Peak memory via `/usr/bin/time -l` and MLX `peak_memory`. Download deleted afterwards.

### **Results**

**Pending.** No prefill rate, decode rate, or peak-memory figure from this comparison is filled in.

| Test | llama.cpp ggml-org Q8_0 | llama.cpp AtomicChat Q8_0 | MLX 8-bit | Peak GB |
|---|---|---|---|---|
| pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** Confirm needs a prefill ratio of at least 1.4x at 8k or 32k, decode at least 0.9x, and MLX peak memory no higher than llama.cpp. The expected bands are wider than that confirm rule (prefill up to 1.5–2.2x at 32k, decode 0.9x–1.3x). Both stay as registered. Neither is a result.

## Final Summary

**Pending.** The question is whether MLX 8-bit prefills at 1.4x–2.0x llama.cpp Q8_0 from 2k to 32k, with the widest gap at 32k, decodes within 0.9x–1.3x, and peaks 10–25% lower in memory.
