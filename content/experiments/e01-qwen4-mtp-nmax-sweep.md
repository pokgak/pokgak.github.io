---
title: "E01: MTP on/off and n-max sweep on Qwen4-35B-A3B Uncensored Q8_0 (llama.cpp)"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, llama.cpp, mtp, qwen4, apple-silicon]
draft: true
---

Native multi-token prediction on one Qwen4 stream: llama.cpp `--spec-type draft-mtp`, the AtomicChat uncensored Q8_0, a sweep of how many draft tokens to propose. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). Hardware is the M3 Ultra Mac Studio (512 GB). The custom llama.cpp build is `72a780e6` (qwen4exp).

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT.

> **Registration note (mid-run).** This hypothesis was written while E01 was already running (started 22:40 MYT). The off-leg had already been measured at about 61 tok/s across the five workloads, and the early n-max 3 legs had already shown about 57–94 tok/s with draft acceptance roughly 0.45–0.70, uncontended. Those observations are disclosed as priors. They inform the remaining predictions (n-max 4/6/8, the off-again drift check, and the temp 0.7 pair) and are not a post-hoc fit of the finished experiment. The registration was not edited after 22:52 MYT.

The numbers in the hypothesis are the prediction plus those disclosed priors. The results section is empty until the sweep finishes.

## The Question

Does llama.cpp's built-in MTP draft head speed up Qwen4 decode enough to be worth enabling, and at which `--spec-draft-n-max` does the gain stop growing?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB.
- **Model:** AtomicChat uncensored Q8_0. This file contains the `blk.40.nextn.*` MTP tensors. The LYSIOS OBLITERATED archive is missing those tensors, so it is not the file under test.
- **Engine:** the experiment llama.cpp build, not the build the servers run.
- **Server:** a fresh `llama-server` on loopback port 8200. It does not touch the 8095 coordinator or the production 8090–8093 / 8099 servers.
- **Sharing:** those other servers use the same GPU, so absolute tok/s are lower bounds. Ratios between legs in this run are the claim.

## Background

### What decode is doing

The model emits one token, then another. Each new token has to read the weights that token uses. Qwen4-35B-A3B is a mixture of experts: about 35 billion parameters stored, about 3 billion active per token. Decode still moves those active bytes on every step. On this Mac Studio the arithmetic is faster than the memory, which is the finding of the [throughput-gap experiments](/experiments/mlx-inference-throughput-gap/). A single token leaves compute idle. A short batch of tokens can share one read of the weights.

### Speculative decoding

A drafter guesses the next few tokens. The target model scores that whole guess in one forward pass. Tokens the target agrees with are kept. At the first disagreement the rest of the guess is thrown away, and the target's own token is written instead. The accepted tokens were produced with one weight load rather than one load each. The rejected tokens still cost the verify pass.

### Why the acceptance rate is the whole game

The acceptance rate is the fraction of drafted tokens the target keeps. Write `p` for that fraction and `k` for how many tokens the drafter proposes (`--spec-draft-n-max`). Under a simple independence model, the expected number of accepted draft tokens per step is:

```
p + p^2 + ... + p^k
```

The sum levels off as `k` grows. Extra proposals past that point are tokens the target was unlikely to keep, and the verify pass still scores them. That is the mechanism behind a sweep: a larger `n-max` is not automatically a larger speedup. The registered prediction is that the gain flattens or reverses at 6 and 8.

This formula is the reason the rate matters. It is not a fit to this run, and the illustration is not a measured acceptance.

### What MTP is

Multi-token prediction is a drafter that lives on the target model. Extra heads, trained with the model, predict token t+2, t+3, and so on from the same trunk that predicts t+1. There is no second model to load. In this build the switch is `--spec-type draft-mtp`. The heads are the `blk.40.nextn.*` tensors. `--spec-draft-n-max` is `k`.

A one-line flag is attractive exactly because the coordinator is a single stream. Whether a batch of streams still wants the flag is [E06](/experiments/e06-mtp-speedup-under-concurrency/). Whether MLX, after a different set of bugfixes, gets a larger ratio on a different quant is [E14](/experiments/e14-mlx-native-mtp-warren-fork/).

### What this run holds constant

All layers on the GPU (`-ngl 99`), 8192 tokens of context, one slot (`-np 1`), Jinja chat templates, thinking off, fixed seeds, `cache_prompt=false` so a warm prompt cache cannot impersonate a faster decode. Five workloads: code, prose, JSON extraction, code edit, chat. Three reps, 300 new tokens. Acceptance is parsed from the server's `draft acceptance` log lines.

The legs are: off, n-max 1, 2, 3, 4, 6, 8, off again, then off and n-max 3 at temperature 0.7. The second off leg is a drift control. Rows are tagged if the coordinator or production `/slots` were busy. Each request waits up to 15 seconds for a quieter moment.

## E01

### **Why this matters**

A one-line flag could raise single-stream coordinator throughput without a second model. Joshua Warren later reported 1.91x on MLX after fixing MTP bugs; we need a llama.cpp baseline on this machine so that comparison (E14) is meaningful. Swarm workers may or may not want the same flag (that's E06).

### **Hypothesis**

MTP will beat the no-spec baseline on code, JSON, and edit workloads, with a smaller gain (or a wash) on open prose. The best n-max will be 3 or 4. Gains will flatten or reverse at n-max 6 and 8 as acceptance falls. Mean speedup at the best n-max will land in **1.25x–1.70x**, not Warren's 1.91x: llama.cpp already had a working MTP path (no 0% acceptance bug to fix), Q8_0 is a heavier target than oQ4e, and the GPU is shared. The off-again leg will stay within 5% of the first off leg. Temp 0.7 will keep a speedup but with slightly lower acceptance than temp 0.

The mid-run off-leg of ~61 tok/s is the baseline I am predicting against. The mid-run n-max 3 numbers already look consistent with a mid-1.x speedup on structured workloads and a smaller (or negative) move on prose; the remaining legs are what can still refute the n-max and temp claims.

#### Expected numbers

| Metric | Expected range | Reasoning |
|---|---|---|
| Off-leg median decode | 55–70 tok/s | Mid-run observation ~61 tok/s; Q8_0 earlier smoked at ~69 tok/s on a quieter GPU |
| Best n-max | 3 or 4 | Smoke on IQ2_XS at n=3 accepted ~0.51–0.57; verify cost grows with T, as in Warren's nd=2 vs nd=3 timing |
| Mean speedup at best n-max (5 workloads) | 1.25x–1.70x | Mid-run n3 already spans ~0.95x (prose) to ~1.5x (JSON); mean should land mid-1.x, below MLX's 1.91x |
| Acceptance at best n-max | 0.40–0.75 | Mid-run n3 already in this band; JSON/edit at the high end, prose at the low end |
| n-max 6 and 8 vs best | slower or within 5% | Extra draft tokens that get rejected waste verify compute |
| Off vs off-again | within 5% | Drift / GPU-contention control |
| Temp 0.7 n3 speedup | still ≥1.15x, acceptance a bit lower than temp 0 | Sampling disagreement with the draft head |

#### Confirm or refute

- **Confirm** if the best n-max is 2, 3, or 4; mean speedup over off is in [1.25, 1.80]; and n-max 6 and 8 are not meaningfully faster than that best.
- **Refute** if no MTP leg beats off by more than 10% on at least three of five workloads, or if n-max 8 is the unique best, or if off-again differs from off by more than 10% (the comparison is too noisy to trust).
- **Partial** if structured workloads speed up as predicted but prose does not, or if the best speedup falls in 1.10–1.24x or 1.81–2.20x.

### **Method**

Fresh `llama-server` on loopback port 8200, `-ngl 99 -c 8192 -np 1 --jinja`, thinking off. Legs: off, n-max 1/2/3/4/6/8, off again, then off and n3 at temp 0.7. Five workloads (code, prose, JSON extraction, code edit, chat) × 3 reps × 300 tokens, fixed seeds, `cache_prompt=false`. Rows tagged if coordinator/prod `/slots` were busy. Acceptance parsed from `draft acceptance` log lines.

### **Results**

**Pending.** The sweep is not finished. The mid-run figures quoted above are the priors disclosed at registration. They are not this table. Every cell stays blank until the run log is written up.

| Workload | Leg | Median decode tok/s | Speedup vs off | Draft acceptance | Contention |
|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending |

`best_nmax.txt`, which [E06](/experiments/e06-mtp-speedup-under-concurrency/) will read, is not written here yet.

### **What this tells us**

**Pending.** The confirm / refute / partial rule above was fixed before the remaining legs. This section will say which of those three the finished table matches. It will not be filled from the mid-run priors.

## Final Summary

**Pending.** The question — whether llama.cpp MTP is worth enabling on this Q8_0, and at which `n-max` the gain stops — is still open. The registered answer to beat or miss is a best `n-max` of 3 or 4 and a mean speedup of 1.25x–1.70x, with the confirm window [1.25, 1.80].
