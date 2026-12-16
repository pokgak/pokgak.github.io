---
title: "E07: KLD / perplexity quant sweep for Qwen4-35B-A3B"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, quantization, kld, qwen4]
draft: true
---

How far each Qwen4 GGUF quant moves the next-token distribution away from official Q8_0, and whether the AtomicChat uncensored edit moves it further than a Q6 quant does. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). Speed of the 4-bit files is [E04](/experiments/e04-mlx-4bit-vs-llamacpp-q4/). The same method on Inkling, against BF16, is [E11](/experiments/e11-inkling-kld-quant-sweep/). Both need the E00 `llama-perplexity` binary.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

Unsloth advertises dynamic (UD) quants as better than same-size standard K-quants. The AtomicChat uncensored Q8_0 is also sitting next to the official Q8_0, so we can measure how far abliteration itself moves the token distribution, separately from quantisation error. "99.7% quality" on a GGUF card is a KLD/top-1 fidelity claim, not task accuracy — this experiment produces our own numbers.

## The Question

Which Qwen4 GGUF quants stay close to official Q8_0 on KLD and same-top-p, and is the AtomicChat uncensored Q8_0 farther from official Q8_0 than a Q6 quant is?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 60 GB RAM, about 65 GB disk at peak, plus about 10 GB for the reference logits. Most of the wall time is downloads. Each candidate is deleted after it is scored.
- **Reference:** ggml-org Q8_0. The queue spec uses Q8_0 because the BF16 file is 113 GB. Scoring official Q8_0 against itself is a tautology and is not a candidate row.
- **Tool:** `llama-perplexity --kl-divergence` from the E00 build, on the wikitext-2 test set (the ggml-org CI copy, with a local-docs fallback), 64 chunks of 512 tokens.
- **Candidates:** AtomicChat Q8_0 and IQ2_XS (already local), ggml-org Q4_K_M and Q2_K, unsloth UD-Q6_K, UD-Q5_K_M, UD-Q4_K_XL, UD-Q3_K_XL, IQ3_XXS, IQ2_M, and IQ1_M.

## Background

### What a quant changes

A quantised model stores the same architecture in fewer bits. Q8_0 is about 8 bits per weight. Q4_K_M and the UD-Q4 family are about 4. IQ2 and IQ1 go lower, using an importance matrix so some weights keep more accuracy than others. Unsloth UD quants are dynamic: the bit width varies by tensor, aimed at a better error for the same file size. A k-quant such as Q4_K_M uses one fixed recipe.

The weights that matter for speed are the active ones. Qwen4-35B-A3B uses about 3 billion parameters per token out of about 35 billion stored. The quant sets the bytes per active parameter, which is why E04 can be faster at 4-bit, and it sets the error in those weights, which is this post.

### Perplexity is a blunt summary

Perplexity on a corpus is `exp(mean negative log-likelihood)`. Lower means the model was less surprised by the text. A single perplexity mixes two things: how hard wikitext-2 is for this architecture, and how much the quant hurt. A ratio against a fixed reference takes out the first part. It still collapses every token into one number.

### KLD and same-top-p

At each position the model puts a probability on every token in the vocabulary. KL divergence between the reference distribution and the candidate's distribution is a direct measure of how much that mass moved. `llama-perplexity` reports the mean over positions and a high percentile (p99), which is the bad tail: positions where the two models disagree sharply even if the average looks calm.

`same-top-p` is the fraction of positions where both models assign their highest probability to the same token. A quant can move a lot of probability and still pick the same winner. That is why the registration can expect the uncensored Q8_0 to show a **larger mean KLD than UD-Q6_K** and still a **high same-top-p (0.90–0.98)**: an abliteration is a weight-space edit aimed at a slice of behaviour, and most tokens in wikitext-2 are not in that slice. Rounding error at Q6 is a small nudge on every weight. The hypothesis says the edit moves the distribution more than that nudge.

The card line "99.7% quality" is this kind of top-1 fidelity claim. It is not a score on a task. This run replaces the card with mean KLD, p99 KLD, same-top-p, perplexity ratio, and file size, all against the same reference and the same 64×512 chunks.

### The cliff

The registration draws a line at Q4: Q4_K_M and UD-Q4_K_XL should keep **same-top-p ≥ 0.93**. Q2, IQ2, and IQ1 should fall through **same-top-p < 0.90**, with IQ1 worst. UD-Q4 should beat ggml Q4_K_M on mean KLD, or land within 10% relative KLD (the confirm rule treats a near tie as acceptable). UD-Q6_K and UD-Q5_K_M should be the closest lossy quants, **same-top-p ≥ 0.96**.

## E07

### **Why this matters**

We should not pick IQ2_XS or IQ1_M for anything that needs quality, and we should not treat "uncensored Q8_0" as a drop-in official Q8_0 if the abliteration shift is large.

### **Hypothesis**

1. Unsloth UD quants will beat the closest standard K-quant at the same size on mean KLD (UD-Q4_K_XL < ggml Q4_K_M; UD-Q6_K closer than a naive Q5/Q6 would be).
2. Q4-class quants (Q4_K_M, UD-Q4_K_XL) will keep **same-top-p ≥ 0.93** and mean KLD low enough to be the default size/quality point.
3. Q2 / IQ2 / IQ1 will fall off a cliff: same-top-p **< 0.90**, clearly higher KLD.
4. AtomicChat uncensored Q8_0 vs official Q8_0 will show a **larger mean KLD than UD-Q6_K vs official Q8_0**, because abliteration is a weight-space edit, not a rounding error. AtomicChat IQ2_XS will be worse than both effects combined.
5. Official Q8_0 used as its own reference is a tautology and is not a candidate row.

#### Expected numbers

| Candidate | vs official Q8_0 | same-top-p (expected) |
|---|---|---|
| unsloth UD-Q6_K / UD-Q5_K_M | smallest KLD among lossy quants | ≥ 0.96 |
| UD-Q4_K_XL, ggml Q4_K_M | low KLD, UD a bit better | ≥ 0.93 |
| UD-Q3_K_XL / IQ3_XXS | mid | 0.88–0.94 |
| UD-IQ2_M, AtomicChat IQ2_XS, Q2_K, IQ1_M | high KLD | < 0.90, IQ1 worst |
| AtomicChat uncensored Q8_0 | KLD > UD-Q6_K | still high same-top-p (0.90–0.98) because most tokens are not safety-critical |

#### Confirm or refute

- **Confirm** if (2) and (4) hold, and the UD-Q4 vs Q4_K_M comparison is in the predicted direction or a near tie (within 10% relative KLD).
- **Refute** if a Q2-class quant matches Q4 on same-top-p (≥ 0.93), or if uncensored Q8_0 is closer to official Q8_0 than UD-Q6_K is (KLD lower).
- **Partial** if UD does not beat K-quants but the Q4 vs Q2 cliff is real, or if the abliteration shift is measurable but smaller than Q6 error.

### **Method**

ggml-org Q8_0 as reference. `llama-perplexity --kl-divergence` on wikitext-2 test (ggml-org/ci; local docs fallback), 64 chunks × 512, using the E00 binaries. Candidates listed in the queue spec, each download deleted after scoring.

### **Results**

**Pending.** No KLD, perplexity, or same-top-p from this sweep is filled in.

| Candidate | Size | Mean KLD | p99 KLD | same-top-p | PPL ratio |
|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending |

### **What this tells us**

**Pending.** The confirm rule needs Q4-class same-top-p at or above 0.93, the uncensored Q8_0 further from official Q8_0 than UD-Q6_K is, and UD-Q4 ahead of Q4_K_M or within 10% relative KLD. The table above is where those comparisons will be read. It is empty.

## Final Summary

**Pending.** The question is which quants stay faithful to official Q8_0, and whether the uncensored Q8_0 is a bigger distribution shift than a Q6 quant. The registered default size/quality point is the Q4 class, at same-top-p ≥ 0.93, with UD a bit closer than Q4_K_M.
