---
title: "Programmatic Inference: Making Language Models Actually Follow Instructions"
description: "IBM Research's ProgInf trains smaller models to generate self-checking Python programs, achieving 8B-class performance at 3B scale while reliably catching and fixing requirement violations."
date: 2026-12-15 18:00:20 +0530
tags: rollup, artificial-intelligence, language-models, ai-verification, inference-optimization
image: "https://images.unsplash.com/photo-1534998158219-e4b687b062c4?q=80&w=1674"
featured: false
---

I've been watching the gap between what language models *can* do and what they *actually deliver* widen lately. A model might nail the substance of a request but botch the format, miss word limits, or return incomplete tables. These aren't deep reasoning failures; they're constraint violations that any deterministic checker could catch. IBM Research just released something that made me rethink how we should deploy LLMs at scale: Programmatic Inference, or ProgInf.

The core insight is elegant. Instead of asking a model to satisfy all constraints in one pass, have it write a Python program that orchestrates model calls with built-in checks and repair logic. Fail a check? Retry with feedback, up to a budget. The model stays focused on what it's good at (language and reasoning), while the program handles what machines are actually good at (deterministic verification and control flow).

## How ProgInf Actually Works

There are two components. A Program Generator (trained with a lightweight LoRA adapter on the base Granite model) writes request-specific Python programs using Mellea, an open-source library for generative code. An Executor runs those programs, applying checks and orchestrating retries.

Take their concrete example: a task asks for a table with three rows, specific columns, and explanations under 20 words each. A direct model call might return just the headers on the first try. ProgInf's generator writes a program that includes both a Python validator (checking structure, counts, word limits) and a model judgment (asking if explanations actually address the question). When the first attempt fails, Mellea retries with feedback. Second attempt? Complete, valid table.

I find this approach pragmatic because it acknowledges reality: models are probabilistic and sometimes miss structured requirements, but we have deterministic tools to verify and correct output.

## The Performance Numbers Are Worth Paying Attention To

Across seven instruction-following benchmarks, ProgInf boosts average scores by 4.7 points (3B) and 5.3 points (8B) compared to direct inference. That's not huge, but here's the kicker: a 3B model with ProgInf reaches the same instruction-following performance as a direct 8B model (42.1 vs 41.0). For anyone shipping models at scale, that's a 2.67x parameter reduction with identical reliability.

The gains concentrate where constraints pile up. Counting and length requirements jump 12.1 points at 3B. On ManyIFEval requests with five to eight instructions, 8B sees gains of 10.8-11.5 points. This is the enterprise pattern: fixed format, length limits, many small rules. ProgInf absolutely shines there.

Ablations show local repair (retrying failed calls with feedback) delivers gains comparable to Best-of-N sampling but with fewer extra tokens generated. At 3B, repair adds 2.3 points of improvement; at 8B, 1.7 points. Both modest, but efficient.

## Training Matters More Than You'd Think

Untrained models asked to generate Mellea programs fail 74% of the time (3B) and 68% (8B). Training on 34,000-24,000 instruction-program pairs using supervised fine-tuning, then reinforcement learning with Group Relative Policy Optimization (GRPO), makes those programs actually executable.

The reward function is cleverly constrained: a program only wins if it passes while not worsening any quality signal, or if it passes while a baseline fails. This avoids chasing gaming metrics.

## What This Means for Application Builders

I see three immediate implications. First, you can deploy smaller models confidently if you wrap them in verification logic. At parameter parity, you get more reliable output. Second, [like retrieval-augmented generation](https://mgks.dev/tags/rag/), this is a pattern that layers on top of existing models. You're not replacing your inference stack; you're adding a verification layer. Third, the approach is model-agnostic. ProgInf is demonstrated on Granite, but the recipe applies to other LLMs.

There's also a philosophy shift embedded here. Instead of asking "can we make models better at following instructions," we're asking "can we make models *and programs* together better at this?" That feels more honest about what models are good at versus what deterministic code excels at.

## Open Questions

I'm curious how ProgInf scales to truly complex multi-step reasoning where the program itself needs to be invented per-request. The examples shown are well-structured constraints, not emergent problem solving. Also, how does this play with agent frameworks like [LangChain or similar orchestration tools](https://mgks.dev/tags/agent-frameworks/)? Do you generate the program once and cache it, or regenerate per request?

IBM is sharing the ProgInf adapter, Mellea toolkit, and agent integrations soon. That's the right move; the community will find uses I haven't thought of.

The deeper question is whether we're entering an era where language model capability is increasingly about scaffolding, not scale. If a 3B model wrapped in the right program beats a raw 8B model on instruction following, we're measuring a different thing than pure model quality. That's not a complaint; it's exactly how systems should work.

Source: https://huggingface.co/blog/ibm-research/programmatic-inference