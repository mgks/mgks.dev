---
title: "LFM3-DFlash2: Why Edge AI Speed Claims Finally Matter"
description: "Liquid AI's new speculative decoding drafters hit 3.4-4.5x speedups on phones and laptops. Here's what actually changed about how we measure edge inference."
date: 2026-12-27 06:00:20 +0530
tags: rollup, artificial-intelligence, edge-ai, inference-optimization, quantization
image: "https://images.unsplash.com/photo-1633412802994-5c058f151b66?q=80&w=2070"
featured: false
---

I've been skeptical of edge AI speed claims for years. Every new model ships with benchmarks that evaporate the moment you run it on actual hardware under real constraints. But LFM3-DFlash2 changed how I think about this, not because the absolute numbers are revolutionary, but because of one detail buried in the methodology: they tuned the drafter against the 4-bit quantized target model, not the full-precision version.

This is the kind of boring-sounding decision that actually matters. Most optimization work chases numbers that look good in papers. This one chases what works when your phone's NPU is running compressed weights.

## Speculative Decoding Finally Fits the Hardware

Speculative decoding isn't new. The basic idea is simple: a small draft model predicts several tokens ahead, the big model verifies them all in one pass, and you keep the ones that match. If the draft model is good, you save a ton of forward passes. DFlash improved this by drafting entire blocks at once instead of token-by-token. DFlash2 goes further with a tree structure that adapts to the drafter's confidence.

What's different here is that they're building the tree differently. Instead of a linear chain of predictions, they keep multiple candidates at each position and score whole paths. When the drafter is confident, the tree collapses to a single line. When it's unsure, branches multiply. The target model verifies the entire tree in one forward pass, with each node only attending to the prompt and its own ancestors. It's elegant and practical.

But here's the thing that made me sit up: each drafter has 338.8M parameters and drafts 15 tokens per pass. That's not tiny. On an M5 Max, you're looking at 3.4x speedup for LFM3-1.7B text generation, hitting 1,353 tokens per second. On a Galaxy S26 Ultra, it's 4.5x speedup, reaching 178 tokens per second sustained on the NPU with a warm phone.

Those are real numbers. But they're only credible because of how they got there.

## The Quantization Gap Nobody Talks About

Most drafter work trains against BF16 (full precision) models and assumes the 4-bit quantized version stays close enough. It doesn't. Quantization shifts token distributions just enough that your drafter's acceptance rate drops in production. I've built [inference optimization pipelines](https://mgks.dev/tags/inference-optimization/) before, and I've watched this happen in real time: a 95% acceptance rate on the validation set becomes 78% when you plug in the actual 4-bit model.

Liquid AI's approach was different. They trained the drafters on BF16 rollouts, but after each epoch they measured acceptance rate against the 4-bit target and picked checkpoints based on that, not validation loss. This single decision makes the speedup claims transferable to actual edge devices.

There's another detail I want to highlight: the same drafter worked on both Apple's Q4_0 QAD format and Samsung's Snapdragon NPU 4-bit format without retraining. That's not an accident. It suggests the drafters learned to predict tokens at a level of abstraction that generalizes across quantization schemes, which has implications for how portable these optimizations could become.

## What This Means for Local-First AI

I build an AI API price-comparison tool, so I think about this constantly: when does running inference locally make economic sense against cloud APIs? It depends on throughput, latency, and accuracy. Everyone focuses on throughput. Nobody counts acceptance rate and correction retries.

If your drafter accepts 5.1 tokens per verification pass and your verification pass costs about 15x what a draft pass costs, you're saving real time and energy. But if acceptance rate degrades on domain-specific outputs like JSON, code, or technical prose, the picture changes. I'd want to know whether these drafters hold up on structured generation, where quantization drift tends to show up first. That's the [quantization](https://mgks.dev/tags/quantization/) detail that actually determines whether local inference beats cloud for a given workload.

The hardware-aware tree sizing is clever too. They use smaller trees on the M5 Max and larger trees on the Galaxy S26 Ultra, tuned to each chip's memory-to-compute ratio. That's the kind of optimization that only matters if you're shipping real products to real constraints.

What I'm curious about now is whether this approach scales to other quantization schemes, or whether these drafters are specifically tuned to the formats Liquid AI tested. If the former, we might be looking at the beginning of a world where local inference is genuinely competitive again.