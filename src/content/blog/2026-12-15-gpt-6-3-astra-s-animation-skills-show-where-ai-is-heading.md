---
title: "GPT-6.3 Astra's Animation Skills Show Where AI is Heading"
description: "OpenAI's new model generates impressive 2D/3D animations and videos using code and image generation. What it means for developers."
date: 2026-12-15 12:00:21 +0530
tags: rollup, engineering, ai-video, code-generation, 3d-modeling
image: "https://images.unsplash.com/photo-1451187580459-43490279c0fa?q=80&w=2072"
featured: false
---

It's been less than two days since GPT-6.3 Astra went live, and the internet is already flooded with jaw-dropping 3D projects, animated videos, and interactive experiences. I decided to dig in myself, and what I found is both impressive and somewhat unsettling in how it reveals where AI development is heading.

When I saw Matthew Berman's prompt "Make the most AI-slop video you possibly can," I had to try it. What Astra produced was absurd: a kitten whose birthday party gets zero likes, triggering tears enough to flood Dubai, and a rescue by a jacked anthropomorphic pelican on a bicycle wearing a tank top and gold chain. The model even referenced my personal benchmark for AI image generation (a pelican on a bicycle) through the ChatGPT memory feature, which it had invisibly injected into the conversation. I remain uncomfortable with that feature, though I admit Astra's dry humor about it was excellent.

## How It Actually Works

Here's where it gets interesting: OpenAI retired Sora, their video generation model, earlier this year. So how did Astra create this 30-second animated video? The answer is surprisingly elegant: it used code.

Astra generated six images as reference frames, each a triptych (the model's own term), using their image generation tool. Then it wrote a custom animation engine in C++ to bring them to life. The code was substantial: 1,635 lines of C++, 660 lines of Python, and 158 of JavaScript. What impressed me most wasn't the size but the specialization. The engine included `tears.h` for fluid simulation, `money.h` for procedurally generated coins and fluttering bills, and `cycling.h` to deform and animate the pelican's legs. Audio came from CMU's Flite speech synthesis, music from FluidSynth with a sound font, and captions rendered via Node.js.

This approach is fundamentally different from what we might have expected. Instead of a monolithic video generation model, Astra is orchestrating multiple tools and writing production-quality code to glue them together. This matters because it suggests future AI won't be about single mega-models doing everything, but about models that are genuinely good at wielding other tools.

## The Implications for Game Development

I tested Astra on my Battle Drones RTS project (originally built with Claude Opus 5.5) and asked it to be "ambitious and wildly creative." It didn't disappoint. It added an Arcade mode where you control individual units, implemented tire tracks for tanks (a surprisingly delightful detail), and redesigned the launch screen. The results aren't perfect, but the direction is unmistakably fun.

What's wild is that David Cramer showed me similar game projects created by Astra, and they all share a distinctive visual aesthetic. This suggests the model has learned something about what makes game interfaces appealing. That's going to accelerate game prototyping for small teams.

## Where 3D Modeling Is Right Now

I pushed Astra toward Blender, asking it to create a realistic 3D video of a kakapo parrot. The initial frame was genuinely impressive, with detailed feathers. But when I played the animation, the face moved disconnected from the body. I opened the Blender file (130MB, bloated with geometry) and realized Astra had only modeled the visible parts of the bird. It's a clever optimization but a limitation that becomes obvious on closer inspection.

This pattern repeated across Twitter. People are posting incredible browser-based experiences: an explorable abandoned swimming pool, an infinite city of neo-Gothic towers in a storm, a time-lapse of Sagrada Familia's 144-year construction, a voice-controlled Daft Punk tribute. Each one represents hours of specialized work compressed into minutes of model interaction.

## What Developers Should Care About

The real story here isn't that Astra can make AI-slop videos or 3D models. It's that the model understands how to decompose complex creative tasks into code, image generation, and procedural animation. It knows when to use C++, when to use Python, and when to invoke external tools.

I'm on the $200/month OpenAI plan, and the 3x usage allowance for 6.3 compared to 6.2 means I can default to Ultra mode without destroying my budget. That accessibility is going to matter. Developers will start using this for things beyond novelty videos.

Read more about how this compares to other approaches in my piece on [code generation breakthroughs](https://mgks.dev/tags/code-generation/) and explore what this means for [the future of AI tools](https://mgks.dev/tags/ai-video/).

The question now isn't whether AI can create impressive visuals. It's whether we're ready for a world where the barrier to entry for game development, 3D animation, and interactive experiences has dropped this dramatically.

Source: https://simonwillison.net/2026/Dec/13/astra-is-a-beast/