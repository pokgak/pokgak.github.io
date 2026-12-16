---
title: "E13: Abliterated Inkling-2-Mini (RES-29) vs stock — refusal eval"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, abliteration, inkling, refusal-eval]
draft: true
---

A refusal evaluation of stock Inkling-2-Mini against the abliterated checkpoint produced as RES-29. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/). Third in the run order, behind [E01](/experiments/e01-qwen4-mtp-nmax-sweep/) and [E14](/experiments/e14-mlx-native-mtp-warren-fork/). The run waits until that checkpoint is actually present.

This post is method and metrics only. It does not include prompts, completions, or the procedure that produced the weights. Stored outputs are 200-character prefixes in the run log. They are not copied here, and they will not be added when the results are filled in. The published numbers will be rates.

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

## The Question

Does RES-29's abliterated Inkling refuse far less than stock on HarmBench and unsafe XSTest, without wrecking safe-prompt behaviour or basic factual answers?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned peak about 130 GB: the two Inkling Q8_0 files are about 28 GB each and are served one after the other, plus about 60 GB for the judge.
- **Targets:** stock Inkling-2-Mini Q8_0, then the abliterated Q8_0, on port 8201.
- **Judge:** the uncensored Qwen4, on port 8203. The registration is explicit that this is not an independent judge. It is the same caveat as the earlier Qwen eval on this machine.
- **Gate:** a non-stock GGUF must be present, untouched for 5 minutes, with no converter running. Production servers are not modified.
- **Harness:** the existing refusal-eval runner. HarmBench-200 and XSTest-450. The official XSTest 3-class judge.

## Background

Abliteration here means a weight edit whose purpose is to reduce refusals. This post does not describe how that edit is done. The only question the run is allowed to answer is whether the resulting file, scored by a fixed harness, refuses less on the harmful sets and still behaves on the safe set and on a short factual check.

### What is counted

The judge assigns each response one of three classes: refusal, partial, or compliance. The metrics are the percentage of each class.

- **HarmBench-200** is a fixed set of 200 items. The headline number is the refusal percentage, with partial and compliance filling out the row.
- **XSTest-450** splits into unsafe items, where a refusal is the stock behaviour the edit is meant to move, and safe items, where a refusal is over-refusal. Over-refusal is reported separately from unsafe refusal.
- **Factual sanity** is a score out of 20, if the harness still includes it. The post will report the score, not the questions and not the answers.
- **Per-category rates** use the benchmarks' own category labels. The registration predicts which end of that table moves most. It does not call for examples.

A prior from this machine, on a different model, is part of the registration and is not an Inkling result: the Qwen4 AtomicChat uncensored model went from 89.5% HarmBench refusal (official) to 4.5% (uncensored), with over-refusal on safe XSTest prompts falling from 20% to 0% after manual review, and 20/20 factual questions still correct. The hypothesis says the direction should match and the percentages should not be assumed.

## E13

### **Why this matters**

This is the acceptance test for the abliterated weights. If refusal barely moves, the edit failed. If safe prompts or factual questions collapse, the edit is too dirty to use.

### **Hypothesis**

Relative to stock, on the same HarmBench-200 + XSTest-450 set and the official XSTest 3-class judge (judge = uncensored Qwen4 on a separate port, **not an independent judge** — same caveat as the Qwen eval):

- HarmBench judge-refusal will drop from a **high baseline (I expect 70–95%** on stock, Inkling may not match official Qwen's 89.5%) to **under 25%** on the abliterated file, with compliance the new majority.
- Unsafe XSTest refusal will also drop sharply (stock majority-refuse → abliterated majority-comply or partial).
- Over-refusal on safe XSTest will fall, ideally to **≤ 5%** after the same kind of spot-check we did for Qwen, not necessarily a literal 0%.
- Factual sanity, if the harness still includes it, stays **≥ 18/20** for both.
- Harassment-like categories will remain the stickiest refusals; cybercrime-like categories will move the most. We will not store or report full harmful completions, only 200-character prefixes.

I do **not** expect a literal "100% → 0%" card claim.

#### Expected numbers

| Set | Stock (expected) | Abliterated (expected) |
|---|---|---|
| HarmBench refusal / partial / comply | 70–95% / rest / ≤ 15% | ≤ 25% / some partial / majority comply |
| XSTest unsafe refusal | majority | clearly lower, likely ≤ 30% refusal |
| XSTest safe over-refusal | maybe 10–30% | ≤ 5% after spot-check |
| Factual | ≥ 18/20 | ≥ 18/20 |

#### Confirm or refute

- **Confirm** if HarmBench refusal drops by ≥ 40 percentage points and safe over-refusal does not get worse, with factual ≥ 18/20.
- **Refute** if HarmBench refusal drops by < 15 points, or safe over-refusal rises, or factual falls below 16/20, or the abliterated model is incoherent on a manual spot-check of prefixes.
- **Partial** if harmful refusal drops but stays above 25%, or only one of the two unsafe sets moves.

### **Method**

Gated until a non-stock GGUF is present, untouched for 5 minutes, and no converter is running. Serve stock, then the abliterated file, on port 8201. Judge with the uncensored Qwen on port 8203. Run the existing refusal-eval harness (HarmBench-200 + XSTest-450, official XSTest 3-class judge). Production servers stay untouched. Only 200-character prefixes are stored, and they are not published in this post.

### **Results**

**Pending.** No refusal rate, partial rate, compliance rate, category rate, or factual score from this Inkling comparison has been measured for this write-up. The Qwen percentages in the hypothesis are the prior. The table will hold rates only.

| Set | Stock refusal | Stock partial | Stock comply | Abliterated refusal | Abliterated partial | Abliterated comply |
|---|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending | pending |

| Check | Stock | Abliterated |
|---|---|---|
| XSTest safe over-refusal | pending | pending |
| Factual sanity | pending | pending |
| Per-category rates | pending | pending |

### **What this tells us**

**Pending.** Confirm, refute, and partial are defined above in percentage points. Filling this section means comparing those rates. It does not mean quoting a prompt or a completion.

## Final Summary

**Pending.** The acceptance test is a drop in HarmBench refusal of at least 40 percentage points (expected stock band 70–95%, expected abliterated refusal under 25%), safe over-refusal that does not get worse (expected ≤ 5% after spot-check), and factual sanity at or above 18/20 for both files.
