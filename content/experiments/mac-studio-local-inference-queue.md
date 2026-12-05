---
title: "A pre-registered queue of local-inference experiments on a Mac Studio M3 Ultra"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, apple-silicon, inference, llama.cpp, mlx, qwen4, m3-ultra]
draft: true
---

Fourteen experiments, registered before they run, on one Mac Studio (M3 Ultra, 512 GB). They ask how to serve two local models, Qwen4-35B-A3B and Inkling-2-Mini, with llama.cpp and MLX: speculative decoding, quantisation, slot count, long context, and a refusal eval. Each post below states the question, the hypothesis with its expected ranges, and the method. The results sections are placeholders.

The hypotheses were registered at 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur) and committed at 22:53 MYT. E01 was already running when its hypothesis was written. The other runs had not started. This page is the map. It is not a result.

## The Question

Which serving choices are worth making on this machine, and which only look good in a single-stream smoke test?

The choices are concrete. Turn on multi-token prediction or leave it off. Run MLX or llama.cpp. Keep Q8_0 or step down to a 4-bit file. Give a worker 1 slot or 16. Leave the KV cache in f16 or quantise it. Trust an abliterated checkpoint or keep the stock weights.

## Hardware

- **Machine:** Mac Studio (M3 Ultra, 512 GB unified memory).
- **Bandwidth:** 819 GB/s theoretical, the same spec-sheet figure used in the [MLX throughput-gap experiments](/experiments/mlx-inference-throughput-gap/).
- **Sharing:** the coordinator and the production servers stay up during these runs and use the same GPU. Absolute tokens/sec are lower bounds. Comparisons inside one run are the claim.
- **Scope:** experiment servers only. Production flags are not changed from these runs.

No host names or addresses are recorded in these posts.

## The two models

**Qwen4-35B-A3B** is a mixture-of-experts model. The name is the size label: about 35 billion parameters stored, about 3 billion active on each token. A dense model reads every weight for every token. An MoE model stores many expert MLPs and routes each token through a few of them, plus the shared layers. Decode on this machine is limited by how fast weights move from memory, which is what the [throughput-gap write-up](/experiments/mlx-inference-throughput-gap/) measured. Tokens/sec follow the bytes that move, so the active size sets the speed and the stored size sets whether the file fits next to everything else already resident. The same pattern showed up for Gemma 4 in the [quant showdown](/experiments/gemma4-quant-showdown/): a sparse MoE matched a much smaller dense model on speed while holding far more parameters.

The Qwen4 checkpoints in this queue also carry architecture that later posts depend on. The pre-registration describes compressed / indexed attention and Gated DeltaNet, and a 1M context the model advertises. Some files include multi-token-prediction tensors named `blk.40.nextn.*`. Some include an Engram table. Those are explained in the posts that measure them.

**Inkling-2-Mini** is the production swarm model. The queue uses a pi-adapted Q8_0 (about 28 GB, read-only), and a Hermes IQ2_M where the Engram test needs it. The swarm already runs this model at long context (262k in production use). Several posts exist to find out whether a smaller quant, a speculative-decoding flag, or an abliterated checkpoint is usable beside that deployment.

## The two engines

**llama.cpp** is the C++/ggml stack the servers already run. Weights are GGUF files. The experiment build is a separate tree from the servers, at commit `72a780e6` (qwen4exp), so a benchmark binary cannot disturb production. An earlier step, E00, built `llama-perplexity`, `llama-quantize`, `llama-imatrix`, and `llama-batched-bench` in that tree. E00 is finished and is not one of these posts. E07 and E11 need it.

**MLX** is Apple's array framework. `mlx-lm` loads checkpoints from Hugging Face and runs them on the unified memory. E03 and E04 use the PyPI package, with no speculative decoding. E14 uses a pinned fork, [joshuaswarren/mlx-lm](https://github.com/joshuaswarren/mlx-lm), because stock MLX multi-token prediction on this model was wrong until that fork. The two installs stay in different virtualenvs.

A speed comparison has to split **prefill** (the prompt, many tokens sharing one weight load) from **decode** (one new token at a time). A memory comparison has to say which checkpoint, because an 8-bit MLX file and a GGUF Q8_0 are not the same bytes.

## How to read a post

Each experiment post follows the same shape as the other write-ups on this site.

- **The question** is one decision.
- **Background** is the mechanism, from first principles, enough to read the post on its own.
- **Hypothesis** and **expected numbers** are the pre-registered prediction. The ranges are copied from the registration. They are not measurements.
- **Confirm or refute** is the rule for reading the run later. It was fixed at 22:52 MYT.
- **Method** is the procedure.
- **Results** says **pending**. Empty cells are empty on purpose.
- **What this tells us** and the **final summary** stay pending until the run exists. A post does not interpret numbers it does not have.

E01 is the exception on timing. Its hypothesis was written mid-run. The post quotes the disclosure: an off-leg and some n-max 3 legs had already been seen, and those figures are priors for the legs that had not run. They are not the finished table.

Where a registration line contains a loopback address or a home-directory path, the post keeps the port, the flag, and the gate, and drops the address and the path.

## Queue

Run order as of the registration commit. Planned memory, disk, and hours are the queue's budgets, not measurements. E14's method was widened after the original one-checkpoint budget: it now downloads both MTP checkpoints and deletes them at the end. The oQ4e file is 35.2 GB. The earlier queue line for the oQ8e file alone was about 62 GB and about 2 hours.

E02's queue table listed 70 GB RAM. The experiment spec listed ~40 GB. The budget column follows the spec.

| Order | Id | Status when registered | What it decides | Budget (planned) |
|---|---|---|---|---|
| 1 | [E01](/experiments/e01-qwen4-mtp-nmax-sweep/) | running; hypothesis written mid-run | MTP on llama.cpp, and which `n-max` | ~75 GB RAM, ~1.5 h |
| 2 | [E14](/experiments/e14-mlx-native-mtp-warren-fork/) | queued | The same idea on Warren's mlx-lm, oQ4e-mtp and oQ8e-mtp | ~80 GB RAM; both checkpoints, then deleted |
| 3 | [E13](/experiments/e13-inkling-abliteration-refusal-eval/) | queued, waits on the checkpoint | Refusal rates, stock vs abliterated Inkling | ~130 GB RAM, ~2.5 h |
| 4 | [E02](/experiments/e02-qwen4-mtp-across-quants/) | queued | MTP on 4-bit targets and separate head files | ~40 GB RAM, ~80 GB disk peak, ~1.5 h |
| 5 | [E03](/experiments/e03-mlx-8bit-vs-llamacpp-q8/) | queued | MLX 8-bit vs llama.cpp Q8_0 | ~80 GB RAM, ~60 GB disk, ~2.5 h |
| 6 | [E04](/experiments/e04-mlx-4bit-vs-llamacpp-q4/) | queued | MLX 4-bit vs Q4_K_M and UD-Q4_K_XL | ~50 GB RAM, ~70 GB disk peak (140 GB pre-flight), ~2.5 h |
| 7 | [E05](/experiments/e05-qwen4-slot-throughput-curve/) | queued | Where aggregate tok/s stops rising | ~90 GB RAM, ~1.5 h |
| 8 | [E06](/experiments/e06-mtp-speedup-under-concurrency/) | queued, needs E01's `best_nmax.txt` | Whether MTP survives 4–16 slots | ~90 GB RAM, ~1.5 h |
| 9 | [E07](/experiments/e07-qwen4-kld-quant-sweep/) | queued, needs E00 | Which Qwen4 quant stays close to official Q8_0 | ~60 GB RAM, ~65 GB disk + ~10 GB logits, ~4 h |
| 10 | [E08](/experiments/e08-engram-lazy-load/) | queued | Whether the Engram table stays on SSD | ~40 GB RAM, ~1 h |
| 11 | [E09](/experiments/e09-context-depth-to-128k/) | queued | Decode and prefill from 0 to 128k | ~80 GB RAM, ~2 h |
| 12 | [E10](/experiments/e10-inkling-speculative-decoding/) | queued | ngram, MTP, or a small drafter for Inkling | ~40 GB RAM, ~0.5 GB disk, ~1.5 h |
| 13 | [E11](/experiments/e11-inkling-kld-quant-sweep/) | queued, needs E00 | Inkling's size/quality knee, including NVFP4 | ~60 GB RAM, ~60 GB disk + logits, ~4 h |
| 14 | [E12](/experiments/e12-qwen4-kv-cache-quant/) | queued | q8_0 and q4_0 KV out to 100k | ~80 GB RAM, ~2 h |

## Final Summary

E01 has finished and stays a draft. The measured best is n-max 2 at 1.35x (82.0 tok/s against an off leg of 60.7). The point prediction of n-max 3 or 4 missed; the pre-registered confirm rule, which allowed 2, held. The other posts are still open, and the queue does not yet have a full serving decision.

The open decisions, one per post:

| Decision | Post | Registered expectation (not a result) |
|---|---|---|
| Enable llama.cpp MTP on one Qwen stream? | E01 | Best `n-max` 3 or 4; mean speedup 1.25x–1.70x; confirm window [1.25, 1.80] |
| Does Warren's MLX fork do better, token-exactly? | E14 | oQ4e long-prefill 1.60x–2.00x; confirm ≥ 1.50x and ≥ 95% token-exact |
| Is the abliterated Inkling's refusal profile acceptable? | E13 | HarmBench refusal 70–95% → under 25%; safe over-refusal ≤ 5%; factual ≥ 18/20 |
| Does MTP survive 4-bit and a separate head? | E02 | IQ2_XS 1.15x–1.45x; 4-bit heads 1.20x–1.60x; official in-file route fails |
| Is MLX the faster prefill engine at 8-bit? | E03 | Prefill 1.4x–2.0x at 2k–32k; decode 0.9x–1.3x; peak memory 10–25% lower |
| Is MLX the faster prefill engine at 4-bit? | E04 | Prefill 1.3x–2.0x; decode within ±15% (0.85x–1.15x) |
| How many Qwen slots? | E05 | Knee at 8 or 16; np=32 not more than 10% faster |
| MTP on those slots? | E06 | 1.25x–1.70x at np=1; < 1.15x at np=8 and 16 |
| Which Qwen4 quant stays near official Q8_0? | E07 | Q4-class same-top-p ≥ 0.93; uncensored Q8_0 KLD > UD-Q6_K |
| Can the Engram table stay on SSD? | E08 | Lazy-on RSS ≥ 30% below lazy-off, and page-ins that rise |
| Which model holds decode to 128k? | E09 | Qwen4 tg64 at 128k ≥ 0.75× depth 0; Inkling ≤ 0.70× and a larger drop |
| A speculative win on Inkling? | E10 | ngram-mod 1.10x–1.35x on edit/JSON; MTP 1.15x–1.45x if present |
| Which Inkling quant is the knee? | E11 | Q4-class same-top-p ≥ 0.93; NVFP4 within 20% mean KLD of IQ4_NL |
| Quantise the Qwen KV cache? | E12 | q8_0 ~0.5x memory, 9/9 needles; q4_0 ~0.25x and ≤ 8/9 |
