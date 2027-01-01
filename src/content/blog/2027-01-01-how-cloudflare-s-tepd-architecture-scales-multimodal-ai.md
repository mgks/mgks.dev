---
title: "How Cloudflare's TEPD Architecture Scales Multimodal AI"
description: "Cloudflare decoupled tokenization and vision encoding from inference. The results: 52% faster time-to-first-token and 24% more throughput in production."
date: 2027-01-01 06:00:20 +0530
tags: rollup, cloud, ai-infrastructure, llm-optimization, distributed-systems
image: "https://images.unsplash.com/photo-1680783954745-3249be59e527?q=80&w=1064"
featured: false
---

I've been watching how AI inference platforms handle scale, and Cloudflare's latest architecture shift caught my attention because it reveals something fundamental about how we'll build production AI systems at scale.

The problem sounds deceptively simple: when you send a request with text and images to a multimodal model like DeepSeek-V4.1-Flash, it can't process raw files. First, text gets tokenized into numerical IDs. Images get encoded into embeddings by a vision transformer. Only then does the language model's attention mechanism kick in. On paper, these should happen sequentially on the same hardware. In practice, that assumption breaks everything.

## The Hidden Cost of Bundling

Cloudflare's engineers discovered that running tokenization, vision encoding, and prefill together on a single pod creates resource contention that's brutal at scale. Your GPU is trying to handle vision encoding while also maintaining the KV cache needed for the language model. Add large images or long conversations, and suddenly you're out of memory. Meanwhile, your CPU is stuck doing tokenization work that could happen elsewhere, starving the GPU of attention.

But here's the kicker: even with distributed KV caches (they use something called Mooncake), redundant work happens constantly. Imagine a user uploading a chart and asking follow-up questions. Each new message includes the original image. Before this change, if that request hit a different pod, the image would get re-encoded even though the conversation history was cached elsewhere. For requests with multiple large images, this waste compounds into measurable latency.

They reduced p95 time-to-first-token by 51.9% while serving 24.2% more prompt tokens per second. That's not incremental improvement; that's architectural validation.

## Disaggregation as Design Philosophy

Cloudflare's solution: tokenize-encode-prefill-decode (TEPD) disaggregation. Separate each stage into independently scalable services. The tokenizer runs on CPUs only, using vLLM's rendering pipeline. The vision encoder runs on just four single-GPU replicas. Prefill and decode stay on GPUs but now operate on already-processed inputs.

This is clever infrastructure thinking, but what interests me as a developer is the broader pattern. We're moving away from treating inference as a monolithic operation toward treating it as a pipeline with distinct cost profiles. Tokenization is CPU-bound and parallelizable. Encoding is GPU-bound but can be cached aggressively. Prefill is compute-intensive but memory-bound. Decode is memory-bound and latency-sensitive.

Once you see these distinctions, bundling them feels wasteful.

## The Cache Awareness Problem

The technical deep-dive here reveals something I hadn't considered: routing without cache awareness is essentially guessing. Before TEPD, Cloudflare relied on approximate token counts and historical cache hit rates. When a client migrated a long conversation from another provider, those heuristics fell apart instantly.

Their solution involves reproducing vLLM's KV cache hashing algorithm in the load balancer itself, then building KV Lookup: a Rust service that maintains an eventually-consistent index of cached pages across all GPUs and distributed storage. For each request, they calculate the exact prefix that's already cached. The load balancer can then route each request to minimize TTFT, without session affinity hints.

I find this particularly relevant if you're building [internal AI infrastructure](https://mgks.dev/tags/ai-infrastructure/) where cache efficiency directly impacts your cost and latency SLAs. Knowing your exact cache hit before routing isn't a nice-to-have; it's the difference between predictable performance and chaos.

## What This Means for Developers

For those of us building on these platforms, several implications matter. First, the abstraction is getting thinner. Cloudflare isn't hiding the disaggregated architecture; they're exposing it through better routing and caching semantics. This is good. Second, multimodal efficiency is becoming table stakes. If you're building with vision models, plan for vision encoding as a distinct bottleneck, not an implementation detail.

Third, and most practically: if you're processing repeated images in conversations, this architecture actually rewards that pattern now. Redundant image encoding is genuinely eliminated. That changes how you might structure prompts or manage image references in long-running conversations.

The broader insight is that we're moving from "throw GPUs at inference" toward "architect inference intelligently." Mooncake, KV caching, disaggregated serving, encoder-only mode: these aren't features, they're requirements for sustainable multimodal AI at scale. See [recent work on distributed inference](https://mgks.dev/tags/distributed-systems/) to understand why this shift matters industry-wide.

Cloudflare's results prove you don't need massive innovations; you need disciplined systems design that respects the actual physics of inference workloads. The question for everyone else building AI infrastructure is: how much latency are you losing by not thinking about it this way?

Source: https://blog.cloudflare.com/tepd-disaggregation/