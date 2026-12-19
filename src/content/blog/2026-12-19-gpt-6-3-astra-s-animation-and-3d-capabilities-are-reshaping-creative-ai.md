---
title: "GPT-6.3 Astra's Animation and 3D Capabilities Are Reshaping Creative AI"
description: "Exploring how OpenAI's new Astra model generates impressive 2D/3D animations and videos through code generation, with real implications for developers."
date: 2026-12-19 06:00:22 +0530
tags: rollup, engineering, ai-video, code-generation, 3d-modeling
image: "https://images.unsplash.com/photo-1747920523600-bd6a3d064f4d?q=80&w=2070"
featured: false
---

Within 48 hours of GPT-6.3 Astra becoming generally available, one capability stood out above the rest: its talent for generating 2D and 3D animations and modeling. I decided to test it myself, and what I discovered has serious implications for how developers will approach creative workflows.

The first thing that surprised me was how Astra doesn't actually generate video directly. After Sora's retirement earlier this year, I wondered how this was even possible. The answer turns out to be elegant and practical: code. Astra uses static image generation paired with custom animation engines written in C++ to create surprisingly polished video content.

## How the Magic Actually Happens

When I ran the prompt "Make the most AI-slop video you possibly can" through ChatGPT's iOS app, Astra generated six images using its image generation tool, then wrote a custom 1,635-line C++ animation engine to bring them to life. It also generated 660 lines of Python and 158 of JavaScript for orchestration.

What fascinated me most was seeing the specialized tools it created. The `tears.h` module simulates fluid dynamics for the character's crying scenes. The `money.h` component generates rotating coins and fluttering bills purely through code. The `cycling.h` module extracts and deforms leg parts from the pelican image to create the illusion of pedaling motion. This isn't just string-together outputs; it's thoughtful, modular architecture.

The audio layer was equally impressive. CMU's Flite speech synthesis drove the narration through Python ctypes, while FluidSynth generated the musical score using the TimGM6mb.sf2 soundfont. Node.js handled caption rendering with proper emoji and typography support.

## A New Paradigm for Developers

What excites me most is what this means for how we'll approach creative generation in the future. Instead of waiting for specialized AI video models, developers can now leverage code generation to orchestrate multiple tools into sophisticated outputs. This is fundamentally different from previous approaches.

I tested this philosophy on my Battle Drones RTS project. I simply asked Astra to be "ambitious and wildly creative" in improving the game. The resulting PR wasn't just competent; it redesigned the launch screen, added an "arcade mode" for individual unit control, and introduced visual details like tank tire tracks. It understood game design principles in a way that felt intuitive.

What's striking is that Astra demonstrated consistent aesthetic preferences across projects. David Cramer pointed out that multiple game projects created by Astra share a recognizable visual style. This suggests the model has developed reliable, predictable design sensibilities that developers can either work with or deliberately work against.

## The 3D Modeling Frontier

My experiment with Blender revealed both the potential and current limitations. I asked Astra to research kākāpō parrots online and create a realistic 3D video. The initial frame showed impressive feather detail, but the animation revealed an interesting shortcut: Astra only fully modeled the parts visible in the shot. The face deformation didn't properly connect to the body because the rear portions were simplified.

This isn't laziness; it's efficiency. For production work, this approach could be powerful. You'd get film-quality results for the parts that matter while maintaining reasonable file sizes and generation times. The 130MB Blender file still seemed excessive, but it's a constraint we can work with.

The Twitter examples Astra has enabled in just two days are genuinely impressive: interactive abandoned swimming pools, procedurally generated neo-Gothic cities, architectural time-lapses, voice-controlled music visualizers. These aren't trivial experiments.

## What This Means for Our Work

For developers, the implications are significant. Code generation combined with animation orchestration opens new possibilities for creative tools. We're not just getting better image generators; we're getting models that understand architecture, can reason about how to combine multiple tools, and can write production-quality code to execute complex visual ideas.

The fact that Astra prefers C++ over Python in my experiments is worth noting. This suggests the model has developed preferences based on problem context, not just training data frequency. That's a sign of genuine reasoning about tool appropriateness.

I'm particularly interested in [exploring how these capabilities might integrate with existing creative workflows](https://mgks.dev/tags/ai-integration/) and whether we'll see specialized models emerge for particular animation styles or domains.

The real question isn't whether Astra is impressive at animation and 3D work. It clearly is. The question is whether this represents a temporary peak before even more capable models emerge, or whether we're entering a sustainable era where code-driven creative generation becomes the standard approach.

Source: https://simonwillison.net/2026/Dec/13/astra-is-a-beast/