---
title: "LLMs Are Skipping the Vector Space Detour for Topic Discovery"
description: "Google's new embedding-free framework uses LLMs directly for privacy-preserving topic discovery across millions of shopping queries, ditching traditional vector clustering."
date: 2026-12-23 18:00:21 +0530
tags: rollup, research, llms, privacy, nlp
image: "https://images.unsplash.com/photo-1655720828018-edd2daec9349?q=80&w=2064"
featured: false
---

I've been watching the AI industry treat vector embeddings like a universal hammer for text understanding. But Google Research just published something that made me reconsider: what if we stopped projecting everything into continuous space and let LLMs work in the discrete text domain instead?

Their new framework, Conversational Architecture for LLM-Led Iterative Organization and Partitioning Engine (I know, the acronym is a mouthful), powers Google Shopping's merchant insights. It's embedding-free, which sounds radical, but the reasoning is sound.

## Why Embeddings Create Hidden Friction

Traditional topic discovery has followed the same pattern for decades: extract features, embed documents into vectors, cluster geometrically, interpret results. This works, but I see three problems that Google identified:

First, dense embeddings obscure interpretability. When you're trying to explain to a retailer why their queries cluster together, "they're close in 384-dimensional space" doesn't cut it. Second, adding noise for privacy (a critical requirement) causes utility cliffs in geometric space. Add noise to centroids, and suddenly your clustering falls apart. Third, this pipeline can't handle the scale gracefully. At billions of queries daily, continuous operations become computationally expensive.

The team realized something important: LLMs are already incredible at understanding discrete text. Why force a detour through vectors?

## Three Primitives Instead of Embedding Clusters

The framework uses three operations, applied recursively:

**Abstraction** compresses raw queries into semantic units. Instead of tokenizing "I need running shoes with arch support for marathon training," it extracts meaningful keywords and requirements directly.

**Synthesis** uses an LLM to aggregate those units into a candidate taxonomy. The model acts like a taxonomy specialist, grouping related concepts into hierarchical categories without computing vector distances.

**Assignment** classifies the full corpus into this schema, recursively partitioning into subcategories (L1 to L2 to L3).

No distances. No geometric operations. Pure discrete text reasoning.

## Privacy Becomes Native, Not Bolted On

What impressed me most is how they embedded differential privacy directly into the synthesis stage. They apply Discrete Gaussian noise to keyword frequencies, then threshold to retain only high-confidence terms. This creates a "privacy-safe" keyword set.

Here's the elegant part: the resulting taxonomy is synthesized *only* from this safe keyword set. That means the taxonomy schema itself is provably differentially private. When they classify millions of queries against this public schema, it costs zero additional privacy budget due to the post-processing property of DP.

This is a fundamentally different approach than trying to add noise to embeddings or cluster assignments. Privacy isn't a constraint layered on top; it's baked into the information flow. And unlike geometric clustering, which degrades catastrophically under noise, this approach gracefully accepts looser privacy guarantees by synthesizing coarser taxonomies.

## Production Reality: Hybrid Approach

I appreciate that Google didn't just publish theory. They solved the production problem: running LLM inference across hundreds of millions of queries is impractical. So they use distilled classifiers trained to replicate the LLM-synthesized taxonomy. This pairs the semantic depth and privacy guarantees of LLM synthesis with the efficiency needed at scale.

They also added an automated LLM auditor that scans generated taxonomies for brand safety and policy violations before merchants see them. This feels like table stakes for shipping AI-powered insights.

What matters for evaluation is that they measure aggregated topic distributions, not individual query labels. Using Symmetric Mean Absolute Percentage Error on trend distributions, they ensure the metric reflects actual product value: "Do merchants see accurate intent patterns?"

## Why This Matters Beyond Shopping

This work challenges an assumption I think many of us have accepted too quickly: that embeddings are the right primitive for all text understanding. Maybe they're not. For interpretable topic discovery at scale with formal privacy guarantees, staying in discrete space might be superior.

I suspect we'll see more discrete-space approaches emerge as teams realize that the embedding abstraction, while powerful, isn't universal. LLMs are remarkably good at understanding and reasoning about text directly. Sometimes the simplest path is the right one.

The real question isn't whether embeddings are good or bad; it's when to use them. This research suggests that for structured hierarchical discovery with privacy requirements, skipping the geometric detour might be exactly what we need.

Source: https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/