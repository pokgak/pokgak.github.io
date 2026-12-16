---
title: "E09: Context-depth scaling to 128k, Qwen4 Q8_0 vs Inkling pi Q8_0"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, context, qwen4, inkling, llama.cpp]
draft: true
---

Decode and prefill as the cache is filled from 0 to 128k tokens, Qwen4 against the production Inkling. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). KV-cache quantisation on Qwen4, which changes the bytes in that cache, is [E12](/experiments/e12-qwen4-kv-cache-quant/).

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

Qwen4 advertises a 1M native context with compressed / indexed attention and Gated DeltaNet. Inkling is the production swarm model, already run at 262k context. We measure both to 128k on this machine.

## The Question

Does Qwen4 keep decode throughput flatter than Inkling as context grows from 0 to 128k, and how much does prefill at depth cost for each?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 80 GB RAM. The GPU is shared, so absolute tok/s will be noisy. The shape of the curve is the claim.
- **Tool:** `llama-bench -fa 1 -d 0,8192,32768,65536,131072 -p 512 -n 64 -r 1`.
- **Models:** ggml-org Qwen4 Q8_0, and the production Inkling pi-adapted Q8_0. The Inkling file is read-only and is not restarted in place.

## Background

### Depth, tg64, pp512

`-d` fills the cache to that many tokens before the timed work. The depths are 0, 8192, 32768, 65536, and 131072. `-n 64` then generates 64 tokens: tg64, the decode measurement. `-p 512` processes a 512-token prompt at that depth: pp512, the prefill measurement. `-fa 1` enables flash attention. `-r 1` is a single rep, so the curve is a shape, not a median of many runs.

### Why decode usually slows down

With ordinary attention, each new token reads the key/value cache for every token already in the prompt. Cache bytes grow linearly with depth. On a bandwidth-bound machine that read competes with the weight read, and tokens/sec fall as the prompt grows. The [KV-cache note](/notes/kv-cache-llm-inference/) walks through why the cache exists and how its size is set. The [throughput-gap experiments](/experiments/mlx-inference-throughput-gap/) saw only about a 5% decode drop from short context to 4k on a 4-bit Mistral-7B, because that cache was small next to the weights. 128k is a different regime. This post is where the drop either stays small or does not.

### What would keep Qwen4 flat

The registration describes Qwen4 as advertising compressed / indexed attention and Gated DeltaNet, and a 1M native context. Indexed or compressed attention does not consult every past token at full width, so the bytes read per decode step grow more slowly than the prompt. Gated DeltaNet keeps a fixed-size recurrent state instead of a growing key/value pair per token. Either mechanism, if it is doing the work the advertisement claims, holds decode closer to its depth-0 rate. The registered bound is a drop of **less than 25%**: tg64 at 128k at least **0.75×** tg64 at depth 0.

Inkling is the control. The registration expects a **larger relative drop**, likely **30–60%** by 128k, and states the mechanism as fuller attention plus the Engram table. The numeric bar in the expected table is tg64 at 128k at most **0.70×** the depth-0 rate. Prefill at depth should fall for both models, with Qwen4 still faster at every depth the bench can finish.

### Priors that are not 128k numbers

The registration records an earlier Inkling idle prefill of hundreds of tok/s at short context, and decode around the mid-30s on llama.cpp and the mid-50s on MLX in the mlx-gap work. Those anchor the short-depth end only. They are not a prediction for 128k, and they are not from this bench.

Agent loops are why the shape matters. A job that starts short and ends past 32k pays the deep end on every later token. If Qwen4 stays flat and Inkling falls, long jobs go to Qwen. If both fall together, context length is a tax on either model.

## E09

### **Why this matters**

Agent loops grow context fast. If Qwen4 stays flat and Inkling falls off, long jobs should go to Qwen; if both fall similarly, context length is a general tax.

### **Hypothesis**

Qwen4's tg64 will drop **less than 25%** from depth 0 to 128k (compressed / linear attention should help). Inkling's tg64 will drop **more than Qwen4's drop**, likely **30–60%** by 128k (fuller attention + Engram). Prefill (pp512 at depth) will fall for both, Qwen4 remaining faster at every depth we can measure. Absolute numbers will be noisy because of GPU sharing; the shape of the curve is the claim. The production Inkling file is used read-only and is not restarted in place.

#### Expected numbers

| Model | tg64 at d=0 vs d=128k | pp512 shape |
|---|---|---|
| Qwen4 ggml Q8_0 | d=128k ≥ 0.75 × d=0 | falling, still above Inkling |
| Inkling pi Q8_0 | d=128k ≤ 0.70 × d=0, and a larger relative drop than Qwen4 | falling |

(Earlier Inkling idle prefill was hundreds of tok/s at short context; decode around the mid-30s on llama.cpp / mid-50s on MLX in the mlx-gap work. Those are priors for the short-depth end, not 128k.)

#### Confirm or refute

- **Confirm** if Qwen4's relative tg64 drop is smaller than Inkling's, and Qwen4 stays within 25% of its d=0 decode at 128k.
- **Refute** if Inkling is flatter than Qwen4, or if Qwen4 decode at 128k is < 50% of d=0.
- **Partial** if both are similarly flat, or if prefill tells a different story from decode.

### **Method**

`llama-bench -fa 1 -d 0,8192,32768,65536,131072 -p 512 -n 64 -r 1` on ggml-org Qwen4 Q8_0 and the production Inkling pi-adapted Q8_0 (read-only).

### **Results**

**Pending.** No tg64 or pp512 figure at any depth is filled in.

| Model | Depth | tg64 tok/s | pp512 tok/s |
|---|---|---|---|
| pending | pending | pending | pending |

### **What this tells us**

**Pending.** Confirm is a smaller relative decode drop for Qwen4, and Qwen4 still within 25% of its own depth-0 rate at 128k (the expected table writes that as ≥ 0.75×). A Qwen4 decode under half of depth 0 refutes the flat-curve claim. Prefill is allowed to fall for both. The curves do not exist yet.

## Final Summary

**Pending.** The question is whether Qwen4's decode stays within 25% from depth 0 to 128k while Inkling drops more, likely 30–60%, with prefill falling for both and Qwen4 still faster.
