---
title: "GPT-6.3 Astra Makes AI Animation and 3D Modeling Surprisingly Accessible"
description: "OpenAI's new GPT-6.3 Astra excels at generating 2D/3D animations and models by combining image generation with custom code. Here's what developers need to know."
date: 2026-12-19 18:00:22 +0530
tags: rollup, engineering, ai-video, code-generation, 3d-modeling
image: "https://images.unsplash.com/photo-1747920523600-bd6a3d064f4d?q=80&w=2070"
featured: false
---

Within 48 hours of GPT-6.3 Astra's general availability, it became clear that this model has an unexpectedly strong superpower: animation and 3D modeling. I decided to test it myself, and what I found suggests we're entering a new phase where AI can orchestrate complex creative workflows that previously required specialized technical knowledge.

## Generating Video Through Orchestration

When I prompted Astra to "make the most AI-slop video you possibly can," I was curious whether it would actually understand the aesthetic. It did, with disturbing confidence. The model generated a video of a kitten whose birthday party flooded Dubai, rescued by a comically muscular pelican on a bicycle (which was apparently a callback to my previous conversations, thanks to ChatGPT's memory feature). The result was absurd and somehow perfect.

What's crucial here is *how* Astra achieved this. OpenAI retired Sora earlier this year, so this isn't a dedicated video generation model. Instead, Astra used a creative workaround: it generated static images using their image generation tool, then wrote a custom C++ animation engine to bring them to life. The model generated six triptych images (the model's own term), then orchestrated 1,635 lines of C++, 660 lines of Python, and 158 lines of JavaScript to animate them, simulate fluid dynamics for tears, generate rotating coins, and even extract pelican legs to create cycling animations.

This approach reveals something important about where AI is heading. Rather than waiting for monolithic models to handle every creative task, newer LLMs are becoming excellent at *orchestrating* workflows. They can reason about which tools to use, write glue code that combines them, and iterate based on results.

## Code Generation as a Creative Medium

I've written before about [AI code generation](/tags/code-generation/), but Astra shows a marked preference for C++ that I haven't seen in earlier models. When I asked it to significantly upgrade my Battle Drones RTS game (originally built with Claude Opus 5.5), it added an arcade mode where you control individual units, redesigned the UI, and implemented tire tracks for tanks. The graphics upgrades weren't just reskins; they involved meaningful code changes.

What struck me was that Astra provided build scripts as a zip file and even created an explainer video showing how each animated scene was constructed. This meta-level of documentation suggests the model understands that developers need to maintain and modify its output, not just consume it.

I noticed something else while browsing Twitter: multiple developers showed game projects that had an almost identical visual aesthetic. David Cramer posted a screenshot of his Astra-generated game, and I immediately spotted similar design language in projects from other developers. This suggests Astra has developed a strong visual preference for game interfaces and environments. That's not necessarily a problem, but it means the initial outputs might converge on predictable patterns before you customize them further.

## 3D and Interactive Projects at Scale

When I asked Astra to create a 3D video of a kakapo parrot using Blender, the initial frames showed impressive feather detail. But when I played the animation, the bird's face moved in ways disconnected from its body. Opening the generated Blender file revealed something pragmatic: Astra had only built out the geometry for areas that would appear on screen. The 130MB file size (inflated by all those feathers) suggested it had generated substantial detail, just not in every direction.

This optimization instinct is interesting. Rather than building a complete 3D model, Astra took an approach that many visual effects studios use: build only what the camera will see. It's a practical constraint that hints at deeper reasoning about efficiency.

Across Twitter, I'm seeing projects that feel genuinely impressive: an explorable abandoned swimming pool in WebGL, an infinite city of neo-Gothic towers in a storm, a time-lapse of Sagrada Familia's construction. These aren't trivial outputs. They represent Astra driving browsers, writing WebGL code, and understanding how to structure interactive experiences.

## What This Means for Developers

The trajectory matters here. We're moving past "AI writes code" into "AI orchestrates technical workflows to create finished experiences." If you're building tools, creative software, or anything that involves multiple specialized components, [AI orchestration](/tags/ai-video/) becomes a multiplier for small teams. Someone who knows code but not 3D modeling or video production can now delegate those steps to an AI that understands how to chain them together.

The question isn't whether this replaces specialized tools or expertise. It doesn't, yet. The question is whether having an AI capable of rapid iteration on complex technical workflows changes how you approach creative projects.

Source: https://simonwillison.net/2026/Dec/13/astra-is-a-beast/