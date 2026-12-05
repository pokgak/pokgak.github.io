---
title: "E12: KV-cache quantisation on Qwen4-35B-A3B uncensored Q8_0"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, kv-cache, qwen4, llama.cpp]
draft: true
---

f16, q8_0, and q4_0 KV caches on Qwen4, scored by memory, speed, and a needle retrieval out to about 100k tokens. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). How decode changes with depth, at f16-class cache, is [E09](/experiments/e09-context-depth-to-128k/). This post does not change production Inkling flags.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

Earlier swarm work found q8_0 KV a wash for speed on Inkling and a risk for close tool-call decisions. Qwen4's attention is different (Gated DeltaNet + QSA), so the same flags may land differently. We will not change production Inkling flags from this.

## The Question

On Qwen4, can q8_0 or q4_0 KV cut memory without a real speed or retrieval cost out to 100k context?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 80 GB RAM.
- **Model:** AtomicChat uncensored Q8_0.
- **Server:** `-c 114688 -np 1 -fa on`, so a ~100k prompt fits and one slot is measured with flash attention on.
- **Cache types:** `-ctk` and `-ctv` set together to `f16`, `q8_0`, or `q4_0`.
- **Probe:** a 6-digit code planted at 10%, 50%, and 90% of the way through prompts of about 8k, 32k, and 100k tokens. That is 9 retrievals per cache type. Plus a short speed bench, prefill time at each length, and the KV buffer size from the log.

## Background

### What the cache is storing

While generating, the model must not recompute the keys and values for every past token. It stores them. The [KV-cache note](/notes/kv-cache-llm-inference/) has the long version. The size grows with layers, KV heads, head dimension, sequence length, and bytes per stored element. A 114688-token slot is long enough that those bytes are a real fraction of the machine, which is why a one-line cache quant is tempting. Weights are already Q8_0 in this run. The cache type is independent of the weight type.

f16 stores 16 bits per element. q8_0 stores the values in 8 bits, plus a scale, so the buffer should land near half of f16, which is the registered **~0.5x**. q4_0 stores 4 bits plus a scale, near a quarter, the registered **~0.25x**. The scales are why the hypothesis says "about" half and "about" a quarter. The log's KV MiB is the measurement. The ratios are the prediction.

### Why retrieval can fail when the average looks fine

Quantising a cache adds error to every past token's key and value. Attention then mixes those tokens. A small error often washes out, which is why q8_0 can be invisible on a short speed bench and still matter when the model has to recall one exact span. The probe here is a 6-digit code at a known depth. The model is asked for that code. Three depths times three lengths is 9 trials. The registration expects **9/9** at f16 and at q8_0, and **at most 8/9** at q4_0, with the misses concentrated at 100k.

A pass on needles is necessary and not sufficient. The Inkling prior, from the swarm optimisation notes, is that q8_0 KV was a wash for speed and a risk for close tool-call decisions. This run does not repeat that tool-call test. Qwen4's attention path is different — Gated DeltaNet plus QSA, as the registration names it — so an Inkling wash is not assumed to transfer. It is the reason the needle grid exists before anyone flips a default.

### Speed

Decode and short-prompt speed for q8_0 should stay within **5%** of f16 (**0.95x–1.05x**). q4_0 may move more, within **10%** on short decode (**0.90x–1.10x**). Prefill tok/s should be nearly unchanged at 8k and may differ slightly at 100k, where the quantised cache is large enough to change the prefill's memory traffic. Context-depth shape at a single cache type is E09. This post crosses cache type with length.

## E12

### **Why this matters**

A 114k-token slot at f16 KV is expensive. If q8_0 halves that and still finds a 6-digit needle at 100k, it is the default for long Qwen sessions. If q4_0 drops needles, it is not.

### **Hypothesis**

- **q8_0 KV** will use about **half** the f16 KV buffer, change decode and short-prompt speed by **≤ 5%**, and **pass all needles** at 8k/32k/100k (10/50/90% depth): 9/9.
- **q4_0 KV** will use about **a quarter** of the f16 buffer, may be within 10% on short decode, but will **fail at least one needle** at 100k (or show a large prefill-quality miss).
- Prefill tok/s will be nearly unchanged at 8k and maybe slightly different at 100k. This does not re-test greedy tool-call flips (that was an Inkling finding); a pass on needles is necessary but not sufficient for agent quality.

#### Expected numbers

| Setting | KV memory vs f16 | short decode vs f16 | needle 8k / 32k / 100k |
|---|---|---|---|
| f16 | 1.0x | 1.0x | 9/9 |
| q8_0 | ~0.5x | 0.95–1.05x | 9/9 |
| q4_0 | ~0.25x | 0.90–1.10x | ≤ 8/9, misses concentrated at 100k |

#### Confirm or refute

- **Confirm** if q8_0 is ~half memory, within 5% speed, and 9/9 needles, and q4_0 misses at least one 100k needle.
- **Refute** if q8_0 misses any needle, or if q4_0 is also 9/9 and within 5% speed (then q4_0 is the better default, and the hypothesis is wrong).
- **Partial** if memory savings appear but speed moves more than expected, or only mid-depth needles fail.

### **Method**

Uncensored Q8_0, `-c 114688 -np 1 -fa on -ctk/-ctv {f16,q8_0,q4_0}`; short speed bench plus needle-in-haystack (6-digit code at 10/50/90% depth, ~8k/32k/100k). KV buffer size from logs.

### **Results**

**Pending.** No KV size, tok/s, or needle pass from this grid is filled in. The 9/9 and ≤ 8/9 figures are the prediction.

| Setting | KV MiB | Prefill tok/s at 8k / 32k / 100k | Decode tok/s | Needles passed |
|---|---|---|---|---|
| pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** Confirm is q8_0 at about half the f16 buffer, within 5% speed, 9/9 needles, and q4_0 missing at least one 100k needle. q8_0 missing any needle refutes using it. q4_0 also at 9/9 and within 5% speed refutes the "q4_0 is too lossy" half and would make q4_0 the better default. That reading waits on the log.

## Final Summary

**Pending.** The question is whether q8_0 KV is the long-context default: about half the memory, speed within 5%, every needle found through 100k. q4_0 is registered as a larger saving, about a quarter of the buffer, that fails at least one 100k retrieval.
