---
title: "E08: Engram-on-SSD / lazy-load — is the table really read on demand?"
date: 2026-12-05T22:52:00+0800
tags: [pre-registered, engram, mmap, llama.cpp, qwen4, inkling]
draft: true
---

Whether `--lazy-mode on` actually leaves the Engram table on disk, measured by resident memory and page-ins, on two local IQ2 checkpoints. Part of the [Mac Studio local-inference queue](/experiments/mac-studio-local-inference-queue/).

**Registered:** 2026-12-05 22:52 MYT (Asia/Kuala_Lumpur). Committed 22:53 MYT, before this run.

An earlier IQ2_XS run at `-ngl 0 --load-mode mmap --lazy-mode on` reached 37 tok/s with 13.8 GB resident, but the lazy-read log line never appeared, so we could not confirm that the Engram/per-layer table stayed on disk.

## The Question

With `--lazy-mode on`, does resident memory stay well below file size while page-ins grow across distinct prompts, compared with lazy-off and full-GPU?

## Setup

- **Machine:** Mac Studio, M3 Ultra, 512 GB. Planned budget about 40 GB RAM. No extra download. No sudo, so the page cache cannot be dropped.
- **Models:** Qwen4 AD-IQ2_XS (the expected-numbers table treats the file as ~24 GB) and Inkling Hermes IQ2_M.
- **Modes, each model:** GPU-all (`-ngl 99`); CPU mmap with lazy-off; CPU mmap with lazy-on.
- **Samples:** RSS and per-process page-ins/faults from `top`, after load and after each of six distinct prompts, plus tok/s and any lazy or mmap log line.

## Background

### The table and the working set

These checkpoints carry an Engram table: a large lookup the model does not touch uniformly. A per-layer table has the same practical shape. If every row had to be resident, the file size would be the memory cost. If a prompt only touches some rows, the working set can be much smaller than the file, and a second prompt that touches new rows should fault those rows in.

That only helps if the runtime cooperates. Three modes:

- **GPU-all** (`-ngl 99`) stages the weights on the GPU. RSS should sit near the file size, or a large fraction of it if some tensors stay mapped rather than copied. Page-ins should happen at load. This mode should be the fastest.
- **CPU mmap, lazy-off** still maps the file, and then pulls the table in. RSS after load should be high. Page-ins should concentrate at load. Tokens/sec should be much lower than GPU, because decode is then reading weights from the CPU side of the unified memory with a worse access pattern. The registration's band is maybe 0.2–0.5x the GPU rate.
- **CPU mmap, lazy-on** is the claim. RSS after load should be **at least 30% below** lazy-off, and well below file size. Page-ins or faults should rise after each new prompt. Tokens/sec should look like lazy-off, maybe a bit lower on the first touch of a cold region.

### RSS is not "bytes read from SSD"

Resident set size is the pages the process is holding. macOS also keeps a page cache. A file that was read an hour ago can be faulted back from RAM without a disk read, and `top` will not show the disk. The registration says this outright: without sudo the cache cannot be dropped, so a table already in cache can hide disk reads. A flat page-in counter together with a low RSS is **inconclusive**, not a confirmation of on-demand reads.

The earlier 13.8 GB at 37 tok/s is the prior that made the question worth reopening. It is one point, on one mode, without the log line that would have said the lazy path ran. The ~24 GB file size in the expected table is what "well below file size" is judged against for the IQ2_XS. GPU-all tok/s is expected in a wide prior band, about 30–80, because the machine is shared.

Six distinct prompts are the probe. Repeating one prompt would touch the same rows and could not grow the page-in counter.

## E08

### **Why this matters**

If lazy load works, a huge Engram table can live on SSD and we can keep more models warm. If it does not, the "13.8 GB RSS" number was just the OS not charging us for a fully cached map.

### **Hypothesis**

On both Qwen4 AD-IQ2_XS and Inkling Hermes IQ2_M:

- **GPU-all (`-ngl 99`)**: RSS close to file size (or a large fraction of it), page-ins mostly at load, tok/s highest.
- **CPU mmap lazy-off**: RSS also high after load (the table is pulled in), page-ins concentrated at load, tok/s much lower than GPU.
- **CPU mmap lazy-on**: RSS after load **at least 30% below** lazy-off (and well below file size), and **page-ins (or faults) rise after each new prompt** as new rows are touched. Tok/s similar to lazy-off, maybe slightly lower on the first prompt of a cold region.

Limitation, pre-registered: without sudo we cannot drop the page cache, so a table already in cache can hide disk reads. A flat page-in counter with low RSS is inconclusive, not a confirmation.

#### Expected numbers

| Mode | RSS after load, IQ2_XS (~24 GB file) | Page-ins across 6 prompts | tok/s vs GPU-all |
|---|---|---|---|
| GPU-all | 20–28 GB class (or less if some tensors stay mapped) | little growth after load | 1.0x (~30–80) |
| CPU lazy-off | close to file size, ≥ lazy-on + 30% | mostly at load | much lower, maybe 0.2–0.5x |
| CPU lazy-on | clearly below file size; the 13.8 GB earlier figure is the prior | rising after new prompts, if the cache is not already warm | similar to lazy-off |

#### Confirm or refute

- **Confirm** if lazy-on RSS is ≥ 30% below lazy-off after load *and* page-ins/faults increase across prompts on at least one model.
- **Refute** if lazy-on and lazy-off RSS and page-in trajectories are indistinguishable.
- **Partial** if RSS is lower but page-ins stay flat (cache already warm — inconclusive on demand reads) or the effect appears on only one of the two models.

### **Method**

Two local models × three modes. After load and after each of six distinct prompts, record process RSS and per-process page-ins/faults via `top`, plus tok/s and any lazy/mmap log lines. No sudo.

### **Results**

**Pending.** The 37 tok/s and 13.8 GB figures are the earlier run cited in the registration. They are not this 2×3 grid.

| Model | Mode | RSS after load | Page-ins after each prompt | tok/s | Lazy/mmap log |
|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending |

Verdict on lazy reading: **pending** (yes / no / inconclusive).

### **What this tells us**

**Pending.** Confirm needs both a ≥30% RSS gap after load and a rising page-in or fault counter on at least one model. A lower RSS with a flat counter stays inconclusive, as registered, because the page cache was not dropped.

## Final Summary

**Pending.** The question is whether lazy-on keeps RSS at least 30% under lazy-off and faults in new rows across six prompts. The earlier 13.8 GB resident at 37 tok/s is the prior that failed to show a lazy-read log line, which is why the grid exists.
