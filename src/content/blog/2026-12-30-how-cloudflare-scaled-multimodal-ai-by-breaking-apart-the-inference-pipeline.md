---
title: "How Cloudflare Scaled Multimodal AI by Breaking Apart the Inference Pipeline"
description: "Cloudflare's TEPD disaggregation architecture separates tokenization, encoding, prefill, and decode into independent services, reducing TTFT by 52% while handling 24% more throughput."
date: 2026-12-30 12:00:20 +0530
tags: rollup, cloud, ai-infrastructure, llm-optimization, distributed-systems
image: "https://images.unsplash.com/photo-1676825446819-284aad06dfdd?q=80&w=2070"
featured: false
---

When I first read about Cloudflare's approach to serving multimodal large language models at scale, I realized something important: the future of AI infrastructure isn't about building bigger monoliths, it's about building smarter disaggregation.

Cloudflare Workers AI hosts frontier models like DeepSeek-V4.1-Flash-1214 and Gemma 4 26B. These models are increasingly multimodal, meaning they accept both text and images as input. But here's the problem: before a model can process anything, that input needs to be converted into numerical representations the GPU can actually work with. And when you're serving thousands of requests per second, the CPU-bound tokenization and GPU-bound vision encoding become bottlenecks that cascade through your entire system.

## The Architecture Evolution

Cloudflare's previous approach used prefill-decode (PD) disaggregation, which independently scaled the compute-bound prefill stage and memory-bound decode stage. That was smart, but it wasn't enough for multimodal workloads. The problem: tokenization, vision encoding, and prefill all competed for GPU resources on the same pod. When you're processing large images, you lose precious GPU memory that should be reserved for key-value (KV) cache storage. Worse, if a request routed to a different pod after the first one cached results, you'd waste cycles re-encoding the same image.

Their solution was elegant: tokenize-encode-prefill-decode (TEPD) disaggregation. By separating these four stages across different services, Cloudflare could scale each independently. The tokenizer service runs on CPUs only, while just four single-GPU encoder replicas handle the entire production deployment. The results speak for themselves: 51.9% reduction in p95 time-to-first-token (TTFT) while serving 24.2% more prompt tokens per second.

## Smart Caching Unlocks Real Efficiency

What impressed me most wasn't the disaggregation itself, but how they optimized caching across this distributed system. When users ask follow-up questions about an image, ideally you only process new tokens, not the entire prompt again. Cloudflare uses Mooncake to share KV cache, but image encoder caches were local to individual pods. If a request routed elsewhere, boom, re-encoding.

Their solution involved three layers of KV cache reuse optimization. First, they built KV Lookup, a Rust service that maintains an eventually-consistent index of cached pages by subscribing to events from vLLM and Mooncake. This service tracks roughly 745 million Mooncake cache keys in 10 GiB of RAM, with p95 lookup latency of just 5 milliseconds. It tells the load balancer exactly which prefill pods and which remote cache contain which pages.

Second, they reproduced vLLM's hashing algorithm in their custom load balancer so they could check for cached prefixes before routing. This eliminated the need to query every prefill pod for every request. Third, they skip re-encoding images that are already covered by reusable KV cache, sending only new images to the encoder service in parallel.

## The Tokenization Challenge

Here's where things get really clever. For [token counting and optimization strategies](https://mgks.dev/tags/llm-optimization/), their tokenizer needs to know how many token positions each image will occupy. But calculating this requires knowing the image's dimensions, and getting that information naively would require either duplicate image preprocessing or encoding the image before you know if caching would even help.

The breakthrough: DeepSeek determines visual feature grid size based purely on image dimensions, not contents. So Cloudflare's load balancer reads the image header without decoding pixels, calculates the grid size, and tokenizes the entire request. Only then do they check the distributed KV cache and determine routing.

## Implications for Developers

What this means for the broader AI infrastructure ecosystem is significant. This isn't just an optimization for Cloudflare; it's a blueprint for anyone serving multimodal models at scale. The principle applies: when you have sequential stages in your inference pipeline with different resource requirements, disaggregation often beats optimization in-place.

I also notice they're being pragmatic about eventual consistency. KV Lookup's view isn't perfectly up-to-date, so occasionally predictions miss cached data. Rather than over-engineer for perfection, they let prefill pods detect missing embeddings and fail fast, then the load balancer retries with fresher cache info. This is production-grade thinking.

For developers building on Cloudflare Workers AI or similar platforms, this architecture means better latency and throughput when you're using multimodal models. For infrastructure engineers, it's a reminder that disaggregation opens doors that optimization closes. Sometimes the fastest system isn't the most tightly integrated one.

I wonder what happens when vision encoders themselves become a bottleneck, and whether we'll see further disaggregation into token-type-specific processing pipelines.

Source: https://blog.cloudflare.com/tepd-disaggregation/