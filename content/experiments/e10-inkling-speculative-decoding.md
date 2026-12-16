---
title: "E10: Inkling-2-Mini speculative decoding (ngram, MTP, dspark)"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, inkling, speculative-decoding, llama.cpp]
draft: true
---

Three speculative-decoding paths on the production pi-adapted Inkling Q8_0: n-gram matching, MTP if the file still has the heads, and a small external drafter. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). The bench is the one defined in [E01](/experiments/e01-qwen4-mtp-nmax-sweep/). Nothing in this run changes production flags.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

The production swarm runs Inkling without speculative decoding. ngram-mod needs no extra weights and should help on repetitive tool/JSON/edit traffic. MTP may exist in the pi-adapted Q8_0. Unsloth publishes a small dspark drafter for the stock model.

## The Question

Which speculative path, if any, speeds up the pi-adapted Inkling Q8_0 enough to consider for swarm workers, without a quality surprise on greedy outputs?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 40 GB RAM and about 0.5 GB of disk for the drafter.
- **Model:** the production pi-adapted Q8_0, read-only, on loopback port 8200. `--reasoning-effort none`.
- **Legs:** off, ngram-mod, ngram-simple, MTP at n-max 2 and 4 if the `nextn` tensors exist, dspark at n-max 4 and 8, off again.
- **Drafter file:** unsloth `Mainline_Support/dspark-Inkling-2-Mini-Q8_0`, 0.5 GB.
- **Work:** E01's five workloads (code, prose, JSON extraction, code edit, chat), three reps, 300 tokens, fixed seeds, prompt cache off.

## Background

Speculative decoding, as [E01](/experiments/e01-qwen4-mtp-nmax-sweep/) lays out, proposes several tokens and verifies them in one target forward. The acceptance rate is the fraction kept. A path with no accepted tokens is pure overhead. Three proposers are on the table, and they fail in different ways.

### N-gram matching needs no weights

`ngram-simple` and `ngram-mod` look back through the context for a recent match of the last few tokens and propose whatever followed that match. There is nothing to download and nothing that can be "out of date" relative to a fine-tune. The proposal is good when the output repeats a span already in the prompt: an edit that echoes the original, a JSON object that repeats keys, a tool call with a stable skeleton. Open prose rarely contains a long repeated n-gram, so acceptance should be weaker there.

The registration expects ngram-mod at **1.10x–1.35x** overall, with the gain on edit and JSON, and prose and chat at **≤ 1.15x**. ngram-simple should be similar or slightly worse (**1.05x–1.30x**). The "why this matters" line says even a 15–25% decode gain at one slot would be interesting for the production ports 8090–8093, and that this experiment will not flip those flags by itself. 15–25% and the 1.10x–1.35x band are both in the registration. They are not collapsed into one number here.

### MTP on a fine-tuned trunk

If the pi-adapted file still contains `nextn` tensors, the same `--spec-type draft-mtp` path as E01 is available, at n-max 2 and 4. The registration expects **1.15x–1.45x** mean, below Qwen4's E01 band, because the head may be stale relative to the LoRA-adapted trunk: the draft was trained to agree with the trunk it was exported with, and a later adaptation moves the trunk. If the tensors are absent, that leg is skipped and recorded as absent. Absence is a result, not a crash.

### A drafter trained on the stock model

dspark is a separate 0.5 GB model. It proposes; Inkling verifies. Unsloth published it for the stock Inkling, not for this pi-adapted file. A drafter that matches the stock distribution will disagree more often with an adapted target, especially on the structured workloads where the adaptation changed the format. The registered band is a wash to a modest win, **0.95x–1.25x**, with lower acceptance than MTP or n-gram on structured work. If the server cannot load the drafter, the leg is logged and the sweep continues.

The second off leg should stay within 5% of the first (expected **0.95x–1.05x**). A larger drift means the GPU moved and the ratios are not usable. That is the same control as E01.

Acceptance and speedup are both recorded, per leg and per workload. A speedup with very low acceptance would mean the verify pass got lucky on timing, and it would not be a reason to enable the flag. The question's "quality surprise on greedy outputs" is watched through that acceptance and through the outputs the bench already stores for the five workloads. This post does not add a new eval set.

## E10

### **Why this matters**

Even a 15–25% decode gain at np=1, if it survived concurrency (a later experiment), would be a free win on 8090–8093 — but we will not change production flags from this experiment alone.

### **Hypothesis**

- **ngram-mod** will help most on edit and JSON: **1.10x–1.35x**, weaker on prose and chat (**≤ 1.15x**). ngram-simple will be similar or slightly worse.
- **MTP**, if the file has `nextn` tensors, will land at **1.15x–1.45x** mean, below Qwen4 E01, because the pi-adapted head may be stale relative to the LoRA-adapted trunk.
- **dspark** (unsloth, stock-trained) on pi-adapted weights will have **lower acceptance than MTP or ngram on structured work**, and may be close to a wash (0.95x–1.25x). If the server fails to load the drafter, that is recorded, not fatal.
- Off-again stays within 5% of off.

#### Expected numbers

| Leg | Mean speedup vs off | Where it helps |
|---|---|---|
| ngram-mod | 1.10–1.35x | edit, JSON |
| ngram-simple | 1.05–1.30x | same, maybe less |
| mtp-n2 / n4 (if present) | 1.15–1.45x | broader, including prose |
| dspark-n4 / n8 | 0.95–1.25x | uncertain on pi-adapted |
| off-again | 0.95–1.05x vs first off | control |

#### Confirm or refute

- **Confirm** if ngram-mod is ≥ 1.10x on edit or JSON and no successful spec leg is a >10% regression on mean tok/s.
- **Refute** if every successful spec leg is within 5% of off or slower.
- **Partial** if only MTP or only ngram works, or if dspark helps the stock-like workloads but not this adapted file.

### **Method**

Server on port 8200, production pi-adapted Q8_0 read-only, `--reasoning-effort none`, same bench as E01. Legs: off, ngram-mod, ngram-simple, MTP n2/n4 if tensors exist, dspark n4/n8 with the 0.5 GB unsloth Mainline_Support file, off again.

### **Results**

**Pending.** No speedup or acceptance for any leg is filled in. Whether the pi-adapted file even contains `nextn` tensors is part of the pending result.

| Leg | Mean decode speedup vs off | Acceptance | Workload where it moved |
|---|---|---|---|
| pending | pending | pending | pending |

### **What this tells us**

**Pending.** Confirm is ngram-mod at or above 1.10x on edit or JSON, and no successful speculative leg more than 10% slower on mean tok/s. A field of legs all within 5% of off refutes the idea that any of these paths pay. Production flags stay as they are either way.

## Final Summary

**Pending.** The question is which proposer, if any, speeds up the pi-adapted Inkling. The registered order of hope is ngram-mod at 1.10x–1.35x on edit and JSON, MTP at 1.15x–1.45x if the tensors exist, and dspark somewhere in 0.95x–1.25x.
