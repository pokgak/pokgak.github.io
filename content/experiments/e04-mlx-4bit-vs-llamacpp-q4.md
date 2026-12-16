---
title: "E04: MLX 4-bit vs llama.cpp Q4_K_M / UD-Q4_K_XL, Qwen4-35B-A3B"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, mlx, llama.cpp, quantization, qwen4]
draft: true
---

The 4-bit companion to [E03](/experiments/e03-mlx-8bit-vs-llamacpp-q8/): two MLX 4-bit checkpoints against ggml-org Q4_K_M and Unsloth UD-Q4_K_XL. Plain decode on stock PyPI mlx-lm. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). Native MTP on `oQ4e-mtp`, with Warren's patched mlx-lm, is [E14](/experiments/e14-mlx-native-mtp-warren-fork/). Quality of these GGUFs is [E07](/experiments/e07-qwen4-kld-quant-sweep/).

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

## The Question

At 4-bit, is MLX still ahead on prefill, and is decode within a small band of llama.cpp's Q4_K_M and Unsloth's dynamic Q4?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 50 GB RAM, about 70 GB disk at the peak of one family, about 140 GB if the files were all on disk before the cleanup. Each download is deleted before the next family.
- **Harness:** the same as E03. `llama-bench -fa 1 -ngl 99`, prompt lengths 512 / 2k / 8k / 32k, 128 generated tokens, 2 reps. MLX through `mlx_lm.stream_generate` on the same synthetic prompts. Peak memory from `/usr/bin/time -l` and MLX `peak_memory`.
- **llama.cpp files:** ggml-org Q4_K_M, unsloth UD-Q4_K_XL.
- **MLX files:** `unsloth/Qwen4-35B-A3B-MLX-4bit`, `mlx-community/Qwen4-35B-A3B-4bit`.
- **Not loaded:** `oQ4e-mtp`. Stock mlx-lm is not Warren's fork.

## Background

### Why 4-bit is a different comparison from E03

E03 holds both engines near 8 bits, so a decode gap is mostly runtime overhead. At 4 bits the files are also different recipes.

- **Q4_K_M** is a k-quant: a fixed ggml scheme, super-blocks, about 4 bits, with a "medium" mix of block types. It is the usual llama.cpp default at this size.
- **UD-Q4_K_XL** is Unsloth's dynamic quant. Sensitive tensors keep more bits and insensitive ones keep fewer, for a similar file size. The registration does not expect it to be clearly faster than Q4_K_M. It might be a few percent better on quality. That is E07.
- **MLX 4-bit** is MLX's own packing. Two publishers are in the run because the bytes differ. Unsloth's MLX-4bit is 34.9 GB on disk and mlx-community's is 32.2 GB. The registration's reason is the vision tower, about 0.9 GB, which Unsloth's conversion keeps even for a text bench.

Fewer bits means fewer bytes per active parameter. Qwen4-35B-A3B still activates about 3 billion parameters per token, so 4-bit decode moves roughly half the weight traffic of 8-bit, and the stored file is what has to fit beside the production Inkling swarm. Speed and fit are this post. Fidelity is E07.

### Prefill can diverge while decode stays close

The weight read dominates single-token decode. Two engines moving a similar number of 4-bit bytes should land near each other: the registered decode band is **0.85x–1.15x** versus Q4_K_M, which is the "within ±15%" in the hypothesis prose. Prefill is a long batched multiply. Kernel choice shows up there. The registered prefill band for both MLX repos is **1.3x–2.0x** versus Q4_K_M.

The confirm rule is a little wider than the expected decode band: both MLX decode results within ±20% of Q4_K_M, and at least one MLX repo prefilling at ≥ 1.3x. Both thresholds are copied as registered. A Warren figure is context only: plain oQ4e on an M1 Ultra was about 37.6 tok/s. This experiment does not load that file and does not treat 37.6 as a target.

Stock mlx-lm without #15 and #16 will not get an MTP speedup even if it is pointed at oQ4e-mtp. The method never points it there, so a "4-bit MLX" number from this post is not an MTP number.

## E04

### **Why this matters**

4-bit is what actually fits comfortably next to the production Inkling swarm. If Unsloth MLX-4bit is as good as their reputation and the M1 Ultra Warren numbers suggest for oQ4e (plain ~37.6 tok/s on a weaker chip), it is the default local Qwen4.

### **Hypothesis**

Both MLX 4-bit repos will prefill **1.3x–2.0x** faster than llama.cpp Q4_K_M. Decode will sit within **±15%** of Q4_K_M and of UD-Q4_K_XL. Unsloth MLX-4bit may use slightly more memory than mlx-community 4-bit because it keeps the vision tower (~0.9 GB) and is a bit larger on disk (34.9 vs 32.2 GB). UD-Q4_K_XL may be a few percent quality-better (that's E07) but not clearly faster than Q4_K_M. Stock mlx-lm without Warren's #15/#16 will **not** get an MTP speedup even if pointed at oQ4e-mtp; we do not load oQ4e-mtp here.

#### Expected numbers

| Candidate | Prefill vs Q4_K_M | Decode vs Q4_K_M | Peak mem |
|---|---|---|---|
| ggml-org Q4_K_M | 1.0x (baseline) | 1.0x | mid |
| unsloth UD-Q4_K_XL | 0.95–1.10x | 0.95–1.10x | similar |
| unsloth MLX-4bit | 1.3–2.0x | 0.85–1.15x | maybe slightly higher |
| mlx-community 4bit | 1.3–2.0x | 0.85–1.15x | lowest or tied |

#### Confirm or refute

- **Confirm** if at least one MLX 4-bit prefills ≥ 1.3x vs Q4_K_M and both MLX decode results are within ±20% of Q4_K_M.
- **Refute** if both MLX 4-bit decodes are < 0.80x of Q4_K_M, or neither prefills faster.
- **Partial** if only one of the two MLX repos behaves as expected, or prefill wins and decode loses by 15–20%.

### **Method**

Same harness as E03. llama.cpp: ggml-org Q4_K_M, unsloth UD-Q4_K_XL. MLX: `unsloth/Qwen4-35B-A3B-MLX-4bit`, `mlx-community/Qwen4-35B-A3B-4bit`. Each download deleted before the next family.

### **Results**

**Pending.** No prefill, decode, or peak-memory number from these four candidates is filled in. The 34.9 GB, 32.2 GB, and ~0.9 GB figures are the registration's description of the files, not a measurement of runtime memory.

| Candidate | Prefill tok/s | Decode tok/s | Peak GB |
|---|---|---|---|
| pending | pending | pending | pending |

### **What this tells us**

**Pending.** Speed only. A winner on this table can still lose on KLD in E07. The confirm rule (prefill ≥ 1.3x for at least one MLX repo, both decodes within ±20%) is the one that will be applied.

## Final Summary

**Pending.** The question is whether both MLX 4-bit checkpoints prefill at 1.3x–2.0x ggml-org Q4_K_M and decode within ±15% of it (expected 0.85x–1.15x), with Unsloth's copy possibly a little heavier because of the vision tower.
