---
title: "E14: MLX native MTP on Warren's mlx-lm #15/#16, oQ4e-mtp and oQ8e-mtp"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, mlx, mtp, qwen4, apple-silicon]
draft: true
---

Multi-token prediction in MLX, on Joshua Warren's fork of mlx-lm, for two Qwen4 checkpoints that ship the MTP heads: `oQ4e-mtp` and `oQ8e-mtp`. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). This is the second run in the queue, directly after [E01](/experiments/e01-qwen4-mtp-nmax-sweep/), so the llama.cpp ratio exists before this one is interpreted. PyPI mlx-lm, used in [E03](/experiments/e03-mlx-8bit-vs-llamacpp-q8/) and [E04](/experiments/e04-mlx-4bit-vs-llamacpp-q4/), is a different virtualenv and is not expected to match these numbers.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

## The Question

On this M3 Ultra, does Warren's patched mlx-lm reproduce a ~1.6–1.9x greedy MTP speedup on oQ4e-mtp (and a similar ratio on oQ8e-mtp) with token-exact outputs, and is that ratio higher than llama.cpp MTP on our Q8_0 (E01)?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. The GPU is shared with the coordinator and the production servers. Ratios are the hypothesis. Absolute tok/s are not.
- **Engine pin:** [joshuaswarren/mlx-lm](https://github.com/joshuaswarren/mlx-lm) at `3a4c8639ddce1d25ddb6c706ef46efb9034d333a` (main as of 2026-12-05 18:35 MYT). That commit includes [#13](https://github.com/joshuaswarren/mlx-lm/pull/13) (`e474c660`), [#15](https://github.com/joshuaswarren/mlx-lm/pull/15) (`bc83fb94`), [#16](https://github.com/joshuaswarren/mlx-lm/pull/16) (`73dd93aa`), and later PLE fixes #14, #18, and #19 that the author needed to load oQ4e-mtp correctly.
- **How MTP is turned on:** `--draft-model mtp --num-draft-tokens N` (default 3), temperature 0.
- **Weights:** `mlx-community/Qwen4-35B-A3B-oQ4e-mtp` (sha `1818a053`, 35.2 GB, uploaded by Jundot / HF Staff, oQ mixed-precision from oMLX 0.8.5) and `mlx-community/Qwen4-35B-A3B-oQ8e-mtp`. Both are from a vetted org.
- **Install:** a dedicated virtualenv, separate from the PyPI mlx-lm environment. Downloads are deleted at the end.
- **Write-up this replays:** Warren's day-0 benchmarks, [qwen4-35b-day0-multi-hardware-benchmarks](https://joshuawarren.com/blog/qwen4-35b-day0-multi-hardware-benchmarks/).

## Background

[E01](/experiments/e01-qwen4-mtp-nmax-sweep/) explains the llama.cpp version of this idea: a draft head proposes several future tokens, the target verifies them in one batched forward, and the acceptance rate decides whether the extra proposals were worth scoring. Read that background for the acceptance sum. This post is the MLX-specific half: why a stock install accepted nothing, and what the three patches change.

### A draft head that never matches

Warren's report, as registered: stock native MTP on MLX accepted 0 tokens until three bugs were fixed in #13. A 0% acceptance rate means every draft token is rejected. The verify pass still runs. The flag cannot speed anything up, and it can slow the step. Any replay has to be on a build where accepted tokens are possible. That is the fork pin above, not PyPI.

### Why a Gated DeltaNet checkpoint has to be O(1)

Gated DeltaNet keeps a fixed-size recurrent state and updates it as tokens arrive. It does not store a key and a value per past token the way a plain KV cache does. Speculative decoding must undo that update when a draft token is rejected, so the next try starts from the state the target actually committed.

If taking that checkpoint copies a cache that grows with context, rejection is expensive and the draft stops being "almost free." If the state is fixed-size, the checkpoint can be O(1): copy a constant block, restore it on rejection. #15 adds O(1) `ArraysCache` checkpoints for the Gated DeltaNet / PLE state. The registered prior on a Mac Studio M1 Ultra (128 GB), workload `long_prefill_32`, is a jump from 37.55 to 68.20 median tok/s (1.82x), with 9/9 token-exact outputs.

### What the fused verify skips

#16 fuses the Gated DeltaNet verify. On greedy sampling it also skips a `logsumexp` over the vocabulary. The registration describes that vocabulary as 248k tokens.

Softmax turns logits into probabilities by subtracting the log of the sum of their exponentials, so the probabilities add up to one. Greedy decoding never uses those probabilities. It takes the largest logit. Computing `logsumexp` anyway reads the whole output row. Skipping it on the greedy path removes that read. The registered prior for #16 on the same M1 Ultra is 68.80 peak tok/s, 1.91x. The same #16 path was 1.61x on a DGX Spark. All of those published rows used `oQ4e-mtp`.

This run adds the 8-bit sibling, `oQ8e-mtp`. The hypothesis expects a similar ratio, a bit lower, because the heavier `lm_head` was one of the costs Warren called out.

### Token-exact is the safety check

Temperature 0 is deterministic. A correct MTP implementation should emit the same token ids as the MTP-off run on the same prompt: an accepted draft token is one the target would have produced, and a rejected one is replaced by the target's own token. If the sequences diverge in the middle, the draft path changed the state and the speedup is not safe to enable for greedy work. Warren's check was 9/9 and 6/6 sequences exact. The bar registered for this machine is at least 95% of generated token sequences.

The model cards request `trust_remote_code` for tokenizer and chat rendering. The run tries without it first, and enables it only for these mlx-community repos if load fails, and logs that choice.

## E14

### **Why this matters**

If we can reproduce token-exact ~1.9x on Metal, MLX plus this fork is the faster Qwen4 decode path, not just a better prefill engine. If we only get ~1.3x, the 1.91x is machine- or workload-specific and llama.cpp remains competitive. If outputs diverge, MTP is not safe to turn on for greedy work.

### **Hypothesis**

1. **oQ4e-mtp, MTP on vs off, greedy:** best of n-max 2 or 3 will land at **1.60x–2.00x** on a long-prefill, short-generation workload in the spirit of Warren's `long_prefill_32` (hundreds of prompt tokens, ~32–64 new tokens), and **1.30x–1.70x** on longer generations (128–300 tokens) like his `short_64` / `gen_128` (he saw 1.45x / 1.47x). I do not require us to beat 1.91x exactly; I do require a clear win above 1.5x on the long-prefill-style workload.
2. **Token-exact:** for each prompt, greedy MTP-on and MTP-off will match on **≥ 95% of generated token sequences** (Warren: 9/9 and 6/6). Mismatches, if any, should be length/EOS edge cases, not mid-string drift.
3. **oQ8e-mtp** will show a **similar ratio**, maybe 0.05–0.15 lower than oQ4e, because the heavier `lm_head` was one of the costs Warren called out. Absolute tok/s will be lower than oQ4e.
4. **Absolute tok/s** on a quiet M3 Ultra should exceed Warren's M1 Ultra 37.6 / 68.8, perhaps in the neighbourhood of 1.3–2.0× those figures, but this machine is not quiet (coordinator + production share the GPU). I therefore treat **ratios, not absolutes**, as the hypothesis. Contention will be logged.
5. **Versus E01:** the MLX MTP ratio on oQ4e will be **higher than llama.cpp's best E01 ratio on Q8_0** (I expect E01 in 1.25–1.70x). Different quants, so this is an engine-plus-quant comparison, not a pure engine A/B.

#### Expected numbers

| Workload (greedy, temp 0) | oQ4e plain | oQ4e MTP best (n=2 or 3) | oQ8e MTP ratio | Token match |
|---|---|---|---|---|
| Long prompt, 32–64 new tokens | baseline | 1.60–2.00x (Warren 1.82–1.91x prior) | 1.50–1.90x | ≥ 95% exact |
| Short prompt, 128–300 new tokens | baseline | 1.30–1.70x (Warren 1.45–1.47x prior) | 1.20–1.60x | ≥ 95% exact |
| Our code/JSON/edit set | baseline | toward the high end of the 1.3–1.9 band | similar | ≥ 95% exact |

#### Confirm or refute

- **Confirm** if oQ4e best MTP speedup is ≥ 1.50x on the long-prefill-style workload, token-exact rate ≥ 0.95, and that speedup is ≥ E01's best mean ratio when E01 numbers exist.
- **Refute** if MTP-on is < 1.15x on every workload, or token-exact rate is < 0.80, or the fork cannot load/run MTP on oQ4e-mtp.
- **Partial** if we get a 1.15–1.49x speedup with token-exact outputs, or token match is 0.80–0.94, or oQ4e confirms but oQ8e does not.

### **Method**

Dedicated virtualenv for the fork, pinned as above. For each of oQ4e-mtp and oQ8e-mtp: load once; run plain and MTP at `--num-draft-tokens` 2 and 3; temp 0; record tok/s, peak memory, and the full token-id sequence for equality. Prompts: a long-prefill short-decode case, a short-prompt 128-token case, and the E01 workload set (code, prose, JSON, edit, chat) at 300 tokens, 2 reps. Downloads from mlx-community only; deleted at the end. Compare a results table against the E01 summary when it exists.

### **Results**

**Pending.** No speedup, token-match rate, or peak-memory figure from this machine is filled in. Warren's 37.55, 68.20, 68.80, 1.82x, 1.91x, 1.61x, 1.45x, and 1.47x are his published priors, quoted in the hypothesis. They are not this run.

| Model | Workload | n-max | Decode tok/s | Speedup vs plain | Token-exact | Peak GB |
|---|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** The decision rule is the confirm / refute / partial list above. In particular the run can confirm a speedup and still be unusable if the token-exact rate is low. That comparison waits on the log, and the comparison against E01 waits on E01's finished ratio.

## Final Summary

**Pending.** The question is whether this pinned fork delivers a token-exact MTP speedup on the M3 Ultra of at least 1.50x (expected 1.60x–2.00x) on a long-prefill greedy workload, a similar ratio on oQ8e-mtp, and a higher ratio than E01's llama.cpp Q8_0 result.
