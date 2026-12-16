---
title: "E11: KLD / perplexity quant sweep for Inkling-2-Mini"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, quantization, kld, inkling]
draft: true
---

The size/quality ladder for Inkling-2-Mini GGUFs, scored by KL divergence and same-top-p against ggml-org BF16. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). The metric definitions are the same as [E07](/experiments/e07-qwen4-kld-quant-sweep/). The swarm already standardises on the pi-adapted Q8_0. This post is about the published ggml-org and unsloth files, including NVFP4, if a smaller worker is ever added.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

## The Question

What is Inkling's best size/quality point among ggml-org and unsloth GGUFs, and is ggml-org NVFP4 competitive with IQ4_NL at the same size?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 60 GB RAM and about 60 GB disk plus the logits file. The BF16 reference is about 52 GB and is a temporary download.
- **Tool:** `llama-perplexity --kl-divergence` from the E00 build, wikitext-2 test, 64 chunks of 512, same procedure as E07.
- **Reference:** ggml-org BF16.
- **Candidates:** ggml-org Q8_0, IQ4_NL, and NVFP4; unsloth UD-Q8_K_XL, UD-Q4_K_XL, UD-Q4_K_M, UD-IQ4_XS, UD-Q3_K_XL, UD-Q2_K_XL, IQ2_XXS, and IQ1_M. Each download is deleted after scoring.

## Background

[E07](/experiments/e07-qwen4-kld-quant-sweep/) defines the three numbers. Short version, enough to read this post alone:

At each token the model assigns a probability to every vocabulary entry. Perplexity is `exp(mean negative log-likelihood)` on wikitext-2. It says how surprised the model was. KL divergence says how far the candidate's distribution moved from the reference. The mean is the typical position. p99 is the tail. `same-top-p` is the fraction of positions where both models give their highest probability to the same token. A file can shift probabilities and still pick the same winner, so same-top-p and KLD are reported together. None of these is a task score.

E07's reference is official Q8_0, because the Qwen4 BF16 file is 113 GB. Inkling's BF16 is about 52 GB, so this run can use the training dtype as the reference. Q8_0 against BF16 is then a real row, not a tautology.

### The knee the registration expects

The production file is about 28 GB at Q8_0. A Q4-class file at about half that, with same-top-p still high, would free memory for more slots or a second model. The registered knee is an unsloth dynamic quant around Q4: **UD-Q4_K_XL or UD-IQ4_XS**, same-top-p **≥ 0.93** versus BF16, clearly better than Q3 and Q2. The whole Q4-class group in the expected table (those two, plus UD-Q4_K_M, ggml IQ4_NL, and ggml NVFP4) shares that **≥ 0.93** bar.

IQ4_NL is a 4-bit importance-matrix quant with a non-linear codebook. NVFP4 is an FP4 layout in the same size class, about **17.6 GB**. "Competitive" is registered as mean KLD within 20% of each other, and the refute line is a collapse: NVFP4 mean KLD more than 2× IQ4_NL. A clear NVFP4 win is a partial, not a confirm, because the hypothesis says they are close, not that one dominates.

UD-Q8_K_XL and ggml Q8_0 should be the closest lossy files, same-top-p **≥ 0.97**. IQ2_XXS and IQ1_M are the floor, same-top-p **< 0.90**. UD-Q3_K_XL sits in between at **0.88–0.94**.

### Engram is part of the score

Inkling's Engram table may be quantised differently in each recipe. A KLD gap might be the table rather than the transformer weights. The registration says to measure that, not to treat it as a confound to subtract. [E08](/experiments/e08-engram-lazy-load/) is the memory-behaviour question for the table. This post is the distribution question.

## E11

### **Why this matters**

Q8_0 is ~28 GB. A Q4-class file at half the size with high same-top-p would let us run more slots or a second model. A bad IQ1/IQ2 would not.

### **Hypothesis**

The knee is an unsloth UD quant around Q4 (**UD-Q4_K_XL or UD-IQ4_XS**): same-top-p **≥ 0.93** vs ggml-org BF16, clearly better than Q3/Q2. ggml-org **NVFP4 will be within a small band of IQ4_NL** (same ~17.6 GB class): mean KLD within 20% of each other, neither collapsing. UD-Q8_K_XL will be closest to BF16 among lossy files. IQ2_XXS and IQ1_M will be the quality floor (same-top-p < 0.90). Engram tables may be quantised differently per recipe; that is part of what this measures, not a confound to ignore.

#### Expected numbers

| Candidate | vs BF16 | same-top-p |
|---|---|---|
| ggml Q8_0, unsloth UD-Q8_K_XL | lowest KLD | ≥ 0.97 |
| UD-Q4_K_XL, UD-Q4_K_M, UD-IQ4_XS, ggml IQ4_NL, ggml NVFP4 | the knee | ≥ 0.93; NVFP4 ≈ IQ4_NL |
| UD-Q3_K_XL | mid | 0.88–0.94 |
| UD-Q2_K_XL, IQ2_XXS, IQ1_M | high KLD | < 0.90 |

#### Confirm or refute

- **Confirm** if a Q4-class file reaches same-top-p ≥ 0.93 and NVFP4 is within 20% mean KLD of IQ4_NL.
- **Refute** if no Q4-class file reaches 0.93, or if NVFP4 is dramatically worse than IQ4_NL (KLD > 2×).
- **Partial** if the knee is Q8 or Q3 rather than Q4, or if NVFP4 wins clearly.

### **Method**

Same as E07 with ggml-org BF16 as reference (~52 GB, temp download). Candidates as listed above, each deleted after scoring. Needs E00.

### **Results**

**Pending.** No KLD, perplexity, same-top-p, or measured file size from this sweep is filled in. The ~28 GB, ~52 GB, and ~17.6 GB figures are the registration's size classes.

| Candidate | Size | Mean KLD | p99 KLD | same-top-p | PPL ratio |
|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** Confirm is at least one Q4-class file at same-top-p ≥ 0.93, and NVFP4 within 20% mean KLD of IQ4_NL. A Q4 class that never reaches 0.93, or an NVFP4 KLD more than twice IQ4_NL, refutes it. The knee being Q8 or Q3, or a clear NVFP4 win, is the registered partial.

## Final Summary

**Pending.** The question is Inkling's size/quality knee and whether NVFP4 matches IQ4_NL. The registered knee is UD-Q4_K_XL or UD-IQ4_XS at same-top-p ≥ 0.93 against BF16, with NVFP4 and IQ4_NL in the same ~17.6 GB class and within 20% mean KLD.
