---
title: "LFM3-DFlash2: Speculative Decoding Finally Makes Edge Inference Practical"
description: "Liquid AI's new draft models achieve 3-4x speedups on phones and laptops. Here's why the technical approach matters for local AI."
date: 2026-12-30 18:00:20 +0530
tags: rollup, artificial-intelligence, edge-ai, inference, speculative-decoding
image: "https://images.unsplash.com/photo-1561557944-6e7860d1a7eb?q=80&w=2070"
featured: false
---

Liquid AI just released LFM3-DFlash2, and I think this is one of those releases that quietly solves a real problem without the hype. Speculative decoding has been theoretically sound for years, but getting it to work reliably on quantized models running on actual phones? That's harder than it sounds.

The core insight here is deceptively simple: instead of having a small draft model guess tokens one-at-a-time, build a tree of the most likely candidates and verify them all in one forward pass with the target model. When the drafter is confident, the tree is a single path. When it's unsure, it branches. The target model checks the whole tree at once, keeping tokens that match its own distribution.

## Why This Actually Works on Real Hardware

What impressed me most wasn't the speedups themselves (though 3.4x on M5 Max and 4.5x on Galaxy S26 Ultra are genuinely good). It was how they handled quantization. They trained the drafters against BF16 target models but then measured acceptance rates using the actual 4-bit quantized versions at checkpoint selection time.

This is the detail that makes the claims credible. Quantization shifts token distributions enough that validation loss on the full-precision teacher doesn't predict real decoding behavior. I've seen teams miss this and ship drafters that look great in benchmarks but underperform on actual hardware. Liquid didn't fall into that trap.

The fact that the same drafter works across different 4-bit quantization schemes (Q4_0 QAD on Apple silicon and Snapdragon NPU format) without retraining is also telling. It suggests the drafters learned robust, hardware-agnostic representations rather than overfitting to one quantization approach.

## The Hardware-Aware Part Matters

I also noticed they tuned the draft tree size to each chip's memory-to-compute ratio. M5 Max gets a tree of 15, Galaxy S26 Ultra gets 34. This is exactly the kind of optimization that separates "works in theory" from "works in practice."

On phones with constrained memory, you don't want a massive tree sitting in VRAM. On compute-rich chips, you can afford to draft more aggressively. The fact that the Galaxy S26 Ultra accepts 5.4 tokens per verification pass versus 5.1 on the M5 Max shows the tuning paid off.

For context, here's what this means for real-world usage: if you're running LFM3-1.7B on an M5 Max, you're looking at around 1,353 tokens per second with the drafter versus 400 without. That's the difference between "snappy" and "waiting for the model to think." On a phone, 178 tokens per second versus 40 is massive.

## What This Means for the Local AI Ecosystem

I think this matters for a few reasons beyond the speed numbers. First, it's validating that [edge inference](https://mgks.dev/tags/edge-ai/) doesn't have to be a second-class citizen. The speedups are real, the approach is principled, and it's available today.

Second, it's starting to push the conversation away from "can we run this model locally" and toward "how do we run it well." Speculative decoding is a technique that benefits from understanding both your model and your hardware. Teams that invest in this kind of optimization are going to build better local experiences.

Third, there's a subtext about quantization I keep thinking about. We've been treating quantized models as approximations of full-precision models, good enough for inference but not perfect. This work suggests that if you're designing a system end-to-end, you can account for quantization distribution shifts early. That's a mindset shift.

## The Open Question

I don't see benchmarks for structured outputs like JSON or code, or domain-specific technical prose. That's where quantization drift typically shows up first in real deployments. I'd be curious whether the 5.4 token acceptance rate holds up when you're generating format-constrained outputs versus free-form text, or if it degrades as expected. This matters for anyone building actual applications, not just demo benchmarks.

If you're running 4-bit LFM3 models on recent Apple silicon or flagship Android phones, this is worth trying. The speed gains are substantial enough to change how you think about local inference, and the technical approach is sound enough that I expect to see this pattern replicated across other model families.

The question isn't really whether local inference is fast enough anymore. It's whether we're going to invest the effort to make it actually good.

Source: https://huggingface.co/blog/LiquidAI/lfm3-dflash2