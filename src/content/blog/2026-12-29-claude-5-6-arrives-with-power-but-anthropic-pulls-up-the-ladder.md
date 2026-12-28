---
title: "Claude 5.6 arrives with power, but Anthropic pulls up the ladder"
description: "Anthropic's new Claude models are capable, but their LLM pretraining restrictions spark backlash. What does this mean for AI research?"
date: 2026-12-29 00:00:20 +0530
tags: rollup, engineering, anthropic, llm-models, ai-safety
image: "https://images.unsplash.com/photo-1727434032792-c7ef921ae086?q=80&w=2232"
featured: false
---

Anthropic dropped Claude Sonnet 5.6 and Opus 5.6 this week, and they're legitimately impressive. Same pricing as before, double the usage limits, and based on my testing, they represent a solid capability jump. But here's what's got the community fired up: Anthropic is now blocking their models from being used for LLM pretraining research.

Sam McCandlish's announcement frames this as a safety issue. The concern is real enough on its surface: as models get better at discovering compute multipliers, the ability to build powerful systems becomes democratized. Anthropic doesn't want Claude helping build "dangerous models without safeguards" or accelerating some kind of uncontrolled intelligence explosion.

But let's be honest about what's happening here. Anthropic is already using Claude to accelerate its own research. By their own admission, they're finding compute multipliers with their models and carefully guarding those discoveries. So the policy creates a two-tier system: Anthropic gets to use Claude as a research accelerator, but everyone else doesn't.

## The Ladder Gets Pulled Up

I get the safety argument, I really do. But this feels less like safety and more like competitive moat-building. Anthropic is at the frontier right now, and this policy ensures outside researchers can't use Claude to help them catch up. It's the classic move: innovate, then restrict the tools you used for innovation.

The community's response has been swift. A new "MIT + NO CLAUDE" license (MITNC-1.0) is making the rounds, and it's already in 11,000 repositories. The idea is straightforward: permissive licensing for everyone except Anthropic. It's a protest license, and it's working.

What interests me most is what this says about the AI industry's maturation. We're moving past the "let's release everything" phase into one where companies are strategically managing what capabilities they distribute. OpenAI did this with GPT-4's training details. DeepSeek did this by being coy about their inference optimizations. Now Anthropic's doing it with pretraining research. This is the new normal.

## How Do They Actually Perform?

I spent some time with Opus 5.6 at San Francisco airport (naturally, I turned the airport terminals into a giant stomping mech robot). The model is sharp. It takes physics seriously, adding center-of-mass visualization to animations without being asked. It's creative in its problem-solving: at one point I caught it rendering sound as an image so it could use vision input to verify audio levels. These aren't mistakes; they're signs of genuine reasoning.

I also ran the same pelican-on-bicycle tests I've used for GPT-6.3 Astra and Gemini 4 Neon. The Max effort level produces surprisingly coherent results. Opus 5.6 adds AI in-jokes and understands slop aesthetics in a way that suggests real pattern matching rather than template filling.

Sonnet 5.6 is now Anthropic's free tier, which makes it worth noting: it's probably the most capable freely available model right now. I haven't spent extensive time with it yet, but the barrier for experimentation just dropped significantly.

## The Competitive Landscape

These models are competing directly with [GPT-6.3 Astra](https://mgks.dev/tags/gpt/) and Gemini 4 Neon. Anthropic's benchmarks show Opus 5.6 ahead, but benchmarks are always suspicious. Real-world performance is messier. Astra's strength in video and 3D modeling means Claude has to prove itself in those domains consistently, not just on static code generation.

What's fascinating is that December has become the season for frontier model releases. All three major labs have shown their hands. We're heading into 2027 with genuine alternatives at the top level.

I'm watching DeepSeek carefully. They have a track record of Christmas-season releases, and their v3 launch on Christmas 2024 was genuinely disruptive. If they drop something in the next few days, it could reshape the conversation entirely.

## What This Means for Developers

The research restrictions matter less for most of us building products. The practical impact is smaller. What matters more is that we're in a phase where model selection is becoming genuinely strategic. You need to understand not just what a model can do, but what its creators will and won't let you do with it.

The MITNC-1.0 protest license is symbolic, but it signals something real: developers are thinking about the long-term implications of choosing tools from companies that might restrict them later. That's healthy friction.

If Anthropic believes pretraining research is too dangerous for external researchers but safe enough for them, they should be ready to defend that publicly with evidence, not just philosophy.

Source: https://simonwillison.net/2026/Dec/21/claude-5-6/