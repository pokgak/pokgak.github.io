---
title: "E06: MTP speedup under concurrency on Qwen4 uncensored Q8_0"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, llama.cpp, mtp, throughput, qwen4]
draft: true
---

[E01](/experiments/e01-qwen4-mtp-nmax-sweep/) measures MTP on one stream. This post asks whether that speedup is still there when the server runs 4, 8, or 16 streams. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). The slot harness is [E05](/experiments/e05-qwen4-slot-throughput-curve/). This run needs E01's `best_nmax.txt` when that file exists, and uses 3 if it does not.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

E01 measures MTP on a single stream. Swarm workers batch many slots. Speculative verify is a short batched forward; under load that work may no longer be "almost free."

## The Question

Does the E01 MTP speedup still show up when the server is running 4, 8, or 16 concurrent streams?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 90 GB RAM, same class of load as E05.
- **Model:** AtomicChat uncensored Q8_0.
- **Points:** `-np` in 1, 4, 8, 16. Each point runs twice, MTP off and MTP on. Context pool `-c n*8192` with the same floor rule as E05.
- **Draft width:** `n-max` from E01, default 3.
- **Load:** `n` client threads, 90 seconds, 160 new tokens.

## Background

### Verify is only cheap while the GPU has spare compute

MTP's win, explained in [E01](/experiments/e01-qwen4-mtp-nmax-sweep/), is that several proposed tokens are scored in one forward pass, and the weight read is shared. That pass is extra compute. On a single stream the chip is waiting on memory, so the extra math can hide. The [throughput-gap experiments](/experiments/mlx-inference-throughput-gap/) showed the same shape for a 4-bit Mistral-7B on this class of machine: below the roofline knee, verifying a handful of draft tokens cost far less than generating them one by one.

A full slot batch is already that handful, multiplied by the number of streams. At np=8 or 16 the step may be full. A rejected draft is then verify work that produced a token for nobody, and it contends with the streams that were doing useful work. The registration allows the ratio at those widths to fall to about 1, or a little under.

### What is being compared

At each `n`, aggregate tok/s with MTP divided by aggregate tok/s with MTP off. Per-stream tok/s the same way. p50 and p95, because a ratio can look fine while the tail gets worse. The partial rule explicitly allows "only latency gets worse."

The np=1 cell should replay E01: expected **1.25x–1.70x**. It is a replay, not a licence to edit E01's hypothesis. If E01's best `n-max` was 4 rather than 3, this run uses 4, because that is what `best_nmax.txt` is for.

The decision the hypothesis names, before the data exists: enable MTP on low-concurrency servers only.

## E06

### **Why this matters**

If MTP only helps at np=1, enable it on the Qwen coordinator and leave it off on any future Qwen swarm workers.

### **Hypothesis**

At np=1, MTP (n-max from E01's `best_nmax.txt`, default 3) will replay E01's speedup, **1.25x–1.70x** agg_tps. At np=4 the speedup will shrink to **1.10x–1.35x**. At np=8 and 16 it will be **< 1.15x**, and may go slightly under 1.0x if rejected drafts add verify work that contends with other streams. I will enable MTP on low-concurrency servers only.

#### Expected numbers

| np | MTP vs off, agg_tps | MTP vs off, per-stream |
|---|---|---|
| 1 | 1.25–1.70x | same band |
| 4 | 1.10–1.35x | similar |
| 8 | 0.95–1.15x | similar |
| 16 | 0.90–1.15x | similar |

#### Confirm or refute

- **Confirm** if np=1 stays ≥ 1.20x and np=8 and 16 are both < 1.15x.
- **Refute** if MTP still gives ≥ 1.20x at np=8 or 16, or if it is a regression (≥ 10% slower) at np=1.
- **Partial** if the fade is real but the crossover is at 4 rather than 8, or if only latency (not agg_tps) gets worse.

### **Method**

As E05, but each n in 1, 4, 8, 16 runs MTP off and on (n-max from E01, default 3), 160-token completions, 90 s. Needs E01 for `best_nmax.txt` if present.

### **Results**

**Pending.** No off-vs-MTP ratio at any slot count is filled in.

| np | n-max | agg tok/s off | agg tok/s MTP | agg ratio | per-stream ratio | p50 | p95 |
|---|---|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** Confirm is np=1 at or above 1.20x and both np=8 and np=16 under 1.15x. The expected bands are tighter and slightly different (1.25x–1.70x at np=1, 0.95x–1.15x at np=8, 0.90x–1.15x at np=16). The run will be read with the confirm rule. Nothing in that rule has been measured.

## Final Summary

**Pending.** The question is whether E01's single-stream MTP speedup survives concurrency. The registered prediction is 1.25x–1.70x at one slot, 1.10x–1.35x at four, and under 1.15x at eight and sixteen.
