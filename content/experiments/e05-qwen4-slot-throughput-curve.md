---
title: "E05: Slot/batch throughput curve on Qwen4-35B-A3B uncensored Q8_0"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, llama.cpp, throughput, qwen4, swarm]
draft: true
---

How many parallel decode slots Qwen4 Q8_0 can carry before aggregate tokens/sec stop rising. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). The uncensored Qwen currently serves the coordinator at `-np 1`. [E06](/experiments/e06-mtp-speedup-under-concurrency/) repeats a subset of these slot counts with MTP on and off.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

## The Question

At what `-np` does aggregate decode tok/s stop rising on Qwen4 Q8_0 on this M3 Ultra, and how badly does per-stream speed fall?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 90 GB RAM.
- **Model:** AtomicChat uncensored Q8_0, the same file as [E01](/experiments/e01-qwen4-mtp-nmax-sweep/).
- **Server:** loopback port 8200, restarted at each point.
- **Points:** `-np` in 1, 2, 4, 8, 16, 32. Context pool `-c n*8192`, with a floor of 16k. Thinking off. Temperature 0.7.
- **Load:** `n` client threads for 90 seconds. Each prompt is unique and about 800 tokens. 128 new tokens. No shared prefix, so a prompt cache cannot inflate the rate.

## Background

### What a slot is

`-np n` asks llama-server for `n` sequences in flight. One step can apply the same loaded weights to `n` tokens, one from each stream. Aggregate tok/s is the sum across streams. Per-stream tok/s is what a single request observes. Latency p50 and p95 are how long a 128-token completion took.

Aggregate should rise while the GPU still has idle compute, because the weight read is shared. Per-stream speed should fall the whole way, because each stream waits behind the others and behind a larger KV cache. The knee is the largest `n` where aggregate is still near its maximum and p95 is still usable. Past the knee, more slots add KV and scheduling and do not add tokens.

The [throughput-gap experiments](/experiments/mlx-inference-throughput-gap/) measured the single-stream version of this on a 4-bit Mistral-7B: batching tokens is cheap while the step is memory-bound, and the roofline knee on that model sat near a batch of about 11. Qwen4-35B-A3B is a different shape — about 3 billion active parameters per token, a different cache, a shared GPU — so that batch size is not a prediction here. It is the reason a curve has a knee at all. The registered knee for this model is **8 or 16**.

### What grows with `n`

The context pool is `n * 8192` tokens, and at least 16k. KV memory for those tokens scales roughly linearly with `n`, which the registration states as a prediction and the run will check from the logged buffer sizes. At 32 slots the pool is large enough that the buffers can crowd the weights. That is the predicted mechanism for a flat or falling aggregate at 32.

Picking 32 "just in case" is the failure mode the question is about. A coordinator wants low latency at np 1–2. A swarm worker wants the knee. The production Inkling servers settled on `-np 16`. That is a deployment fact from the registration, not a Qwen measurement.

### Why the prompts are unique

llama.cpp can reuse a cached prompt. If every client sent the same 800-token prefix, prefill would collapse after the first request and the curve would measure the cache. Unique prompts, 90 seconds each, temperature 0.7, make the point a real concurrent decode. The E01 off-leg prior (about 55–70 tok/s if this run sits near that) is only a hint for the np=1 cell.

## E05

### **Why this matters**

A coordinator wants low latency at np 1–2. A swarm worker wants the knee. Picking 32 "just in case" can blow KV memory and hurt every stream.

### **Hypothesis**

Aggregate decode tok/s will rise from np=1 through **8 or 16**, then flatten or drop at 32 as KV and compute buffers fight the GPU. Per-stream tok/s will fall steadily (roughly half by np=8, a third or less by np=16). The knee (best agg_tps that still has usable p95 latency) will be **8 or 16**. p95 latency at the knee will be under **15 s** for 128-token completions on ~800-token prompts. KV memory will scale roughly linearly with np.

#### Expected numbers

| np | agg_tps vs np=1 | per-stream vs np=1 | p95 latency |
|---|---|---|---|
| 1 | 1.0x (~55–70 tok/s if close to E01 off) | 1.0x | lowest |
| 2 | 1.5–1.9x | ~0.8–0.95x | slightly up |
| 4 | 2.0–3.2x | ~0.55–0.80x | up |
| 8 | 2.5–4.5x, near the knee | ~0.40–0.65x | still usable |
| 16 | 2.5–5.0x, at or just past the knee | ~0.25–0.45x | maybe p95 > 10 s |
| 32 | ≤ the 16-slot value, or down | lowest | worst |

#### Confirm or refute

- **Confirm** if the max agg_tps is at np=8 or 16, and np=32 is not more than 10% faster than that max.
- **Refute** if agg_tps is still clearly rising at 32, or if it already peaks at 1 or 2.
- **Partial** if 4 and 8 tie, or if latency at the throughput knee is unusable (>20 s p95).

### **Method**

Uncensored Q8_0 on port 8200, restart per point with `-np n -c n*8192` (min 16k) for n in 1, 2, 4, 8, 16, 32; n client threads for 90 s, unique ~800-token prompts, 128 new tokens, temp 0.7, thinking off.

### **Results**

**Pending.** No aggregate rate, per-stream rate, latency, or buffer size is filled in.

| np | agg tok/s | per-stream tok/s | p50 | p95 | KV / compute buffers | Errors |
|---|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** The confirm rule is a maximum at np=8 or 16, with np=32 no more than 10% above that maximum. The expected p95 at the knee is under 15 s. A knee whose p95 exceeds 20 s is the registered partial outcome. None of those has been measured.

## Final Summary

**Pending.** The question is where aggregate decode stops rising. The registered answer is a knee at 8 or 16, per-stream speed falling to about 0.40x–0.65x by np=8 and about 0.25x–0.45x by np=16, and np=32 no faster than the 16-slot point.
