---
title: "LFM3-DFlash2: Why Edge AI Speed Claims Finally Matter"
description: "Liquid AI's new speculative decoding drafters hit 3-4x speedup on edge devices. I break down why training against 4-bit targets changes everything."
date: 2026-12-30 00:00:20 +0530
tags: rollup, artificial-intelligence, edge-ai, speculative-decoding, llm-optimization
image: "https://images.unsplash.com/photo-1680783954745-3249be59e527?q=80&w=1064"
featured: false
---

Liquid AI just released LFM3-DFlash2, a pair of speculative decoding draft models for their LFM3 family. On paper, it sounds like another incremental speedup: 3.4x faster on M5 Max, 4.5x on Galaxy S26. But the detail that caught my attention isn't the speedup itself. It's how they achieved it.

They trained the drafters against 4-bit quantized target models, not the full-precision versions. That single decision makes the speed claims actually credible for real-world edge deployment.

## Why This Matters More Than Raw Speed

I've watched a lot of edge AI optimization claims over the past two years. Usually they measure against BF16 models in controlled lab conditions, then ship 4-bit versions to users and hope the speedup still holds. It often doesn't. Quantization introduces enough token distribution shift that a drafter tuned on full precision starts accepting tokens the 4-bit target would reject.

Liquid AI did the unglamorous thing: they measured acceptance rates against the actual 4-bit models users run. After each training epoch, they picked checkpoints based on how well the drafter performed with the 4-bit target, not validation loss on the full-precision teacher. This means the 1,353 tokens per second on an M5 Max and 178 tokens per second on the Galaxy S26 aren't theoretical. They're the speedup you'll actually see.

This is the kind of detail that separates shipping products from shipping papers.

## The Tree-Based Approach

The technical contribution here is also worth understanding. Speculative decoding normally works like this: a small draft model predicts the next token, the large model checks it, and you move on. DFlash extended this to predict whole blocks. DFlash2 goes further, keeping multiple candidates per position and using a selector to pick the best path.

Liquid's approach builds a tree from the most likely candidates, scoring each by its full path probability from the current token. When the drafter is confident, the tree collapses to a single line. When it's uncertain, the tree branches into alternatives. The target model verifies the entire tree in one forward pass, with each node attending only to the prompt and its ancestors.

What matters here is the tree shape adapts to the drafter's actual uncertainty. On M5 Max, they use trees of size 15. On Galaxy S26 Ultra, trees of size 34, tuned to each chip's memory-to-compute ratio. The Galaxy accepts 5.4 tokens per verification pass versus 5.1 on the M5 Max, showing that the larger tree pays off on the more constrained device.

## Why Transfer Without Retraining Is Surprising

One detail I'd want more investigation on: the same drafter works across Apple's Q4_0 QAD format and Snapdragon's NPU 4-bit format without retraining. That's impressive, but I'm curious where it breaks. Dense technical prose and structured outputs like JSON and code tend to show quantization drift first. The benchmarks use balanced text sets (SpecForge). I'd want acceptance rate numbers for domain-specific workloads before assuming universal transfer.

That said, if the transfer holds across hardware-specific quantization formats, that's genuinely useful for a tool vendor. You could ship one drafter, run it against whatever 4-bit format the device uses, and get predictable speedup.

## The Local Tokens/Second Problem

I build an AI API comparison tool myself, and this release made me think about how to surface local inference costs. Tokens per second is useless without context. 1,353 tokens/sec on M5 Max sounds fast until you factor in acceptance rate, retries on rejected tokens, and the memory footprint of keeping both drafter and target in VRAM. The local break-even against cloud APIs depends on all of those variables, and they vary by workload.

Liquid's measurement methodology (batch size 1, their own inference engine, recommended sampling settings) is transparent enough that you can reason about extrapolation. That's good practice. But I'd push the ecosystem toward standardized benchmarks that include full cost of ownership: memory, power draw on battery, latency variance, and acceptance rate on domain-specific tasks.

If you're running LFM3-1.7B or LFM3-VL-2B locally on recent Apple silicon or Snapdragon, the DFlash2 drafters are worth integrating. The speedup is real, the implementation is open, and the training methodology respects actual hardware constraints. For less powerful chips (M4 and earlier), they also released DSpark drafters as a lighter alternative.

The question isn't whether edge AI is fast enough now. It's whether we're measuring speed in ways that actually predict production performance.

Source: https://huggingface.co/blog/LiquidAI/lfm3-dflash2