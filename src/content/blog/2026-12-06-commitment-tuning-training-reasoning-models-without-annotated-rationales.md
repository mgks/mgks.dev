---
title: "Commitment Tuning: Training Reasoning Models Without Annotated Rationales"
description: "Google researchers introduce JQ losses that unify SFT and RL through a single commitment parameter, enabling models to learn reasoning from input-output pairs alone."
date: 2026-12-06 06:00:21 +0530
tags: rollup, research, ai-research, reasoning-models, post-training
image: "https://images.unsplash.com/photo-1676825446819-284aad06dfdd?q=80&w=2070"
featured: false
---

I've been watching the post-training landscape shift, and this research from Google Cloud engineers Chu-Cheng Lin and Eugene Ie represents a meaningful crack in how we think about training reasoning models. The core insight is deceptively simple: what if we didn't need annotated reasoning traces at all? What if we could unify supervised fine-tuning and reinforcement learning into a single, tuneable spectrum?

That's exactly what commitment tuning does. The researchers introduce the JQ loss family, built on the Tsallis q-logarithm, which interpolates between pure RL (q=0) and supervised fine-tuning (q=1) using a single parameter they call commitment. The elegance here matters because it reframes an operational problem as a theoretical one.

## The Cold Start Problem

The standard recipe for post-training reasoning models has always felt inelegant to me. You bootstrap with supervised fine-tuning on annotated traces, then apply RL with verifiable rewards. But this two-stage pipeline assumes something crucial: clean reasoning traces exist. In domains like robotics, cross-modal control, or chemistry, reasoning traces aren't natural language. They're waypoints, clicks in an app, or sequences of bond changes. Annotating these is expensive or impossible.

Worse, cold start becomes a brick wall. When a model almost never produces a correct answer initially, standard RL barely moves the needle. The gradient signals are too weak. This is where commitment tuning's insight shines: by amplifying gradients on difficult examples inversely proportional to current success probability, the model gets traction precisely where it needs it most.

Think of it this way: for a financial reasoning question the model has never answered correctly, its success probability might be near zero (10^-9 at cold start for Qwen 3 0.6B). With high commitment (q=0.75), that example's gradient gets amplified roughly 5.6 million-fold. At q=1, it's amplified a billion-fold. That's the traction needed to escape cold start without annotated rationales.

## The Noise-Robustness Tradeoff

Here's where the research gets genuinely interesting. There's an asymmetry built into the commitment axis: high commitment escapes cold start quickly but memorizes noise readily. Low commitment resists noise but can't escape cold start at all. The researchers proved this theoretically and confirmed it empirically by deliberately corrupting 20% of training labels on FinQA.

At q=1, performance dropped 12-29% under noise. At q=0.75, it barely moved (at most 3% degradation). This isn't a minor detail. In https://mgks.dev/tags/post-training/, we're often working with messy real-world data. The ability to train effectively while maintaining robustness to label corruption is genuinely valuable.

## Practical Implications for Developers

What excites me most is the simplification this enables. The standard two-stage recipe required task-specific knowledge: prompt engineering for bootstrapping, reward shaping, careful annotation workflows. GARL (Gradient-Amplified RL), the resulting algorithm, trains in a single stage from input-output pairs alone.

The experiments show GARL outperforming GRPO (the baseline using prompts and reward shaping) on every model and benchmark tested. On Qwen 3 0.6B, GARL's majority-vote lead was +1.5 to +2.0 points. On Gemma 4 E4B, it reached +29.7 points. These aren't marginal improvements.

What matters most though is the domain applicability. This approach is explicitly designed for settings where annotated rationales don't exist. In robotics, where you have state-action sequences but no natural language explanations, this could be transformative. Same for chemistry or any domain where the reasoning process isn't interpretable text.

## The Bigger Picture

I think this research points toward a broader shift in how we approach post-training. We've been treating SFT and RL as fundamentally different beasts requiring different tooling and workflows. But if they're really points on a continuous spectrum, what else have we been wrong about? https://mgks.dev/tags/machine-learning/ usually benefits from unified frameworks that reveal hidden structure.

The commitment parameter itself is elegant: it's the training-time analogue of inference temperature. At sampling, temperature controls how sharply a model commits to its own distribution. During training, commitment controls how strongly each update pulls toward supervisory signals the model doesn't yet produce. Same intuition, different phase of the pipeline.

The research also reveals why standard workflows felt necessary. SFT at high commitment lifts models out of cold start fast. RL at low commitment comes second because it's robust to noise, something you only need once training has begun. But if you can find the sweet spot in between, you get both properties simultaneously.

The limiting factor now becomes validation. The researchers use validation data to select q, which is pragmatic but introduces another hyperparameter to tune. How sensitive is performance to this choice? How does optimal q vary with model scale, task complexity, or data quality? These are open questions.

What I keep thinking about is what happens when this scales to truly multimodal reasoning or domains we haven't tried yet, where the reasoning trace is so foreign to natural language that the concept of "annotated rationales" becomes almost meaningless.

Source: https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/